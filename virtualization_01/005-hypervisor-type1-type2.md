# 005. 하이퍼바이저 Type 1 vs Type 2, 진짜 기준은?

> 분류: 가상화 · 본편 02 · 원문(티스토리): https://nyam-dh.tistory.com/47

> **한 줄 요약**: Type 1/2는 **"하드웨어의 1차 주인이 누구냐"**, 즉 하이퍼바이저가 **어디에 앉아 있느냐**로 나누는 분류예요. 게스트에게 무엇을 보여주는지(전/반가상화)와는 상관없는 **구조의 축**이에요. KVM은 이 기준에서 경계에 걸쳐 있어서, 왜 보통 Type 1으로 분류하는지 따져 볼 만해요.

## 이 글에서 답할 질문

- Type 1과 Type 2는 정확히 무엇을 기준으로 나눌까요?
- 그 차이가 실제로 무엇을 바꿀까요? 성능, 드라이버, 보안 측면에서요.
- Type 2도 커널 드라이버와 VT-x를 쓰는데, 왜 KVM만 Type 1이라고 할까요?
- Xen, Hyper-V, ESXi, KVM은 모두 Type 1인데 왜 구조가 이렇게 다를까요?

## 💡 비유로 먼저 잡기

연극 세트장(VM)을 지을 장소를 생각해 보세요.

- **Type 1** = **자기 소유 부지에 지은 촬영 스튜디오**예요. 전기, 출입, 공사를 스튜디오(하이퍼바이저)가 직접 결정해요.
- **Type 2** = **남의 건물 한 층을 빌려 꾸민 세트장**이에요. 세트장 안의 연극은 똑같이 할 수 있어요. 하지만 전기를 더 끌어오거나 벽을 뚫으려면 건물주(호스트 OS)의 허락을 받아야 해요. 건물주가 엘리베이터를 점검하면 세트장도 멈춰요.

이 비유가 깨지는 지점은 KVM이에요. KVM은 **건물주가 직접 스튜디오 사업부를 차린 것**에 가까워요. 이게 Type 1이냐 2냐 하는 논쟁의 핵심이에요.

## 분류의 기원: Goldberg, 1973

이 분류는 Robert Goldberg의 1973년 박사 논문 *Architectural Principles for Virtual Computer Systems*에서 나왔어요.

- **Type I**: VMM이 **맨 하드웨어(bare machine)** 위에서 돈다.
- **Type II**: VMM이 **다른 OS가 만들어 준 환경(extended machine)** 위에서 돈다.

질문은 단순해요. **"하이퍼바이저 바로 아래에 무엇이 있나?"** 하드웨어가 있으면 Type 1, 다른 OS가 있으면 Type 2예요.

![Type 1 vs Type 2](assets/02-hypervisor-type1-type2/type1-vs-type2.png)

## 그 차이가 실제로 바꾸는 것 4가지

"아래에 OS가 하나 더 있다"는 사실은 네 가지를 바꿔요.

### 1. 누가 하드웨어 자원을 1차로 배분하나

- **Type 1**: 하이퍼바이저가 직접 CPU 시간을 VM들에게 나눠 주고(스케줄링), 메모리를 할당해요.
- **Type 2**: 호스트 OS가 CPU와 메모리의 주인이에요. 하이퍼바이저는 호스트 OS에게 "CPU 시간 좀 주세요, 메모리 좀 주세요"라고 부탁하는 **앱**이에요. 호스트에서 브라우저가 CPU를 많이 쓰면 VM이 느려지는 이유예요.

### 2. 누가 장치 드라이버를 갖나

실제 NIC, 디스크 컨트롤러, GPU를 다루려면 드라이버가 필요해요.

- **Type 2**: 호스트 OS의 드라이버를 그대로 써요. 노트북에 VirtualBox를 깔면 와이파이가 바로 되는 이유예요.
- **Type 1**: 하이퍼바이저가 드라이버를 **직접 갖거나**(ESXi), 드라이버를 가진 **특별한 VM에게 맡겨요**(Xen의 dom0, Hyper-V의 root 파티션). 아래에서 자세히 볼게요.

### 3. I/O가 지나는 층의 수

- **Type 1 (ESXi 기준)**: 게스트 → 하이퍼바이저 → 장치
- **Type 2**: 게스트 → 하이퍼바이저 → **호스트 OS** → 장치

층이 하나 많은 만큼 오버헤드와 지연이 커질 수 있어요. 단, Type 1이라도 Xen과 Hyper-V는 드라이버를 dom0나 root 파티션(또 하나의 OS)에 두기 때문에, I/O가 그 OS를 거쳐요. 아래 "실제 하이퍼바이저" 절에서 다시 봐요.

### 4. 신뢰해야 하는 코드의 양 (TCB)

VM의 격리가 깨지지 않으려면, VM 아래에 있는 코드가 전부 안전해야 해요. 이걸 **신뢰 컴퓨팅 기반(TCB, Trusted Computing Base)** 이라고 해요.

- **Type 2**: 호스트 OS 전체(수천만 줄)가 TCB예요. 호스트 커널이 뚫리면 그 위의 VM도 모두 위험해요.
- **Type 1**: 원칙적으로 하이퍼바이저만 TCB예요. 그래서 Xen처럼 하이퍼바이저를 아주 작게 만드는 설계가 나왔어요. 다만 Xen도 드라이버를 가진 dom0는 TCB에 포함돼요. dom0가 뚫리면 다른 VM도 위험하니까요.

## "커널 드라이버를 쓰면 Type 1"이 아니다

흔히 "KVM은 커널 모듈이니까 Type 1"이라고 설명해요. 그런데 이 설명은 **틀렸거나, 적어도 부족해요.** Type 2인 VMware Workstation과 VirtualBox도 커널 드라이버(`vmmon`, `vboxdrv`)를 쓰고, VT-x도 써요. 하드웨어 가상화 명령은 커널 권한에서만 실행할 수 있으니까요.

진짜 차이는 **하이퍼바이저가 호스트 커널과 어떤 관계냐**예요.

![Hosted 구조의 world switch vs KVM](assets/02-hypervisor-type1-type2/hosted-world-switch-vs-kvm.png)

### Hosted 구조: 세계를 나눠 쓰는 손님

아래는 **VT-x가 나오기 전** VMware Workstation의 구조예요. 2001년 논문(Sugerman 외, *Virtualizing I/O Devices on VMware Workstation's Hosted Virtual Machine Monitor*)에 자세히 나와 있어요. 핵심은 **"world switch"** 예요.

1. 호스트 OS 안에서 VM 앱(사용자 공간)과 커널 드라이버가 돌아요.
2. VM을 실행할 차례가 되면, 드라이버가 **호스트의 CPU 상태(페이지 테이블, 인터럽트 테이블 등)를 통째로 저장**해요.
3. 그리고 CPU를 **VMM 전용 세계**로 갈아태워요. 이 세계는 호스트 커널과 무관한 자체 주소 공간을 써요.
4. 게스트가 장치 I/O를 하면 다시 호스트 세계로 돌아와서, VM 앱이 호스트의 일반 시스템 콜(`read`, `write`, 소켓 등)로 처리해요.

호스트 커널은 VMM 세계에서 무슨 일이 있었는지 몰라요. VMM은 호스트 커널의 기능(스케줄러, 메모리 관리)을 **쓰지 않고 옆에서 같이 사는 손님**이에요.

요즘 Type 2는 모습이 많이 바뀌었어요.

- **VirtualBox**는 VT-x/AMD-V를 쓸 때 별도 세계로 갈아타지 않고, 호스트 커널 드라이버(`vboxdrv`) 안에서 바로 VM entry를 해요. VT-x 없이 돌던 옛 raw-mode는 6.1에서 없어졌어요.
- 많은 Type 2가 아예 **OS가 제공하는 하이퍼바이저 API** 위에서 돌아요. Hyper-V가 켜진 Windows의 WHP(Windows Hypervisor Platform), macOS의 Hypervisor.framework가 그 예예요. 이 경우 VT-x를 직접 만지는 건 OS 쪽이고, VM 앱은 그 API를 부르는 손님이에요. 구조로 보면 KVM + QEMU와 꽤 닮았어요. 차이는 그 API를 제공하는 쪽이 "범용 OS의 부가 기능"이냐, "하이퍼바이저가 된 커널"이냐예요.

### KVM: 커널 그 자체

KVM은 반대로 **하이퍼바이저 기능을 리눅스 커널 안에 녹였어요.**

- **vCPU = 평범한 리눅스 스레드**예요. 리눅스 스케줄러가 다른 프로세스와 똑같이 스케줄해요.
- **게스트 메모리 = QEMU 프로세스의 평범한 메모리**예요. 리눅스 메모리 관리자의 기능을 그대로 받아요. 디스크로 내보내기(swap), 같은 내용의 페이지 합치기(KSM), 큰 페이지 자동 사용(THP), 프로세스 그룹별 자원 제한(cgroup)이요. ([14]에서 자세히)
- VM에 들어가고 나오는 건 VT-x의 VM entry/exit뿐이에요. 별도의 세계로 갈아타지 않아요.

그래서 KVM 쪽의 주장은 이래요. **"KVM이 리눅스를 하이퍼바이저로 만든다. 하이퍼바이저 아래에 다른 OS가 있는 게 아니라, 그 OS가 곧 하이퍼바이저다. 그러니 Type 1이다."**

반대쪽 주장도 있어요. **"리눅스는 범용 OS이고, 그 위에서 일반 프로세스(QEMU)가 VM을 관리한다. 구조만 보면 hosted다."** 일부에서 "Type 1.5"라고 부르는 이유예요.

이 블로그의 입장은 이래요. **분류 이름보다 앞에서 본 4가지 질문이 중요해요.** KVM은 하드웨어 자원 배분과 드라이버를 하이퍼바이저(=리눅스 커널)가 직접 가져요. I/O 경로에 다른 OS가 끼지 않아요. 이 기준으로는 Type 1의 성질을 가져요. 다만 TCB는 리눅스 커널 전체라서 작지 않아요.

## Type 1도 다 같지 않다: 실제 하이퍼바이저 5종

Type 1이라는 이름 아래에도 설계는 제각각이에요. **"장치 드라이버를 누가 갖나"** 를 보면 차이가 선명해요.

![실제 하이퍼바이저 5종](assets/02-hypervisor-type1-type2/real-hypervisors.png)

| 하이퍼바이저 | 분류 | 드라이버를 가진 곳 | 설계 철학 |
|---|---|---|---|
| **VMware ESXi** | Type 1 | 하이퍼바이저(vmkernel) 자신 | 하이퍼바이저가 모든 걸 직접. 대신 드라이버를 VMware가 다 만들어야 해서 지원 하드웨어 목록(HCL)이 좁아요 |
| **Xen** | Type 1 | 특권 VM **dom0**(보통 리눅스) | 하이퍼바이저는 스케줄링과 메모리만 맡고 아주 작게 유지해요. 드라이버는 리눅스 것을 빌려 써요 |
| **Hyper-V** | Type 1 | **root 파티션**(Windows) | Xen과 비슷해요. Hyper-V를 켜면 원래 쓰던 Windows가 하이퍼바이저 위의 root 파티션으로 "내려앉아요" |
| **KVM** | Type 1 (논쟁) | 리눅스 커널 | 하이퍼바이저와 범용 OS가 한 몸이에요. 리눅스의 드라이버와 스케줄러를 그대로 써요 |
| **VirtualBox, VMware Workstation** | Type 2 | 호스트 OS | 하이퍼바이저는 호스트 OS 위의 손님이에요 |

Xen과 Hyper-V가 흥미로워요. 둘 다 Type 1이지만, **드라이버를 가진 범용 OS가 결국 필요해요.** 그 OS를 하이퍼바이저 "아래"가 아니라 "옆의 특권 VM"에 둔 것뿐이에요. 그러니 Type 1과 Type 2의 경계는 생각보다 흐릿해요. 결국 이 분류는 **"하이퍼바이저가 맨 아래에서 자원을 1차로 쥐고 있느냐"** 를 보는 거예요.

## 이 축이 답하지 않는 것

Type 1/2는 **위치**에 대한 답일 뿐이에요. 다음 질문에는 아무것도 말해 주지 않아요.

- 게스트 OS를 고쳐야 하나? → **03편 전가상화/반가상화**
- 위험한 명령을 어떻게 가로채나? → **03편(바이너리 번역), 04편(VT-x)**
- 디스크와 네트워크는 어떻게 가상화하나? → **05편**

그래서 "Type 1이면서 반가상화(Xen PV)", "Type 2이면서 전가상화(VirtualBox)" 같은 조합이 모두 성립해요.

## Proxmox에서는

Proxmox는 KVM 위에 있으니, 위에서 본 "VM = 리눅스 프로세스" 성질이 그대로 드러나요.

- 각 VM은 `/usr/bin/kvm`(QEMU) 프로세스 하나예요. PID는 `/var/run/qemu-server/<VMID>.pid`에 있어요.
- Proxmox는 각 VM을 systemd의 **`qemu.slice/<VMID>.scope`** 에 넣어요. 그래서 cgroup으로 CPU와 메모리를 제한해요. VM 설정의 CPU limit, CPU units가 cgroup 값으로 바뀌어요.
- 노드의 리눅스 스케줄러가 VM의 vCPU 스레드와 일반 데몬(pveproxy 등)을 **함께** 스케줄해요. 노드에서 무거운 작업을 돌리면 VM도 영향을 받는 이유예요.

## 직접 확인해 보기

```bash
# 1) VM 100의 QEMU 프로세스 찾기
cat /var/run/qemu-server/100.pid

# 2) vCPU가 "그냥 리눅스 스레드"인지 보기
ps -T -p $(cat /var/run/qemu-server/100.pid) -o tid,psr,pcpu,comm
#   → comm 열에 "CPU 0/KVM", "CPU 1/KVM" 같은 스레드가 보여요.
#     psr 열은 그 스레드가 지금 돌고 있는 물리 CPU 번호예요. 리눅스 스케줄러가 옮겨 다니게 해요.

# 3) VM이 cgroup으로 묶여 있는지 보기
systemctl status 100.scope
#   → CGroup: /qemu.slice/100.scope 아래에 kvm 프로세스가 보여요.

# 4) 게스트 메모리가 "프로세스 메모리"인지 보기
grep -E 'VmRSS|VmSwap' /proc/$(cat /var/run/qemu-server/100.pid)/status
#   → VM에 할당한 메모리 중 실제로 쓰인 만큼이 이 프로세스의 RSS(실제로 RAM에 올라와 있는 메모리 양)로 잡혀요.
```

## 정리

- Type 1/2는 하이퍼바이저 **아래에 다른 OS가 있느냐**로 나누는 **위치(구조)** 분류예요. Goldberg가 1973년에 정의했어요.
- 이 차이는 자원 배분 주체, 드라이버 위치, I/O 경로 길이, TCB 크기를 바꿔요.
- "커널 드라이버를 쓰면 Type 1"은 틀린 설명이에요. Type 2도 커널 드라이버와 VT-x를 써요. 차이는 **호스트 커널 옆의 손님(world switch)이냐, 커널 그 자체냐**예요.
- KVM은 리눅스 커널이 곧 하이퍼바이저라서 보통 Type 1로 분류하지만, 논쟁이 있어요.
- 이 축은 게스트와의 계약(전/반가상화)에 대해서는 아무것도 말해 주지 않아요. 그건 다음 글의 주제예요.

## 더 읽을거리

- R. P. Goldberg, *Architectural Principles for Virtual Computer Systems*, PhD thesis, Harvard University, 1973
- J. Sugerman, G. Venkitachalam, B. Lim, *Virtualizing I/O Devices on VMware Workstation's Hosted Virtual Machine Monitor*, USENIX ATC 2001
- A. Kivity 외, *kvm: the Linux Virtual Machine Monitor*, Ottawa Linux Symposium 2007

## 관련 글

- 선수 지식: [B01] CPU 권한 수준: 링, 커널 모드, trap / [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd / [B23] 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable
- [01] 가상화란? VM의 조건과 분류 지도
- [03] 전가상화 vs 반가상화, 왜 또 나눌까?
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
