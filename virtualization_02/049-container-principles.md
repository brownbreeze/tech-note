# 049. 컨테이너는 가벼운 VM이 아니다

> 분류: 가상화 · 본편 24 · 원문(티스토리): https://nyam-dh.tistory.com/95

> **한 줄 요약**: 리눅스 커널 안에 "컨테이너"라는 객체는 없어요. 컨테이너는 **평범한 프로세스**에 세 가지를 씌운 거예요. **namespace**로 보이는 세상을 좁히고, **cgroup**으로 쓸 수 있는 양을 제한하고, **capability·seccomp·AppArmor**로 할 수 있는 일을 줄여요. 커널은 호스트 것을 그대로 쓰기 때문에 빠르고 가볍지만, 격리의 경계가 **하드웨어(VM)가 아니라 커널의 시스템 콜 인터페이스 전체**가 돼요.

## 이 글에서 답할 질문

- 컨테이너 안의 `ps`에는 왜 프로세스가 몇 개만 보이고, PID 1이 따로 있을까요?
- CPU·메모리 제한은 커널의 어떤 장치로 걸릴까요? cgroup v2는 v1과 무엇이 다를까요?
- "커널을 공유한다"는 건 구체적으로 무엇을 할 수 없고, 무엇이 위험하다는 뜻일까요?
- VM과 컨테이너의 격리는 **어떤 기준으로** 비교해야 할까요?

## 💡 비유로 먼저 잡기

VM과 컨테이너를 집에 비유해 볼게요.

- **VM은 단독 주택**이에요. 땅(하드웨어)은 하이퍼바이저가 나눠 주지만, 집마다 **기초 공사부터 수도·전기 설비(커널)까지** 따로 있어요. 옆집 배관이 터져도 우리 집은 멀쩡해요.
- **컨테이너는 아파트 한 세대**예요. 세대마다 현관문, 벽, 문패(namespace)가 있고, 관리비 계량기(cgroup)로 물과 전기 사용량이 제한돼요. 하지만 **건물의 기초와 배관(커널)은 모두가 함께** 써요.

아파트는 짓기 빠르고 땅도 덜 써요. 대신 공용 배관에 문제가 생기면 모든 세대가 영향을 받아요. 비유가 깨지는 곳도 있어요. 실제 아파트 벽은 물리적인 벽이지만, 컨테이너의 "벽"은 커널이 **프로세스마다 다른 표를 보여 주는 것**일 뿐이에요. 벽이 있는 게 아니라 **옆집이 안 보이게 해 둔** 거예요.

## 문제: VM은 왜 무거운가

`[05] KVM과 QEMU, I/O 가상화`에서 본 VM은 **기계 한 대 전체**를 흉내 내요. 그래서 VM마다 이런 비용이 있어요.

- **게스트 커널이 하나씩** 돌아요. 커널 자체가 쓰는 메모리, 페이지 캐시, 커널 스레드가 VM 수만큼 중복돼요.
- **부팅**이 필요해요. 펌웨어 → 부트로더 → 커널 → init. 수 초에서 수십 초가 걸려요.
- **I/O가 두 번** 처리돼요. 게스트 커널의 파일시스템·네트워크 스택을 거친 뒤, 호스트에서 다시 처리돼요.

리눅스 서버 위에 **리눅스 서비스**를 여러 개 띄우는 게 목적이라면, 커널을 여러 벌 돌릴 필요가 있을까요? 필요한 건 "서로 안 보이고, 자원을 나눠 쓰고, 서로를 망가뜨리지 못하는" 프로세스 묶음이에요. 이 생각의 계보가 컨테이너예요.

| 시기 | 기술 | 의미 |
|---|---|---|
| 1979~1982 | `chroot` (Unix V7, BSD) | 프로세스가 보는 **루트 디렉터리**만 바꿈. 격리라기보다 파일시스템 시야 제한 |
| 2000 | FreeBSD jail | 파일시스템 + 프로세스 + 네트워크를 묶은 최초의 본격 OS 수준 격리 |
| 2004~2005 | Solaris Zones, OpenVZ | 상용/패치 커널 기반 컨테이너. Proxmox도 초기엔 OpenVZ를 썼어요 |
| 2002~2013 | 리눅스 namespace (mount부터 user까지 차례로) | 메인라인 커널에 격리 기능이 조각조각 들어옴 |
| 2008 | cgroup (리눅스 2.6.24), LXC | 자원 제한이 메인라인에 들어오고, 이를 묶어 쓰는 사용자 공간 도구 LXC가 등장 |
| 2015 | Proxmox VE 4.0 | OpenVZ를 버리고 **메인라인 커널 기능 기반 LXC**로 전환 |
| 2016 | cgroup v2 (리눅스 4.5에서 안정화) | 계층 구조를 하나로 통합한 새 cgroup |

리눅스의 특징은 **"컨테이너" 기능을 하나로 넣지 않고 부품으로 넣었다**는 거예요. namespace 하나하나, cgroup 컨트롤러 하나하나가 독립 기능이고, LXC·Docker·systemd-nspawn 같은 도구가 이 부품을 조립해요. 그래서 "컨테이너"의 정의가 도구마다 조금씩 달라요.

## 원리 1: 컨테이너 = 프로세스 + 세 겹의 제약

![컨테이너의 해부: 프로세스에 씌운 세 겹](assets/24-container-principles/container-anatomy.png)

| 질문 | 커널 장치 | 비유 |
|---|---|---|
| **무엇이 보이나?** | namespace | 세대별 문패와 벽 (옆집이 안 보임) |
| **얼마나 쓸 수 있나?** | cgroup | 세대별 계량기와 차단기 |
| **무엇을 할 수 있나?** | capability, seccomp, LSM(AppArmor) | 관리 규약 (배관 공사는 관리실만) |

> 📌 **LSM(Linux Security Module)**: 커널 곳곳(파일 열기, 마운트 등)에 걸린 "검사 지점"에 보안 정책을 끼워 넣는 커널 틀이에요. AppArmor, SELinux가 LSM 구현이에요. 일반 권한(UID, 파일 모드)을 통과해도 LSM 정책이 막으면 안 돼요.

세 가지는 서로 독립이에요. namespace만 있으면 안 보일 뿐 자원을 무한정 쓸 수 있고, cgroup만 있으면 자원은 제한되지만 옆 프로세스가 다 보여요. 셋을 겹쳐야 우리가 아는 컨테이너가 돼요.

## 원리 2: namespace, 커널 자원의 "보이는 범위"를 나누기

### 기본 아이디어

커널에는 전역 자원 표가 여러 개 있어요. 프로세스 번호 표, 마운트 표, 네트워크 인터페이스 표, 호스트 이름 같은 것들이요. namespace는 이 표를 **여러 벌** 만들고, 프로세스마다 **어느 벌을 보는지** 붙여 두는 장치예요.

프로세스가 시스템 콜로 "프로세스 목록 줘", "eth0 주소 줘"라고 하면, 커널은 **그 프로세스가 속한 namespace의 표**에서 답해요. 같은 커널, 같은 시스템 콜인데 답이 달라져요.

### 종류

| namespace | 나누는 것 | 컨테이너 안에서 보이는 효과 |
|---|---|---|
| **mount** (mnt) | 마운트 표 | 자기만의 루트 파일시스템(`/`). 호스트의 다른 마운트가 안 보임 |
| **UTS** | 호스트 이름, 도메인 이름 | `hostname`이 컨테이너 이름 |
| **IPC** | System V IPC, POSIX 메시지 큐 | 공유 메모리 세그먼트가 분리됨 |
| **PID** | 프로세스 번호 | 컨테이너 init이 **PID 1**. 바깥 프로세스는 안 보임 |
| **network** (net) | 인터페이스, 라우팅 표, 방화벽, 소켓 | 자기 `eth0`, 자기 `lo`, 자기 포트 공간 |
| **user** | UID/GID 번호 | 안의 root가 밖에선 일반 사용자일 수 있음 (`[25] privileged vs unprivileged LXC`) |
| **cgroup** | cgroup 계층의 루트 위치 | `/sys/fs/cgroup`에서 자기 cgroup이 최상위로 보임 |
| **time** | 일부 시계(부팅 후 시간 등)의 오프셋 | 최근 커널에 추가. LXC 기본 구성의 핵심은 아님 |

시스템 콜은 세 개가 핵심이에요.

- `clone()`에 `CLONE_NEWPID`, `CLONE_NEWNET` 같은 플래그를 주면 **새 namespace 안에서 자식 프로세스**가 태어나요.
- `unshare()`는 **지금 프로세스**를 새 namespace로 옮겨요.
- `setns()`는 **이미 있는 namespace에 들어가요.** `pct enter`나 `nsenter`가 이걸로 컨테이너 안에 들어가요.

namespace는 `/proc/<PID>/ns/` 아래 파일로 보여요. 두 프로세스의 같은 종류 파일이 **같은 inode 번호**를 가리키면 같은 namespace에 있는 거예요.

### PID namespace를 따라가 보기

컨테이너를 시작하면 LXC가 `clone(CLONE_NEWPID | …)`로 첫 프로세스를 만들어요. 이 프로세스는 두 개의 PID를 가져요.

- **새 PID namespace 안에서는 1번**이에요. 컨테이너의 init(systemd 등)이 돼요.
- **호스트 PID namespace에서는 평범한 번호**(예: 23817)예요. 호스트의 `ps`에도 보여요.

PID namespace는 **중첩 구조**예요. 부모 namespace는 자식 namespace의 프로세스를 볼 수 있지만, 자식은 부모 쪽을 못 봐요. 그래서 호스트에서는 모든 컨테이너 프로세스가 다 보이고, 컨테이너 안에서는 자기 것만 보여요. `/proc/<PID>/status`의 `NSpid` 줄에 각 계층에서의 번호가 나란히 적혀 있어요.

PID 1이라는 자리에는 의미가 있어요. 리눅스에서 PID 1은 세 가지가 특별해요.

- **고아를 거둬요(reap).** 부모가 먼저 죽은 프로세스는 PID 1의 자식으로 옮겨져요. 프로세스가 끝나면 부모가 `wait()`로 종료 상태를 읽어 줘야 커널 표에서 사라지는데, 이걸 안 해 주면 좀비(zombie)가 쌓여요. PID 1이 이 뒤처리 담당이에요.
- **시그널을 덜 받아요.** 보통 프로세스는 `SIGTERM`에 핸들러가 없으면 기본 동작으로 죽어요. PID 1은 커널이 보호해서, 핸들러를 직접 등록하지 않은 시그널은 **무시**돼요(같은 namespace 안에서 보낸 `SIGKILL`도 마찬가지). 그래서 컨테이너 안에서 `kill 1`을 해도 아무 일이 없을 수 있어요.
- **PID 1이 죽으면 그 namespace의 모든 프로세스가 정리**돼요. 컨테이너를 멈춘다는 건 결국 그 namespace의 PID 1을 끝내는 거예요.

### network namespace와 veth

새 network namespace는 처음엔 `lo`만 있는 빈 네트워크 스택이에요. 밖과 통하려면 선을 꽂아야 해요. 여기서 **veth 쌍**을 써요. veth는 한쪽에 들어간 프레임이 다른 쪽으로 나오는 가상 케이블이에요.

```
[컨테이너 netns]  eth0 ═══veth═══ veth101i0  [호스트 netns] ── vmbr0 ── 물리 NIC
```

![network namespace 두 개를 잇는 veth 쌍](assets/24-container-principles/netns-veth.png)

Proxmox는 CT 101의 `net0`에 대해 호스트 쪽 끝을 `veth101i0`으로 만들어 vmbr0(또는 방화벽이 켜져 있으면 fwbr)에 꽂고, 다른 끝을 컨테이너 namespace로 옮겨 `eth0`으로 이름 붙여요. VM의 tap(`[20] Linux bridge와 tap`)과 자리는 같지만, **반대편에 QEMU가 아니라 커널의 다른 network namespace**가 있다는 점이 달라요. 프레임이 사용자 공간을 거치지 않아서 경로가 짧아요.

### mount namespace와 루트 파일시스템

LXC는 새 mount namespace를 만든 뒤 컨테이너의 rootfs(Proxmox에서는 `rootfs:`로 지정한 볼륨)를 마운트하고, `pivot_root()`로 그걸 `/`로 바꿔요. 이전 루트는 떼어내요.

`chroot`와의 차이는 **"시야만 바꾸느냐, 마운트 자체를 바꾸느냐"** 예요.

- `chroot`는 그 프로세스가 경로를 해석할 때 **출발점(루트 디렉터리)만** 바꿔요. 호스트의 원래 `/`는 마운트 표에 그대로 있어요. 그래서 root 권한이 있으면 열어 둔 디렉터리 fd나 `chroot`를 한 번 더 하는 고전적인 수법으로 원래 `/`로 빠져나갈 수 있어요.
- `pivot_root`는 mount namespace 안에서 **새 rootfs를 진짜 루트 마운트로 올리고, 옛 루트를 다른 자리로 옮긴 뒤 떼어(umount) 버려요.** 그 namespace의 마운트 표에서 호스트 `/`가 아예 없어지니, 돌아갈 길 자체가 사라져요. 그 위에 `/proc`, `/sys`, `/dev`를 컨테이너용으로 다시 마운트해요.

## 원리 3: cgroup v2, "얼마나"를 제한하기

### 구조

cgroup(control group)은 **프로세스를 계층적인 그룹으로 묶고, 그룹마다 자원 사용량을 재고 제한**하는 장치예요. 인터페이스는 파일시스템이에요. `/sys/fs/cgroup` 아래 디렉터리 하나가 그룹 하나고, 그 안의 파일에 값을 쓰면 제한이 걸려요.

![cgroup v2 계층과 Proxmox 설정의 대응](assets/24-container-principles/cgroup-v2-tree.png)

### v1과 v2의 차이: 계층이 하나로

cgroup v1은 **컨트롤러마다 따로 계층**이 있었어요. CPU 계층, 메모리 계층, blkio 계층이 각자 트리를 이루고, 한 프로세스가 트리마다 다른 위치에 있을 수 있었어요. 유연해 보이지만 문제가 컸어요.

- 메모리와 I/O는 서로 얽혀 있어요. 예를 들어 컨테이너 A가 파일에 1GB를 쓰면, 데이터는 먼저 메모리(페이지 캐시)에 쌓이고 **나중에 커널 스레드가 디스크로 내려 써요(writeback).** 이 디스크 쓰기는 A가 아니라 커널 스레드가 하는 거라, v1에서는 "이 I/O가 A 몫"이라고 알기 어려웠어요. 메모리 트리와 blkio 트리가 따로라 "A의 메모리 그룹 = A의 I/O 그룹"으로 짝지을 수도 없었고요. 그래서 A가 쓴 데이터의 writeback이 A의 I/O 제한을 피해 가곤 했어요. v2는 계층이 하나라 페이지가 속한 메모리 그룹이 곧 I/O 그룹이 되어, writeback도 A의 몫으로 계산해요.
- 트리마다 규칙이 조금씩 달라서 도구가 복잡해졌어요.

cgroup v2는 **단일 계층(unified hierarchy)** 이에요. 프로세스는 트리에서 딱 한 위치에 있고, 그 위치에서 켠 컨트롤러들이 함께 적용돼요. 그 밖의 규칙도 정리됐어요.

- **프로세스는 잎(leaf) 노드에만** 둬요. 자식 그룹이 있는 그룹에는 직접 프로세스를 두지 않는 게 원칙이에요(no internal processes).
- 부모가 `cgroup.subtree_control`에 켠 컨트롤러만 자식이 쓸 수 있어요. 제한은 위에서 아래로 내려가며 **자식은 부모의 제한을 넘을 수 없어요.**
- **위임(delegation)** 이 공식 개념이 됐어요. 하위 트리의 소유권을 넘겨, 컨테이너 안의 systemd가 자기 하위 그룹을 직접 관리할 수 있어요.

Proxmox VE 7.0부터 호스트가 기본으로 **순수 cgroup v2**로 부팅해요. 그래서 컨테이너 안 배포판도 cgroup v2를 이해해야 해요. cgroup v2 환경에서 컨테이너 안 systemd가 제대로 동작하려면 **systemd 231 이상**이어야 해요. 아주 오래된 배포판 템플릿에서 문제가 생기는 이유가 이거예요.

### 주요 컨트롤러와 파일

| 컨트롤러 | 파일 | 의미 |
|---|---|---|
| cpu | `cpu.max` | `할당량 주기` 형식. 예: `50000 100000` = 100ms마다 50ms까지 = CPU 0.5개 분량. `max`면 무제한 |
| cpu | `cpu.weight` | 경쟁할 때의 상대적 비중. 기본 100 |
| cpuset | `cpuset.cpus` | 쓸 수 있는 CPU 번호 목록 |
| memory | `memory.max` | 넘으면 회수(reclaim)를 시도하고, 안 되면 그룹 안에서 **OOM kill** |
| memory | `memory.high` | 넘으면 강하게 회수하며 느려지게 함 (죽이지는 않음) |
| memory | `memory.swap.max` | 스왑 사용 상한 |
| io | `io.max`, `io.weight` | 장치별 대역폭/IOPS 상한, 상대 비중 |
| pids | `pids.max` | 만들 수 있는 프로세스·스레드 수. 포크 폭탄 방지 |

`cpu.max`가 "코어 수"가 아니라 **시간 할당량**이라는 점이 중요해요. `cpulimit: 0.5`인 컨테이너는 CPU를 반 개만 쓰는 게 아니라, 여러 코어를 잠깐씩 쓰다가 100ms 주기 안의 할당량을 다 쓰면 다음 주기까지 **멈춰요(throttling).** 지연에 민감한 서비스가 cpulimit 때문에 간헐적으로 느려지는 이유예요. `cpu.stat`의 `nr_throttled`, `throttled_usec`에서 확인할 수 있어요.

### Proxmox 설정과의 대응

| `/etc/pve/lxc/<CTID>.conf` | 대응하는 cgroup 장치 | 메모 |
|---|---|---|
| `cores: 2` | cpuset (쓸 CPU 수) | 컨테이너 안에서 보이는 CPU 개수도 이 값이 돼요 |
| `cpulimit: 1.5` | `cpu.max` | 기본 0 = 제한 없음 |
| `cpuunits: 100` | `cpu.weight` | cgroup v2 기준 기본 100 |
| `memory: 2048` | `memory.max` | MB 단위 |
| `swap: 512` | 스왑 상한 | 기본 512 MB |

정확한 값은 직접 확인해 보는 게 좋아요. 아래 "직접 확인해 보기"에서 파일을 열어 봐요.

### lxcfs: `/proc`가 거짓말을 하지 않게

cgroup으로 메모리를 2GB로 제한해도, 컨테이너 안에서 `free`를 치면 원래는 **호스트 전체 메모리**가 보여요. `/proc/meminfo`는 namespace로 나뉘는 정보가 아니기 때문이에요. 이러면 메모리 크기를 보고 캐시 크기를 정하는 프로그램(JVM, 데이터베이스)이 잘못 판단해요.

Proxmox는 **lxcfs**로 이 문제를 풀어요. lxcfs는 FUSE(Filesystem in Userspace, 파일 읽기 요청을 커널이 사용자 공간 프로그램에 넘겨 대신 답하게 하는 장치) 파일시스템으로, 컨테이너의 `/proc/meminfo`, `/proc/cpuinfo`, `/proc/uptime` 같은 파일 위에 덮어 마운트돼서 **그 컨테이너의 cgroup 값으로 계산한 내용**을 보여 줘요. 커널을 속이는 게 아니라, 사용자 공간 파일시스템이 대신 답해 주는 방식이에요.

## 원리 4: "커널을 공유한다"의 정확한 의미

![VM과 컨테이너: 격리 경계가 어디에 있나](assets/24-container-principles/vm-vs-container.png)

### 할 수 없는 것

| 제약 | 이유 |
|---|---|
| 다른 OS(Windows, BSD) 실행 | 시스템 콜을 받는 건 호스트 리눅스 커널이에요 |
| 다른 커널 버전 사용 | `uname -r`이 호스트와 같아요. 컨테이너 배포판이 기대하는 커널 기능이 없으면 그냥 없어요 |
| 커널 모듈 로드 | 모듈은 커널 전체에 적용돼요. 컨테이너 하나가 정할 수 없어요 |
| 커널 전역 sysctl 변경 | `net.*`처럼 namespace로 나뉜 것만 컨테이너별로 바꿀 수 있어요 |
| 라이브 마이그레이션 (Proxmox) | 프로세스 상태가 호스트 커널 객체에 흩어져 있어서, VM처럼 메모리 통째로 옮기기 어려워요. Proxmox CT 마이그레이션은 재시작 방식이에요 |

### 무엇이 위험한가: 공격 표면의 차이

격리를 비교하는 기준은 **"게스트가 바깥과 대화할 수 있는 창구가 얼마나 넓은가"** 예요.

- **VM**: 게스트가 호스트에 영향을 주는 길은 **VM exit**(`[04] VT-x와 메모리 가상화`)와 **가상 장치**(QEMU의 장치 모델, virtio 백엔드)뿐이에요. 게스트 커널이 완전히 뚫려도, 공격자는 다시 하이퍼바이저의 좁은 인터페이스를 뚫어야 해요.
- **컨테이너**: 컨테이너 프로세스는 **호스트 커널에 직접 시스템 콜**을 해요. 리눅스 시스템 콜은 수백 개이고, 그 뒤에 파일시스템, 네트워크, 메모리 관리 등 커널 전체가 있어요. **커널 버그 하나가 곧 탈출구**가 될 수 있어요.

그래서 컨테이너에는 세 번째 겹, **"무엇을 할 수 있나"** 제약이 꼭 필요해요.

- **capability**: root의 권한을 40여 개 조각으로 나눈 것이에요. 컨테이너 root에게서 `CAP_SYS_MODULE`(모듈 로드), `CAP_SYS_TIME`(시계 변경) 같은 위험한 조각을 빼요.
- **seccomp**: 프로세스가 호출할 수 있는 시스템 콜을 필터링해요. 컨테이너에 필요 없는 위험한 시스템 콜을 아예 막아요.
- **LSM(AppArmor)**: 경로·동작 단위로 접근을 막는 강제 접근 제어예요. 예를 들어 `/proc/sys`나 `/sys`의 민감한 곳에 쓰지 못하게 해요.

이 셋과 user namespace가 어떻게 조합되는지, 그리고 privileged/unprivileged가 어디서 갈리는지는 `[25] privileged vs unprivileged LXC`에서 다뤄요.

### 대가 정리

| 축 | VM (KVM) | 컨테이너 (LXC) |
|---|---|---|
| 격리 경계 | 하드웨어 가상화 + 좁은 하이퍼바이저 인터페이스 | 커널의 시스템 콜 인터페이스 전체 (+ capability/seccomp/LSM로 좁힘) |
| 커널 | VM마다 따로 | 호스트 것 공유 |
| 시작 시간 | 부팅 (수 초~수십 초) | 프로세스 시작 (보통 수 초 이내) |
| 메모리 오버헤드 | 게스트 커널, 페이지 캐시 중복 | 거의 없음. 페이지 캐시도 호스트 하나 |
| I/O 경로 | 게스트 커널 → 가상 장치 → 호스트 | 호스트 커널이 직접 |
| 자원 제한 | vCPU 수, 할당 메모리 (게스트는 자기 전체로 인식) | cgroup (탄력적, 남는 건 남이 씀) |
| 운영체제 | 아무 OS | 리눅스, 호스트 커널 기준 |
| 라이브 마이그레이션 | 됨 | Proxmox에선 재시작 방식 |
| 커널 버그의 영향 | 그 VM만 | 호스트와 모든 컨테이너 |

어느 쪽이 "더 좋다"가 아니라, **경계를 어디에 둘지 고르는 문제**예요. 서로 믿는 내부 서비스를 촘촘히 올릴 땐 컨테이너가, 서로 모르는 사용자나 다른 OS를 다룰 땐 VM이 맞아요. 공식 문서도 최대 격리나 라이브 마이그레이션이 필요하면 Proxmox VM 안에서 컨테이너를 돌리는 방법을 권해요.

## Proxmox에서는

| 무엇 | 어디서 |
|---|---|
| CT 설정 파일 | `/etc/pve/lxc/<CTID>.conf` |
| CT 관리 CLI | `pct` (`pct create`, `pct start`, `pct enter`, `pct config`, `pct exec`) |
| 실제 컨테이너 런타임 | LXC. `pct start`는 내부적으로 LXC로 컨테이너를 시작해요 |
| CPU·메모리 제한 | Resources 탭 → `cores`, `cpulimit`, `cpuunits`, `memory`, `swap` |
| 네트워크 | Network 탭 → `net0: name=eth0,bridge=vmbr0,...` → 호스트 쪽 `veth<CTID>i0` |
| 루트 파일시스템 | `rootfs:` (스토리지의 볼륨이 mount namespace의 `/`가 됨) |

설정 파일 예시는 이런 형태예요.

```
arch: amd64
cores: 2
memory: 2048
swap: 512
hostname: web01
net0: name=eth0,bridge=vmbr0,ip=dhcp,type=veth
ostype: debian
rootfs: local-lvm:vm-101-disk-0,size=8G
unprivileged: 1
```

`unprivileged: 1`이 무엇을 바꾸는지가 다음 글의 주제예요.

## 직접 확인해 보기

CT 101이 실행 중이라고 할게요.

```bash
# 1) 컨테이너 init의 호스트 PID 찾기
lxc-info -n 101
#   → "State: RUNNING", "PID: <숫자>" 줄을 보세요. 이 PID가 컨테이너 안의 PID 1이에요.
CTPID=$(lxc-info -n 101 -p -H)

# 2) 한 프로세스, 두 개의 PID
grep NSpid /proc/$CTPID/status
#   → "NSpid: <호스트 PID>  1" 처럼 두 숫자가 나와요. 오른쪽이 컨테이너 안에서의 번호예요.

# 3) namespace 비교: 호스트 init vs 컨테이너 init
ls -l /proc/1/ns/ /proc/$CTPID/ns/
#   → 각 줄 끝의 "pid:[4026531836]" 같은 숫자를 비교하세요.
#     mnt, uts, ipc, pid, net(그리고 unprivileged면 user)이 서로 다르면 분리된 거예요.
lsns -p $CTPID
#   → 그 프로세스가 속한 namespace 목록과 각 namespace에 속한 프로세스 수가 보여요.

# 4) 같은 커널
uname -r; pct exec 101 -- uname -r
#   → 두 값이 똑같아요. 컨테이너 배포판이 무엇이든 커널은 호스트 것이에요.

# 5) cgroup 위치와 제한값
cat /proc/$CTPID/cgroup
#   → cgroup v2면 "0::/lxc/101/..." 한 줄만 나와요. 계층이 하나라는 증거예요.
ls /sys/fs/cgroup/lxc/101/
cat /sys/fs/cgroup/lxc/101/memory.max /sys/fs/cgroup/lxc/101/cpu.max
#   → memory.max는 바이트 단위예요. memory: 2048이면 2147483648 근처 값이 보여야 해요.
#     cpu.max는 cpulimit이 0이면 "max 100000" 형태예요.
cat /sys/fs/cgroup/lxc/101/cpu.stat
#   → nr_throttled가 계속 늘면 cpulimit에 걸려 멈추고 있다는 뜻이에요.

# 6) 네트워크: veth 쌍
ip -br link | grep veth101
#   → 호스트 쪽 veth101i0이 보여요. bridge link 로 vmbr0(또는 fwbr)에 붙어 있는지 보세요.
nsenter -t $CTPID -n ip -br addr
#   → 컨테이너 network namespace에 들어가서 본 주소예요. eth0과 lo만 보여요.

# 7) lxcfs가 덮어쓴 /proc
pct exec 101 -- free -m
#   → total이 호스트 메모리가 아니라 memory 설정값(2048MB 근처)으로 보여요.
pct exec 101 -- grep lxcfs /proc/mounts
#   → /proc/meminfo, /proc/cpuinfo 등이 lxcfs로 마운트된 줄이 보여요.
```

**실험 추천: memory.max의 효과.** 테스트용 CT의 `memory`를 256으로 낮추고, 안에서 메모리를 많이 쓰는 프로그램(예: `stress-ng --vm 1 --vm-bytes 400M`)을 돌려 보세요. 호스트의 `dmesg`나 컨테이너 cgroup의 `memory.events` 파일에서 `oom_kill` 카운트가 늘어나는 걸 볼 수 있어요. 호스트 전체가 아니라 **그 cgroup 안에서만** OOM이 일어난다는 게 핵심이에요.

## 정리

- 컨테이너는 커널 객체가 아니라 **프로세스 + namespace(보이는 것) + cgroup(쓰는 양) + capability·seccomp·LSM(할 수 있는 일)** 의 조합이에요.
- namespace는 커널 전역 표를 여러 벌 만들어 프로세스마다 다른 벌을 보여 줘요. PID 1, 자기 `eth0`, 자기 `/`가 이렇게 생겨요.
- cgroup v2는 **단일 계층**으로 CPU 시간(`cpu.max`), 메모리(`memory.max`), I/O, 프로세스 수를 제한해요. Proxmox는 7.0부터 순수 cgroup v2를 써요.
- 커널을 공유하므로 빠르고 가볍지만, 격리 경계가 **시스템 콜 인터페이스 전체**라 VM보다 넓어요. 그래서 세 번째 겹의 보안 장치가 필수예요.

## 더 읽을거리

- Linux man-pages: `namespaces(7)`, `pid_namespaces(7)`, `network_namespaces(7)`, `cgroups(7)`, `clone(2)`, `unshare(2)`, `setns(2)`
- Linux 커널 문서, *Control Group v2* (docs.kernel.org/admin-guide/cgroup-v2.html)
- Proxmox VE Administration Guide, *Proxmox Container Toolkit* 장 (pve.proxmox.com/pve-docs/chapter-pct.html)
- LXC 프로젝트 문서 (linuxcontainers.org)

## 관련 글

- 선수 지식: [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B17] systemd, cgroup, 스케줄러 기초 / [B19] 리눅스 권한 모델: UID, capability, LSM, seccomp
- [01] 가상화란? VM의 조건과 분류 지도
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [25] 컨테이너 안의 root는 진짜 root일까
