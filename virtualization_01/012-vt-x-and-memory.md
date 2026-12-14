# 012. VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나

> 분류: 가상화 · 본편 04 · 원문(티스토리): https://nyam-dh.tistory.com/49

> **한 줄 요약**: VT-x는 x86 명령을 고치는 대신 **"게스트 전용 CPU 모드"(VMX non-root)를 하나 더 만들어서** trap-and-emulate를 가능하게 했어요. 무엇을 가로챌지는 vCPU마다 있는 **VMCS**에 하이퍼바이저가 직접 적어요. 메모리는 **EPT/NPT**가 "주소 변환 한 단계 더"를 하드웨어로 처리해요. 그래도 남는 비용이 **VM exit**이고, 이후 가상화 성능 개선은 거의 다 exit를 줄이는 이야기예요.

## 이 글에서 답할 질문

- Intel은 왜 trap 안 되는 명령을 그냥 고치지 않고 새 모드를 만들었을까요?
- VMCS에는 무엇이 들어 있고, 하이퍼바이저는 이걸로 무엇을 정할까요?
- VM exit는 정확히 무슨 일이 일어나는 거고, 왜 비쌀까요?
- 게스트의 "물리 메모리"는 어떻게 가짜로 만들까요? shadow 페이지 테이블, direct paging, EPT는 무엇이 다를까요?

## 💡 비유로 먼저 잡기

**경기장과 심판**이에요.

- 선수(게스트)는 경기장(non-root 모드) 안에서 **자기가 주인인 것처럼** 마음대로 뛰어요. 공을 차고 패스하는 평범한 플레이는 심판이 끼어들지 않아요.
- 심판(KVM)은 미리 **규칙표(VMCS)** 를 정해 둬요. "경기장 밖으로 공이 나가면 휘슬", "핸드볼이면 휘슬"처럼요.
- 규칙에 걸리는 순간 **휘슬(VM exit)** 이 저절로 울리고, 경기가 멈춰요. 심판이 판정한 다음 **재개(VM entry)** 해요.
- 휘슬이 자주 울리면 경기가 늘어져요. 그래서 좋은 심판은 **꼭 필요한 것만** 규칙표에 적어요.

비유가 깨지는 지점도 있어요. 진짜 심판은 선수를 지켜보지만, VT-x에서는 **CPU가 규칙표를 보고 자동으로** 휘슬을 불어요. 하이퍼바이저는 휘슬이 울린 뒤에야 깨어나요.

## 1. 왜 "새 모드"였나

[03]에서 본 문제는 **ring 3에서 실행해도 trap되지 않는 민감한 명령**이었어요. 가장 단순한 해결책은 그 명령들이 trap되도록 CPU를 고치는 거예요. 하지만 그러면 **기존 소프트웨어가 깨져요.** 지금까지 그 명령의 "조용한" 동작에 기대던 프로그램이 갑자기 예외를 맞게 되니까요.

그래서 Intel은 기존 동작은 그대로 두고 **모드를 하나 더** 만들었어요.

![VT-x의 두 세계](assets/04-vt-x-and-memory/vmx-modes.png)

- **VMX root 모드**: 지금까지의 x86과 똑같아요. 하이퍼바이저(호스트 커널 + KVM)가 여기서 돌아요.
- **VMX non-root 모드**: 게스트용이에요. 여기에도 **ring 0~3이 전부** 있어요.

이게 핵심이에요. 게스트 커널은 non-root의 **ring 0**에서 돌아요. [03]에서 본 **권한 강등이 필요 없어져요.** `PUSH CS`를 해도 0이 보여요. 게스트 입장에선 진짜 커널 자리에 앉아 있는 거예요. 대신 non-root 모드에서는 **하이퍼바이저가 정해 둔 사건**이 일어나면 CPU가 자동으로 root 모드로 넘어가요. 이게 VM exit예요.

즉 VT-x가 바꾼 건 "어떤 명령이 trap되느냐"가 아니라 **"누가 trap 목록을 정하느냐"** 예요. 옛 x86에서는 CPU 설계가 정했고, VT-x에서는 **하이퍼바이저가 VMCS에 적어서** 정해요.

### 생명주기

| 단계 | 명령 | 하는 일 |
|---|---|---|
| 1 | `VMXON` | 이 CPU를 VMX 동작 상태로 켬 |
| 2 | `VMCLEAR` → `VMPTRLD` | VMCS를 초기화한 뒤, 이번에 실행할 vCPU의 VMCS를 "현재 VMCS"로 지정 |
| 3 | `VMWRITE` | VMCS 필드 채우기 (게스트 초기 상태, exit 규칙) |
| 4 | `VMLAUNCH` | 처음으로 non-root에 진입 |
| 5 | (VM exit) | 사건 발생 → CPU가 자동으로 root로 복귀 |
| 6 | `VMRESUME` | 처리를 마치고 다시 진입. 5~6을 무한 반복 |

AMD-V(SVM)도 같은 구조예요. 이름만 달라요. VMCS 대신 **VMCB**, `VMLAUNCH/VMRESUME` 대신 **`VMRUN`** 하나를 써요.

## 2. VMCS: 전환 설명서이자 trap 정책

VMCS(Virtual Machine Control Structure)는 **vCPU마다 하나씩** 있는 메모리 구조체예요. 하이퍼바이저는 일반 메모리 쓰기가 아니라 `VMREAD`/`VMWRITE` 명령으로만 다뤄요.

> 📌 **아래 표에 나오는 레지스터 용어** (자세히는 [B02] x86 레지스터 기초)
> - **RIP**: 다음에 실행할 명령의 주소. "호스트 RIP"는 exit 직후 CPU가 점프할 주소예요.
> - **CR0/CR3/CR4**: CPU 동작 방식을 정하는 제어 레지스터. 특히 **CR3**는 현재 페이지 테이블의 위치예요.
> - **MSR**: CPU 모델별 설정·정보 레지스터(타이머, 전원 관리 등). `RDMSR`/`WRMSR`로 읽고 써요.
> - **I/O 포트 vs MMIO**: 장치 레지스터에 접근하는 두 방법이에요. I/O 포트는 `IN`/`OUT`이라는 전용 명령으로, MMIO는 장치 레지스터를 메모리 주소처럼 매핑해 일반 읽기·쓰기로 접근해요. ([B05])

![VMCS의 6개 영역](assets/04-vt-x-and-memory/vmcs-areas.png)

| 영역 | 역할 |
|---|---|
| ① 게스트 상태 | exit 순간의 게스트 레지스터를 CPU가 여기 저장하고, entry 때 복원해요 |
| ② 호스트 상태 | exit 때 CPU가 불러올 하이퍼바이저 상태예요. **호스트 RIP**에는 exit 처리 루틴 주소가 들어 있어서, exit하자마자 KVM 코드로 점프해요 |
| ③ 실행 제어 | **무엇을 가로챌지**: `HLT`, 특정 I/O 포트(I/O 비트맵), 특정 MSR(MSR 비트맵), CR3 쓰기, 외부 인터럽트 등. **EPT·VPID를 쓸지**도 여기서 켜요 |
| ④ exit 제어 | exit 때 추가로 저장하거나 불러올 것 |
| ⑤ entry 제어 | entry 때 할 일. 대표적으로 **게스트에 가상 인터럽트나 예외를 주입**해요 |
| ⑥ exit 정보 | exit할 때 CPU가 써 주는 사유서. **exit reason**과 세부 사항(qualification) |

③이 특히 중요해요. 비트맵 덕분에 **I/O 포트 하나, MSR 하나 단위로** 가로챌지 말지 정할 수 있어요. 예를 들어 게스트가 자주 읽지만 위험하지 않은 MSR은 비트맵에서 빼서 exit 없이 직접 읽게 해요. 이렇게 **trap 정책을 프로그래밍할 수 있다**는 게 VT-x의 진짜 힘이에요.

단, 하이퍼바이저가 끌 수 없는 **무조건 exit**도 있어요. `CPUID`가 대표적이에요. 게스트가 CPU 정보를 물으면 항상 하이퍼바이저가 답해요. 그래서 하이퍼바이저가 게스트에게 보여줄 CPU 모델을 마음대로 정할 수 있어요. ([12] vCPU와 CPU 타입)

## 3. VM exit: 무슨 일이 일어나고, 왜 비싼가

### exit reason

exit하면 CPU가 VMCS ⑥에 이유를 번호로 적어요. 자주 보는 것들이에요.

| 번호 | 이름 | 언제 |
|---|---|---|
| 1 | External interrupt | 진짜 하드웨어 인터럽트가 왔을 때 (호스트가 처리해야 함) |
| 10 | CPUID | 게스트가 CPUID 실행 (무조건 exit) |
| 12 | HLT | 게스트가 할 일이 없어 CPU를 쉬게 함 |
| 28 | Control-register access | CR0, CR3, CR4 등 접근 (설정에 따라) |
| 30 | I/O instruction | `IN`/`OUT`으로 I/O 포트 접근 |
| 31 / 32 | RDMSR / WRMSR | 가로채기로 설정된 MSR 접근 |
| 48 | EPT violation | 게스트 물리 주소가 EPT에 없거나 권한 위반 (아래 메모리 절) |
| 49 | EPT misconfiguration | EPT 항목이 일부러 잘못 설정된 곳 접근. KVM은 이걸 MMIO 감지에 써요 |

### 한 번의 exit에 드는 일

1. CPU가 게스트 상태를 VMCS에 **저장**해요.
2. 호스트 상태를 VMCS에서 **불러와요.**
3. 호스트 RIP(KVM의 exit 처리 코드)로 점프해요.
4. KVM이 exit reason을 읽고 해당 처리 함수를 불러요.
5. 처리가 끝나면 `VMRESUME`으로 다시 게스트 상태를 불러와 진입해요.

비용은 세 겹이에요.

- **전환 자체**: CPU 세대에 따라 다르지만 왕복에 수백 사이클 이상 들어요. 초기 VT-x CPU에서는 훨씬 비쌌어요.
- **처리 비용**: KVM이 하는 일이에요. 커널 안에서 끝나면 짧고, QEMU까지 다녀오면 훨씬 길어요. ([05])
- **간접 비용**: 하이퍼바이저 코드가 돌면서 CPU 캐시와 TLB에 자기 데이터를 채워 넣어요(오염). 게스트로 돌아오면 게스트가 쓰던 데이터가 밀려나 있어서 한동안 느려져요.

### 역사의 교훈: 초기 VT-x는 소프트웨어보다 느렸다

2006년 VMware의 Adams와 Agesen은 논문 *A Comparison of Software and Hardware Techniques for x86 Virtualization*에서 흥미로운 결과를 보였어요. **1세대 VT-x가 바이너리 번역보다 느린 경우가 많았다**는 거예요. 이유는 두 가지예요.

- exit 한 번이 너무 비쌌어요.
- **메모리 가상화를 하드웨어가 돕지 않았어요.** 그래서 페이지 테이블 관련 exit가 쏟아졌어요.

VT-x는 **정확성 문제**(trap 안 되는 명령)는 풀었지만, **성능 문제**는 그 뒤의 기능들이 풀었어요. 그 첫째가 메모리예요.

## 4. 메모리 가상화: 주소 변환이 한 단계 늘었다

### 문제

보통 OS에서는 주소가 한 번 변환돼요.

- **가상 주소** → (페이지 테이블) → **물리 주소**

> 📌 **페이지 테이블과 TLB 30초 정리** (자세히는 [B03] 가상 메모리)
> - x86-64의 페이지 테이블은 **4단계 트리**예요. CR3가 가리키는 1단계 표 → 2단계 → 3단계 → 4단계 표를 차례로 읽어야 물리 주소가 나와요. 이걸 **페이지 워크**라고 해요. 변환 한 번에 메모리를 4번 읽는 셈이에요.
> - 매번 4번씩 읽으면 너무 느리니, CPU는 최근 변환 결과를 **TLB**라는 작은 캐시에 담아 둬요. TLB에 있으면(hit) 바로 변환되고, 없으면(**TLB miss**) 페이지 워크를 해요.
> - 대부분의 메모리 접근은 TLB hit이라서, 가상화의 메모리 비용은 주로 **TLB miss 때 페이지 워크가 얼마나 길어지느냐**로 결정돼요.

게스트 OS도 자기가 이걸 한다고 믿어요. 하지만 게스트가 "물리 주소 0x1000"이라고 생각하는 곳이 진짜 RAM의 0x1000일 수는 없어요. 다른 VM이나 호스트가 쓰고 있을 테니까요. 그래서 한 단계가 더 생겨요.

| 이름 | 뜻 | 누가 관리 |
|---|---|---|
| GVA (Guest Virtual Address) | 게스트 앱이 쓰는 주소 | 게스트 OS의 페이지 테이블 |
| GPA (Guest Physical Address) | 게스트가 "물리"라고 믿는 주소 | 하이퍼바이저의 매핑 |
| HPA (Host Physical Address) | 진짜 RAM 위치 | — |

그런데 CPU의 페이지 워커(MMU)는 원래 **한 단계만** 변환할 줄 알아요. 게스트의 페이지 테이블을 그대로 CPU에 물리면 GVA→GPA까지만 가요. GPA를 진짜 주소로 착각하고 엉뚱한 RAM을 읽게 돼요. **자원 제어 조건**이 깨지는 거예요.

![메모리 가상화 세 가지 방식](assets/04-vt-x-and-memory/memory-virtualization.png)

### 방법 1. Shadow 페이지 테이블 (전가상화, 소프트웨어)

하이퍼바이저가 **GVA→HPA를 바로 잇는 그림자 테이블**을 따로 만들어 CPU에 물려요.

- 게스트의 페이지 테이블 페이지는 **쓰기 금지**로 표시해요. 게스트가 고치면 exit가 나고, 하이퍼바이저가 그림자 테이블도 함께 고쳐요.
- 게스트가 프로세스를 바꾸면서 CR3(페이지 테이블 위치)를 바꾸면 그것도 exit해서 맞는 그림자 테이블로 바꿔 줘요.

게스트는 아무것도 몰라요. 그래서 전가상화예요. 하지만 프로세스 생성, 전환, 메모리 할당이 잦은 작업일수록 exit가 폭증해요. 1세대 VT-x가 느렸던 주원인이에요.

### 방법 2. Direct paging (반가상화, Xen PV)

[03]에서 본 Xen PV의 방식이에요. 게스트가 **진짜 물리 주소를 알고** 자기 페이지 테이블에 직접 적어요. 단, 페이지 테이블은 게스트에게 읽기 전용이에요. 고치려면 하이퍼콜로 요청하고, Xen이 "남의 메모리를 가리키지 않는지" 검사한 뒤 반영해요. 여러 건을 모아서 한 번에 보낼 수 있어서 shadow 방식보다 전환이 적어요. 대신 게스트 커널을 고쳐야 해요.

### 방법 3. EPT / NPT (전가상화, 하드웨어)

Intel은 **EPT**(Extended Page Tables), AMD는 **NPT**(Nested Page Tables, RVI라고도 함)라는 이름으로, **두 번째 페이지 테이블을 CPU가 직접 읽게** 했어요.

- 게스트는 자기 페이지 테이블(GVA→GPA)을 **마음대로** 고쳐요. exit가 나지 않아요.
- 하이퍼바이저는 EPT(GPA→HPA)만 관리해요.
- TLB miss가 나면 CPU가 두 테이블을 함께 걸어서(2차원 페이지 워크) 최종 HPA를 찾아요.

대가는 **TLB miss 비용**이에요. 게스트 페이지 테이블의 각 단계 주소도 GPA라서, 그걸 읽을 때마다 EPT를 또 걸어야 해요. 둘 다 4단계 테이블이면 최악의 경우 메모리 참조가 **24번**까지 늘어요. (게스트 4단계 각각에 EPT 4단계 + 1, 그리고 최종 주소에 EPT 4단계: 4×5 + 4 = 24)

![2차원 페이지 워크](assets/04-vt-x-and-memory/2d-page-walk.png)

이걸 완화하는 방법이 둘 있어요.

- **큰 페이지(Huge page)**: 2MB나 1GB 페이지를 쓰면 테이블 단계가 줄고, TLB 한 칸이 덮는 범위가 넓어져서 miss 자체가 줄어요.
- **VPID**(Virtual Processor ID): TLB 항목에 "어느 VM 것인지" 꼬리표를 붙여요. 그러면 exit/entry 때 TLB를 통째로 비울 필요가 없어요.

### EPT가 하이퍼바이저에게 주는 덤

EPT는 하이퍼바이저가 게스트 메모리를 **페이지 단위로 통제하는 도구**도 돼요.

- **게으른 할당**: VM에 8GB를 줘도 EPT를 처음엔 비워 둬요. 게스트가 처음 건드리는 순간 EPT violation(48)이 나고, 그때 진짜 RAM을 붙여 줘요. VM의 메모리 사용량이 서서히 늘어나는 이유예요.
- **MMIO 감지**: 장치 레지스터 주소는 EPT에 일부러 잘못된 항목을 넣어 둬요. 게스트가 거기 접근하면 EPT misconfiguration(49)으로 바로 잡아내요. ([05])
- **dirty page 추적**: 쓰기 권한을 잠깐 빼 두고 어떤 페이지가 바뀌는지 기록해요. 라이브 마이그레이션의 핵심이에요. ([30])

### 다시 보는 분류 축

메모리에서도 [03]의 축이 그대로 반복돼요.

| 방식 | 계약 축 | 구현 축 |
|---|---|---|
| Shadow 페이지 테이블 | 전가상화 | 소프트웨어 |
| Direct paging | **반가상화** | 소프트웨어 |
| EPT/NPT | 전가상화 | **하드웨어** |

이걸 보면 [01]에서 말한 "자원 단위로 따로 묻는 축"이 왜 필요한지 보여요. **CPU를 어떻게 가상화했는지와 메모리를 어떻게 가상화했는지는 별개의 선택**이에요.

## 5. exit를 줄이는 하드웨어 기능들

VT-x 이후 추가된 기능 대부분은 결국 **exit를 줄이는** 기능이에요.

| 기능 | 줄이는 exit |
|---|---|
| EPT/NPT | 페이지 테이블 수정, CR3 변경 |
| VPID | (exit는 아니지만) 전환 때마다 생기던 TLB 비우기 |
| APICv / posted interrupt | 인터럽트 전달과 완료 처리 ([06]) |
| VMCS shadowing | 중첩 가상화에서 L1 하이퍼바이저의 VMREAD/VMWRITE ([09]) |
| PAUSE-loop exiting | 반대로 **일부러 exit를 내요.** 게스트가 스핀락을 기다리며 헛돌면(락을 쥔 vCPU가 밀려나 있을 가능성이 커요, [03]의 PV spinlock 참고) exit시켜 다른 vCPU에게 양보해요 |

## Proxmox에서는

- VM 옵션 **KVM hardware virtualization**이 이 글의 VT-x/AMD-V를 쓰겠다는 스위치예요.
- VM 설정 파일(`/etc/pve/qemu-server/<VMID>.conf`)의 `hugepages` 옵션(`2`, `1024`, `any`)으로 게스트 메모리를 2MB나 1GB 큰 페이지에 올릴 수 있어요. 2차원 페이지 워크 비용을 줄이는 설정이에요. 노드에 큰 페이지를 미리 확보해 둬야 해요.
- BIOS/UEFI에서 **Intel Virtualization Technology(VT-x)** 또는 **SVM Mode**가 꺼져 있으면 VM이 시작되지 않아요. 이 글의 VMX 모드 자체가 없는 거예요.

## 직접 확인해 보기

Proxmox 노드(호스트)에서 실행해요.

```bash
# 1) CPU가 지원하는 가상화 기능
grep -o -w -E 'vmx|svm|ept|vpid|npt' /proc/cpuinfo | sort | uniq -c
#   → Intel이면 vmx, ept, vpid / AMD면 svm, npt가 논리 CPU(하이퍼스레드 포함) 수만큼 보여요.

# 2) KVM이 EPT를 실제로 쓰고 있나 (Intel)
cat /sys/module/kvm_intel/parameters/ept      # Y
# AMD라면
cat /sys/module/kvm_amd/parameters/npt        # 1 또는 Y

# 3) VM exit를 이유별로 세어 보기 (linux-perf 패키지 필요)
perf kvm stat record -a sleep 10     # 10초 동안 기록
perf kvm stat report                 # exit reason별 횟수와 평균 처리 시간
#   → VM-EXIT 열에 EXTERNAL_INTERRUPT, HLT, EPT_MISCONFIG, MSR_WRITE 같은 이름이 보여요.
#     VM이 놀고 있으면 HLT가, 디스크/네트워크를 쓰면 EPT_MISCONFIG(MMIO)나 IO_INSTRUCTION이 많아요.
```

**실험 추천**: 같은 VM에서 아무것도 안 할 때와, `dd`로 디스크를 쓰거나 `iperf3`로 네트워크를 쓸 때 `perf kvm stat report` 결과를 비교해 보세요. 어떤 작업이 어떤 exit를 만드는지 보이면, [05]의 I/O 가상화가 왜 그렇게 설계됐는지 바로 이해돼요.

## 정리

- VT-x는 명령을 고치는 대신 **non-root 모드**를 추가했어요. 게스트 커널은 그 안의 ring 0에서 강등 없이 돌아요.
- 무엇을 가로챌지는 하이퍼바이저가 **VMCS**의 실행 제어(비트맵 포함)에 적어요. trap 정책을 프로그래밍할 수 있게 된 거예요.
- **VM exit**는 상태 저장·복원, 처리, 캐시 오염의 세 겹 비용이 들어요. 1세대 VT-x는 바이너리 번역보다 느린 경우도 있었어요.
- 메모리는 GVA→GPA→HPA로 한 단계가 늘어요. 방법은 **shadow(소프트웨어 전가상화), direct paging(반가상화), EPT/NPT(하드웨어 전가상화)** 세 가지예요.
- EPT는 TLB miss 비용(최대 24번 참조)이 있어서 큰 페이지와 VPID로 완화해요. 이후 하드웨어 기능은 대부분 **exit를 줄이는** 방향이에요.

## 더 읽을거리

- Intel® 64 and IA-32 Architectures Software Developer's Manual, Volume 3C (VMX 장)
- K. Adams, O. Agesen, *A Comparison of Software and Hardware Techniques for x86 Virtualization*, ASPLOS 2006
- R. Bhargava 외, *Accelerating Two-Dimensional Page Walks for Virtualized Systems*, ASPLOS 2008

## 관련 글

- 선수 지식: [B02] x86 레지스터 기초: RIP부터 CR3·MSR까지 / [B03] 가상 메모리: 페이지 테이블과 TLB
- [03] 전가상화 vs 반가상화, 왜 또 나눌까?
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
