# 015. VM은 인터럽트와 시간을 어떻게 받을까

> 분류: 가상화 · 본편 06 · 원문(티스토리): https://nyam-dh.tistory.com/77

> **한 줄 요약**: 게스트가 받는 인터럽트와 시간은 전부 **하이퍼바이저가 만든 가짜**예요. 초기 KVM은 인터럽트 하나를 넣을 때마다 VM exit와 VM entry를 거쳐야 했고, 시간을 읽을 때도 가상 장치를 흉내 내야 했어요. **APICv와 posted interrupt**는 "인터럽트 전달"을, **TSC offset/scaling과 kvmclock**은 "시간 읽기"를 VM exit 없이 하게 만든 장치예요.

## 이 글에서 답할 질문

- 게스트 OS는 인터럽트 컨트롤러(APIC)를 직접 만진다고 믿어요. 하이퍼바이저는 이걸 어떻게 속이고, 어떻게 인터럽트를 "주입"할까요?
- 인터럽트 하나에 VM exit가 몇 번 생길까요? APICv와 posted interrupt는 그중 무엇을 없앴을까요?
- VM이 잠깐 멈췄다가 다시 돌면 시계는 어떻게 될까요? `kvm-clock`이라는 clocksource는 무엇을 해결할까요?

## 💡 비유로 먼저 잡기

회의 중인 사람(vCPU)에게 급한 전화(인터럽트)가 왔다고 해 볼게요.

- **옛날 방식**: 비서(하이퍼바이저)가 회의실 문을 열고 들어가 회의를 **멈추게 한 뒤**(VM exit), 메모를 건네고, 다시 회의를 **재개시켜요**(VM entry). 그런데 회의 참석자가 "지금은 방해 금지"(인터럽트 비활성화) 팻말을 걸어 두었다면, 비서는 팻말이 내려갈 때 다시 불러 달라고 부탁해 두어야 해요.
- **posted interrupt**: 회의실 탁자 위에 **메모함**이 있어요. 비서는 메모를 넣고 작은 벨만 울려요. 참석자는 회의를 멈추지 않고 메모함을 확인해요.
- **시간**: 회의실 안 벽시계(TSC)는 회의실 밖 시계와 **시차**(offset)가 있어요. 비서는 "벽시계 값에 이만큼 더하면 실제 시각이에요"라는 **환산표**(kvmclock)를 탁자에 붙여 둬요.

비유가 깨지는 곳도 있어요. 실제 하드웨어에는 "비서가 없어도" CPU가 메모함을 알아서 읽는 회로가 들어 있어요. 소프트웨어가 아니라 **CPU가 직접** 처리한다는 점이 핵심이에요.

## 먼저, 진짜 x86에서 인터럽트가 오는 길

가상화를 보기 전에 실제 하드웨어의 경로를 정리할게요. 현대 x86의 인터럽트 컨트롤러는 세 층이에요.

| 부품 | 위치 | 하는 일 |
|---|---|---|
| **8259 PIC** | 칩셋 (옛 부품) | IRQ 0~15를 받아 CPU 하나에 전달. 지금은 부팅 초기와 호환용 |
| **IOAPIC** | 칩셋 | 장치의 인터럽트 선(핀)을 받아, 어느 CPU의 어느 벡터로 보낼지 정하는 **라우팅 표**(redirection table)를 가짐 |
| **Local APIC (LAPIC)** | CPU 코어마다 하나 | 실제로 인터럽트를 받아 우선순위를 따지고 CPU에 전달. **타이머**와 **IPI**(CPU 간 인터럽트)도 여기서 나감 |

여기에 PCI 장치는 **MSI/MSI-X**(Message Signaled Interrupts)라는 지름길을 써요. 인터럽트 "선"을 당기는 대신, 장치가 **특정 메모리 주소(0xFEExxxxx 영역)에 데이터 한 워드를 쓰면** 그게 곧 "이 CPU의 이 벡터로 인터럽트"라는 메시지가 돼요. IOAPIC를 거치지 않아요.

LAPIC 안에서 인터럽트는 이렇게 처리돼요.

1. 인터럽트가 도착하면 **IRR**(Interrupt Request Register, 256비트) 중 해당 벡터 비트가 켜져요. "대기 중"이라는 뜻이에요.
2. CPU가 인터럽트를 받을 수 있는 상태(RFLAGS.IF=1, 더 높은 우선순위 처리 중 아님)면, IRR에서 가장 높은 벡터를 골라 **ISR**(In-Service Register)로 옮기고 CPU에 전달해요.
3. OS의 인터럽트 핸들러가 끝나면 **EOI**(End Of Interrupt) 레지스터에 써서 "처리 끝"을 알려요. 그래야 같은 우선순위 이하의 다음 인터럽트를 받을 수 있어요.

이 과정에서 OS는 LAPIC 레지스터를 **아주 자주** 건드려요. 인터럽트마다 EOI를 쓰고, 다른 CPU를 깨울 때 ICR(Interrupt Command Register)에 쓰고, 타이머를 다시 맞춰요. 가상화에서 이게 문제가 돼요.

## 문제: 게스트는 진짜 APIC를 만질 수 없다

게스트가 진짜 LAPIC를 직접 만지게 두면 [01] 가상화란? VM의 조건과 분류 지도에서 본 **자원 제어 조건**이 깨져요. 게스트가 다른 물리 CPU에 IPI를 쏘거나, 호스트의 타이머를 바꿀 수 있으니까요. 그래서 하이퍼바이저는 VM마다 **가상 PIC, 가상 IOAPIC, vCPU마다 가상 LAPIC**를 만들어요.

여기서 두 가지 질문이 생겨요.

1. **누가 이 가상 장치를 구현하나?** QEMU(사용자 공간)인가, KVM(커널)인가?
2. **가상 인터럽트를 게스트에 어떻게 넣나?** 게스트는 하드웨어 인터럽트를 받는다고 믿어야 해요.

### 누가 구현하나: in-kernel irqchip

초기 KVM에서는 QEMU가 PIC/IOAPIC/LAPIC를 전부 에뮬레이션했어요. 그런데 LAPIC는 앞에서 봤듯이 **매우 자주** 접근돼요. 접근할 때마다 커널에서 QEMU까지 올라갔다 오면([05] KVM과 QEMU, I/O 가상화의 exit 처리 경로 중 가장 비싼 길) 너무 느려요.

그래서 KVM은 이 칩들을 **커널 안에** 구현했어요. 이걸 **in-kernel irqchip**이라고 해요. QEMU가 VM을 만들 때 KVM에 "인터럽트 컨트롤러는 네가 맡아"라고 요청하면, 그 뒤로 LAPIC 접근은 커널 안에서 끝나요.

| 구성 | LAPIC | IOAPIC/PIC | 특징 |
|---|---|---|---|
| 사용자 공간 irqchip | QEMU | QEMU | 가장 느림. 지금은 거의 안 씀 |
| **in-kernel (full)** | KVM | KVM | LAPIC·IOAPIC 접근이 커널에서 끝남 |
| **split irqchip** | KVM | QEMU | 자주 쓰는 LAPIC만 커널에, 드물게 쓰는 IOAPIC/PIC는 QEMU에. 커널 공격 면적을 줄이려는 절충 |

split이 나온 이유는 **보안**이에요. 커널 코드는 버그가 나면 호스트 전체가 위험해요. IOAPIC는 주로 부팅 때와 레거시 장치에서만 쓰이고, 현대 PCI 장치는 MSI로 IOAPIC를 건너뛰니까, 성능 손해 없이 커널 밖으로 뺄 수 있다는 판단이에요.

## 원리 1: 인터럽트 주입(injection)

가상 LAPIC의 IRR에 비트가 켜졌다고 해 볼게요. 이걸 게스트 CPU가 "받게" 하려면 하드웨어의 도움이 필요해요. VT-x는 VMCS의 VM-entry 제어 영역에 **VM-entry interruption-information** 필드를 둬요. ([04] VT-x와 메모리 가상화의 VMCS 구조 참고)

동작은 이래요.

1. KVM이 이 필드에 "벡터 N, 외부 인터럽트, 유효함"을 써요.
2. VM entry를 하면, CPU는 게스트 코드로 돌아가는 **바로 그 순간** 마치 진짜 인터럽트가 온 것처럼 게스트의 IDT에서 벡터 N의 핸들러로 점프해요.

여기서 두 가지 문제가 생겨요.

**문제 A: vCPU가 지금 게스트 코드를 실행 중이라면?** VMCS 필드는 VM entry 때만 읽혀요. 그래서 KVM은 그 vCPU가 돌고 있는 물리 CPU에 **IPI를 보내서 강제로 VM exit**를 시켜요(이른바 "kick"). 그다음 필드를 채우고 다시 entry해요.

IPI 하나로 exit가 나는 이유는 KVM이 VMCS에 **external-interrupt exiting**을 켜 두기 때문이에요. 이 설정이 켜져 있으면 게스트 실행 중 물리 CPU에 외부 인터럽트가 도착할 때마다, 게스트 IDT로 가지 않고 VM exit가 나서 호스트가 먼저 받아요. 호스트 장치의 인터럽트를 게스트가 가로채지 못하게 하려는 장치인데, KVM은 이걸 "vCPU를 멈춰 세우는 벨"로도 써요.

**문제 B: 게스트가 인터럽트를 꺼 두었다면?** 게스트가 `cli`를 실행했거나 다른 인터럽트를 처리 중일 수 있어요. 이때 주입하면 안 돼요. KVM은 VMCS에 **interrupt-window exiting**을 켜 두고 entry해요. 게스트가 인터럽트를 다시 받을 수 있게 되는 순간 CPU가 VM exit를 일으켜 줘요. 그때 주입해요.

이걸 다 합치면, APICv가 없을 때 **인터럽트 하나**의 비용은 이래요.

```
[장치 완료] → IPI로 vCPU kick ─────────────── VM exit ①
              KVM이 VMCS에 인터럽트 기록 → VM entry
              (게스트가 인터럽트 꺼 둠?) → interrupt window ── VM exit ②
[게스트 핸들러 실행]
              EOI 레지스터에 쓰기 ──────────────────────── VM exit ③
              (다른 vCPU 깨우려 ICR 쓰기) ───────────────── VM exit ④
```

VM exit 한 번은 세대에 따라 대략 수백 ns에서 1µs 이상이에요. 초당 수만 번 인터럽트가 오는 네트워크 VM이라면 이 비용이 CPU 시간을 눈에 띄게 잡아먹어요.

### x2APIC: 같은 레지스터, 더 싼 접근

LAPIC 레지스터에 접근하는 방법은 두 가지예요.

- **xAPIC**: 메모리 주소(기본 0xFEE00000)에 MMIO로 읽고 써요. 가상화에서는 이 페이지 접근이 VM exit을 일으키고, KVM은 **어떤 명령이 무엇을 쓰려 했는지 명령어를 디코딩**해야 해요. 비싸요.
- **x2APIC**: 같은 레지스터를 **MSR**(`rdmsr`/`wrmsr`)로 접근해요. exit가 나도 "MSR 번호 X에 값 Y를 쓰려 함"이라는 정보가 레지스터에 바로 있어서 디코딩이 필요 없어요.

그래서 KVM은 호스트 CPU에 x2APIC가 없어도 **게스트에게는 x2APIC를 보여줘요**. 가상 LAPIC는 소프트웨어니까 가능해요. 게스트 리눅스가 x2APIC 모드로 동작하면 그만큼 exit 처리가 가벼워져요.

## 원리 2: APICv, exit를 하드웨어로 없애기

위의 exit ①~③을 하드웨어가 없애 주는 기능 묶음이 Intel의 **APICv**(APIC virtualization)예요. AMD에서는 **AVIC**(Advanced Virtual Interrupt Controller)가 비슷한 역할을 해요. APICv는 여러 기능의 묶음이에요. 표에 나오는 두 레지스터는 이래요.

> 📌 **TPR**(Task Priority Register): "이 우선순위 이하 인터럽트는 지금 받지 않겠다"는 문턱값이에요. OS가 임계 구역에서 자주 바꿔요.
> **ICR**(Interrupt Command Register): 다른 CPU로 IPI를 보낼 때 쓰는 레지스터예요. 대상 CPU와 벡터를 적어 쓰면 IPI가 나가요.

| 기능 | 없애는 exit | 원리 |
|---|---|---|
| **TPR shadow** | 우선순위 레지스터(TPR) 접근 | 게스트의 TPR 읽기/쓰기를 메모리의 **virtual-APIC page**에서 처리 |
| **APIC-register virtualization** | 대부분의 LAPIC 레지스터 읽기 | 읽기를 virtual-APIC page에서 바로 돌려줌 |
| **Virtual-interrupt delivery** | ② interrupt window, ③ EOI | CPU가 virtual-APIC page의 가상 IRR/ISR을 직접 보고, 게스트가 인터럽트를 받을 수 있게 되면 **스스로 전달**. EOI도 하드웨어가 가상 ISR에서 처리. 단, EOI exit가 사라지는 건 **edge-triggered** 인터럽트(MSI 등)뿐이에요 |
| **Posted interrupt** | ① kick | 게스트 실행 중에도 **VM exit 없이** 인터럽트를 밀어 넣음 (아래) |
| **IPI virtualization (IPIv)** | ④ ICR 쓰기 | 게스트의 ICR 쓰기를 하드웨어가 받아 대상 vCPU의 posted-interrupt descriptor에 바로 기록. Sapphire Rapids 이상 CPU, Linux 5.19 이상에서 지원 |

두 가지 예외를 기억해 두세요.

- **④ ICR 쓰기는 고전 APICv로는 안 없어져요.** 게스트가 다른 vCPU에 IPI를 보내면 여전히 exit가 나고, KVM이 대상을 찾아 전달해요. 이 exit까지 없애는 건 Intel의 **IPIv**나 AMD **AVIC**(설계부터 IPI 가속을 포함)예요.
- **level-triggered 인터럽트의 EOI는 exit가 남아요.** IOAPIC 핀으로 오는 level-triggered 인터럽트는 EOI를 받은 뒤 가상 IOAPIC의 상태도 정리해야 해요. 그래서 KVM은 VMCS의 **EOI-exit bitmap**에 그 벡터를 표시해 두고, 해당 벡터의 EOI에서는 exit를 받아요. MSI는 edge-triggered라 이 문제가 없어요.

핵심 아이디어는 **virtual-APIC page**예요. vCPU마다 4KB 페이지 하나를 두고, CPU가 이 페이지를 **가상 LAPIC의 레지스터 파일**로 써요. 게스트가 LAPIC를 읽고 쓰면 진짜 LAPIC가 아니라 이 페이지가 바뀌고, CPU가 그 값을 보고 인터럽트 전달 규칙(IRR → ISR, 우선순위 비교)을 **하드웨어로** 적용해요. 하이퍼바이저는 정말 필요한 경우(예: 다른 vCPU로 IPI 보내기 일부, 타이머 설정)에만 개입해요.

## 원리 3: posted interrupt

virtual-interrupt delivery만으로는 ①이 남아요. vCPU가 게스트 코드를 실행하는 동안에는 virtual-APIC page의 IRR을 바꿔도 CPU가 바로 알아채지 못하니까요. posted interrupt는 이 마지막 exit를 없애요.

![인터럽트 전달 경로: 소프트웨어 주입 vs posted interrupt](assets/06-interrupt-timer-virtualization/interrupt-paths.png)

### 구조

- **posted-interrupt descriptor**: vCPU마다 64바이트 메모리 구조예요. 안에 256비트 **PIR**(Posted Interrupt Requests, 벡터마다 1비트)과 **ON**(Outstanding Notification) 비트가 있어요.
- **notification vector**: 호스트가 정한 특별한 인터럽트 벡터 하나예요. VMCS에 기록해 둬요.

### 흐름

1. 다른 CPU(예: vhost 스레드가 도는 CPU)에서 KVM이 vCPU에 벡터 N을 보내고 싶어요.
2. PIR의 N번 비트를 **원자적으로** 켜고, ON 비트를 켜요.
3. vCPU가 돌고 있는 물리 CPU에 **notification vector로 IPI**를 보내요.
4. 그 물리 CPU는 지금 VMX non-root(게스트 실행)예요. 들어온 인터럽트의 벡터가 notification vector인 걸 CPU가 알아채면, **VM exit를 하지 않고** PIR 내용을 virtual-APIC page의 IRR에 합쳐요(OR).
5. 그다음은 virtual-interrupt delivery가 처리해요. 게스트가 받을 수 있는 상태면 즉시 핸들러로 들어가요.

vCPU가 게스트를 실행 중이 아니라면(예: HLT로 쉬는 중) IPI 대신 그 vCPU 스레드를 깨우고, 다음 VM entry 때 PIR이 반영돼요.

### 한 걸음 더: VT-d posted interrupt

위 흐름에서 PIR에 비트를 켜는 건 여전히 **소프트웨어**(KVM)예요. PCI 패스스루 장치라면 IOMMU(Intel VT-d)가 이 일을 대신할 수 있어요. 장치가 MSI를 쏘면 IOMMU의 인터럽트 재매핑 표가 그 메시지를 **바로 해당 vCPU의 posted-interrupt descriptor에 기록**하고 notification을 보내요. 이 경우 호스트 커널은 인터럽트 경로에 아예 끼지 않아요. 자세한 IOMMU 이야기는 [33] PCI 패스스루와 SR-IOV에서 다뤄요.

### virtio 장치에서는 누가 인터럽트를 만드나

virtio 장치의 "완료" 인터럽트는 QEMU나 vhost가 **irqfd**라는 eventfd에 쓰는 것으로 시작돼요. KVM은 irqfd 신호를 받으면 GSI 라우팅 표를 보고 "이건 MSI 메시지 X이고, 대상은 vCPU 1의 벡터 N"으로 변환한 뒤 위의 경로로 주입해요.

> 📌 **GSI**(Global System Interrupt)는 KVM이 인터럽트 입력에 붙이는 번호예요. **GSI 라우팅 표**는 "GSI 번호 → 실제로 무엇을 할지"를 적은 KVM 안의 표예요. 항목은 "IOAPIC의 몇 번 핀"이거나 "MSI 메시지(주소, 데이터)"예요. QEMU가 `KVM_SET_GSI_ROUTING`으로 채워요.

![irqfd → GSI 라우팅 → MSI → vCPU의 가상 LAPIC](assets/06-interrupt-timer-virtualization/irqfd-routing.png)

게스트가 장치의 MSI-X 표를 설정하면 QEMU가 그 값을 라우팅 표에 등록하고, eventfd를 그 GSI에 묶어요(`KVM_IRQFD`). 그 뒤로는 eventfd에 쓰기만 하면 커널 안에서 MSI로 바뀌어 vCPU에 도착해요. irqfd 자체는 [05] KVM과 QEMU, I/O 가상화에서, virtio의 알림 억제는 [07] virtio 깊이 보기에서 다뤄요.

### HLT와 halt polling

인터럽트 전달과 짝을 이루는 게 **쉬는 vCPU를 깨우는 비용**이에요. 게스트가 할 일이 없어서 `hlt`를 실행하면 VM exit가 나고, KVM은 vCPU 스레드를 재워요. 인터럽트가 오면 깨워서 다시 entry해요. 스케줄러를 거쳐 재우고 깨우는 데는 수 µs 이상이 걸릴 수 있어요.

KVM의 **halt polling**은 HLT exit 후 바로 재우지 않고 **잠깐 바쁘게 기다리며(poll)** 인터럽트가 오는지 봐요. 짧은 간격으로 인터럽트가 오는 워크로드는 지연이 줄고, 대신 그 시간만큼 호스트 CPU를 태워요. 상한은 `kvm` 모듈 파라미터 `halt_poll_ns`로 정하고, KVM이 실제 대기 시간을 보고 자동으로 늘리고 줄여요.

## 타이머와 시간: 두 가지는 다른 문제다

시간 관련 가상화는 두 문제로 나눠서 봐야 해요.

| 질문 | 예 | 가상화 난점 |
|---|---|---|
| **"지금 몇 시?"** (시간 읽기) | `clock_gettime`, `rdtsc` | 매우 자주 호출. 읽을 때마다 exit가 나면 안 됨. VM이 멈췄다 돌아오면 값이 튀면 안 됨 |
| **"N초 뒤에 깨워 줘"** (타이머) | LAPIC 타이머, HPET, PIT | 게스트가 설정한 시각에 가상 인터럽트를 주입해야 함. 호스트 타이머로 대신 걸어 줘야 함 |

### 게스트가 쓸 수 있는 시계 장치

x86에는 시간 장치가 여러 개 있어요. 가상화 관점에서 성격이 다 달라요.

| 장치 | 원래 용도 | 가상화 비용 |
|---|---|---|
| PIT (8254) | 레거시 주기 타이머 | 포트 I/O → exit. 에뮬레이션 |
| RTC (CMOS) | 날짜/시각 저장, 저속 주기 인터럽트 | 포트 I/O → exit |
| HPET | 고정밀 타이머 | MMIO → exit |
| **LAPIC 타이머** | 코어별 타이머. one-shot, periodic, **TSC-deadline** 모드 | 설정 시 exit. KVM이 호스트 hrtimer로 대신 걸어 줌 |
| **TSC** | CPU 사이클 카운터. `rdtsc` 명령으로 읽음 | 보통 **exit 없음**. 하드웨어가 offset/scaling 적용 |
| **kvmclock** | KVM 전용 반가상화 시계 | exit 없음. 공유 메모리 + TSC |

현대 리눅스 게스트는 "시간 읽기"는 TSC나 kvmclock으로, "타이머"는 LAPIC 타이머(TSC-deadline 모드)로 해요. PIT, RTC, HPET는 부팅이나 호환을 위해 존재해요.

### LAPIC 타이머 가상화

게스트가 "TSC가 이 값이 되면 인터럽트를 줘"라고 TSC-deadline MSR에 쓰면, 원래는 `wrmsr` exit가 나고 KVM이 호스트의 hrtimer를 걸어요. 시간이 되면 hrtimer가 울리고 KVM이 가상 타이머 인터럽트를 주입해요.

Intel CPU에는 **VMX-preemption timer**라는 장치가 있어요. VMCS에 값을 넣어 두면 게스트 실행 중 그 시간이 지나면 VM exit를 일으켜 줘요. KVM은 이걸로 게스트의 LAPIC 타이머를 흉내 낼 수 있어요.

왜 유리할까요? hrtimer 방식은 만료 순간 **호스트 타이머 인터럽트**가 먼저 울려요. 그 인터럽트 때문에 external-interrupt exit가 나고, 호스트 인터럽트 핸들러와 hrtimer 코드를 거친 뒤에야 KVM이 주입을 준비해요. preemption timer는 **VMCS 안의 카운터가 0이 되는 순간 바로 VM exit**가 나요. 거쳐 가는 호스트 코드가 줄어서 지연과 흔들림(jitter)이 작아요. 대신 이 타이머는 게스트가 실행 중일 때만 줄어들어요. 그래서 vCPU가 HLT로 잠들었거나 스케줄 아웃되면 KVM은 다시 hrtimer로 바꿔서 걸어요.

### TSC: 가장 싸지만 가장 까다로운 시계

TSC(Time Stamp Counter)는 CPU가 일정한 속도로 올리는 64비트 카운터예요. `rdtsc` 명령 하나로 읽을 수 있어서 가장 빨라요. 하지만 가상화에서는 세 가지 문제가 있어요.

1. **VM마다 시작점이 달라야 해요.** 게스트는 부팅 시 TSC가 0 근처에서 시작한다고 기대해요. 호스트는 몇 달째 켜져 있을 수 있어요.
   → VMCS의 **TSC offset** 필드. 게스트가 `rdtsc`하면 CPU가 `호스트 TSC + offset`을 돌려줘요. exit 없이요.
2. **호스트끼리 TSC 주파수가 달라요.** 2.4GHz 서버에서 3.0GHz 서버로 라이브 마이그레이션하면 게스트 입장에서 시계가 갑자기 25% 빨라져요.
   → **TSC scaling**(최근 세대의 Intel·AMD CPU가 지원). CPU가 `(호스트 TSC × 비율) + offset`을 돌려줘요. 하드웨어가 없으면 KVM은 `rdtsc`를 trap하거나 게스트에게 TSC를 믿지 말라고 알려야 해요.
3. **TSC가 정말 일정한 속도로 가나요?** 옛 CPU는 절전 상태에서 TSC 속도가 바뀌거나 멈췄어요. 현대 CPU는 **invariant TSC**(cpuinfo의 `constant_tsc`, `nonstop_tsc`)를 보장해요.

### kvmclock: 환산표를 공유 메모리에 두기

TSC만으로는 부족한 이유가 있어요. 게스트는 "TSC 1틱이 몇 ns인지"와 "TSC 값 X일 때 실제 시각이 몇인지"를 알아야 해요. 이걸 부팅 때 한 번 측정하면 **VM이 일시정지되거나, 마이그레이션되거나, 호스트 시계가 NTP로 보정될 때** 어긋나요.

kvmclock은 이 환산표를 **호스트가 계속 갱신해 주는** 반가상화 시계예요.

![kvmclock: 공유 메모리의 환산표로 시간 계산하기](assets/06-interrupt-timer-virtualization/kvmclock.png)

1. 게스트는 부팅 시 vCPU마다 작은 구조체(`pvclock_vcpu_time_info`)를 메모리에 잡고, 그 물리 주소를 KVM 전용 MSR(`MSR_KVM_SYSTEM_TIME_NEW`)에 써서 알려요. 이 등록에서만 exit가 나요.
2. 호스트(KVM)는 이 구조체에 값을 채워요.
   - `tsc_timestamp`: 기준 시점의 TSC 값
   - `system_time`: 그 시점의 시각(ns, 부팅 기준)
   - `tsc_to_system_mul`, `tsc_shift`: TSC 틱을 ns로 바꾸는 배율
   - `version`: 갱신 중이면 홀수, 끝나면 짝수
   - `flags`: TSC가 모든 vCPU에서 안정적인지 알리는 비트(`PVCLOCK_TSC_STABLE_BIT`)
3. 게스트는 시간을 읽을 때 **exit 없이** 계산해요.
   ```
   delta = rdtsc() - tsc_timestamp
   delta = delta를 tsc_shift만큼 왼쪽(양수) 또는 오른쪽(음수)으로 시프트
   시각  = system_time + (delta × tsc_to_system_mul) >> 32
   ```
   `tsc_to_system_mul`은 **고정소수점**(fixed-point) 수예요. 정수 32비트를 "소수점 아래 32자리"로 보고, 1.0을 2³²로 나타내요. 그래서 곱한 뒤 `>> 32`(2³²로 나누기)를 하면 "delta × 소수 배율"이 돼요. 부동소수점 연산 없이 정수 곱셈 하나로 끝내려는 장치예요. `tsc_shift`는 그 전에 delta를 2의 거듭제곱 단위로 미리 키우거나 줄여서, 배율이 32비트 범위에 들어오게 맞추는 역할이에요.

   `version`을 계산 앞뒤로 읽어서 같고 짝수일 때만 결과를 믿어요. 호스트가 중간에 갱신했으면 다시 읽어요. 락 없이 일관성을 맞추는 seqlock 방식이에요.
4. VM이 일시정지에서 깨어나거나 다른 호스트로 옮겨지면, KVM이 구조체를 새 기준값으로 갱신해요. 게스트는 아무것도 몰라도 다음 읽기부터 맞는 시각을 얻어요.

이 계산은 리눅스의 vDSO에서도 돌아서, 사용자 프로그램의 `clock_gettime()`도 시스템 콜 없이 끝나요.

> 💡 그럼 왜 아직도 게스트에서 `tsc`를 clocksource로 쓰는 경우가 있을까요? 호스트 TSC가 invariant이고 KVM이 TSC가 안정적이라고 알려 주면, 게스트 리눅스는 굳이 배율 계산이 필요 없는 TSC를 직접 쓰기도 해요. 반대로 TSC가 불안정하면 kvmclock이 안전망이 돼요. 어느 쪽이 선택되는지는 커널 버전과 CPU 플래그에 따라 달라요.

### 관련 반가상화 정보: steal time

같은 방식(MSR로 공유 메모리 주소 등록)으로 KVM은 **steal time**도 알려 줘요. vCPU가 실행되고 싶었지만 호스트가 다른 일을 하느라 물리 CPU를 못 받은 시간이에요. 게스트의 `top`에서 `st` 항목이 이거예요. 이 값이 크면 호스트 CPU가 과하게 오버커밋된 거예요. ([12] vCPU와 CPU 타입)

## 분류 기준: 무엇을 하드웨어가, 무엇을 계약이 해결했나

이 글에 나온 기술들을 [01] 가상화란? VM의 조건과 분류 지도의 축으로 나눠 보면 이래요.

| 기술 | 축 | 게스트 수정 필요? | 없애는 것 |
|---|---|---|---|
| in-kernel irqchip | 구현 위치 (커널 vs 사용자 공간) | 아니요 | QEMU 왕복 |
| x2APIC | 인터페이스 선택 | 아니요 (게스트가 x2APIC 지원하면 됨) | 명령어 디코딩 |
| APICv / AVIC | **하드웨어 지원** | 아니요 | EOI(edge-triggered), TPR, 레지스터 읽기 exit. ICR exit는 IPIv/AVIC만 |
| posted interrupt | **하드웨어 지원** | 아니요 | kick exit |
| TSC offset/scaling | **하드웨어 지원** | 아니요 | `rdtsc` exit |
| kvmclock, steal time, PV EOI | **반가상화 계약** | 예 (리눅스는 기본 내장) | 시간 보정 오차, 일부 exit |

> 📌 **PV EOI**(paravirtual EOI): 게스트와 KVM이 공유 메모리의 비트 하나로 "이 인터럽트는 EOI exit가 필요 없음"을 주고받는 반가상화 약속이에요. KVM이 비트를 켜 두면 게스트는 EOI 레지스터에 쓰는 대신 그 비트만 지워요. APICv가 없는 환경에서 ③ EOI exit를 줄여요.

경향이 보여요. **처음에는 반가상화 계약**(kvmclock, PV EOI)으로 exit를 줄였고, **나중에 하드웨어가 같은 일을 투명하게** 해 주면서 게스트 수정 없이도 빨라졌어요. [03] 전가상화 vs 반가상화에서 본 흐름과 똑같아요.

## 대가: 공짜는 없다

- **APICv/posted interrupt**: VMCS 설정과 virtual-APIC page 관리가 복잡해지고, 하드웨어 버그(erratum)가 생기면 꺼야 할 수도 있어요. 일부 기능(예: 특정 디버깅이나 중첩 가상화 조합)과 함께 쓸 때 KVM이 APICv를 끄기도 해요.
- **halt polling**: 지연을 줄이는 대신 호스트 CPU를 소비해요. 전력과 다른 VM의 CPU 몫이 줄어요.
- **in-kernel irqchip**: 빠르지만 커널 코드가 커져요. split irqchip은 그 공격 면적을 줄이려는 절충이에요.
- **TSC 노출**: 게스트가 TSC를 직접 쓰면 빠르지만, 마이그레이션 대상 호스트에 TSC scaling이 없으면 시간이 어긋날 수 있어요. 그래서 KVM은 TSC 안정성 여부를 게스트에 보수적으로 알려요.

## Proxmox에서는

Proxmox는 VM을 만들 때 QEMU에 KVM 가속과 in-kernel irqchip을 쓰도록 명령을 만들어요. 이 글의 내용은 대부분 **설정 없이 기본으로** 적용돼요. 대신 몇 가지가 설정으로 드러나요.

| 설정 (`/etc/pve/qemu-server/VMID.conf`) | 이 글과의 관계 |
|---|---|
| `cpu: host` 또는 CPU 모델 | 게스트에 x2APIC, TSC-deadline, invariant TSC 같은 CPUID 비트가 어떻게 보이는지 결정해요. 모델별 차이는 [12] vCPU와 CPU 타입 |
| `ostype: win10`, `win11` 등 | Windows용 Hyper-V enlightenment(예: 합성 타이머, 참조 시계)가 함께 켜져요. Windows판 kvmclock이라고 볼 수 있어요. ([13] Windows VM 제대로 만들기) |
| `localtime: 1` | RTC를 UTC가 아니라 **현지 시각**으로 보여줘요. Windows는 RTC를 현지 시각으로 해석하기 때문이에요 |
| `agent: 1` | Guest Agent가 있으면 스냅샷 복원 등 뒤에 게스트 시계를 다시 맞추는 데 도움이 돼요. ([14] Guest Agent, ballooning, KSM) |

실제 QEMU 명령은 `qm showcmd VMID`로 볼 수 있어요. `-machine`, `-cpu` 인자에서 KVM 가속과 CPU 플래그를 확인해요.

## 직접 확인해 보기

### 호스트에서

```bash
# 1) APICv / AVIC가 켜져 있는가
cat /sys/module/kvm_intel/parameters/enable_apicv   # Intel: Y면 사용
cat /sys/module/kvm_amd/parameters/avic             # AMD: 1/Y면 사용
#   → N이면 CPU가 지원하지 않거나 꺼져 있어요. 이때 인터럽트마다 exit가 더 생겨요.

# 2) halt polling 상한
cat /sys/module/kvm/parameters/halt_poll_ns

# 3) VM exit 원인 분포 보기 (perf가 있을 때)
perf kvm stat live
#   → exit 이유별 횟수와 평균 시간이 나와요. 이런 이름들을 보세요.
#     EXTERNAL_INTERRUPT : 호스트 인터럽트(또는 kick)로 인한 exit
#     HLT                : 게스트가 쉬려고 함
#     MSR_WRITE          : x2APIC/TSC-deadline 쓰기 등
#     PREEMPTION_TIMER   : VMX-preemption timer로 흉내 낸 LAPIC 타이머
#   APICv가 꺼진 호스트와 켜진 호스트에서 비교하면 MSR_WRITE와 EXTERNAL_INTERRUPT 비율이 달라져요.
```

```bash
# 4) 가상 LAPIC와 인터럽트 상태 보기 (QEMU 모니터)
qm monitor VMID
qm> info lapic          # vCPU의 가상 LAPIC 레지스터(IRR/ISR, 타이머 등)
qm> info pic            # 가상 PIC 상태
qm> info irq            # IRQ별 발생 횟수 (구성에 따라 일부만 보임)
```

### 게스트(리눅스)에서

```bash
# 5) 어떤 clocksource를 쓰는가
cat /sys/devices/system/clocksource/clocksource0/current_clocksource
cat /sys/devices/system/clocksource/clocksource0/available_clocksource
#   → kvm-clock 또는 tsc가 보통이에요. hpet이나 acpi_pm이 선택되어 있으면 시간 읽기마다 exit가 나서 느려요.

# 6) x2APIC와 TSC 관련 CPU 플래그
grep -o -w -E 'x2apic|tsc_deadline_timer|constant_tsc|nonstop_tsc' /proc/cpuinfo | sort | uniq -c
dmesg | grep -i -E 'x2apic|clocksource|kvm-clock'

# 7) 인터럽트가 MSI로 오는가
cat /proc/interrupts | grep -i -E 'virtio|MSI'
#   → virtio 장치마다 "PCI-MSI" 줄이 큐별로 보이면, IOAPIC를 거치지 않는 MSI-X를 쓰는 거예요.
#     줄이 어느 CPU 열에서 늘어나는지 보면 인터럽트가 어느 vCPU로 가는지도 알 수 있어요.

# 8) steal time
top       # %Cpu(s) 줄의 st 값
```

**실험 추천**: 게스트에서 네트워크 부하(`iperf3`)를 주면서 호스트에서 `perf kvm stat live`를 돌려 보세요. exit 종류와 초당 횟수가 어떻게 변하는지 보면 이 글의 경로가 숫자로 보여요.

## 정리

- 게스트의 PIC/IOAPIC/LAPIC는 전부 가상 장치예요. KVM은 자주 쓰는 LAPIC를 **커널 안에** 구현해요(in-kernel irqchip, split irqchip).
- 인터럽트 주입은 VMCS의 VM-entry 필드로 해요. 하드웨어 도움이 없으면 **kick, interrupt window, EOI**마다 VM exit가 나요.
- **APICv/AVIC**는 virtual-APIC page로 레지스터 접근과 EOI를, **posted interrupt**는 실행 중인 vCPU로의 전달을 exit 없이 처리해요. 다른 vCPU로 보내는 IPI(ICR 쓰기)는 Intel IPIv나 AMD AVIC가 있어야 exit가 사라져요.
- 시간은 **TSC offset/scaling**(하드웨어)과 **kvmclock**(호스트가 갱신하는 공유 환산표)으로 exit 없이, 일시정지·마이그레이션에도 맞게 읽어요.

## 더 읽을거리

- Intel® 64 and IA-32 Architectures Software Developer's Manual, Vol. 3C: "APIC Virtualization and Virtual Interrupts" 장 (virtual-APIC page, posted interrupt)
- Linux 커널 문서: `Documentation/virt/kvm/x86/msr.rst` (kvmclock, steal time 등 KVM 전용 MSR)
- Linux 커널 문서: `Documentation/virt/kvm/api.rst` (KVM_CREATE_IRQCHIP, KVM_IRQFD, split irqchip 관련 capability)
- Linux 커널 문서: `Documentation/virt/kvm/halt-polling.rst`

## 관련 글

- 선수 지식: [B02] x86 레지스터 기초: RIP부터 CR3·MSR까지 / [B04] 인터럽트 기초: IRQ부터 APIC까지 / [B15] 시간과 타이머 기초: TSC, clocksource, NTP / [B16] 동시성 기초: 원자 연산, 메모리 배리어, 락
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
