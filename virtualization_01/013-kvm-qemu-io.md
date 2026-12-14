# 013. KVM과 QEMU, I/O 가상화까지 한 번에

> 분류: 가상화 · 본편 05 · 원문(티스토리): https://nyam-dh.tistory.com/50

> **한 줄 요약**: KVM은 **CPU와 메모리**를 커널 안에서 가상화하고, QEMU는 **장치와 VM 관리**를 사용자 공간에서 맡아요. 둘은 `/dev/kvm`의 `ioctl`로 연결되고, VM exit는 **0단계(하드웨어, exit 없음) → 1단계(KVM) → 2단계(QEMU)** 중 가능한 한 낮은 번호 단계에서 끝내요. I/O 가상화는 **에뮬레이션(전가상화), virtio(반가상화), 패스스루** 세 갈래이고, 차이는 결국 "VM exit와 데이터 복사를 얼마나 줄이느냐"예요.

## 이 글에서 답할 질문

- KVM과 QEMU는 왜 둘로 나뉘었고, 정확히 어떻게 맞물려 돌까요?
- VM exit가 나면 누가 처리할까요? 왜 어떤 exit는 싸고 어떤 exit는 비쌀까요?
- 디스크와 네트워크는 어떻게 가상화할까요? 에뮬레이션, virtio, 패스스루는 원리가 어떻게 다를까요?
- 그래서 KVM은 왜 "하이브리드"라고 불릴까요?

## 💡 비유로 먼저 잡기

VM을 **자동차**라고 해 볼게요.

- **KVM = 엔진** ⚙️ 힘(CPU 연산)을 내요. 대부분의 시간은 엔진 혼자 달려요.
- **QEMU = 차체·핸들·계기판** 🚗 운전에 필요한 장치들이에요. 바퀴(디스크), 창문(네트워크), 계기판(화면)이요.
- **고장 신고(VM exit)** 를 처리하는 곳은 세 군데예요. 운전자가 직접 해결하거나(하드웨어), 엔진룸의 자동 진단기가 해결하거나(KVM), **정비소에 차를 맡기거나**(QEMU)요. 정비소에 자주 가는 차는 느려요.

## 1. 왜 둘로 나뉘었나: KVM의 설계 철학

KVM은 2006년 Qumranet의 Avi Kivity가 만들었고, 2007년 리눅스 2.6.20에 들어갔어요. 당시 Xen은 스케줄러, 메모리 관리, 드라이버 모델을 갖춘 **별도의 하이퍼바이저**였어요. KVM은 정반대로 생각했어요.

> **"리눅스에 이미 다 있는데 왜 새로 만드나?"**

- **스케줄러** → 리눅스 것을 써요. vCPU = 스레드.
- **메모리 관리** → 리눅스 것을 써요. 게스트 메모리 = 프로세스 메모리.
- **드라이버** → 리눅스 것을 써요.
- **장치 에뮬레이션** → 이미 성숙한 에뮬레이터 **QEMU**를 가져다 써요.

그래서 KVM 모듈은 **VT-x/AMD-V를 다루는 얇은 층**만 새로 만들었어요. [02]에서 본 "리눅스가 곧 하이퍼바이저"가 이 철학의 결과예요.

| | **KVM** (커널 공간) | **QEMU** (사용자 공간) |
|---|---|---|
| 정체 | 커널 모듈 `kvm.ko` + `kvm_intel.ko` 또는 `kvm_amd.ko` | 일반 프로세스. Proxmox에서는 `/usr/bin/kvm` |
| 맡는 일 | VT-x 제어, VMCS 관리, EPT 관리, 가상 인터럽트 컨트롤러, 자주 생기는 exit 처리 | 장치 모델(디스크, NIC, USB, VGA), 펌웨어(SeaBIOS/OVMF), 디스크 이미지, 스냅샷, 마이그레이션, 관리 인터페이스(QMP) |
| 혼자 쓰면 | 장치가 없어서 부팅조차 못 해요. 짝이 꼭 QEMU일 필요는 없어요(Firecracker, cloud-hypervisor, crosvm, kvmtool도 KVM 위의 VMM이에요) | 동작은 하지만 CPU를 소프트웨어로 번역(TCG)해서 느려요. [01]의 "에뮬레이션" |

> 📌 **표에 나온 용어**
> - **SeaBIOS / OVMF**: VM이 켜질 때 처음 실행되는 가상 펌웨어예요. SeaBIOS는 옛 BIOS 방식, OVMF는 UEFI 방식이에요. ([11], [13])
> - **QMP**(QEMU Machine Protocol): 실행 중인 QEMU에 JSON으로 명령을 보내는 관리 통로예요. Proxmox가 VM을 멈추고, 스냅샷을 찍고, 마이그레이션할 때 이걸 써요. ([08])
> - **LAPIC / IOAPIC**: x86의 인터럽트 컨트롤러예요. LAPIC은 CPU마다 하나씩, IOAPIC은 장치 인터럽트를 CPU로 나눠 줘요. ([B04], [06])
> - **tap**: 커널이 만들어 주는 가상 랜카드예요. 한쪽 끝은 QEMU(또는 vhost)가 읽고 쓰고, 다른 끝은 호스트의 브리지(vmbr0)에 꽂혀요. ([20])

## 2. 둘을 잇는 끈: /dev/kvm

먼저 전체 그림이에요. VM 하나는 QEMU 프로세스 하나이고, 그 안의 스레드들이 커널의 KVM과 대화해요.

![KVM + QEMU 전체 구조](assets/05-kvm-qemu-io/kvm-qemu-architecture.png)

QEMU는 `/dev/kvm` 장치 파일을 열고 `ioctl` 시스템 콜로 KVM에게 일을 시켜요. (파일 디스크립터(fd), `ioctl`, `mmap`, eventfd가 낯설다면 [B06] 시스템 콜과 사용자/커널 공간을 먼저 보세요.) 파일 디스크립터가 세 층으로 나뉘어요.

| 층 | 얻는 방법 | 대표 ioctl |
|---|---|---|
| 시스템 | `open("/dev/kvm")` | `KVM_CREATE_VM` → VM용 fd를 돌려받음 |
| VM | `KVM_CREATE_VM`의 결과 | `KVM_SET_USER_MEMORY_REGION`(게스트 메모리 등록), `KVM_CREATE_VCPU`, `KVM_IRQFD`, `KVM_IOEVENTFD` |
| vCPU | `KVM_CREATE_VCPU`의 결과 | `KVM_RUN`(게스트 실행), `KVM_GET_REGS`/`KVM_SET_REGS` |

몇 가지가 눈여겨볼 만해요.

- **게스트 메모리 등록**: QEMU가 자기 프로세스 메모리 일부를 `mmap`으로 잡고, `KVM_SET_USER_MEMORY_REGION`으로 "이 영역이 게스트 물리 주소 0번지부터야"라고 알려줘요. KVM은 이걸 바탕으로 [04]의 EPT를 채워요. 게스트 메모리가 QEMU 프로세스의 RSS로 보이는 이유예요.
- **vCPU 하나 = 스레드 하나**: QEMU는 vCPU마다 스레드를 만들고, 각 스레드가 자기 vCPU fd에 `KVM_RUN`을 호출해요.
- **`kvm_run` 공유 구조체**: vCPU fd를 `mmap`하면 `kvm_run`이라는 구조체가 나와요. `KVM_RUN`이 돌아올 때 KVM이 여기에 **exit 이유와 세부 정보**(어느 I/O 포트에 몇 바이트를 썼는지 등)를 적어 줘요.

### vCPU 스레드의 일생

```
while (1) {
    ioctl(vcpu_fd, KVM_RUN);          // 커널로 → VM entry → 게스트 실행
    // ...게스트가 달리다가 KVM이 혼자 처리할 수 없는 exit가 나면 여기로 돌아옴
    switch (run->exit_reason) {
    case KVM_EXIT_IO:   /* 포트 I/O → 해당 장치 모델 호출 */  break;
    case KVM_EXIT_MMIO: /* 메모리 매핑 I/O → 해당 장치 모델 호출 */ break;
    ...
    }
}
```

중요한 건 **대부분의 exit는 이 루프까지 오지 않는다**는 거예요.

## 3. VM exit는 어디서 처리되나: 3단계

![VM exit 처리 3단계](assets/05-kvm-qemu-io/exit-handling-layers.png)

### 0단계: 하드웨어 — exit 자체가 없다

[04]에서 본 것처럼 EPT 덕분에 게스트의 메모리 접근과 페이지 테이블 수정은 exit 없이 처리돼요. posted interrupt([06])가 있으면 인터럽트 전달도 exit 없이 돼요.

### 1단계: KVM — 커널 안에서 끝낸다

exit가 나더라도 KVM이 커널 안에서 처리하고 바로 `VMRESUME`하면, 사용자 공간으로 넘어가는 비용이 없어요.

- `CPUID`: KVM이 게스트용 CPU 정보 표를 들고 있다가 바로 답해요.
- 대부분의 MSR 읽기/쓰기
- `HLT`: 게스트가 쉬겠다고 하면 vCPU 스레드를 재워요. 그동안 물리 CPU는 다른 일을 해요.
- **가상 인터럽트 컨트롤러**(LAPIC, IOAPIC, 타이머): 원래는 QEMU 몫이었는데, 너무 자주 쓰여서 KVM 안으로 옮겼어요. (in-kernel irqchip)
- EPT violation: 게스트가 처음 건드린 메모리에 진짜 페이지를 붙여 줘요.
- **ioeventfd**: 아래에서 자세히 볼게요. virtio의 알림을 "eventfd에 신호만 주고 바로 복귀"로 처리해요.

### 2단계: QEMU — 정비소로

KVM이 모르는 장치에 접근하면 `KVM_RUN`이 `KVM_EXIT_IO`나 `KVM_EXIT_MMIO`로 돌아와요. QEMU가 장치 모델을 실행하고 다시 `KVM_RUN`을 불러요. **exit + 커널↔사용자 공간 전환 두 번 + 장치 에뮬레이션**이 붙어서 가장 비싸요. 커널↔사용자 전환은 레지스터 저장·복원과 권한 전환이 필요하고, QEMU 쪽 코드와 데이터가 캐시에 없으면 더 느려져요. ([B06])

KVM의 성능 역사는 **2단계로 가던 일을 1단계로, 1단계로 가던 일을 0단계로 옮기는 과정**이었어요.

## 4. I/O 가상화의 세 가지 방식

CPU와 메모리는 하드웨어 지원으로 거의 해결됐어요. 남은 큰 비용이 I/O예요. 네트워크 카드를 예로 세 방식을 비교해 볼게요.

![I/O 가상화의 세 가지 방식](assets/05-kvm-qemu-io/io-three-ways.png)

### 방식 1. 에뮬레이션 (전가상화)

QEMU가 **실제로 존재하는 장치**(Intel e1000 랜카드, IDE 컨트롤러)를 소프트웨어로 똑같이 흉내 내요.

진짜 e1000도 데이터를 레지스터로 주고받지는 않아요. 패킷과 디스크립터 링은 **메모리**에 두고, 레지스터로는 "새로 쌓았어"를 알리거나 상태를 읽어요. ([B05] 장치 I/O 기초)

1. 게스트의 e1000 드라이버가 메모리의 전송 디스크립터 링에 패킷 위치를 적고, **tail 레지스터(TDT)** 에 새 위치를 써요. 이 레지스터는 MMIO 주소예요.
2. 그 주소는 EPT에 진짜 메모리가 없으니 exit → `KVM_EXIT_MMIO` → QEMU
3. QEMU의 e1000 모델이 진짜 장치의 DMA처럼 게스트 메모리에서 디스크립터와 패킷을 읽어 호스트의 tap 장치로 보내요.
4. 전송이 끝나면 인터럽트를 넣고, 게스트 드라이버는 인터럽트 원인 레지스터(ICR)를 읽고 마스크 레지스터(IMS/IMC)를 쓰는 등 레지스터를 **여러 번** 만져요. 그때마다 1~2가 반복돼요.

virtio와의 진짜 차이는 "메모리에 링을 둔다"가 아니에요. **레지스터 하나하나가 진짜 하드웨어의 의미를 따라야 해서 exit가 많고, 각 exit마다 하드웨어 동작을 정확히 흉내 내야 한다**는 점이에요.

**장점**: 게스트에 드라이버를 깔 필요가 없어요. Windows 설치 CD에도 e1000 드라이버는 들어 있어요.
**단점**: [03]의 결론 그대로예요. "진짜와 똑같이"를 지키는 비용이 exit로 쏟아져요.

### 방식 2. virtio (반가상화)

진짜 장치를 흉내 내지 않고, **가상화를 위해 설계된 가상 장치 규격**을 써요. 게스트는 virtio 드라이버가 있어야 해요.

핵심은 **virtqueue**예요. 게스트 메모리 안에 게스트와 호스트가 함께 보는 공유 자료구조를 두는 거예요.

![virtqueue 구조](assets/05-kvm-qemu-io/virtqueue.png)

- **Descriptor table**: 버퍼가 게스트 메모리의 **어디에, 몇 바이트** 있는지 적는 표
- **Available ring**: 게스트 → 호스트. "이 디스크립터들을 처리해 줘"
- **Used ring**: 호스트 → 게스트. "이것들 다 처리했어"

동작은 이래요.

1. 게스트 드라이버가 패킷 여러 개를 디스크립터에 적고, available ring에 번호를 넣어요. 패킷 하나가 "virtio 헤더 + 데이터"처럼 여러 버퍼로 나뉘면 디스크립터를 `NEXT`로 체인처럼 잇고, available ring에는 **체인의 첫 번호만** 넣어요. **여기까지는 그냥 메모리 쓰기라서 exit가 없어요.**
2. 다 넣고 나서 **알림(kick)** 을 한 번 보내요. 알림용 레지스터에 쓰는 거라 여기서 exit가 하나 나요.
3. 호스트가 available ring을 읽고, 디스크립터가 가리키는 **게스트 메모리를 직접** 읽어서 처리해요. 게스트와 하이퍼바이저 사이에 별도의 중간 버퍼를 두지 않아요. (tap으로 넘길 때 호스트 네트워크 버퍼로 복사되는 건 여전히 있어요. 이것까지 줄이는 zerocopy 옵션도 있어요.)
4. 끝나면 used ring에 기록하고 게스트에 인터럽트를 보내요.

여기에 알림을 더 줄이는 장치도 있어요. 호스트가 이미 바쁘게 큐를 읽고 있으면 게스트에게 "지금은 알림 안 줘도 돼"라고 표시해 둘 수 있어요(알림 억제). 그러면 **패킷 수십 개에 exit 한 번**도 가능해요. ([07]에서 자세히 다뤄요.)

#### ioeventfd와 irqfd: 알림을 QEMU 없이 전달하기

2번의 알림 exit를 처리하는 방법이 성능을 크게 좌우해요.

- **ioeventfd**: QEMU가 KVM에 "이 주소에 쓰기가 오면 이 eventfd에 신호만 줘"라고 등록해 둬요. 게스트가 kick하면 KVM이 **커널 안에서** eventfd에 신호를 주고 바로 게스트로 돌아가요(1단계 처리). vCPU 스레드는 QEMU까지 올라가지 않아요. 실제 처리는 그 eventfd를 기다리던 **다른 스레드**가 해요.
- **irqfd**: 반대 방향이에요. 처리를 끝낸 쪽이 eventfd에 신호를 주면 KVM이 그걸 **게스트 인터럽트로 바꿔 주입**해요. QEMU의 vCPU 스레드를 거칠 필요가 없어요.

한 번의 전송을 시간 순서로 펼치면 이래요. vhost-net까지 쓰는 경우예요.

![ioeventfd와 irqfd 흐름](assets/05-kvm-qemu-io/ioeventfd-irqfd.png)

#### vhost-net: QEMU마저 건너뛰기

ioeventfd로 알림이 가볍게 됐어도, 기본 구조에서는 virtqueue를 처리하는 게 QEMU 프로세스(사용자 공간)예요. 패킷은 결국 커널의 tap 장치로 가야 하니 사용자 공간을 한 번 거치는 셈이에요.

**vhost-net**은 virtqueue 처리를 **커널 안의 워커**(`vhost-<QEMU PID>`)로 옮겼어요. 예전에는 독립된 커널 스레드였고, 리눅스 6.4부터는 QEMU 프로세스에 속한 스레드(vhost_task)로 보여요. 어느 쪽이든 커널 코드만 실행해요. 게스트 kick → ioeventfd → vhost 워커가 virtqueue를 읽고 바로 tap으로 → 완료되면 irqfd로 인터럽트. **데이터 경로에서 QEMU가 완전히 빠져요.** QEMU는 처음에 vhost를 설정하는 역할만 해요.

### 방식 3. 패스스루 (진짜 장치를 직접)

아예 **물리 장치를 VM에 통째로** 줘요. 리눅스의 **VFIO** 프레임워크를 써요.

- 장치의 레지스터 영역을 EPT로 게스트에 직접 매핑해요. 게스트 드라이버가 레지스터를 만져도 exit가 없어요.
- 장치가 메모리를 읽고 쓰는 **DMA**가 문제예요. 게스트 드라이버는 게스트 물리 주소(GPA)를 장치에 알려줄 텐데, 장치는 진짜 주소(HPA)로 접근하니까요. 그래서 **IOMMU**(Intel VT-d, AMD-Vi)가 장치용 주소 변환표 역할을 해요. EPT가 CPU용 GPA→HPA라면, IOMMU는 장치용 GPA→HPA예요. 동시에 장치가 다른 VM의 메모리에 DMA하지 못하게 막아요.

**장점**: 거의 네이티브 성능이에요. GPU처럼 흉내 내기 불가능한 장치도 쓸 수 있어요.
**단점**: 그 장치를 그 VM이 **독점**해요. 장치 상태를 하이퍼바이저가 모르니 **라이브 마이그레이션이 어려워요.** (SR-IOV로 장치 하나를 여러 개로 쪼개는 방법은 [33]에서 다뤄요.)

### 세 방식 비교

| | 에뮬레이션 | virtio (+vhost) | 패스스루 (VFIO) |
|---|---|---|---|
| 계약 축 | 전가상화 | 반가상화 | (가상화하지 않음) |
| 게스트 드라이버 | 진짜 장치용(기본 내장) | virtio 드라이버 필요 | 진짜 장치용 |
| VM exit | 레지스터 접근마다 | 알림 때만, 그것도 억제 가능 | 거의 없음 |
| 데이터 경로 | 게스트 → KVM → QEMU → tap | 게스트 → (ioeventfd) → vhost → tap | 게스트 ↔ 장치 직접 (IOMMU) |
| 라이브 마이그레이션 | 가능 | 가능 | 어려움 |
| 필요 하드웨어 | 없음 | 없음 | IOMMU |

## 5. 그래서 KVM은 하이브리드

| 자원 | KVM의 방식 | 계약 축 | 구현 축 |
|---|---|---|---|
| CPU | VT-x/AMD-V | 전가상화 | 하드웨어 |
| 메모리 | EPT/NPT | 전가상화 | 하드웨어 |
| 인터럽트·타이머 | in-kernel irqchip, APICv, kvmclock | 전가상화 + 반가상화 | 소프트웨어 + 하드웨어 |
| 디스크·네트워크 | 에뮬레이션 / **virtio** / 패스스루 | 선택 | 선택 |

[01]에서 "KVM은 전가상화예요, 반가상화예요?"라는 질문에 **"어느 자원 얘기인가요?"** 가 정답이라고 했던 이유가 이 표예요.

## Proxmox에서는

Proxmox는 VM 설정 파일을 읽어서 QEMU 실행 명령을 직접 만들어요(libvirt를 쓰지 않아요). 그래서 이 글의 개념이 명령줄에 그대로 보여요.

```bash
qm showcmd 100 --pretty
```

출력에서 볼 곳이에요.

| 보이는 것 | 의미 |
|---|---|
| `-accel kvm` 또는 `-enable-kvm` | KVM을 쓴다 (없으면 TCG 에뮬레이션) |
| `-device virtio-net-pci,...` 와 `-netdev type=tap,...,vhost=on` | virtio NIC + vhost-net. Proxmox는 VirtIO NIC에 vhost를 기본으로 켜요 |
| `-device e1000,...` | 에뮬레이션 NIC (Model을 E1000으로 골랐을 때) |
| `-device virtio-scsi-pci` 또는 `virtio-blk-pci` | virtio 디스크 컨트롤러 |
| `-object iothread,...` | 디스크 I/O를 vCPU 스레드와 분리하는 전용 스레드 ([08], [18]) |
| `-device vfio-pci,host=...` | PCI 패스스루 |

## 직접 확인해 보기

Proxmox 노드에서 실행해요. `100`은 VM ID예요.

```bash
PID=$(cat /var/run/qemu-server/100.pid)

# 1) QEMU가 KVM과 어떤 파일 디스크립터로 연결돼 있나
ls -l /proc/$PID/fd | grep -E 'kvm|eventfd'
#   → anon_inode:kvm-vm (VM fd), anon_inode:kvm-vcpu:0, kvm-vcpu:1 ... (vCPU fd)
#     anon_inode:[eventfd] 가 여러 개 보여요. ioeventfd/irqfd용이에요.

# 2) vhost 워커가 있나 (VirtIO NIC를 쓰는 VM)
ps -T -p $PID | grep vhost          # 커널 6.4 이상 (현재 Proxmox): QEMU의 스레드로 보여요
ps -ef | grep "\[vhost-$PID\]"      # 커널 6.3 이하: 별도 커널 스레드로 보여요
#   → vhost-<PID>가 보이면 데이터 경로가 QEMU 사용자 공간 코드를 거치지 않는다는 뜻이에요.

# 3) vhost 모듈
lsmod | grep vhost
#   → vhost_net, vhost 가 보여요.
```

리눅스 게스트 안에서는 이렇게 확인해요.

```bash
# virtio 장치와 큐별 인터럽트
lspci | grep -i virtio
grep virtio /proc/interrupts
#   → virtio0-input.0, virtio0-output.0 처럼 큐마다 인터럽트가 따로 잡혀 있어요.
#     패킷을 보내면 해당 줄의 숫자가 올라가요.
```

**실험 추천**: 같은 VM의 NIC를 E1000으로 바꿔 `iperf3`로 속도를 재고, 그동안 노드에서 `perf kvm stat live`로 exit를 보세요. 그다음 VirtIO로 바꿔 똑같이 해 보세요. 속도 차이와 함께 **exit 수가 얼마나 줄어드는지** 보이면, 이 글의 3단계 구조와 virtqueue가 왜 필요한지 몸으로 이해돼요.

## 정리

- KVM은 "리눅스에 있는 건 다시 만들지 않는다"는 철학으로 **CPU·메모리 가상화만** 커널에 더했고, 장치는 **QEMU**에 맡겼어요.
- 둘은 `/dev/kvm`의 시스템·VM·vCPU fd와 `ioctl`로 연결돼요. vCPU 스레드는 `KVM_RUN` 루프를 돌아요.
- VM exit는 **하드웨어(exit 없음) → KVM(커널 안 처리) → QEMU(사용자 공간)** 순으로 비싸져요. 성능 개선의 역사는 2단계 일을 1단계로, 1단계 일을 0단계로 옮기는 과정이었어요.
- I/O는 **에뮬레이션(전가상화), virtio(반가상화), 패스스루** 세 갈래예요. virtio는 virtqueue로 요청을 모으고, ioeventfd·irqfd·vhost로 QEMU를 데이터 경로에서 빼요. 패스스루는 IOMMU로 진짜 장치를 직접 줘요.
- 그래서 KVM은 자원마다 방식이 다른 **하이브리드**예요.

## 더 읽을거리

- A. Kivity 외, *kvm: the Linux Virtual Machine Monitor*, Ottawa Linux Symposium 2007
- 리눅스 커널 문서 *The Definitive KVM API Documentation* (Documentation/virt/kvm/api.rst)
- R. Russell, *virtio: Towards a De-Facto Standard For Virtual I/O Devices*, ACM SIGOPS OSR 2008
- OASIS, *Virtual I/O Device (VIRTIO) Specification*

## 관련 글

- 선수 지식: [B04] 인터럽트 기초: IRQ부터 APIC까지 / [B05] 장치 I/O 기초: 포트 I/O, MMIO, DMA / [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [02] 하이퍼바이저 Type 1 vs Type 2, 진짜 기준은?
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
