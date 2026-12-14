# 023. Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지

> 분류: 가상화 · 본편 10 · 원문(티스토리): https://nyam-dh.tistory.com/81

> **한 줄 요약**: Proxmox VE는 새 하이퍼바이저가 아니라 **Debian + Proxmox 커널(KVM 포함) + 데몬 몇 개 + Perl로 된 관리 계층**이에요. 웹 UI에서 "Start"를 누르면 요청이 pveproxy → pvedaemon → qemu-server로 흘러가고, qemu-server가 `/etc/pve/qemu-server/VMID.conf`를 읽어 **긴 QEMU 명령줄을 직접 조립**해서 실행해요. 이 경로를 알면 Proxmox의 모든 설정이 결국 "QEMU 옵션 하나"로 번역된다는 걸 볼 수 있어요.

## 이 글에서 답할 질문

- Proxmox는 하이퍼바이저인가요, 아니면 하이퍼바이저를 관리하는 도구인가요?
- 웹 UI의 버튼 하나가 실제 VM 프로세스로 바뀌기까지 누가 무엇을 하나요?
- 왜 데몬이 pveproxy와 pvedaemon으로 나뉘어 있나요?
- Proxmox는 왜 libvirt를 쓰지 않고, 그 선택은 무엇을 의미하나요?

## 💡 비유로 먼저 잡기

Proxmox를 **식당**으로 생각해 보세요.

- **주방 설비(가스레인지, 오븐)** 는 KVM이에요. 실제로 요리(명령 실행)를 하는 힘은 여기서 나와요. 리눅스 커널에 원래 있던 설비예요.
- **요리사**는 QEMU예요. 손님 한 명(VM 한 대)당 요리사 한 명이 붙어서 설비를 써요.
- **홀 직원(pveproxy)** 은 손님 주문을 받아요. 하지만 주방 열쇠는 없어요.
- **주방장(pvedaemon)** 은 열쇠(root 권한)를 가지고 있어서 실제로 요리사를 불러요.
- **레시피 카드(VMID.conf)** 를 보고 **주문서(QEMU 명령줄)** 를 쓰는 건 qemu-server예요.

비유가 깨지는 지점도 있어요. 식당과 달리 Proxmox의 레시피 카드 보관함(`/etc/pve`)은 **클러스터의 모든 노드가 실시간으로 공유**해요. 이건 29편에서 다뤄요.

## Proxmox가 푸는 문제

[05] KVM과 QEMU, I/O 가상화에서 봤듯이, 리눅스에는 이미 가상화에 필요한 부품이 다 있어요. KVM 모듈(`kvm.ko`, `kvm_intel.ko`/`kvm_amd.ko`)이 `/dev/kvm`을 열어 주고, QEMU가 그 위에서 장치를 흉내 내요. 그러면 Proxmox 없이도 VM을 돌릴 수 있어요.

```bash
qemu-system-x86_64 -enable-kvm -m 4096 -smp 4 \
  -drive file=disk.qcow2,if=virtio -netdev tap,id=n0 -device virtio-net-pci,netdev=n0 ...
```

문제는 이걸 **운영**하는 일이에요.

| 손으로 할 때의 문제 | Proxmox가 대신하는 것 |
|---|---|
| VM마다 수십 개 옵션의 명령줄을 기억하고 관리해야 함 | 설정 파일 한 장(`VMID.conf`)에서 명령줄을 자동 생성 |
| 디스크 이미지, LVM 볼륨, Ceph RBD를 각각 다른 방법으로 만들어야 함 | 스토리지 플러그인 계층(16편)이 같은 인터페이스로 감쌈 |
| tap 장치를 만들고 브리지에 붙이는 일을 직접 해야 함 | 시작할 때 tap을 만들고 `vmbrN`에 연결 (20편) |
| 서버가 여러 대면 설정을 어디에 둘지, 누가 어떤 VM을 돌리는지 알 수 없음 | `/etc/pve` 공유 파일시스템과 corosync (28·29편) |
| 권한 관리, 작업 기록, 백업, HA | REST API, 권한 시스템, 작업(task) 로그, vzdump, HA 매니저 |

즉 Proxmox의 정체는 **"KVM/QEMU와 LXC를 운영 가능한 시스템으로 묶는 관리 계층"** 이에요. 하이퍼바이저 자체는 리눅스 커널 안의 KVM이고, Proxmox가 하이퍼바이저를 새로 만든 건 아니에요.

> 💡 그래서 "Proxmox는 Type 1인가요?"라는 질문은 사실 "KVM은 Type 1인가요?"와 같은 질문이에요. 이 논쟁은 [02] 하이퍼바이저 Type 1 vs Type 2에서 다뤄요.

## 층으로 보는 Proxmox

![Proxmox VE의 층 구조](assets/10-proxmox-architecture/layers.png)

아래에서 위로 올라가며 볼게요.

### 1층: Debian과 Proxmox 커널

Proxmox VE는 **Debian 배포판 위에 패키지를 얹은 것**이에요. 버전마다 기반 Debian이 정해져 있어요.

| Proxmox VE | 기반 Debian |
|---|---|
| 8.x | Debian 12 "bookworm" |
| 9.x | Debian 13 "trixie" |

그래서 `apt`, `systemd`, `/etc/network/interfaces` 같은 Debian 도구가 그대로 동작해요. 네트워크 설정 파일 `/etc/network/interfaces`를 읽어 브리지·bond·VLAN을 실제로 만드는 도구는 **ifupdown2**예요. Debian의 옛 ifupdown을 다시 짠 것으로, 재부팅 없이 `ifreload -a`로 설정을 다시 적용할 수 있어서 Proxmox가 기본으로 써요. (20·21편) 다만 **커널은 Debian 것이 아니에요.** Proxmox는 Ubuntu 커널 소스를 바탕으로 자체 패치를 더한 커널을 배포해요. ZFS 모듈이 기본으로 들어 있고, 새 하드웨어 지원과 KVM 수정이 Debian 기본 커널보다 빨리 들어와요.

이 커널 안에 **KVM 모듈**이 있어요. 하이퍼바이저의 핵심은 여기예요.

### 2층: 클러스터와 상태 공유

- **pmxcfs** (`pve-cluster` 서비스): `/etc/pve`에 마운트되는 FUSE 파일시스템이에요. 실제 데이터는 `/var/lib/pve-cluster/config.db`라는 SQLite 데이터베이스에 있고, 클러스터라면 corosync를 통해 모든 노드에 복제돼요. VM 설정, 스토리지 설정, 사용자와 권한이 전부 여기에 있어요. (29편)
- **corosync**: 노드끼리 멤버십과 메시지를 주고받는 통신 계층이에요. 단일 노드에서는 쓰지 않아요. (28편)

중요한 건, **Proxmox의 거의 모든 데몬이 설정을 `/etc/pve`에서 읽는다**는 점이에요. 설정의 "진실의 원천(single source of truth)"이 한 곳이에요.

### 3층: 관리 데몬

| 데몬 | 실행 사용자 | 하는 일 |
|---|---|---|
| **pveproxy** | `www-data` | 포트 8006에서 HTTPS로 웹 UI와 REST API를 제공. 인증 확인. 권한이 필요한 요청은 pvedaemon에, 다른 노드의 요청은 그 노드로 넘김 |
| **pvedaemon** | `root` | `127.0.0.1`에서만 받는 내부 API 서버. root 권한이 필요한 작업을 실제로 실행 |
| **pvestatd** | `root` | 주기적으로 VM·스토리지·노드 상태를 모아 RRD 그래프용 데이터로 보냄. **RRD**(Round-Robin Database)는 크기가 고정된 시계열 저장 형식이에요. 오래된 값은 평균으로 뭉쳐 덮어써서 파일이 커지지 않아요. 웹 UI의 CPU·메모리 그래프가 여기서 나와요 |
| **pvescheduler** | `root` | 예약 작업(백업 일정, 복제 일정) 실행 |
| **pve-firewall** | `root` | 방화벽 규칙을 커널 규칙으로 컴파일해 적용 (22편) |
| **pve-ha-crm / pve-ha-lrm** | `root` | HA 상태 머신 (31편) |
| **spiceproxy** | `www-data` | SPICE 원격 화면 프록시 |

이 데몬들은 대부분 **Perl**로 쓰여 있어요. 코드는 `/usr/share/perl5/PVE/` 아래에 그대로 있어서 직접 읽어 볼 수 있어요.

### 4층: 게스트 실행 계층

- **qemu-server** 패키지: `qm` 명령과 `PVE::QemuServer` Perl 모듈. VM 설정을 QEMU 명령줄로 바꾸고, 시작·정지·마이그레이션을 맡아요.
- **pve-qemu-kvm** 패키지: Proxmox가 패치한 QEMU 바이너리예요. `/usr/bin/kvm`으로 실행돼요. 백업(26편)이나 PBS 연동(27편) 같은 기능이 이 패치에 들어 있어요.
- **pve-container** 패키지: `pct` 명령. LXC 컨테이너를 같은 방식으로 관리해요. (24·25편)

VM 한 대는 결국 **호스트의 QEMU 프로세스 하나**예요. `ps`로 보면 그냥 프로세스로 보여요.

## 왜 pveproxy와 pvedaemon으로 나눴나: 권한 분리

웹 서버는 인터넷(또는 사내망)에 노출되는 부분이에요. 여기에 버그가 있으면 공격자가 그 프로세스의 권한을 얻어요. 만약 웹 서버가 root로 돈다면, 웹 서버 버그 하나가 곧 **호스트 전체 장악**이에요.

그래서 Proxmox는 일을 둘로 쪼갰어요.

1. **바깥과 대화하는 쪽(pveproxy)** 은 권한이 낮은 `www-data`로 돌아요. TLS 처리, 요청 파싱, 인증 티켓 확인 같은 "위험한 입력을 다루는 일"을 맡아요.
2. **실제로 시스템을 바꾸는 쪽(pvedaemon)** 은 root로 돌지만 **루프백 주소에서만** 요청을 받아요. 바깥에서는 직접 닿을 수 없어요.

이건 OpenSSH의 privilege separation, Postfix의 다중 프로세스 구조와 같은 고전적인 설계 원칙이에요. **공격 표면(attack surface)과 권한을 서로 다른 프로세스에 두는 것**이죠.

대가도 있어요. 요청 하나가 프로세스 두 개를 거치니 약간의 지연과 복잡도가 생겨요. 관리 API는 초당 수천 번 불리는 경로가 아니라서 이 비용은 문제가 되지 않아요.

### 인증은 어디서 확인하나

웹 UI에 로그인하면 Proxmox는 **티켓(ticket)** 을 발급해요. 티켓은 클러스터 공용 키(`/etc/pve`에 있는 `authkey`)로 서명된 문자열이고, 브라우저는 이걸 `PVEAuthCookie` 쿠키로 들고 다녀요. 상태를 바꾸는 요청에는 CSRF 방지 토큰도 함께 보내요.

서명 키가 `/etc/pve`에 있으니 **클러스터의 어느 노드에서든 같은 티켓을 검증**할 수 있어요. 노드 A에 로그인한 브라우저가 노드 B의 VM 콘솔을 열 수 있는 이유예요. 자동화 스크립트에는 티켓 대신 **API 토큰**을 쓰는 게 일반적이에요.

## 클릭 한 번이 QEMU 프로세스가 되기까지

이제 이 글의 핵심이에요. 웹 UI에서 VM 100의 **Start**를 누르면 무슨 일이 일어날까요?

![Start 버튼에서 QEMU 프로세스까지](assets/10-proxmox-architecture/start-flow.png)

### 1단계: REST 요청

브라우저는 이런 API를 호출해요.

```
POST /api2/json/nodes/<노드이름>/qemu/100/status/start
```

웹 UI도, `pvesh` CLI도, Terraform 같은 외부 도구도 **모두 같은 REST API**를 써요. 웹 UI는 이 API의 클라이언트 중 하나일 뿐이에요. 그래서 UI로 할 수 있는 건 거의 다 API로도 할 수 있어요.

### 2단계: pveproxy가 받아서 넘김

pveproxy가 티켓을 확인하고, 이 사용자가 VM 100에 `VM.PowerMgmt` 권한이 있는지 봐요. VM을 시작하려면 root 권한이 필요하니 요청을 **pvedaemon으로 전달**해요. 요청한 노드가 VM 100이 있는 노드가 아니라면, 받은 노드의 pveproxy가 **VM이 있는 노드의 pveproxy**(포트 8006)로 요청을 그대로 넘겨요. 그 노드의 pveproxy가 다시 자기 노드의 pvedaemon에 전달하니, 이후 3~6단계는 VM이 있는 노드에서 일어나요. 티켓은 어느 노드에서나 검증되니 사용자는 이 전달을 의식하지 않아요.

### 3단계: pvedaemon이 작업(task)을 만듦

pvedaemon은 VM 시작을 **비동기 작업**으로 돌려요. 작업마다 **UPID**(Unique Process ID)라는 식별자가 붙고, API는 바로 UPID를 돌려줘요. UPID는 이런 형태의 문자열이에요.

```
UPID:pve1:000012AB:0001A2B3:675D1234:qmstart:100:root@pam:
```

콜론으로 나뉜 칸은 앞에서부터 노드 이름(`pve1`), 작업 프로세스 PID(16진수), 프로세스 시작 시점, 작업 시작 시각(16진수 유닉스 시간), 작업 종류(`qmstart`), 대상 ID(`100`), 요청한 사용자(`root@pam`)예요. (예시 값은 형식을 보여 주려고 만든 것이에요.)

노드 이름과 PID가 들어 있어서 어느 노드의 어느 프로세스가 맡은 작업인지 문자열만 보고 알 수 있어요. 웹 UI 아래쪽의 "Tasks" 목록과 작업 로그 창이 이 UPID를 따라가는 거예요. 작업 로그는 `/var/log/pve/tasks/` 아래에 쌓여요.

> 💡 왜 비동기일까요? VM 시작은 스토리지 활성화, 네트워크 준비, QEMU 실행까지 수 초 이상 걸릴 수 있어요. HTTP 요청을 그동안 붙잡아 두면 연결이 끊기거나 타임아웃이 나요. "작업을 만들고 번호표를 준다"는 패턴은 오래 걸리는 관리 작업에서 흔히 쓰는 방식이에요.

### 4단계: qemu-server가 설정을 읽고 준비

작업 안에서 `PVE::QemuServer`의 시작 함수가 불려요. 이 함수가 하는 일을 순서대로 보면 이래요.

1. **설정 파일 잠금과 읽기**: `/etc/pve/qemu-server/100.conf`를 읽어요. 같은 VM에 대한 다른 작업과 충돌하지 않게 잠금을 걸어요.
2. **스토리지 활성화**: `scsi0: local-lvm:vm-100-disk-0` 같은 볼륨 ID를 스토리지 플러그인에 넘겨 **실제 경로**를 받아요. LVM이면 논리 볼륨을 활성화해서 `/dev/pve/vm-100-disk-0` 같은 블록 장치 경로를, 디렉터리 스토리지면 파일 경로를 받아요. (16편)
3. **QEMU 명령줄 조립**: 설정의 키 하나하나를 QEMU 옵션으로 번역해요. 이게 핵심이에요. 아래에서 자세히 볼게요.
4. **systemd scope 안에서 실행**: QEMU 프로세스를 `qemu.slice` 아래의 `100.scope`라는 systemd 단위 안에서 띄워요. cgroup으로 CPU 가중치(`cpuunits`)나 제한(`cpulimit`)을 걸 수 있는 근거가 이거예요. (12편)
5. **네트워크 연결**: QEMU가 tap 장치(`tap100i0` 형태)를 만들면, Proxmox의 스크립트가 그 tap을 설정에 적힌 브리지(`vmbr0`)에 붙여요. 방화벽이 켜져 있으면 중간에 방화벽용 브리지를 끼워요. (20·22편)
6. **QMP로 마무리**: QEMU가 뜨면 QMP 소켓으로 연결해서 상태를 확인하고 필요한 후속 설정을 해요.

### 5단계: QEMU와 KVM

여기서부터는 [05] KVM과 QEMU, I/O 가상화에서 본 세계예요. QEMU는 `/dev/kvm`을 열어 VM과 vCPU를 만들고, vCPU 스레드마다 `KVM_RUN`을 호출해서 게스트 코드를 실제 CPU에서 실행해요.

## qemu-server는 설정을 어떻게 번역하나

`qm showcmd 100 --pretty`를 실행하면 qemu-server가 만드는 명령줄을 **실행하지 않고 보여 줘요.** Proxmox 원리를 공부할 때 가장 유용한 명령이에요. 출력은 대략 이런 형태예요. (VM 설정과 버전에 따라 달라요. 예를 들어 QEMU 11 이상이면 `-name` 뒤에 `debug-threads=on`이 붙지 않아요.)

```
/usr/bin/kvm \
  -id 100 \
  -name 'web01,debug-threads=on' \
  -chardev 'socket,id=qmp,path=/var/run/qemu-server/100.qmp,server=on,wait=off' \
  -mon 'chardev=qmp,mode=control' \
  -pidfile /var/run/qemu-server/100.pid \
  -daemonize \
  -smp '4,sockets=1,cores=4,maxcpus=4' \
  -cpu 'x86-64-v2-AES,enforce,...' \
  -m 4096 \
  -device 'virtio-scsi-pci,id=virtioscsi0,...' \
  -drive 'file=/dev/pve/vm-100-disk-0,if=none,id=drive-scsi0,...' \
  -device 'scsi-hd,bus=virtioscsi0.0,...,drive=drive-scsi0,id=scsi0,...' \
  -netdev 'type=tap,id=net0,ifname=tap100i0,script=.../pve-bridge,...' \
  -device 'virtio-net-pci,mac=BC:24:11:..,netdev=net0,...' \
  -machine 'type=...'
  ...
```

설정 파일의 키와 명령줄을 나란히 놓으면 번역 규칙이 보여요.

| `100.conf`의 키 | 만들어지는 QEMU 옵션 | 무엇이 일어나나 |
|---|---|---|
| `cores: 4`, `sockets: 1` | `-smp 4,sockets=1,cores=4,...` | vCPU 스레드 4개, 게스트가 보는 CPU 토폴로지 (12편) |
| `cpu: x86-64-v2-AES` | `-cpu x86-64-v2-AES,enforce,...` | 게스트에 보여줄 CPUID 결정 (12편) |
| `memory: 4096` | `-m 4096` | 게스트 RAM 크기 |
| `scsihw: virtio-scsi-pci` | `-device virtio-scsi-pci,...` | 디스크 컨트롤러 장치 모델 (07·18편) |
| `scsi0: local-lvm:vm-100-disk-0,...` | `-drive file=/dev/pve/...` + `-device scsi-hd,...` | 스토리지 플러그인이 경로를 풀어 준 뒤 백엔드(drive)와 프론트엔드(device)를 따로 만듦 |
| `net0: virtio=BC:24:11:..,bridge=vmbr0` | `-netdev tap,...` + `-device virtio-net-pci,...` | tap 장치와 virtio NIC. 브리지 이름은 시작 스크립트로 전달 (20편) |
| `ostype: win11` | `-cpu ...,hv_relaxed,hv_vapic,...` 등 | Windows용 Hyper-V enlightenment 자동 추가 (13편) |

몇 가지 눈여겨볼 점이 있어요.

- **`-chardev socket,...100.qmp` + `-mon mode=control`**: QMP(QEMU Machine Protocol) 소켓이에요. Proxmox는 실행 중인 VM을 **이 소켓으로 제어**해요. 정지, 일시정지, 디스크 핫플러그, 마이그레이션, 백업이 전부 QMP 명령이에요. (08편)
- **`-name ...,debug-threads=on`**: 스레드에 "CPU 0/KVM" 같은 이름을 붙이는 옵션이에요. QEMU 11부터는 스레드 이름이 항상 켜지고 이 옵션은 deprecated라서, 최신 qemu-server는 QEMU 버전에 따라 `-name <이름>`만 붙여요. (08편)
- **`-daemonize`와 `-pidfile`**: QEMU는 백그라운드로 떠나고, PID 파일로 Proxmox가 프로세스를 추적해요.
- **`-drive`와 `-device`가 짝으로 나옴**: QEMU는 "데이터를 어디에 저장하나(백엔드)"와 "게스트에게 어떤 장치로 보이나(프론트엔드)"를 분리해요. 이 분리가 있어서 같은 LVM 볼륨을 IDE로도, virtio-scsi로도 보여 줄 수 있어요.
- **`enforce`**: 요청한 CPU 기능을 호스트가 못 주면 조용히 빼지 말고 **시작을 실패시키라**는 뜻이에요. `host`가 아닌 CPU 타입에 qemu-server가 자동으로 붙여요. 12편에서 왜 이게 중요한지 봐요.

## libvirt를 쓰지 않는다는 선택

리눅스 가상화 세계에서 QEMU를 관리하는 표준 계층은 **libvirt**예요. virt-manager, OpenStack Nova, oVirt가 libvirt를 거쳐 QEMU를 다뤄요. Proxmox는 libvirt를 쓰지 않고 **자체 Perl 코드가 QEMU 명령줄과 QMP를 직접** 다뤄요.

| 기준 | libvirt 기반 (virt-manager, OpenStack 등) | Proxmox (qemu-server) |
|---|---|---|
| VM 정의 | XML 도메인 정의 | 한 줄에 키 하나인 텍스트 설정 (`VMID.conf`) |
| QEMU와의 거리 | 추상화 계층 하나를 더 거침 | QEMU 옵션으로 바로 번역 |
| 다른 하이퍼바이저 지원 | Xen, LXC 등 여러 드라이버 | KVM/QEMU와 LXC만 |
| 새 QEMU 기능 반영 | libvirt가 지원해야 쓸 수 있음 | Proxmox가 직접 붙이면 바로 사용 |
| 클러스터 상태 | libvirt 밖의 상위 도구가 맡음 | `/etc/pve`와 corosync에 통합 |

얻는 것은 **단순함과 직접성**이에요. 설정 파일은 사람이 읽기 쉽고, `qm showcmd`로 최종 명령을 그대로 볼 수 있어요. Proxmox 전용 QEMU 패치(백업 등)도 바로 연결할 수 있어요.

잃는 것은 **생태계 호환성**이에요. libvirt를 기대하는 도구(virsh, virt-manager)는 Proxmox VM을 관리하지 못해요. 그 대신 Proxmox는 자체 REST API를 외부 연동의 창구로 삼아요.

> 💡 이 선택 덕분에 Proxmox는 **KVM/QEMU 원리를 공부하기에 좋은 교재**예요. 설정 한 줄이 QEMU 옵션 어디로 가는지 숨기지 않으니까요. 이 시리즈의 "Proxmox에서는" 섹션이 늘 `qm showcmd`로 돌아오는 이유예요.

## VM과 컨테이너가 같은 체계로 관리되는 방식

Proxmox는 VM(qemu-server)과 컨테이너(pve-container)를 함께 다뤄요. 둘은 실행 방식이 완전히 달라요. VM은 QEMU 프로세스이고, 컨테이너는 호스트 커널을 공유하는 LXC 프로세스 트리예요. 그래도 관리 방식은 같아요.

| | VM | 컨테이너 |
|---|---|---|
| CLI | `qm` | `pct` |
| 설정 위치 | `/etc/pve/qemu-server/VMID.conf` | `/etc/pve/lxc/CTID.conf` |
| API 경로 | `/nodes/<노드>/qemu/<VMID>` | `/nodes/<노드>/lxc/<CTID>` |
| 실행 실체 | QEMU 프로세스 (+ KVM) | LXC 컨테이너 (커널 공유) |

ID 공간도 클러스터 전체에서 하나라서, VM 100과 컨테이너 100이 동시에 있을 수 없어요. 스토리지, 백업, 방화벽, HA는 두 종류에 똑같이 적용돼요.

## 대가: 이 구조가 주는 것과 가져가는 것

| 얻는 것 | 잃는 것 |
|---|---|
| 하이퍼바이저는 검증된 리눅스 KVM. Proxmox가 하이퍼바이저 버그를 새로 만들 일이 적음 | 호스트가 범용 리눅스라서 ESXi 같은 전용 하이퍼바이저보다 호스트 OS가 큼 (관리할 패키지, 업데이트가 많음) |
| Debian 생태계와 도구를 그대로 사용 | 호스트에 아무 패키지나 깔면 Proxmox 패키지와 충돌할 수 있음 |
| 설정이 텍스트 파일, 최종 명령을 볼 수 있음 | libvirt 기반 도구와 호환되지 않음 |
| 모든 상태가 `/etc/pve` 한 곳 | `/etc/pve`가 읽기 전용이 되면(quorum 상실) 설정 변경이 막힘 (28·29편) |

## Proxmox에서는

이 글 자체가 "Proxmox에서는"이에요. 대신 각 층을 확인할 수 있는 위치를 정리할게요.

| 층 | 확인할 곳 |
|---|---|
| Debian 버전 | `/etc/debian_version`, `/etc/os-release` |
| Proxmox 패키지 버전 | `pveversion -v` |
| 커널 | `uname -r` (버전 뒤에 `-pve`가 붙어요) |
| 데몬 | `systemctl status pveproxy pvedaemon pvestatd pve-cluster` |
| 설정 저장소 | `/etc/pve` (`mount`로 보면 FUSE 파일시스템) |
| QEMU 명령 번역 | `qm showcmd <VMID> --pretty` |
| 실행 중인 VM | `systemctl status <VMID>.scope`, `/var/run/qemu-server/` |
| 코드 | `/usr/share/perl5/PVE/QemuServer.pm` 등 |

## 직접 확인해 보기

```bash
# 1) 이 Proxmox는 어떤 Debian과 커널 위에 있나?
cat /etc/debian_version
uname -r
pveversion -v | head -20
#   → uname -r 끝에 "-pve"가 붙어 있으면 Proxmox 커널이에요.
#   → pveversion -v에서 proxmox-ve, pve-manager, qemu-server, pve-qemu-kvm 같은
#     패키지 이름을 찾아보세요. 이 글의 층 구조가 패키지 이름 그대로예요.

# 2) KVM 모듈이 올라와 있나?
lsmod | grep kvm
ls -l /dev/kvm
#   → kvm과 kvm_intel(또는 kvm_amd)이 보여야 해요. 하이퍼바이저의 실체예요.

# 3) 데몬은 누구 권한으로, 어디서 듣고 있나?
ps -o user,pid,cmd -C pveproxy -C pvedaemon
ss -tlnp | grep -E 'pveproxy|pvedaemon'
#   → pveproxy는 www-data, pvedaemon은 root로 도는지 보세요.
#   → pveproxy는 모든 주소의 8006번에서, pvedaemon은 127.0.0.1에서만 듣는지 보세요.
#     이게 위에서 본 권한 분리예요.

# 4) /etc/pve는 진짜 디스크가 아니다
mount | grep /etc/pve
#   → 파일시스템 종류가 fuse로 나와요. pmxcfs가 만든 가상 파일시스템이에요.

# 5) 설정이 명령줄로 어떻게 번역되나 (VM 100이 있다고 가정)
cat /etc/pve/qemu-server/100.conf
qm showcmd 100 --pretty
#   → 설정 파일의 cores, memory, scsi0, net0이 명령줄의 어느 옵션이 됐는지 짝지어 보세요.
#   → ostype을 win11로 바꾼 뒤 다시 showcmd를 실행하면 -cpu 뒤에 hv_ 옵션이 생겨요.

# 6) 실행 중인 VM은 그냥 프로세스다
cat /var/run/qemu-server/100.pid
systemctl status 100.scope
ps -T -p "$(cat /var/run/qemu-server/100.pid)" | head
#   → 스레드 이름에 "CPU 0/KVM", "CPU 1/KVM" 같은 vCPU 스레드가 보여요. (12편)

# 7) 웹 UI와 같은 API를 CLI에서 부르기
pvesh get /nodes/$(hostname)/qemu/100/status/current
#   → 웹 UI의 Summary 화면이 이 API를 부르고 있어요.
```

## 정리

- Proxmox VE는 **Debian + Proxmox 커널(KVM) + 관리 데몬 + Perl 관리 계층**이에요. 하이퍼바이저는 리눅스의 KVM이에요.
- 웹 UI, `pvesh`, 외부 도구는 모두 **같은 REST API**를 써요. pveproxy(`www-data`, 8006)가 받고, root 권한이 필요한 일은 루프백의 pvedaemon이 해요. 이건 **권한 분리** 설계예요.
- VM 시작은 **qemu-server가 `VMID.conf`를 QEMU 명령줄로 번역**하는 일이에요. `qm showcmd`로 그 결과를 볼 수 있어요.
- Proxmox는 libvirt를 쓰지 않아요. 단순하고 직접적인 대신 libvirt 도구와는 호환되지 않아요.
- 설정의 진실의 원천은 `/etc/pve`(pmxcfs) 한 곳이에요.

## 더 읽을거리

- Proxmox VE Administration Guide (pve.proxmox.com/pve-docs): "Proxmox VE Services", "QEMU/KVM Virtual Machines", "Proxmox Cluster File System (pmxcfs)" 장
- Proxmox VE API 문서와 `pvesh` 매뉴얼 (pve.proxmox.com/pve-docs/api-viewer)
- Proxmox 소스 저장소: git.proxmox.com 의 `qemu-server`, `pve-manager`, `pve-cluster`
- QEMU 문서: "QEMU Machine Protocol (QMP)", "Invocation" (qemu.org/docs)

## 관련 글

- 선수 지식: [B17] systemd, cgroup, 스케줄러 기초 / [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [02] 하이퍼바이저 Type 1 vs Type 2, 진짜 기준은?
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [08] QEMU 프로세스 속을 열어 보면
- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
