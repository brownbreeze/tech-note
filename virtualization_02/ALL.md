# 가상화 02: Proxmox — 스토리지·네트워크·컨테이너·백업·클러스터

- 기간: 2026-12 ~
- 학습 목적: Proxmox VE가 KVM/QEMU·LXC·ZFS·리눅스 브리지·corosync를 어떻게 엮는지, 설정 한 줄이 실제로 무엇을 바꾸는지 이해한다.
- 범위: 022 ~ 060 (39편)
- 순서: 본편 앞에 그 본편이 처음 필요로 하는 기초 지식 글을 끼워 넣었어요. 번호 순서대로 읽거나 들으면 돼요.
- 글 안의 `[05]`, `[B07]` 같은 표기는 티스토리 연재 번호예요. 아래 표의 "연재 번호"로 찾으면 돼요.

| 번호 | 연재 번호 | 구분 | 제목 |
|---|---|---|---|
| [022](022-systemd-cgroup-scheduler.md) | B17 | 기초 지식 | systemd, cgroup, 스케줄러 기초 |
| [023](023-proxmox-architecture.md) | 10 | 본편 | Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지 |
| [024](024-lvm-device-mapper.md) | B21 | 기초 지식 | LVM과 device-mapper: PV, VG, LV, thin pool |
| [025](025-pc-boot-process.md) | B22 | 기초 지식 | PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs |
| [026](026-proxmox-install-first-vm.md) | 11 | 본편 | Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기 |
| [027](027-numa-cpu-topology.md) | B11 | 기초 지식 | NUMA와 CPU 토폴로지 |
| [028](028-side-channel-attacks.md) | B26 | 기초 지식 | 부채널 공격 기초: Spectre, 타이밍, Rowhammer |
| [029](029-vcpu-cpu-type.md) | 12 | 본편 | vCPU와 CPU 타입: host를 고르면 안 되는 순간 |
| [030](030-hash-and-crypto.md) | B20 | 기초 지식 | 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM |
| [031](031-windows-vm.md) | 13 | 본편 | Windows VM 제대로 만들기: UEFI, vTPM, virtio |
| [032](032-block-filesystem-mount-cow.md) | B08 | 기초 지식 | 블록 장치, 파일시스템, 마운트, Copy-on-Write |
| [033](033-guest-agent-balloon-ksm.md) | 14 | 본편 | 게스트와 대화하는 법: Guest Agent, Ballooning, KSM |
| [034](034-cloud-init-template-clone.md) | 15 | 본편 | VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리 |
| [035](035-ssd-thin-provisioning.md) | B24 | 기초 지식 | SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭 |
| [036](036-network-storage-protocols.md) | B25 | 기초 지식 | 네트워크 스토리지 프로토콜: NFS, SMB, iSCSI, NVMe-oF |
| [037](037-proxmox-storage-model.md) | 16 | 본편 | Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID |
| [038](038-raid-and-erasure-coding.md) | B07 | 기초 지식 | RAID와 이레이저 코딩 |
| [039](039-lvm-thin-vs-zfs.md) | 17 | 본편 | LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학 |
| [040](040-disk-io-path.md) | 18 | 본편 | VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부 |
| [041](041-snapshots-internals.md) | 19 | 본편 | 스냅샷은 복사가 아니다 |
| [042](042-linux-packet-filter.md) | B14 | 기초 지식 | 리눅스 패킷 필터: netfilter, iptables, nftables |
| [043](043-linux-bridge-and-tap.md) | 20 | 본편 | vmbr0의 정체: 커널 안의 스위치와 tap 장치 |
| [044](044-vlan-and-bond.md) | 21 | 본편 | VLAN과 bond: 랜선 하나로 여럿, 둘로 하나 |
| [045](045-proxmox-firewall.md) | 22 | 본편 | Proxmox 방화벽은 어디서 패킷을 거를까 |
| [046](046-bgp-basics.md) | B18 | 기초 지식 | BGP 기초: ASN, 피어, 경로 광고 |
| [047](047-sdn-vxlan-evpn.md) | 23 | 본편 | VXLAN과 EVPN, 노드를 넘는 가상 스위치 |
| [048](048-linux-permission-model.md) | B19 | 기초 지식 | 리눅스 권한 모델: UID, capability, LSM, seccomp |
| [049](049-container-principles.md) | 24 | 본편 | 컨테이너는 가벼운 VM이 아니다 |
| [050](050-privileged-vs-unprivileged-lxc.md) | 25 | 본편 | 컨테이너 안의 root는 진짜 root일까 |
| [051](051-vzdump-backup.md) | 26 | 본편 | VM을 끄지 않고 백업하는 원리: vzdump 해부 |
| [052](052-proxmox-backup-server.md) | 27 | 본편 | 매일 풀백업인데 용량은 그대로? PBS의 비밀 |
| [053](053-distributed-systems-basics.md) | B09 | 기초 지식 | 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft |
| [054](054-corosync-quorum.md) | 28 | 본편 | 과반수가 아니면 아무것도 못 한다: Corosync와 quorum |
| [055](055-pmxcfs.md) | 29 | 본편 | /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체 |
| [056](056-live-migration.md) | 30 | 본편 | 라이브 마이그레이션: 달리는 VM을 옮기는 법 |
| [057](057-ha-manager.md) | 31 | 본편 | Proxmox HA: 죽은 노드를 확실히 죽이는 법 |
| [058](058-ceph-basics.md) | 32 | 본편 | Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지 |
| [059](059-pci-passthrough-sriov.md) | 33 | 본편 | PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법 |
| [060](060-performance-tuning.md) | 34 | 본편 | Proxmox 성능 튜닝: 원리로 고르는 체크리스트 |

## 음성으로 듣기 (Gemini Notebook / NotebookLM)

- 이 폴더를 노트북 하나로 만들고, 하루 하나씩 해당 번호 파일만 골라 Audio Overview를 만들어요.
- 예: "008-interrupt-basics 내용으로 한국어 대화형 오디오를 만들어 줘. 표와 명령어는 말로 풀어서."
- 그림(PNG)은 오디오에 반영되지 않을 수 있어요. 그림 내용은 본문 설명을 참고하세요.


---

# 022. systemd, cgroup, 스케줄러 기초

> 분류: 가상화 · 기초 지식 B17 · 원문(티스토리): https://nyam-dh.tistory.com/67

> **한 줄 요약**: 리눅스에서 "프로세스 묶음에 자원을 얼마나 줄지"는 세 층이 나눠 맡아요. **systemd**는 서비스와 VM을 **unit**(service, scope, slice)으로 관리하고, 각 unit을 **cgroup**이라는 커널 그룹에 넣어요. cgroup은 그룹별 **가중치(cpu.weight)와 상한(cpu.max, memory.max)** 을 들고 있고, 커널 **스케줄러**가 실행 대기열에서 그 숫자대로 CPU 시간을 나눠 줘요. Proxmox의 VM은 이 구조에서 `qemu.slice/<VMID>.scope` 하나예요.

## 이 글에서 답할 질문

- systemd의 service, scope, slice는 무엇이 다를까요? Proxmox VM은 왜 "scope"일까요?
- cgroup v2의 디렉터리와 파일은 무엇을 뜻하고, 계층은 어떻게 동작할까요?
- 리눅스 스케줄러(CFS, EEVDF)는 CPU 시간을 어떻게 나눌까요?
- "가중치"와 "상한"은 무엇이 다르고, 왜 상한을 걸면 한가한 서버에서도 느려질까요?

## 💡 비유로 먼저 잡기

**공유 오피스 건물**을 떠올려 보세요.

- **systemd**는 건물 관리 사무소예요. 입주사(서비스)를 등록하고, 문을 열고 닫고, 어느 층(slice)에 배치할지 정해요.
- **cgroup**은 층과 사무실마다 달린 **전기 계량기와 차단기**예요. 사용량을 재고, 정해진 양을 넘으면 끊어요.
- **스케줄러**는 회의실 하나(CPU 코어)를 여러 팀이 나눠 쓰게 하는 **예약 담당자**예요. 지금까지 덜 쓴 팀에게 먼저 차례를 줘요.
- **가중치**는 "붐빌 때 A팀은 B팀의 두 배를 쓴다"는 약속이에요. 회의실이 비어 있으면 누구든 마음껏 써요.
- **상한**은 "A팀은 한 시간에 30분까지만"이에요. 회의실이 텅 비어 있어도 30분이 지나면 나가야 해요.

비유가 깨지는 지점도 있어요. 회의실 예약은 분 단위지만, 스케줄러는 **밀리초 단위**로 차례를 바꿔요. 그래서 사람 눈에는 여러 프로그램이 "동시에" 도는 것처럼 보여요.

## 1. 문제: 프로세스 하나가 아니라 "묶음"을 다뤄야 한다

옛 리눅스의 자원 제어는 **프로세스 단위**였어요. `nice`로 우선순위를 바꾸고, `ulimit`으로 프로세스 하나의 한도를 걸었어요. 그런데 현실의 단위는 묶음이에요.

- 웹 서버는 프로세스 수십 개를 띄워요. 하나하나에 한도를 걸어도 **합계**는 못 막아요.
- 데몬이 자식 프로세스를 만들고 부모가 죽으면, 자식은 init에 입양돼서 **누구 소속인지** 잃어버려요. 서비스를 멈춰도 자식이 남아요.
- Proxmox VM 하나는 QEMU 프로세스 하나지만, 그 안에 vCPU 스레드, I/O 스레드가 여럿 있어요. "이 VM 전체에 코어 2개분"을 걸고 싶어요.

그래서 커널에 **cgroup**(control group)이 들어왔고, 그 cgroup을 서비스 단위로 자동 관리하는 게 **systemd**예요.

## 2. systemd: unit으로 관리하기

systemd는 부팅 후 PID 1로 도는 프로그램이에요. 관리 대상 하나하나를 **unit**이라고 불러요. 이름 끝의 확장자가 종류예요.

| unit 종류 | 무엇 | 예 |
|---|---|---|
| `.service` | systemd가 **직접 띄우고** 관리하는 데몬. unit 파일에 실행 명령이 있음 | `pveproxy.service`, `sshd.service` |
| `.scope` | **다른 누군가가 띄운** 프로세스를 systemd에 등록해 묶은 것. systemd가 실행하지 않음 | `100.scope`(Proxmox VM), 로그인 세션 `session-3.scope` |
| `.slice` | 프로세스를 직접 갖지 않고 **다른 unit을 담는 폴더**. 자원 정책을 계층으로 걸 때 씀 | `system.slice`, `user.slice`, `qemu.slice` |
| `.socket`, `.timer`, `.mount`, `.target` | 소켓 활성화, 예약 실행, 마운트, 묶음 목표 | `pve-daily-update.timer` |

service와 scope의 차이가 핵심이에요. **service는 systemd가 프로세스를 낳고**, **scope는 이미 다른 프로그램이 낳은 프로세스를 systemd 관리 아래로 옮겨요.** Proxmox의 `qm start`는 qemu-server(Perl 코드)가 QEMU 명령줄을 직접 만들어 실행해요. 그래서 그 프로세스를 systemd에 "이건 VM 100이에요"라고 등록해 scope로 만들어요. 등록하는 순간 QEMU 프로세스와 그 스레드 전체가 그 scope의 cgroup에 들어가요.

slice는 이름에 계층이 들어 있어요. `-`가 경계예요. 가장 위는 `-.slice`(루트)이고, 그 아래 `system.slice`(시스템 서비스), `user.slice`(로그인 사용자), `machine.slice`(VM·컨테이너용 관례) 같은 것들이 있어요. Proxmox는 VM용으로 `qemu.slice`를 써요.

unit에는 자원 설정을 직접 적을 수 있어요. `CPUWeight=`, `CPUQuota=`, `MemoryMax=`, `TasksMax=` 같은 항목이고, systemd가 이것을 아래 cgroup 파일 값으로 바꿔 써요. 실행 중인 unit은 `systemctl set-property`로 바꿀 수 있어요.

## 3. cgroup v2: 커널의 계층형 계량기

cgroup의 인터페이스는 **파일시스템**이에요. `/sys/fs/cgroup`에 마운트돼 있고, **디렉터리 하나가 그룹 하나**예요. systemd는 unit마다 디렉터리를 만들어요.

![systemd unit이 cgroup 트리가 되고, 스케줄러가 가중치와 상한대로 나누는 구조](assets/B17-systemd-cgroup-scheduler/cgroup-scheduler.png)

```
/sys/fs/cgroup/                 ← 루트
├── system.slice/
│   ├── pveproxy.service/
│   └── sshd.service/
├── qemu.slice/
│   ├── 100.scope/              ← VM 100의 QEMU 프로세스 전체
│   └── 101.scope/
├── lxc/101/                    ← Proxmox 컨테이너 (24편)
└── user.slice/
```

각 디렉터리 안의 파일이 설정과 통계예요.

| 파일 | 뜻 |
|---|---|
| `cgroup.procs` | 이 그룹에 속한 프로세스 PID 목록. 여기에 PID를 쓰면 그 프로세스가 이 그룹으로 이동 |
| `cgroup.controllers` | 이 그룹에서 쓸 수 있는 컨트롤러 목록 |
| `cgroup.subtree_control` | **자식들에게** 켜 준 컨트롤러 목록 |
| `cpu.weight`, `cpu.max`, `cpu.stat` | CPU 가중치, 상한, 사용 통계 |
| `memory.max`, `memory.current`, `memory.events` | 메모리 상한, 현재 사용량, OOM 등 사건 횟수 |
| `pids.max`, `io.max` 등 | 프로세스 수, 디스크 I/O 제한 |

**컨트롤러**(controller)는 자원 종류별 담당 부품이에요. `cpu`, `cpuset`, `memory`, `io`, `pids` 등이 있어요.

v2의 규칙 몇 가지가 동작을 이해하는 열쇠예요.

1. **단일 계층**: 프로세스는 트리의 딱 한 곳에 있어요. v1처럼 CPU 트리, 메모리 트리가 따로 있지 않아요. (v1과 v2의 차이는 [24]에서 자세히 다뤄요)
2. **위에서 아래로**: 부모가 `cgroup.subtree_control`에 켜 준 컨트롤러만 자식이 써요. 자식의 제한은 부모의 제한을 넘을 수 없어요.
3. **프로세스는 잎에만**: 자식에게 컨트롤러를 나눠 주는 중간 그룹은 프로세스를 직접 갖지 않아요(루트는 예외). 그래서 slice는 폴더 역할만 하고, 프로세스는 service나 scope에 있어요.
4. **사용량은 위로 합산**: 자식들의 사용량이 부모에 합쳐져요. `qemu.slice`의 `memory.current`는 모든 VM 메모리의 합이에요.

### 주요 CPU·메모리 손잡이

| 파일 | 형식 | 의미 |
|---|---|---|
| `cpu.weight` | 1~10000, 기본 100 | **형제 그룹끼리** 경쟁할 때의 상대 비중 |
| `cpu.max` | `할당량 주기` (µs), 기본 `max 100000` | 주기마다 쓸 수 있는 CPU 시간. `200000 100000` = 100ms마다 200ms = 코어 2개분 |
| `cpuset.cpus` | CPU 번호 목록 | 이 그룹이 돌 수 있는 코어 |
| `memory.max` | 바이트 | 넘으면 회수를 시도하고, 안 되면 그룹 안에서 OOM kill |
| `memory.high` | 바이트 | 넘으면 강하게 회수하며 느리게 만듦(죽이지는 않음) |
| `memory.min`, `memory.low` | 바이트 | 이만큼은 회수에서 보호 |

## 4. 스케줄러: 실행 대기열에서 차례 정하기

cgroup이 숫자를 들고 있다면, 실제로 CPU를 나눠 주는 건 **스케줄러**예요.

### 실행 대기열

리눅스는 **CPU 코어마다 실행 대기열**(run queue)을 둬요. 실행할 준비가 된 스레드(runnable)가 여기 줄을 서요. 디스크를 기다리거나 잠든 스레드는 대기열에 없어요. 스케줄러는 타이머 인터럽트([B15] 시간과 타이머 기초)나 스레드가 잠드는 순간마다 "다음은 누구?"를 정해요. 코어 사이에서는 대기열 길이를 비교해 스레드를 옮기는 **부하 균형**(load balancing)도 해요.

리눅스 커널 입장에서 프로세스와 스레드는 모두 스케줄링 대상(task)이에요. QEMU의 vCPU 스레드도 웹 서버 스레드와 똑같이 이 대기열에 서요.

### CFS: 덜 쓴 쪽에게 먼저

2007년(리눅스 2.6.23)부터 오랫동안 쓰인 **CFS**(Completely Fair Scheduler)의 생각은 단순해요.

1. 스레드마다 **가상 실행 시간**(vruntime)을 기록해요. 실제로 돈 시간을 **가중치로 나눈** 값이에요. 가중치가 두 배면 같은 시간을 돌아도 vruntime은 절반만 늘어요.
2. 다음 차례는 **vruntime이 가장 작은**(가장 덜 쓴) 스레드예요. 빨리 찾으려고 vruntime 순으로 정렬된 트리에 둬요.
3. 결과적으로 오래 경쟁하면 각자 **가중치 비율대로** CPU 시간을 받아요.

`nice` 값(-20~19)이 이 가중치로 바뀌어요. nice 0의 가중치를 1024로 두고, nice가 1 내려갈 때마다 약 1.25배씩 커져요. 그래서 nice 한 단계 차이가 대략 10% 정도의 CPU 몫 차이가 돼요.

### EEVDF: 공평함에 "마감"을 더하기

리눅스 6.6부터 기본 스케줄러가 **EEVDF**(Earliest Eligible Virtual Deadline First)로 바뀌었어요. 가중치대로 나눈다는 목표는 같아요. 달라진 점은 이래요.

- 스레드마다 받을 몫 대비 얼마나 덜 받았는지(**lag**)를 따져서, 덜 받은 스레드만 **자격**(eligible)이 있어요.
- 자격 있는 스레드 중 **가상 마감 시각**(virtual deadline)이 가장 이른 것을 골라요. 짧게 자주 도는 스레드는 마감이 빨리 와서 지연이 줄어요.

CFS가 지연을 줄이려고 쌓아 온 여러 휴리스틱을 더 단순한 규칙으로 바꾼 거예요. 쓰는 커널이 어느 쪽인지는 `uname -r`로 버전을 보면 돼요. 이 글의 "가중치대로 나눈다"는 설명은 두 스케줄러에 모두 맞아요.

### cgroup은 대기열의 "한 줄"이 된다

가중치는 스레드에만 붙지 않아요. cgroup의 `cpu` 컨트롤러가 켜져 있으면 **그룹 자체가 부모 대기열의 참가자 하나**가 돼요(group scheduling). 그룹이 차례를 받으면, 그 안에서 다시 자식들끼리 나눠요.

예를 들어 한 코어에서 VM 두 개가 계속 바쁘다고 해 볼게요.

```
qemu.slice
├── 100.scope  cpu.weight 200  (vCPU 스레드 4개)
└── 101.scope  cpu.weight 100  (vCPU 스레드 1개)

→ 100은 2/3, 101은 1/3을 받아요.
  스레드 수가 아니라 그룹의 가중치로 먼저 나눠요.
  100 안의 vCPU 4개는 받은 2/3를 다시 나눠 가져요.
```

가중치는 **형제끼리만** 비교해요. `qemu.slice` 전체가 `system.slice`와 먼저 나누고, 그 몫 안에서 VM들이 나눠요.

## 5. 가중치 vs 상한: 성격이 완전히 다르다

| | 가중치 (`cpu.weight`) | 상한 (`cpu.max`) |
|---|---|---|
| 언제 효과가 있나 | **경쟁할 때만**. CPU가 남으면 아무 효과 없음 | **항상**. CPU가 남아돌아도 막음 |
| 성격 | 상대적 비율 | 절대적 양 (시간 할당량) |
| 넘으면 | 해당 없음 (넘는다는 개념이 없음) | 주기 안의 할당량을 다 쓰면 **다음 주기까지 그룹 전체가 멈춤** (throttling) |
| 보이는 증상 | 바쁠 때 덜 받음 | 한가한 서버에서도 주기적으로 끊김. 지연이 튐 |
| 확인 | 스케줄러 대기 시간 | `cpu.stat`의 `nr_throttled`, `throttled_usec` |
| Proxmox | `cpuunits` | `cpulimit` |

상한은 **코어 수가 아니라 시간**이라는 점이 중요해요. `cpu.max`가 `50000 100000`(코어 0.5개분)인 그룹은 코어 하나를 절반 속도로 쓰는 게 아니에요. 여러 스레드가 여러 코어에서 동시에 돌다가 100ms 주기의 50ms를 **몇 ms 만에** 다 써 버리면, 남은 시간 동안 **전부 멈춰요.** 응답 시간이 중요한 서비스에서 간헐적 지연이 생기는 이유예요.

그래서 기본 전략은 이래요. **공평하게 나누는 건 가중치로**, 상한은 "이 VM이 아무리 바빠도 이 이상은 안 된다"는 계약이 필요할 때만 걸어요.

## 6. 대가

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| cgroup으로 묶기 | 묶음 단위 계량·제한, 서비스 종료 시 자식까지 깔끔히 정리 | 계층이 깊어질수록 스케줄링·계량 비용이 조금씩 늘어남 |
| 가중치 | 남는 자원을 버리지 않음 | 보장이 아니라 비율이라, 경쟁 상대가 많으면 내 몫도 줄어듦 |
| 상한 | 예측 가능한 최대치, 이웃 보호 | 남는 CPU를 못 씀. 스로틀링으로 지연이 튐 |
| `memory.max` | 그룹 밖으로 OOM이 번지지 않음 | 너무 낮으면 그룹 안에서 프로세스가 죽음 |

## 가상화와의 연결

[12]의 표현대로 vCPU는 **호스트 스케줄러가 돌리는 평범한 스레드**예요. 그래서 이 글의 구조가 VM 자원 관리의 바닥이 돼요.

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| scope와 slice | [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지 의 4단계. qemu-server가 QEMU를 `qemu.slice` 아래 `<VMID>.scope`로 띄워요. `systemctl status 100.scope`로 VM 프로세스를 볼 수 있는 이유예요 |
| `cpu.weight` / `cpu.max` | [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간 의 `cpuunits` / `cpulimit`. 경쟁 대기와 스로틀링을 구분하는 표가 이 글 5절의 내용이에요 |
| 실행 대기열 | [12] 호스트 코어보다 vCPU가 많으면(오버커밋) vCPU 스레드가 대기열에서 기다리고, 게스트 안에서는 그 시간이 **steal time**으로 보여요 |
| 대기열과 락 | [03] [B16] 락을 쥔 vCPU 스레드가 대기열 뒤로 밀리면 lock-holder preemption이 생겨요 |
| `cpuset.cpus`, 코어 지정 | [12] [34] affinity와 피닝. 스레드를 특정 코어 집합에만 돌게 해요. 집합 안의 배치는 여전히 스케줄러가 정해요 |
| cgroup v2 계층과 컨트롤러 | [24] 컨테이너는 가벼운 VM이 아니다 의 원리 3. 컨테이너도 `lxc/<CTID>` cgroup으로 CPU·메모리·프로세스 수를 제한해요. 위임(delegation)으로 컨테이너 안 systemd가 하위 트리를 관리해요 |
| `memory.max`와 OOM | [24] 컨테이너는 그룹 안에서 OOM이 일어나요. VM은 게스트 메모리를 QEMU가 미리 잡으므로 성격이 달라요([14] ballooning) |

## 직접 확인해 보기

평범한 리눅스 머신(systemd를 쓰는 배포판)이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) cgroup v2인지 확인
stat -fc %T /sys/fs/cgroup
#   → "cgroup2fs"면 순수 v2예요.

# 2) systemd unit이 만든 cgroup 트리 보기
systemd-cgls --no-pager | head -40
#   → system.slice, user.slice 아래에 서비스가 보여요.
#     Proxmox에서 VM이 돌고 있으면 qemu.slice/100.scope 아래에 kvm 프로세스가 보여요.

# 3) 그룹별 실시간 CPU·메모리 사용량
systemd-cgtop

# 4) 루트에서 켜진 컨트롤러와 VM 그룹의 값
cat /sys/fs/cgroup/cgroup.subtree_control
cat /sys/fs/cgroup/qemu.slice/100.scope/cpu.weight
cat /sys/fs/cgroup/qemu.slice/100.scope/cpu.max
cat /sys/fs/cgroup/qemu.slice/100.scope/cpu.stat
#   → cpu.stat의 nr_throttled가 늘고 있으면 상한(cpulimit)에 걸리고 있는 거예요.

# 5) 어떤 프로세스가 어느 cgroup에 있나
cat /proc/self/cgroup
#   → v2에서는 "0::/user.slice/..." 같은 한 줄이에요.

# 6) 스케줄러 쪽 통계: 스레드가 대기열에서 기다린 시간
cat /proc/<PID>/schedstat
#   → 세 숫자 중 두 번째가 실행 대기열에서 기다린 시간(ns)이에요.
```

**실험 추천: 가중치와 상한의 차이.** 테스트 머신에서 CPU를 태우는 프로그램을 scope 두 개로 띄워 보세요.

```bash
# 한 코어에 묶어서 경쟁시키기 (taskset -c 0)
sudo systemd-run --scope -p CPUWeight=200 taskset -c 0 sh -c 'while :; do :; done' &
sudo systemd-run --scope -p CPUWeight=100 taskset -c 0 sh -c 'while :; do :; done' &
top     # 두 프로세스가 대략 2:1로 나눠 가져요.

# 하나만 남기면 가중치와 상관없이 100% 가까이 써요.
# 이번엔 상한을 걸어 보기
sudo systemd-run --scope -p CPUQuota=30% sh -c 'while :; do :; done' &
top     # 놀고 있는 코어가 있어도 30% 근처에서 멈춰요.
```

끝나면 `kill`로 정리하세요. `systemd-run --scope`가 바로 Proxmox가 VM을 scope로 감싸는 것과 같은 종류의 일이에요.

## 정리

- **systemd**는 관리 대상을 unit으로 다뤄요. **service**는 systemd가 띄운 것, **scope**는 남이 띄운 프로세스를 등록한 것, **slice**는 unit을 담는 폴더예요. Proxmox VM은 `qemu.slice/<VMID>.scope`예요.
- **cgroup v2**는 `/sys/fs/cgroup`의 **단일 계층**이에요. 디렉터리가 그룹이고, 파일이 제한값이에요. 제한은 위에서 아래로, 사용량은 아래에서 위로 흘러요.
- **스케줄러**는 코어마다 실행 대기열을 두고, **덜 쓴 쪽**(CFS) 또는 **자격 있고 마감이 이른 쪽**(EEVDF, 6.6+)에게 차례를 줘요. cgroup은 대기열의 참가자 하나가 돼요.
- **가중치**(`cpu.weight`, cpuunits)는 경쟁할 때만 효과가 있는 비율이고, **상한**(`cpu.max`, cpulimit)은 항상 걸리는 시간 할당량이라 스로틀링을 일으켜요.

## 더 읽을거리

- 리눅스 커널 문서 *Documentation/admin-guide/cgroup-v2.rst*
- 리눅스 커널 문서 *Documentation/scheduler/* (sched-design-CFS, sched-eevdf, sched-bwc)
- systemd 문서: `systemd.unit(5)`, `systemd.slice(5)`, `systemd.scope(5)`, `systemd.resource-control(5)`, `systemd-run(1)`
- Linux man-pages: `cgroups(7)`, `sched(7)`

## 관련 글

- [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [24] 컨테이너는 가벼운 VM이 아니다
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B11] NUMA와 CPU 토폴로지
- [B15] 시간과 타이머 기초: TSC, clocksource, NTP
- [B16] 동시성 기초: 원자 연산, 메모리 배리어, 락


---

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


---

# 024. LVM과 device-mapper: PV, VG, LV, thin pool

> 분류: 가상화 · 기초 지식 B21 · 원문(티스토리): https://nyam-dh.tistory.com/71

> **한 줄 요약**: 리눅스 커널의 **device-mapper**는 "이 가상 블록 장치의 N번 섹터는 저 장치의 M번 섹터"라는 **매핑 표**로 새 블록 장치를 만드는 틀이에요. **LVM**은 그 위에서 디스크(**PV**)를 모아 풀(**VG**)을 만들고, 거기서 가상 파티션(**LV**)을 잘라 주는 사용자 공간 도구예요. **thin pool**은 매핑을 미리 정하지 않고 **쓸 때 채우는** 특별한 LV이고, Proxmox의 `local-lvm`이 바로 이거예요.

## 이 글에서 답할 질문

- 파티션이 있는데 LVM은 왜 필요할까요? PV, VG, LV는 각각 무엇일까요?
- `/dev/mapper/pve-root`와 `/dev/dm-0`은 무슨 관계일까요? device-mapper는 무엇을 하는 걸까요?
- 일반(thick) LV와 thin LV는 무엇이 다르고, thin pool의 메타데이터와 청크는 무엇일까요?
- LV를 "활성화"한다는 건 무슨 뜻이고, 스냅샷은 어떻게 만들어질까요?

## 💡 비유로 먼저 잡기

**창고 임대업**을 생각해 보세요.

- 땅 여러 필지(**PV**, 디스크나 파티션)를 사서 **하나의 큰 부지(VG)** 로 합쳐요. 부지는 같은 크기의 **칸(extent)** 으로 나눠 번호를 매겨요.
- 손님에게는 "칸 10~30번"처럼 칸을 묶어 **창고(LV)** 로 빌려줘요. 손님 눈에는 하나의 연속된 창고지만, 실제 칸은 여러 필지에 흩어져 있을 수 있어요.
- 이 대응 관계를 적은 **장부**를 보고 실제로 길 안내를 하는 건 **경비실(device-mapper)** 이에요. 장부를 쓰는 건 사무실(LVM 도구), 매 순간 안내하는 건 경비실(커널)이에요.
- **thin pool**은 "100평 창고"라고 계약하되 **짐이 들어올 때마다 칸을 하나씩 내주는** 방식이에요. 계약 면적 합계가 실제 부지보다 커도 돼요. 대신 모두가 한꺼번에 짐을 채우면 자리가 없어요.

비유가 깨지는 곳도 있어요. 실제 창고는 칸이 크지만, LVM의 칸은 보통 몇 MiB, thin pool의 칸(청크)은 64KiB부터라서 훨씬 잘게 나눠져요.

## 1. 문제: 파티션은 너무 딱딱하다

디스크를 파티션으로 나누면 각 파티션은 **디스크 위의 연속된 구간**이에요.

- 크기를 늘리려면 바로 뒤가 비어 있어야 해요.
- 디스크 두 개를 합쳐 하나의 큰 공간으로 쓸 수 없어요.
- 쓰는 중인 데이터를 다른 디스크로 옮기려면 멈추고 복사해야 해요.

해결책은 **간접 참조 한 단계**예요. 파일시스템이나 VM이 보는 "블록 장치"와 실제 디스크 위치 사이에 **번역 표**를 하나 끼우면, 표만 고쳐서 크기를 바꾸고, 여러 디스크를 묶고, 데이터를 옮길 수 있어요. 리눅스에서 이 번역을 하는 커널 부품이 device-mapper예요.

## 2. device-mapper: 매핑 표로 만드는 가상 블록 장치

**device-mapper**(dm)는 리눅스 커널의 블록 계층 틀이에요. 할 일은 하나예요. **새 가상 블록 장치를 만들고, 그 장치로 오는 I/O를 표에 따라 다른 장치로 보내는 것**이에요.

표는 줄 단위이고, 한 줄은 "가상 장치의 이 구간을 이 **타깃**(target)이 처리한다"예요.

```
# 시작섹터  길이(섹터)  타깃     타깃 인자
0          16777216    linear   8:3 2048
16777216   8388608     linear   8:19 2048
```

뜻: 가상 장치의 앞 8GiB는 장치 8:3(예: `/dev/sda3`)의 2048번 섹터부터, 뒤 4GiB는 장치 8:19(예: `/dev/sdb3`)로 보내요. (섹터는 512바이트예요.)

**타깃**이 곧 기능이에요. 같은 틀에 다른 타깃을 끼우면 다른 일을 해요.

| 타깃 | 하는 일 | 누가 쓰나 |
|---|---|---|
| `linear` | 구간을 다른 장치의 구간으로 그대로 이어 줌 | LVM 일반 LV |
| `striped` | 여러 장치에 번갈아 나눠 씀 | LVM 스트라이프 LV |
| `raid`, `mirror` | 복제·패리티 | LVM RAID LV |
| `crypt` | 블록 단위 암호화 | LUKS(cryptsetup) |
| `snapshot` | 옛 방식 스냅샷 (CoW 예외 저장소) | LVM 일반 스냅샷 |
| **`thin-pool`, `thin`** | 쓸 때 할당하는 씬 프로비저닝 + 스냅샷 | **LVM-thin** |
| `multipath` | 같은 디스크로 가는 여러 경로 | iSCSI/FC 다중 경로 |
| `cache` | 빠른 장치를 느린 장치의 캐시로 | LVM 캐시 |

이렇게 만든 장치는 커널에서 `/dev/dm-0`, `/dev/dm-1`…로 나타나고, 사람이 읽기 좋은 이름으로 `/dev/mapper/<이름>` 링크가 생겨요. dm 장치도 블록 장치라서 **그 위에 또 dm 장치를 쌓을 수** 있어요(예: LUKS 위에 LVM). `dmsetup`이 이 표를 직접 보고 만지는 저수준 도구예요.

## 3. LVM: PV → VG → LV

device-mapper 표를 손으로 쓰는 건 고역이에요. **LVM**(Logical Volume Manager)은 "디스크를 모으고 잘라 준다"는 개념으로 이 표를 대신 계산해 주는 **사용자 공간 도구 모음**이에요.

![LVM 계층과 device-mapper, 그리고 thin pool](assets/B21-lvm-device-mapper/lvm-stack.png)

| 계층 | 이름 | 무엇인가 | 만드는 명령 |
|---|---|---|---|
| 1 | **PV** (Physical Volume) | LVM이 쓰도록 표시한 디스크나 파티션. 앞부분에 **LVM 메타데이터**가 기록돼요 | `pvcreate /dev/sda3` |
| 2 | **VG** (Volume Group) | PV 여러 개를 묶은 공간 풀. **PE**(Physical Extent, 기본 4MiB) 단위로 잘려 있어요 | `vgcreate pve /dev/sda3` |
| 3 | **LV** (Logical Volume) | VG에서 PE를 골라 묶은 가상 파티션. 블록 장치로 보여요 | `lvcreate -L 32G -n root pve` |

LV는 `/dev/<VG>/<LV>`(예: `/dev/pve/root`)와 `/dev/mapper/<VG>-<LV>`(예: `/dev/mapper/pve-root`) 두 이름으로 보이고, 둘 다 같은 `/dev/dm-N`을 가리켜요. 이름에 원래 `-`가 있으면 `--`로 두 번 써서 구분해요. 그래서 `pve/vm-100-disk-0`은 `/dev/mapper/pve-vm--100--disk--0`이 돼요.

### 메타데이터는 디스크에, 매핑은 커널에

이 구분이 중요해요.

| | 어디에 | 무엇 |
|---|---|---|
| **LVM 메타데이터** | 각 PV 앞부분 (텍스트 형식, 여러 사본) | "VG `pve`에는 LV `root`가 있고 PE 0~8191을 쓴다" 같은 **설계도** |
| **dm 매핑 표** | 커널 메모리 | 설계도를 바탕으로 만든 **실제 동작 중인** 가상 장치 |

LVM 명령(`lvcreate`, `lvextend`…)은 메타데이터를 고치고, 필요하면 커널의 dm 표도 함께 갱신해요. 메타데이터 이전 버전은 `/etc/lvm/backup`, `/etc/lvm/archive`에 자동으로 남아서 실수했을 때 되돌릴 수 있어요.

### 활성화(activation)

여기서 **활성화**라는 개념이 나와요.

- LV가 메타데이터에 **존재**한다고 해서 커널에 장치가 있는 건 아니에요.
- **활성화**는 LVM이 메타데이터를 읽어 커널에 **dm 장치를 실제로 만드는** 거예요. 그때 `/dev/pve/xxx`가 생겨요. **비활성화**는 그 dm 장치를 지워요(데이터는 그대로).
- `lvchange -ay pve/xxx`로 켜고 `-an`으로 꺼요. `lvs`의 `Attr` 열 다섯 번째 글자가 `a`면 활성 상태예요.

보통 배포판은 부팅할 때 찾은 VG의 LV를 **자동 활성화**해요. 그런데 이게 항상 좋은 건 아니에요.

- **공유 스토리지**: 여러 노드가 같은 iSCSI/FC 디스크 위의 VG를 본다면, 두 노드가 같은 LV를 동시에 활성화하고 쓰면 데이터가 깨져요. LVM 자체는 클러스터를 모르기 때문이에요. 그래서 "VM이 도는 노드에서만 그 LV를 활성화"하는 관리가 필요해요.
- **LV가 아주 많을 때**: VM 디스크와 스냅샷이 수백 개면, 다 켜 두는 것 자체가 부담이에요.

그리고 LV마다 **활성화 건너뛰기**(activation skip) 표시를 붙일 수 있어요. 이 표시가 있으면 일반 활성화 명령에서 제외돼요. thin 스냅샷은 기본으로 이 표시를 달고 만들어져요. `lvs`의 `Attr` 열 열 번째 글자가 `k`면 이 표시가 있는 거예요.

## 4. thick vs thin

### thick LV: 미리 떼어 주기

일반 LV는 만들 때 **PE를 실제로 할당**해요. 32GiB LV를 만들면 VG에서 32GiB가 즉시 빠지고, dm 표는 `linear` 몇 줄이에요. 가상 장치의 N번 블록 위치는 **계산으로** 바로 나와요. 장부가 필요 없으니 빠르고 단순해요. 대신 안 쓴 공간도 계속 차지해요.

### thin pool과 thin LV: 쓸 때 채우기

**thin pool**은 dm의 `thin-pool` 타깃을 쓰는 특별한 LV예요. 내부에 숨은 LV 두 개를 가져요.

| 구성 | `lvs -a`에서 보이는 이름 | 내용 |
|---|---|---|
| 데이터 영역 | `[data_tdata]` | 실제 데이터 **청크**들이 들어가는 큰 공간 |
| 메타데이터 영역 | `[data_tmeta]` | **장부.** B-트리로 "thin 장치 번호 + 가상 블록 → 데이터 청크" 매핑과 청크별 **참조 횟수** |
| (예비 메타데이터) | `[lvol0_pmspare]` | 메타데이터 복구할 때 쓰는 여분 공간 |

그 위의 **thin LV**(예: `vm-100-disk-0`)는 `thin` 타깃 장치예요. 자기 공간이 없고 "풀 X의 장치 번호 Y"라는 정보만 가져요.

- **청크**(chunk): 풀의 할당 단위예요. 64KiB~1GiB, 64KiB의 배수이고, **풀을 만든 뒤엔 바꿀 수 없어요.**
- **처음 쓰는 곳**: 빈 청크를 하나 골라 장부에 적어요. 청크보다 작은 쓰기면 나머지를 0으로 채워요(zeroing). 이전 데이터가 새어 나오지 않게 하려는 거예요.
- **읽는데 장부에 없는 곳**: 0을 돌려줘요.
- **과할당**(overprovisioning): thin LV 크기의 합이 풀보다 커도 만들 수 있어요. 실제 사용량이 풀을 넘는 순간이 위험해요.

| | thick LV | thin LV |
|---|---|---|
| 공간 할당 | 만들 때 전부 | 처음 쓸 때 청크 단위로 |
| dm 타깃 | `linear` 등 | `thin` (풀은 `thin-pool`) |
| 위치 찾기 | 계산 | 메타데이터 B-트리 조회 |
| 과할당 | 불가 | 가능 (가득 차면 위험) |
| 스냅샷 | 옛 방식 dm-snapshot | 매핑 공유로 즉시, 깊어져도 느려지지 않음 |
| 여러 노드에서 공유 | 활성화만 조심하면 가능 | **불가.** 장부를 한 노드의 커널만 고칠 수 있음 |

마지막 줄이 중요해요. thin pool의 메타데이터는 활성화한 **한 노드의 커널**이 메모리에 들고 고쳐요. 다른 노드가 같은 풀을 동시에 열면 장부가 엇갈려요. 그래서 공유 LVM은 thick LV로만 쓰고, thin pool은 로컬 전용이에요.

### 감시해야 할 두 숫자

`lvs`에서 thin pool의 `Data%`와 `Meta%`를 봐요. 데이터가 차면 새 청크가 필요한 쓰기가 멈추거나 실패하고, **메타데이터가 차면 풀 전체가 망가질 수 있어서** 더 위험해요. 자세한 동작은 [17]에서 다뤄요.

## 5. 스냅샷: 두 가지 방식

| | 옛 LVM 스냅샷 (thick, dm-snapshot) | thin 스냅샷 (dm-thin) |
|---|---|---|
| 만들 때 | 스냅샷용 **예외 저장소**(COW 영역) 크기를 정해 따로 떼어 줌 | 새 thin 장치를 만들고 **원본의 매핑을 공유** |
| 원본에 쓸 때 | 옛 블록을 예외 저장소로 **복사한 뒤** 원본에 씀 | 공유 청크면 **새 청크를 할당**해 거기 씀. 옛 청크는 스냅샷이 계속 가리킴 |
| 비용 | 스냅샷마다 쓰기가 추가로 일어나 **여러 개면 점점 느려짐** | 장부 하나로 관리, 깊어져도 느려지지 않음 |
| 공간이 차면 | 예외 저장소가 가득 차면 **스냅샷이 무효**가 됨 | 풀 전체 공간을 함께 씀 |

thin 스냅샷은 `lvcreate -s pve/vm-100-disk-0 -n snap1`처럼 **크기 없이** 만들어요. 크기를 주면 옛 방식 스냅샷이 돼요. 만든 스냅샷에는 기본으로 activation skip 표시가 붙어요. [19]의 롤백 명령에서 `-kn`으로 "이 표시를 붙이지 말라"고 하는 이유가 이거예요. 롤백 결과물은 VM이 평소처럼 활성화해서 써야 하는 볼륨이니까요.

## 대가: 한 단계 간접 참조의 값

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| 파티션 → LVM | 크기 조정, 디스크 묶기, 온라인 이동 | 계층 하나 추가. 메타데이터를 잃으면 복구가 어려움 (백업 파일이 있음) |
| thick → thin | 쓴 만큼만 공간, 즉시 스냅샷·클론 | 장부 조회, 첫 쓰기의 할당·zeroing, 과할당 고갈 위험, 노드 간 공유 불가 |
| 큰 청크 ↔ 작은 청크 | 크면 메타데이터 작고 순차 I/O에 유리 | 크면 스냅샷 뒤 작은 쓰기가 큰 복사로 증폭되고, discard로 돌려받기 어려움 |
| 자동 활성화 끄기 | 공유 스토리지 안전, 많은 LV 관리 | 필요할 때 누군가(Proxmox)가 켜 줘야 함 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| PV, VG `pve`, LV `root`/`swap`/`data` | [11] 설치 프로그램이 디스크 나머지를 PV로 만들고 VG `pve`에 LV 세 개. `root`는 `local`(디렉터리)이 되고 `data` thin pool은 `local-lvm`이 돼요 |
| 활성화, 자동 활성화, 공유 LVM | [16] 플러그인의 `activate_volume`. LV 활성화 = 커널에 dm 장치 만들기. Proxmox는 자동 활성화를 끄고, VM이 도는 노드에서만 켜요 |
| thin-pool 타깃, tdata/tmeta, 청크, zeroing, Data%/Meta% | [17] LVM-thin 구조, 쓰기 경로, 풀이 꽉 찼을 때, 청크 크기와 쓰기 증폭 |
| thin 스냅샷, activation skip | [19] `snap_vm-100-disk-0_<이름>`, 롤백의 `lvcreate -kn -s` |
| thin pool은 한 노드 전용 | [16] 축 2(로컬 vs 공유), [30] 로컬 디스크 마이그레이션이 데이터를 복사해야 하는 이유 |

## 직접 확인해 보기

Proxmox 노드(ext4/xfs로 설치)에서 보면 이 글의 구조가 그대로 보여요. 일반 리눅스라도 LVM을 쓰고 있다면 대부분 볼 수 있어요.

```bash
# 1) 블록 장치 나무: 디스크 → 파티션 → LVM → dm 장치
lsblk
#   → sda3 아래에 pve-swap, pve-root, pve-data_tmeta, pve-data_tdata가 있고,
#     그 아래 pve-data-tpool, 다시 그 아래 pve-vm--100--disk--0 같은 thin LV가 매달려 보여요.

# 2) 세 계층 요약
pvs      # PV: 어느 파티션이 어느 VG에 속하나, 크기와 남은 공간
vgs      # VG: PV 수, LV 수, VFree(아직 LV에 안 준 공간)
lvs      # LV: 크기, Attr, thin pool이면 Data%와 Meta%

# 3) 숨은 LV와 청크 크기까지
lvs -a -o lv_name,lv_attr,lv_size,pool_lv,data_percent,metadata_percent,chunk_size pve
#   → [data_tdata], [data_tmeta], [lvol0_pmspare]가 보여요.
#     Attr 첫 글자: t = thin pool, V = thin 볼륨. 다섯 번째 a = 활성, 열 번째 k = activation skip.

# 4) 커널에 실제로 있는 dm 장치와 매핑 표
ls -l /dev/mapper/
#   → pve-root -> ../dm-1 처럼 dm-N을 가리키는 링크들
sudo dmsetup ls --tree
#   → 어떤 dm 장치가 어떤 장치 위에 쌓였는지 나무로
sudo dmsetup table pve-root
#   → "0 <길이> linear 8:3 <시작>" 형태. thick LV는 linear 한두 줄이에요.
sudo dmsetup table pve-data-tpool
#   → "0 <길이> thin-pool <메타 장치> <데이터 장치> <청크 섹터 수> ..." 형태
sudo dmsetup status pve-data-tpool
#   → 사용 중인 메타데이터 블록/전체, 데이터 블록/전체가 숫자로 나와요. Data%·Meta%의 원본이에요.

# 5) 활성화 상태 바꿔 보기 (테스트 VM이 꺼져 있을 때만!)
lvs -o lv_name,lv_active pve
#   → 꺼진 VM의 디스크는 비활성일 수 있어요. 그러면 /dev/pve/ 아래에 링크가 없어요.

# 6) 메타데이터 백업
ls /etc/lvm/backup/ /etc/lvm/archive/ | head
```

## 정리

- **device-mapper**는 매핑 표로 가상 블록 장치(`/dev/dm-N`)를 만드는 커널 틀이고, **타깃**(linear, crypt, thin-pool…)이 기능을 정해요.
- **LVM**은 PV를 모아 VG를 만들고, PE 단위로 LV를 잘라 주는 도구예요. 설계도(메타데이터)는 PV 앞부분에, 동작 중인 장치는 커널에 있어요. 둘을 잇는 게 **활성화**예요.
- **thin pool**은 데이터 영역과 메타데이터(B-트리 장부)로 이뤄지고, thin LV는 처음 쓸 때 **청크** 단위로 공간을 받아요. 과할당이 되는 대신 `Data%`·`Meta%` 감시가 필수이고, 한 노드에서만 쓸 수 있어요.
- **thin 스냅샷**은 매핑 공유라 즉시 만들어지고 깊어져도 느려지지 않아요. 기본으로 activation skip 표시가 붙어요.

## 더 읽을거리

- 리눅스 커널 문서 *Documentation/admin-guide/device-mapper/* (특히 `thin-provisioning.rst`)
- man 페이지: `lvm(8)`, `lvmthin(7)`, `lvs(8)`, `lvchange(8)`, `dmsetup(8)`
- Red Hat, *Configuring and managing logical volumes* (RHEL 공식 문서)
- Proxmox VE Administration Guide, *LVM Backend*, *LVM thin Backend*

## 관련 글

- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [19] 스냅샷은 복사가 아니다
- [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [B24] SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭


---

# 025. PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs

> 분류: 가상화 · 기초 지식 B22 · 원문(티스토리): https://nyam-dh.tistory.com/72

> **한 줄 요약**: 전원이 들어오면 CPU는 **리셋 벡터**에서 펌웨어(**BIOS** 또는 **UEFI**)를 실행하고, 펌웨어는 디스크의 파티션 표(**MBR** 또는 **GPT**)를 보고 **부트로더**를 찾아요. 부트로더가 **커널과 initramfs**를 메모리에 올리면, 커널은 initramfs 안의 도구로 진짜 루트 파일시스템을 찾아 마운트하고 **systemd**에게 넘겨요. VM도 이 순서를 똑같이 밟아요. 다만 펌웨어와 디스크가 소프트웨어일 뿐이에요.

## 이 글에서 답할 질문

- 전원 버튼을 누른 직후 CPU는 무엇을 실행할까요? BIOS와 UEFI는 무엇이 다를까요?
- MBR과 GPT는 무엇이고, Proxmox 설치 디스크에 BIOS boot 파티션과 ESP가 왜 같이 생길까요?
- 부트로더와 initramfs는 왜 필요할까요? 커널이 바로 디스크를 읽으면 안 될까요?
- systemd는 부팅 순서를 어떻게 정하고, generator는 무엇일까요?

## 💡 비유로 먼저 잡기

**릴레이 경주**를 떠올려 보세요. 주자마다 아는 것이 조금씩 더 많아요.

1. 첫 주자(**펌웨어**)는 경기장 지도도 모르고, "출발선(리셋 벡터)에 서 있다가 뛰라"는 것만 알아요. 그래도 신발 끈 묶기(하드웨어 초기화)와 "다음 주자가 어느 레인에 있는지(부팅 순서)"는 알아요.
2. 두 번째 주자(**부트로더**)는 지도를 읽을 줄 알아요(파일시스템). 커널이 어디 있는지 찾아 바통을 넘겨요.
3. 세 번째 주자(**커널**)는 힘이 세지만, 진짜 결승선(루트 디스크)으로 가는 길에 필요한 장비(RAID, LVM, 암호 해제 드라이버)를 다 들고 오진 않았어요. 그래서 **장비 가방(initramfs)** 을 함께 받아요.
4. 마지막 주자(**systemd**)는 여러 일을 동시에 처리하는 감독이에요. 서비스들을 순서와 의존 관계에 맞춰 띄워요.

비유가 깨지는 곳도 있어요. 릴레이 주자는 각자 계속 뛰지만, 부팅에서는 앞 주자가 **메모리에서 사라지기도** 해요. UEFI 펌웨어는 대부분 퇴장하고 일부 "런타임 서비스"만 남고, initramfs는 진짜 루트로 갈아탄 뒤 메모리에서 비워져요.

## 1. 리셋 벡터: 맨 처음 실행되는 주소

전원이 들어오거나 리셋되면 CPU는 레지스터를 정해진 초깃값으로 놓고, **정해진 주소**에서 명령을 가져와 실행해요. 이 주소가 **리셋 벡터**(reset vector)예요.

- x86에서는 **4GiB 바로 아래, 0xFFFFFFF0**이에요.
- 메인보드는 이 주소 근처에 **펌웨어가 든 플래시 칩**이 보이도록 회로를 짜 둬요. 그래서 CPU가 처음 가져오는 명령이 곧 펌웨어 코드예요.
- 이때 CPU는 16비트 **리얼 모드**예요. 페이지 테이블도 없고([B03] 가상 메모리), 메모리 컨트롤러도 아직 초기화 전이에요. 펌웨어는 CPU 캐시를 임시 메모리처럼 쓰면서 RAM을 먼저 깨워요.

## 2. 펌웨어: BIOS와 UEFI

펌웨어가 하는 일은 공통이에요. **메모리와 장치를 초기화하고**(POST, Power-On Self Test), **부팅할 장치를 골라**, 다음 단계 코드를 메모리에 올려 실행해요. 방식이 크게 두 갈래예요.

| | BIOS (전통 방식, Legacy) | UEFI |
|---|---|---|
| 역사 | 1980년대 IBM PC부터 | 2000년대 Intel EFI → UEFI 포럼 표준 |
| 실행 모드 | 16비트 리얼 모드 | 32/64비트 보호 모드 |
| 디스크 이해 | **파일시스템을 모름.** 첫 섹터 512바이트만 읽음 | **FAT 파일시스템과 GPT를 이해함.** 파일 이름으로 부트로더를 찾음 |
| 부트로더 형식 | 첫 섹터의 기계어 조각 | `.efi` 실행 파일 (PE 형식) |
| 부팅 순서 저장 | 펌웨어 설정(CMOS)의 장치 순서 | **NVRAM 변수** `Boot0000`, `Boot0001`…와 `BootOrder` |
| OS에 주는 서비스 | `INT 13h`(디스크) 같은 소프트웨어 인터럽트 | 부트 서비스(부팅 중에만) + 런타임 서비스(OS가 계속 사용, 예: 변수 읽기/쓰기) |
| 서명 검증 | 없음 | **Secure Boot** 가능 |

UEFI 펌웨어 중에는 옛 OS를 위해 BIOS 흉내를 내는 **CSM**(Compatibility Support Module)을 가진 것도 있어요. 요즘 PC와 서버는 UEFI가 기본이고 CSM은 점점 빠지는 추세예요.

### 옵션 ROM

네트워크 카드, RAID 카드, GPU 같은 확장 카드에는 자기 초기화 코드가 담긴 작은 펌웨어, **옵션 ROM**이 있어요. 펌웨어는 PCI 장치를 훑다가([B10] PCI/PCIe 기초) 옵션 ROM을 찾아 실행해요. 네트워크 부팅(PXE)이나 RAID 카드 디스크 인식이 이 코드 덕분이에요. 펌웨어 단계에서 실행되는 코드라서 Secure Boot의 검증 대상이에요.

## 3. 파티션 표: MBR과 GPT

펌웨어가 디스크에서 부트로더를 찾으려면 디스크가 어떻게 나뉘었는지 알아야 해요.

![BIOS와 UEFI 부팅 경로, 그리고 디스크 배치](assets/B22-pc-boot-process/boot-chain.png)

### MBR

**MBR**(Master Boot Record)은 디스크 **첫 섹터(512바이트)** 하나에 모든 걸 담아요.

| 위치 | 크기 | 내용 |
|---|---|---|
| 0~445 | 446바이트 | **부트 코드** (BIOS가 실행) |
| 446~509 | 64바이트 | 파티션 항목 4개 (16바이트씩) |
| 510~511 | 2바이트 | 서명 `0x55 0xAA` |

한계가 뚜렷해요. **주 파티션은 4개**뿐이고(확장 파티션이라는 우회책이 있지만), 섹터 번호가 32비트라 512바이트 섹터 기준 **약 2TiB**까지만 다뤄요. 446바이트 부트 코드로는 파일시스템을 읽을 수 없으니, 실제 부트로더 본체는 다른 곳에 숨겨 두고 그걸 불러오는 역할만 해요.

### GPT

**GPT**(GUID Partition Table)는 UEFI 규격의 일부로 나온 파티션 표예요.

- **LBA 0**: 보호용 MBR(protective MBR). GPT를 모르는 옛 도구가 "빈 디스크"로 오해해 덮어쓰지 않도록, 디스크 전체를 하나의 GPT 파티션으로 표시해 둬요.
- **LBA 1**: GPT 헤더. 디스크 GUID, 파티션 항목 위치, 그리고 **CRC32 체크섬**([B20] 해시와 암호 기초)이 있어요.
- 그 뒤: 파티션 항목 배열(보통 128개). 항목마다 **파티션 종류 GUID**, 고유 GUID, 시작·끝 LBA, 이름이 있어요.
- **디스크 맨 끝**: 헤더와 항목의 **백업 사본**. 앞쪽이 깨져도 복구할 수 있어요.

섹터 번호가 64비트라 크기 한계가 사실상 없어요.

### ESP와 BIOS boot 파티션

| 파티션 | 누가 쓰나 | 무엇 |
|---|---|---|
| **ESP** (EFI System Partition) | UEFI 펌웨어 | FAT(보통 FAT32) 파티션. `\EFI\<배포판>\grubx64.efi` 같은 부트로더 파일이 들어 있어요. 기본 탐색 경로 `\EFI\BOOT\BOOTX64.EFI`도 있어요 |
| **BIOS boot 파티션** | BIOS + GRUB | **GPT 디스크를 BIOS로 부팅**할 때, MBR의 446바이트로 못 담는 GRUB 본체(core.img)를 넣어 두는 작은(보통 1MiB 정도) 파티션. 파일시스템 없음 |

MBR 디스크에서는 GRUB 본체를 첫 섹터와 첫 파티션 사이의 빈 공간에 넣었는데, GPT에는 그 자리에 파티션 항목이 있어서 전용 파티션이 생긴 거예요. Proxmox 설치 프로그램이 **둘 다** 만들어 두는 이유는, 같은 디스크를 BIOS로 부팅하든 UEFI로 부팅하든 뜨게 하려는 거예요.

## 4. 부트로더: 커널을 찾아 올리기

**부트로더**는 파일시스템을 읽어 커널과 initramfs 파일을 찾고, 메모리에 올리고, **커널 명령줄**(kernel command line)을 넘긴 뒤 커널로 점프해요.

| | GRUB | systemd-boot |
|---|---|---|
| 지원 | BIOS와 UEFI 모두 | UEFI 전용 |
| 파일시스템 | ext4, xfs, btrfs, ZFS(기능 제한), LVM, RAID 등 직접 읽음 | ESP(FAT)만. 커널을 ESP에 복사해 둬야 함 |
| 설정 | `grub.cfg`(보통 `update-grub`이 생성). 셸과 스크립트까지 있는 작은 OS 수준 | 항목마다 짧은 텍스트 파일 |
| 성격 | 기능이 많음 | 단순함 |

**커널 명령줄**은 커널에 주는 옵션 문자열이에요. `root=/dev/mapper/pve-root ro quiet` 같은 형태이고, 실행 중에는 `/proc/cmdline`으로 보여요. IOMMU를 켜는 `intel_iommu=on` 같은 옵션도 여기에 들어가요([33]).

> 💡 Proxmox는 설치 방식에 따라 부트로더가 달라요. 대부분 GRUB이고, 이때 명령줄은 `/etc/default/grub`에서 고치고 `update-grub`을 돌려요. ZFS 루트를 UEFI로 설치한 일부 구성에서는 `proxmox-boot-tool`이 관리하는 systemd-boot를 쓰고, 명령줄은 `/etc/kernel/cmdline`에 있어요. 어느 쪽인지는 `proxmox-boot-tool status`로 확인할 수 있어요. (버전과 Secure Boot 여부에 따라 달라질 수 있으니 공식 문서의 "Host Bootloader" 장을 함께 보세요.)

## 5. 커널과 initramfs: 진짜 루트를 찾기까지

커널은 메모리에 올라오면 자기 압축을 풀고, CPU·메모리·인터럽트를 초기화하고, 내장 드라이버로 장치를 찾아요. 그다음 **루트 파일시스템**을 마운트해야 하는데, 여기서 닭과 달걀 문제가 생겨요.

- 루트가 **LVM** 위에 있으면 LVM을 활성화해야 하고([B21] LVM과 device-mapper),
- **ZFS**면 풀을 import해야 하고, **소프트웨어 RAID**면 조립해야 하고, **LUKS**면 비밀번호를 물어야 해요.
- 디스크 컨트롤러 드라이버가 **모듈**이면 그 모듈 파일은… 아직 마운트 못 한 루트 디스크 안에 있어요.

이걸 모든 경우에 맞춰 커널 안에 다 넣을 수는 없어요. 그래서 **initramfs**(initial RAM filesystem)를 써요.

1. 부트로더가 커널과 함께 **initramfs 파일**(cpio 아카이브, 보통 압축)을 메모리에 올려요.
2. 커널은 이걸 메모리 위의 임시 루트 파일시스템으로 풀고, 그 안의 **`/init`** 을 실행해요.
3. `/init`(Debian은 `initramfs-tools`가 만든 셸 스크립트, 배포판에 따라 systemd)이 필요한 모듈을 올리고, LVM·RAID·ZFS·LUKS를 준비하고, 진짜 루트를 마운트해요.
4. **`switch_root`**: 진짜 루트를 `/`로 바꾸고 initramfs의 메모리를 비운 뒤, 진짜 루트의 `/sbin/init`(= systemd)을 실행해요. 이 프로세스가 **PID 1**이에요.

initramfs는 커널 업데이트나 관련 설정(모듈 옵션, 암호화 설정)이 바뀔 때 다시 만들어야 해요. Debian 계열은 `update-initramfs -u`예요. "드라이버 옵션을 바꿨는데 부팅 때 반영이 안 된다"면 대개 initramfs를 안 다시 만든 거예요.

## 6. systemd: 의존 관계로 부팅 순서 정하기

PID 1인 systemd는 부팅의 나머지를 맡아요. 옛 SysV init이 스크립트를 **번호 순서대로** 돌렸다면, systemd는 **유닛**(unit)들 사이의 **의존 관계**를 보고 가능한 건 **동시에** 띄워요.

| 개념 | 뜻 |
|---|---|
| unit | 관리 대상 하나. `.service`(데몬), `.mount`(마운트), `.target`(묶음 지점) 등 |
| `Wants=` / `Requires=` | "이것도 같이 띄워라" (약한 / 강한 의존) |
| `After=` / `Before=` | "순서만" 정함. 의존과 순서는 **별개**예요 |
| target | 여러 유닛을 묶은 도달 지점. `local-fs.target`(로컬 마운트 끝), `network-online.target`(네트워크 준비), `multi-user.target`(일반 서버의 최종 상태) |

부팅은 `default.target`(서버라면 보통 `multi-user.target`)에 도달하는 데 필요한 유닛들을 의존 그래프로 풀어서 실행하는 과정이에요.

### generator: 부팅 초기에 유닛을 만들어 내는 프로그램

**generator**는 systemd가 부팅 아주 초기에(그리고 `systemctl daemon-reload` 때마다) 실행하는 작은 프로그램이에요. 설정 파일이나 환경을 보고 **유닛 파일을 그 자리에서 만들어** `/run/systemd/generator*/` 아래에 넣어요.

- 대표 예: `systemd-fstab-generator`가 `/etc/fstab`의 각 줄을 `.mount` 유닛으로 바꿔요. 그래서 fstab이 systemd 의존 그래프에 들어가요.
- [15]의 cloud-init도 generator를 써요. `ds-identify`로 데이터소스가 있는지 빠르게 보고, 없으면 cloud-init 유닛을 **아예 켜지 않아요.** 일반 부팅을 느리게 만들지 않으려는 거예요.

generator는 다른 유닛이 실행되기 **전에** 돌기 때문에 빨라야 하고, 네트워크 같은 건 쓸 수 없어요. "부팅 그래프 자체를 조건에 따라 바꾸는" 장치예요.

## 7. 네트워크 부팅(PXE)과 Secure Boot

### PXE

**PXE**(Preboot eXecution Environment)는 디스크 대신 **네트워크에서** 부트로더를 받아 부팅하는 방식이에요.

1. NIC의 옵션 ROM(또는 UEFI 네트워크 스택)이 **DHCP**로 IP 주소와 함께 "부트 서버 주소와 파일 이름"을 받아요.
2. **TFTP**로 그 파일(작은 부트로더)을 내려받아 실행해요.
3. 부트로더가 다시 네트워크로 커널과 initramfs를 받아요.

대량 설치나 디스크 없는 서버에 써요. UEFI에는 TFTP 대신 HTTP로 받는 HTTP 부팅도 있어요.

### Secure Boot 개요

UEFI의 **Secure Boot**는 펌웨어가 `.efi` 파일을 실행하기 전에 **전자서명**을 확인하고, NVRAM의 허용 목록(db)에 있는 인증서로 서명된 것만 실행하는 기능이에요([B20] 해시와 암호 기초). 리눅스는 보통 이렇게 사슬을 이어요.

```
UEFI 펌웨어 ──(db의 Microsoft 서드파티 인증서로 확인)──▶ shim
shim ──(배포판 인증서로 확인)──▶ GRUB
GRUB/shim ──(배포판 인증서로 확인)──▶ 커널 ──(서명 확인)──▶ 커널 모듈
```

**shim**은 Microsoft가 서명해 준 작은 1단계 부트로더예요. 그 안에 배포판의 인증서가 들어 있어서, 펌웨어의 db를 건드리지 않고도 배포판이 자기 부트로더와 커널을 서명할 수 있어요. 사용자가 직접 키를 추가하는 MOK(Machine Owner Key)도 shim이 관리해요. 측정 부팅(TPM)과의 차이는 [B20]과 [13]에서 다뤄요.

## 대가: 단계마다 무엇을 얻고 잃나

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| BIOS | 단순함, 상태 없음, 옛 OS 호환 | 2TiB 한계(MBR), 파일시스템 모름, Secure Boot 없음 |
| UEFI | GPT, 파일 단위 부팅, NVRAM 부팅 항목, Secure Boot | **상태가 생김**(NVRAM 변수). 펌웨어가 커지고 복잡해짐 |
| initramfs | 어떤 루트 구성(LVM/ZFS/RAID/LUKS)이든 범용 커널로 부팅 | 한 단계 더. 설정을 바꾸면 다시 만들어야 함 |
| systemd 병렬 부팅 | 빠른 부팅, 명시적 의존 관계 | 순서와 의존을 잘못 적으면 "가끔만" 실패하는 문제 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| BIOS boot 파티션, ESP | [11] Proxmox 설치 프로그램이 부트용 파티션 두 개를 만들고 나머지를 LVM PV로 써요 |
| 리셋 벡터, 펌웨어, 장치 탐색, 부팅 순서, 부트로더, initramfs | [11] VM 부팅 6단계. QEMU는 펌웨어를 게스트 메모리에 넣기만 하고, 실행은 게스트 vCPU가 리셋 벡터에서 시작해요. 부팅 순서는 `boot: order=` → `bootindex` → fw_cfg로 펌웨어에 전달돼요 |
| BIOS vs UEFI | [11] SeaBIOS(`bios: seabios`, 상태 없음) vs OVMF(`bios: ovmf`, `efidisk0` 필요). "No bootable device"는 펌웨어가 부트로더를 못 찾은 단계예요 |
| NVRAM 변수, 옵션 ROM, Secure Boot | [13] §1: VM에는 플래시 칩이 없으니 EFI 디스크가 NVRAM 변수(부팅 항목, PK/KEK/db/dbx)를 저장해요. 옵션 ROM도 검증 대상이에요 |
| systemd 유닛·target·generator | [15] cloud-init의 generator + `ds-identify`, local(네트워크 전) → network → config → final 단계 |
| 커널 명령줄 | [33] IOMMU를 켜는 커널 옵션(`intel_iommu=on` 등)을 넣는 곳 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) 지금 UEFI로 부팅했나, BIOS로 부팅했나
ls /sys/firmware/efi 2>/dev/null && echo UEFI || echo BIOS
#   → 이 디렉터리가 있으면 UEFI로 부팅한 거예요.

# 2) UEFI 부팅 항목 (UEFI일 때)
efibootmgr -v
#   → BootOrder: 0003,0001,... 과 Boot0003* proxmox  HD(2,GPT,...)/File(\EFI\proxmox\grubx64.efi)
#     같은 줄이 보여요. 디스크의 몇 번째 파티션의 어떤 .efi인지 나와요.

# 3) 파티션 표 종류와 파티션
sudo fdisk -l /dev/sda
#   → "Disklabel type: gpt"(또는 dos=MBR), 그리고 "BIOS boot", "EFI System", "Linux LVM" 같은 Type이 보여요.
lsblk -o NAME,SIZE,FSTYPE,PARTTYPE,MOUNTPOINT
#   → ESP는 FSTYPE vfat, /boot/efi에 마운트돼 있는 경우가 많아요.

# 4) 커널 명령줄과 initramfs
cat /proc/cmdline
#   → BOOT_IMAGE=/boot/vmlinuz-... root=... ro quiet 형태
ls -lh /boot/
#   → vmlinuz-<버전>(커널)과 initrd.img-<버전>(initramfs)이 짝으로 있어요.
lsinitramfs /boot/initrd.img-$(uname -r) | grep -E 'lvm|zfs|virtio' | head
#   → initramfs 안에 LVM/ZFS 도구와 드라이버 모듈이 들어 있는 게 보여요. (Debian 계열)

# 5) systemd 부팅 시간과 순서
systemd-analyze
#   → Startup finished in 펌웨어 + 로더 + 커널 + 사용자 공간 시간이 나눠서 보여요.
#     (펌웨어·로더 시간은 UEFI에서만 보여요)
systemd-analyze critical-chain
#   → default.target까지 가장 오래 걸린 의존 사슬이 들여쓰기로 보여요.
systemctl get-default
#   → 보통 서버는 multi-user.target

# 6) generator가 만든 유닛
ls /run/systemd/generator/
#   → fstab에서 만들어진 -.mount, boot-efi.mount 같은 파일들이 보여요.

# 7) Secure Boot와 Proxmox 부트로더 관리
mokutil --sb-state
proxmox-boot-tool status        # Proxmox 노드에서
#   → 어떤 ESP를 관리하는지, grub인지 systemd-boot인지 나와요.
```

VM에서도 같은 명령이 그대로 통해요. `bios: ovmf`인 VM 안에서 `efibootmgr -v`를 치면 OVMF가 EFI 디스크에 저장해 둔 부팅 항목이 보이고, `seabios`인 VM에서는 `/sys/firmware/efi`가 없어요.

## 정리

- CPU는 **리셋 벡터**(x86은 0xFFFFFFF0)에서 펌웨어를 실행해요. **BIOS**는 첫 섹터만 읽고, **UEFI**는 GPT와 FAT를 이해해 ESP의 `.efi` 파일을 NVRAM 부팅 항목대로 실행해요.
- **MBR**은 512바이트 한 섹터에 부트 코드와 파티션 4개(약 2TiB 한계), **GPT**는 CRC가 붙은 헤더와 백업 사본을 가진 64비트 파티션 표예요. GPT+BIOS에는 **BIOS boot 파티션**, UEFI에는 **ESP**가 필요해요.
- **부트로더**(GRUB, systemd-boot)는 커널과 initramfs를 올리고 명령줄을 넘겨요. **initramfs**는 LVM/ZFS/RAID/LUKS 위의 진짜 루트를 마운트한 뒤 `switch_root`로 systemd에 넘겨요.
- **systemd**는 유닛 의존 관계로 병렬 부팅하고, **generator**는 부팅 초기에 유닛을 만들어 그래프를 바꿔요. **Secure Boot**는 펌웨어 → shim → GRUB → 커널로 서명 사슬을 이어요.

## 더 읽을거리

- UEFI Forum, *UEFI Specification* (GPT, 부팅 관리자, Secure Boot 장)
- 리눅스 커널 문서 *Documentation/admin-guide/initrd.rst*, *Documentation/filesystems/ramfs-rootfs-initramfs.rst*, *Documentation/admin-guide/kernel-parameters.rst*
- man 페이지: `bootup(7)`, `systemd.unit(5)`, `systemd.generator(7)`, `efibootmgr(8)`, `initramfs-tools(7)`
- GNU GRUB Manual (gnu.org/software/grub/manual)
- Proxmox VE Administration Guide, *Host Bootloader* 장

## 관련 글

- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
- [B10] PCI/PCIe 기초: BDF, BAR, 설정 공간, 토폴로지
- [B20] 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM
- [B21] LVM과 device-mapper: PV, VG, LV, thin pool


---

# 026. Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기

> 분류: 가상화 · 본편 11 · 원문(티스토리): https://nyam-dh.tistory.com/82

> **한 줄 요약**: Proxmox 설치는 "Debian을 깔고, 디스크를 LVM-thin이나 ZFS로 나누고, NIC를 브리지(`vmbr0`) 뒤로 옮기는" 일이에요. 첫 VM을 만들면 마법사의 각 칸이 `/etc/pve/qemu-server/VMID.conf`의 **키 한 줄**이 되고, 시작할 때 그 줄들이 QEMU 옵션이 돼요. 이 파일을 읽을 줄 알면 GUI 없이도 VM을 이해하고 고칠 수 있어요.

## 이 글에서 답할 질문

- 설치 프로그램은 디스크와 네트워크를 **왜 그런 모양으로** 만들어 놓을까요?
- enterprise 저장소와 no-subscription 저장소는 정확히 무엇이 다를까요?
- VM 설정 파일의 각 줄은 무슨 뜻이고, 왜 이런 형식일까요?
- "Start"를 누른 뒤 게스트 OS 커널이 뜨기까지 어떤 단계가 있을까요?

## 💡 비유로 먼저 잡기

Proxmox 설치는 **빈 건물에 공용 설비를 까는 일**이에요.

- 디스크 나누기는 **창고 칸막이**예요. 관리실(호스트 OS)이 쓸 칸과, 입주자(VM)에게 나눠 줄 창고(thin pool)를 미리 갈라 둬요.
- `vmbr0`는 **건물 공용 배전반**이에요. 바깥에서 들어온 선(물리 NIC)을 배전반에 꽂고, 각 집(VM)은 배전반 단자에서 선을 받아요. 관리실(호스트)은 배전반 몸체에 바로 붙어 있어요.
- `VMID.conf`는 **각 집의 시방서**예요. 방 몇 개(vCPU), 평수(메모리), 창고 위치(디스크)가 적혀 있고, 시공팀(qemu-server)은 이걸 보고 매번 똑같이 집을 지어요.

비유가 깨지는 지점이 있어요. 진짜 집은 한 번 지으면 끝이지만, VM은 **켤 때마다 시방서를 읽어서 새로 지어요.** 그래서 시방서를 고치면 다음 부팅부터 바로 다른 집이 돼요.

## 설치 프로그램이 하는 일

Proxmox VE ISO로 부팅하면 그래픽(또는 텍스트) 설치 프로그램이 몇 가지를 물어요. 질문 자체는 단순하지만, 각 답이 **나중에 바꾸기 어려운 구조**를 결정해요.

| 묻는 것 | 결과물 | 나중에 바꾸기 |
|---|---|---|
| 대상 디스크와 파일시스템 (ext4 / xfs / ZFS / btrfs) | 파티션, LVM 또는 ZFS 풀, 기본 스토리지 2개 | 어려움 (재설치 수준) |
| 국가, 시간대, 키보드 | 로캘, 시간대, apt 미러 선택 | 쉬움 |
| root 비밀번호, 이메일 | root 계정(PAM), 알림 받을 주소 | 쉬움 |
| 관리 NIC, 호스트 이름(FQDN), IP, 게이트웨이, DNS | `/etc/network/interfaces`의 `vmbr0`, `/etc/hosts`, `/etc/hostname` | 가능하지만 클러스터에서는 까다로움 |

### 디스크: 왜 "local"과 "local-lvm" 두 개가 생기나

ext4나 xfs를 고르면 설치 프로그램은 디스크를 이렇게 나눠요.

![설치 후 디스크와 네트워크 모양](assets/11-proxmox-install-first-vm/install-layout.png)

- 부트용 파티션(BIOS boot, EFI 시스템 파티션)
- 나머지 전부를 **LVM 물리 볼륨**으로 만들고, 그 위에 볼륨 그룹 `pve`를 만들어요. 그 안에 논리 볼륨 세 개가 생겨요.
  - `root`: 호스트 OS의 `/`. ext4나 xfs로 포맷돼요.
  - `swap`: 호스트 스왑.
  - `data`: **LVM-thin 풀**. 파일시스템이 없는 블록 공간이에요.

> 📌 **LVM 용어** ([B21] LVM과 device-mapper: PV, VG, LV, thin pool)
> - **PV**(물리 볼륨): LVM이 쓰도록 표시한 디스크나 파티션이에요.
> - **VG**(볼륨 그룹): PV 여러 개를 묶은 하나의 큰 공간 풀이에요. 여기서는 `pve`예요.
> - **LV**(논리 볼륨): VG에서 잘라 낸 가상 파티션이에요. `root`, `swap`, `data`가 LV예요.
> - **thin 풀**: 공간을 미리 떼어 주지 않고, 그 안의 볼륨이 **실제로 쓸 때** 조금씩 나눠 주는 특수한 LV예요.

그리고 이 두 영역이 Proxmox 스토리지 두 개로 등록돼요.

| 스토리지 ID | 종류 | 실제 위치 | 담는 것 |
|---|---|---|---|
| `local` | 디렉터리 (`dir`) | `/var/lib/vz` (root LV 안) | ISO 이미지, 컨테이너 템플릿, 백업 파일 |
| `local-lvm` | LVM-thin (`lvmthin`) | `pve/data` 풀 | VM 디스크, 컨테이너 루트 디스크 |

왜 굳이 둘로 나눌까요? **담는 것의 성격이 달라서**예요.

- ISO나 백업은 **파일**이에요. 파일시스템 위에 있어야 이름으로 찾고, 복사하고, 내려받을 수 있어요.
- VM 디스크는 **블록 장치**로 게스트에 보여야 해요. 파일시스템 위의 이미지 파일(qcow2)로 둘 수도 있지만, LVM-thin의 논리 볼륨을 그대로 넘기면 호스트 파일시스템이라는 층 하나를 건너뛰어요. 그리고 thin 풀이라서 **실제로 쓴 만큼만 공간을 차지하고**, 스냅샷도 블록 수준에서 떠요.

ZFS를 고르면 모양이 달라져요. `rpool`이라는 풀이 생기고, 호스트 `/`도 ZFS 데이터셋이 되고, VM 디스크용으로 `local-zfs`(zvol)가 등록돼요. 두 방식의 원리와 선택 기준은 [17] LVM-thin vs ZFS에서 다뤄요. 지금은 **"호스트용 파일 공간"과 "게스트용 블록 공간"을 나눈다**는 원칙만 기억하면 돼요.

> 💡 설치 화면의 고급 옵션에서 `hdsize`, `swapsize`, `maxroot`, `minfree`, `maxvz` 같은 값으로 각 영역의 크기를 조정할 수 있어요. 기본값은 디스크 크기에 따라 자동으로 계산돼요. 디스크가 작다면 root가 너무 커지지 않았는지, thin 풀이 충분한지 설치 전에 한 번 보는 게 좋아요.

### 네트워크: NIC에 IP를 주지 않고 브리지에 준다

설치가 끝나면 `/etc/network/interfaces`는 대략 이런 모양이에요.

```
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.1.10/24
        gateway 192.168.1.1
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0
```

눈여겨볼 점은 **물리 NIC(`eno1`)에는 IP가 없다**는 거예요. IP는 리눅스 브리지 `vmbr0`에 있고, `eno1`은 그 브리지의 포트 하나로 들어가요.

왜 이렇게 할까요? VM이 바깥 네트워크와 **같은 L2 세그먼트**(라우터를 거치지 않고 MAC 주소만으로 서로 닿는 범위, 쉽게 말해 같은 스위치·같은 공유기 아래)에 있어야 공유기에서 IP를 받고, 다른 PC가 VM에 바로 접속할 수 있어요. 그러려면 물리 NIC와 VM의 가상 NIC(tap)가 같은 스위치에 꽂혀 있어야 해요. 리눅스 브리지가 바로 그 소프트웨어 스위치예요. 호스트 자신은 그 스위치의 포트로 꽂히는 게 아니라, **브리지 인터페이스 `vmbr0` 자체**를 자기 네트워크 인터페이스로 써요. 그래서 IP가 `eno1`이 아니라 `vmbr0`에 붙어요. (그림의 오른쪽처럼 `eno1`, `tap`은 포트이고, 호스트는 브리지 몸체에 붙어 있어요.) 패킷 경로와 MAC 학습은 [20] Linux bridge와 tap에서 자세히 봐요.

### `/etc/hosts`: 사소해 보이지만 중요한 줄

설치 프로그램은 `/etc/hosts`에 이런 줄을 넣어요.

```
192.168.1.10 pve1.example.lan pve1
```

`pve-cluster`(pmxcfs)는 **자기 호스트 이름을 실제 IP로 풀 수 있어야** 정상 동작해요. 나중에 IP를 바꾸면서 이 줄을 같이 고치지 않으면, `/etc/pve`가 안 뜨고 웹 UI가 이상해지는 일이 생겨요. 호스트 이름이나 IP를 바꿀 때 `/etc/hosts`, `/etc/hostname`, `/etc/network/interfaces`를 함께 봐야 하는 이유예요.

## 저장소: enterprise vs no-subscription

설치 직후 `apt update`를 하면 **401 오류**가 나는 경우가 많아요. 기본으로 켜져 있는 enterprise 저장소가 구독 키를 요구하기 때문이에요.

### 무엇이 다른가: 코드가 아니라 "언제 받느냐"

| 저장소 | 접근 | 성격 |
|---|---|---|
| `pve-enterprise` | 구독 키 필요 | 가장 오래 검증된 패키지. 운영 환경 권장 |
| `pve-no-subscription` | 누구나 | enterprise보다 먼저 패키지가 올라옴. 테스트·비운영 용도로 안내됨 |
| `pvetest` | 누구나 | 개발자용 최신 패키지 |

세 저장소는 **기능이 다른 별개 제품이 아니에요.** 같은 소스에서 나온 패키지가 test → no-subscription → enterprise 순서로 흘러가요. no-subscription에서 문제가 발견되면 enterprise로 넘어가기 전에 고쳐져요. 구독자는 "검증 기간"과 기술 지원에 돈을 내는 셈이에요.

> 💡 이게 대가(trade-off)의 핵심이에요. no-subscription은 **새 기능과 수정을 더 빨리** 받는 대신, 드물게 회귀(regression)를 먼저 겪을 수 있어요. 홈랩에서는 대개 no-subscription이 합리적이고, 운영 환경이라면 enterprise의 검증 기간이 돈값을 해요.

### 파일로 보면

Proxmox VE 9(Debian 13 trixie)부터는 apt 저장소 설정이 deb822 형식의 `.sources` 파일이에요. 공식 문서 기준으로 이렇게 생겼어요.

```
# /etc/apt/sources.list.d/pve-enterprise.sources
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

```
# /etc/apt/sources.list.d/proxmox.sources
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

구독 없이 쓴다면 enterprise 파일에 `Enabled: no`를 추가하고, no-subscription 파일을 두면 돼요. Ceph 저장소(`ceph.sources`)도 같은 방식으로 enterprise/no-subscription이 나뉘어요. 웹 UI의 노드 → Updates → Repositories 화면에서도 같은 작업을 할 수 있어요. Proxmox VE 8(bookworm)은 한 줄짜리 `.list` 형식이었으니 버전에 맞는 문서를 보세요.

그리고 업데이트는 `apt upgrade`가 아니라 **`apt full-upgrade`**(또는 `dist-upgrade`)로 해요. Proxmox 패키지는 버전이 올라가며 새 의존 패키지를 끌어오는 일이 잦은데, `apt upgrade`는 새 패키지 설치가 필요한 업그레이드를 보류해서 일부만 올라간 어정쩡한 상태가 될 수 있어요.

## 첫 VM 만들기: 마법사의 칸은 설정 키다

웹 UI의 "Create VM" 마법사는 탭이 General, OS, System, Disks, CPU, Memory, Network, Confirm 순서예요. 각 탭이 하는 일은 결국 **설정 파일에 키를 쓰는 것**이에요.

| 탭 | 주로 쓰는 키 | 의미 |
|---|---|---|
| General | VMID, `name` | 클러스터 전체에서 유일한 번호, 표시 이름 |
| OS | `ide2: ...,media=cdrom`, `ostype` | 설치 ISO를 CD로 연결, 게스트 OS 종류 힌트 |
| System | `machine`, `bios`, `scsihw`, `agent` | 칩셋 종류, 펌웨어(SeaBIOS/OVMF), 디스크 컨트롤러, 게스트 에이전트 |
| Disks | `scsi0` 등 | 어느 스토리지에 얼마짜리 볼륨을, 어떤 옵션으로 |
| CPU | `sockets`, `cores`, `cpu` | vCPU 수와 CPU 모델 (12편) |
| Memory | `memory`, `balloon` | RAM 크기, 벌루닝 하한 (14편) |
| Network | `net0` | NIC 모델, MAC, 브리지, VLAN, 방화벽 |

Confirm 단계에서 API 호출 한 번이 나가고, pvedaemon이 디스크 볼륨을 만든 뒤 설정 파일을 써요.

## `VMID.conf` 해부

리눅스 VM 하나를 기본값 위주로 만들면 `/etc/pve/qemu-server/100.conf`는 대략 이런 모양이에요. (값은 예시이고, Proxmox 버전과 고른 옵션에 따라 키가 조금씩 달라요.)

![VMID.conf 한 장 해부](assets/11-proxmox-install-first-vm/conf-anatomy.png)

```
boot: order=scsi0;ide2;net0
cores: 2
cpu: x86-64-v2-AES
ide2: local:iso/debian-13-netinst.iso,media=cdrom
memory: 2048
meta: creation-qemu=...,ctime=...
name: deb01
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0,firewall=1
numa: 0
ostype: l26
scsi0: local-lvm:vm-100-disk-0,iothread=1,size=32G
scsihw: virtio-scsi-single
smbios1: uuid=...
sockets: 1
vmgenid: ...
```

### 형식의 규칙

- **한 줄에 키 하나**, `키: 값` 형식이에요.
- 값이 여러 하위 옵션을 가지면 **쉼표로 구분된 "property string"** 이에요. 예: `scsi0: local-lvm:vm-100-disk-0,iothread=1,size=32G`. 첫 칸은 기본 값(여기서는 볼륨), 나머지는 `이름=값`이에요.
- 디스크·NIC처럼 여러 개일 수 있는 장치는 **번호가 붙은 키**예요. `scsi0`, `scsi1`, `net0`, `net1`처럼요.

이 형식이 좋은 이유는 **스키마가 하나**라는 점이에요. Proxmox는 각 키를 Perl 안의 JSON Schema로 정의해요. 같은 정의로부터

- 설정 파일 파서와 검증기,
- REST API의 파라미터와 API 문서,
- `qm set --cores 4` 같은 CLI 옵션

이 모두 만들어져요. 그래서 **설정 키 이름 = API 파라미터 이름 = CLI 옵션 이름**이에요. `cores`를 알면 `qm set 100 --cores 4`도, API의 `cores` 파라미터도 바로 알 수 있어요.

### 줄 하나씩 읽기

| 키 | 읽는 법 | 시작할 때 일어나는 일 |
|---|---|---|
| `boot: order=scsi0;ide2;net0` | 부팅 시도 순서 | 각 장치의 `-device ...,bootindex=N`으로 번역돼 펌웨어에 전달 |
| `cores`, `sockets` | 소켓 1개 × 코어 2개 = vCPU 2개 | `-smp`. vCPU 스레드 2개 생성 |
| `cpu` | 게스트에게 보여줄 CPU 모델 | `-cpu`. CPUID가 결정됨 (12편) |
| `ide2: local:iso/...,media=cdrom` | `local` 스토리지의 ISO를 IDE CD-ROM으로 | 스토리지가 볼륨 ID를 파일 경로로 풀어 줌 |
| `memory: 2048` | MiB 단위 RAM | `-m 2048` |
| `meta` | 만든 시점의 QEMU 버전, 생성 시각 | 기록용. 기본값이 바뀌어도 옛 VM의 동작을 유지하는 판단에 쓰임 |
| `net0: virtio=MAC,bridge=vmbr0,firewall=1` | virtio NIC, 이 MAC으로, vmbr0에, 방화벽 켬 | tap 장치 + `virtio-net-pci`. 방화벽이 켜져 있으면 중간 브리지 추가 |
| `numa: 0` | 게스트에 NUMA 토폴로지를 보여주지 않음 | (12편) |
| `ostype: l26` | 리눅스 2.6 이후 커널 | 게스트 종류에 맞는 기본값 선택. Windows면 Hyper-V 기능 추가 (13편) |
| `scsi0: local-lvm:vm-100-disk-0,...` | `local-lvm` 스토리지의 `vm-100-disk-0` 볼륨 | `-drive`(백엔드) + `scsi-hd`(프론트엔드) |
| `scsihw: virtio-scsi-single` | 디스크마다 virtio-scsi 컨트롤러 하나씩 | 디스크별 iothread를 줄 수 있음 (18편) |
| `smbios1: uuid=...` | 게스트가 보는 시스템 UUID | `-smbios type=1,...`. 클론하면 새로 만들어짐 |
| `vmgenid` | VM Generation ID | 스냅샷 복원·클론 때 값이 바뀌어서, 게스트가 "나는 과거로 되돌려졌거나 복제됐다"를 알아챌 수 있게 하는 장치 |

> 💡 **vmgenid가 왜 필요할까요?** 게스트 입장에서 스냅샷 롤백은 "시간이 거꾸로 간" 사건인데, 스스로는 알 길이 없어요. 대표적인 피해자가 Windows의 Active Directory 도메인 컨트롤러예요. 롤백된 DC가 이미 다른 DC에 알린 변경 번호를 다시 쓰면 복제가 꼬여요(USN 롤백). vmgenid 값이 바뀐 걸 보면 DC는 자기 복제 ID를 새로 만들어 이 사고를 피해요. 리눅스 커널도 이 값의 변화를 보고 난수 생성기를 다시 섞어서, 클론끼리 같은 난수를 내지 않게 해요.

### 볼륨 ID: `스토리지:볼륨`

`local-lvm:vm-100-disk-0`은 경로가 아니라 **볼륨 ID**예요. 앞부분은 `/etc/pve/storage.cfg`에 정의된 스토리지 이름이고, 뒷부분은 그 스토리지 안의 볼륨 이름이에요. 실제 경로는 시작할 때 스토리지 플러그인이 알려 줘요.

이렇게 한 단계를 두는 이유는 **위치 독립성**이에요. 같은 이름의 공유 스토리지(NFS, Ceph)가 모든 노드에 있으면, 설정 파일을 한 글자도 안 고치고 VM을 다른 노드에서 켤 수 있어요. 노드마다 마운트 경로나 장치 이름이 달라도 상관없어요. 마이그레이션(30편)과 HA(31편)가 가능한 기반이에요.

`size=32G`는 **참고용 캐시 값**이에요. 실제 크기는 스토리지가 알아요. 둘이 어긋나면 `qm rescan`으로 다시 맞출 수 있어요.

### 파일 안의 다른 섹션들

설정 파일에는 대괄호로 시작하는 섹션이 붙을 수 있어요.

```
[PENDING]
memory: 4096

[before-upgrade]
parent: ...
snaptime: ...
...
```

- **`[PENDING]`**: 실행 중인 VM에 바로 적용할 수 없는 변경이 여기 쌓여요. 다음 재시작 때 본문으로 옮겨져요. 웹 UI에서 주황색으로 보이는 값이 이거예요. `qm pending 100`으로 볼 수 있어요.
- **`[스냅샷이름]`**: 스냅샷을 뜨면 그 시점의 설정 전체가 섹션으로 복사돼요. `parent`로 스냅샷 트리를 이어요. (19편)

> 💡 "설정 파일을 직접 고쳐도 되나요?" 됩니다. `/etc/pve`는 일반 파일처럼 편집할 수 있고, 다음 시작부터 반영돼요. 다만 웹 UI나 다른 작업과 동시에 고치면 한쪽 변경이 덮일 수 있어요. API는 설정과 함께 **digest**(설정 내용의 해시)를 주고받아서 "내가 읽은 뒤로 누가 바꿨나"를 확인해요. 손으로 고칠 땐 이 보호가 없으니 `qm set`을 쓰는 게 안전해요.

## Start에서 게스트 커널까지: VM 부팅 과정

[10] Proxmox란? 구조 한눈에에서 Start 버튼이 QEMU 프로세스가 되는 과정을 봤어요. 여기서는 **그 뒤**, QEMU가 뜬 다음 게스트 안에서 무슨 일이 일어나는지 볼게요.

![VM 부팅 과정](assets/11-proxmox-install-first-vm/boot-sequence.png)

1. **QEMU가 가상 하드웨어를 조립해요.** `machine` 키에 따라 칩셋(기본은 i440fx, `q35`면 PCIe 기반)을 만들고, 그 위에 `-device`로 장치를 꽂아요. 이 시점에서 게스트 메모리는 비어 있어요.
2. **펌웨어가 시작돼요.** QEMU는 펌웨어 이미지를 게스트 메모리 맨 위쪽의 ROM(또는 플래시) 영역에 **넣어 두기만** 해요. `bios` 키가 기본값(`seabios`)이면 SeaBIOS, `ovmf`면 UEFI 펌웨어(OVMF)예요. 그 코드를 실행하는 쪽은 QEMU가 아니라 **게스트의 vCPU**예요. vCPU는 실제 PC처럼 리셋 벡터에서 출발해 KVM 위에서 펌웨어 코드를 직접 실행해요. 그래서 그림에서 2단계부터는 "게스트" 띠 아래에 있어요.
3. **펌웨어가 장치를 찾아요.** PCI 버스를 훑어 디스크 컨트롤러, NIC, VGA를 찾고 초기화해요. 이 펌웨어 단계의 디스크 읽기는 펌웨어 안의 드라이버(SeaBIOS의 virtio-blk/virtio-scsi 드라이버 등)가 해요.
4. **부팅 순서를 따라 부트로더를 찾아요.** QEMU는 `boot: order=`를 각 장치의 `bootindex`로 바꿔서 **fw_cfg**라는 QEMU 전용 통로로 펌웨어에 넘겨요. 펌웨어는 그 순서대로 디스크의 MBR(또는 EFI 시스템 파티션), CD, PXE를 시도해요.
5. **부트로더가 커널을 올려요.** 설치 전이라면 CD의 설치 프로그램이, 설치 후라면 디스크의 GRUB이 리눅스 커널과 initramfs를 메모리에 올려요.
6. **게스트 커널이 자기 드라이버로 다시 장치를 잡아요.** 여기서부터 펌웨어 드라이버는 퇴장하고, 게스트 커널의 `virtio_scsi`, `virtio_net` 같은 드라이버가 같은 장치를 다시 초기화해요. 리눅스는 이 드라이버들을 기본으로 가지고 있어서 따로 설치할 게 없어요. Windows는 그렇지 않아서 13편의 문제가 생겨요.

> 📌 **부팅 용어** ([B22] PC 부팅 과정)
> - **리셋 벡터**(reset vector): CPU가 전원이 켜지거나 리셋된 직후 **무조건 처음 실행하는 주소**예요. x86에서는 4GiB 바로 아래(0xFFFFFFF0)이고, 펌웨어 ROM이 이 자리에 놓여요.
> - **fw_cfg**: QEMU가 펌웨어에게 "부팅 순서, 메모리 크기, ACPI 표" 같은 정보를 건네는 QEMU 전용 통로예요. 실제 PC에는 없는 장치예요.
> - **ESP**(EFI 시스템 파티션): UEFI 펌웨어가 부트로더 파일(`.efi`)을 찾는 FAT 파티션이에요. BIOS 방식의 MBR 부트 코드 자리에 해당해요.
> - **PXE**: 디스크 대신 **네트워크에서** 부트로더를 내려받아 부팅하는 방식이에요. NIC의 펌웨어(옵션 ROM)가 DHCP/TFTP로 파일을 받아요.
> - **initramfs**: 커널과 함께 메모리에 올라가는 작은 임시 루트 파일시스템이에요. 진짜 루트 디스크를 마운트하는 데 필요한 드라이버와 스크립트가 들어 있어요.

> 💡 그래서 "부팅이 안 돼요"를 디버깅할 때는 **어느 단계에서 멈췄는지**를 먼저 봐요. 콘솔에 펌웨어 화면조차 안 나오면 1~2단계(QEMU 시작 실패, 작업 로그 확인), "No bootable device"면 4단계(부팅 순서, 디스크 연결), 커널이 뜨다가 root를 못 찾으면 6단계(드라이버, 컨트롤러 종류)예요.

### SeaBIOS vs OVMF: 왜 기본은 SeaBIOS인가

| | SeaBIOS (`bios: seabios`, 기본) | OVMF (`bios: ovmf`) |
|---|---|---|
| 방식 | 전통 BIOS. MBR 부팅 | UEFI. EFI 시스템 파티션 부팅 |
| 상태 저장 | 없음 | 부팅 항목과 Secure Boot 키를 담는 **EFI 디스크**(`efidisk0`)가 필요 |
| Secure Boot | 불가 | 가능 |
| 필요한 경우 | 대부분의 리눅스, 옛 OS | Windows 11, Secure Boot, 일부 GPU 패스스루 |

SeaBIOS가 기본인 이유는 **상태가 없어서 단순**하기 때문이에요. 별도 디스크가 필요 없고, 거의 모든 OS가 BIOS 부팅을 지원해요. UEFI가 꼭 필요한 경우의 이야기는 [13] Windows VM 제대로 만들기에서 해요.

## Proxmox에서는

| 하고 싶은 것 | 방법 |
|---|---|
| 설정 보기 | `qm config 100` 또는 `cat /etc/pve/qemu-server/100.conf` |
| 설정 바꾸기 | `qm set 100 --memory 4096` (키 이름 = 옵션 이름) |
| 적용 대기 중인 변경 보기 | `qm pending 100` |
| 최종 QEMU 명령 보기 | `qm showcmd 100 --pretty` |
| CLI로 VM 만들기 | `qm create 101 --name test --memory 2048 --cores 2 --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-single --scsi0 local-lvm:32` |
| 스토리지 보기 | `pvesm status`, `cat /etc/pve/storage.cfg` |

`--scsi0 local-lvm:32`처럼 **`스토리지:숫자`** 를 주면 "그 스토리지에 32GiB짜리 새 볼륨을 만들라"는 뜻이에요. 만들고 나면 설정에는 실제 볼륨 이름(`local-lvm:vm-101-disk-0`)으로 바뀌어 저장돼요.

## 직접 확인해 보기

```bash
# 1) 설치 프로그램이 만든 디스크 구조
lsblk
vgs; lvs
#   → lsblk에서 디스크 아래 pve-root, pve-swap, pve-data(thin pool)가 보이는지 보세요.
#   → lvs의 Attr 칸에서 data는 thin pool("t"로 시작), VM 디스크는 thin volume("V")이에요.
#     Data% 칸이 thin pool이 실제로 얼마나 찼는지예요. 이 값이 100%에 가까워지면 위험해요. (17편)

# 2) 스토리지 정의와 상태
cat /etc/pve/storage.cfg
pvesm status
#   → local은 dir, local-lvm은 lvmthin 타입으로 나와요. content 줄에서 무엇을 담는지 보세요.

# 3) 네트워크: IP가 물리 NIC가 아니라 브리지에 있는가
ip -br addr
bridge link
#   → IP 주소가 vmbr0에 붙어 있고, eno1(등 물리 NIC)은 vmbr0의 포트로 보여야 해요.
#   → VM을 켜면 bridge link에 tap100i0 같은 포트가 하나 더 생겨요.

# 4) 저장소 설정
ls /etc/apt/sources.list.d/
apt update
#   → 401 Unauthorized가 enterprise.proxmox.com에서 나면 구독 없이 enterprise 저장소가 켜진 상태예요.

# 5) 설정 키가 QEMU 옵션으로 가는 길 따라가기
qm config 100
qm showcmd 100 --pretty | grep -E 'bootindex|-smp|-m |-cpu'
#   → boot: order=scsi0;ide2;net0 이 각 -device의 bootindex=100, 101, 102 같은 값으로
#     번역된 걸 볼 수 있어요. (숫자는 버전에 따라 다를 수 있어요. 순서만 보세요.)

# 6) PENDING 체험
qm set 100 --memory 4096      # VM이 켜진 상태에서
qm pending 100
#   → memory 줄에 현재 값과 대기 중인 값이 따로 보여요. 메모리 핫플러그가 꺼져 있으면
#     재시작 전까지 적용되지 않아요.

# 7) 볼륨 ID가 실제 경로로 풀리는 것 보기
pvesm path local-lvm:vm-100-disk-0
#   → /dev/pve/vm-100-disk-0 같은 블록 장치 경로가 나와요. qm showcmd의 -drive file= 값과 같아요.
```

## 정리

- 설치 프로그램은 디스크를 **호스트용 파일 공간(`local`)과 게스트용 블록 공간(`local-lvm` 또는 `local-zfs`)** 으로 나누고, IP를 물리 NIC 대신 **브리지 `vmbr0`** 에 줘요. VM이 바깥 네트워크와 같은 L2에 있기 위해서예요.
- enterprise와 no-subscription은 **같은 패키지가 도착하는 시점**이 달라요. 기능 차이가 아니라 검증 기간의 차이예요.
- `VMID.conf`는 한 줄 한 키, property string 형식이고, **설정 키 = API 파라미터 = CLI 옵션**이에요. 디스크는 경로가 아니라 **볼륨 ID**로 적혀서 노드 간 이동이 가능해요.
- VM 부팅은 QEMU 하드웨어 조립 → 펌웨어 → 부팅 순서(fw_cfg/bootindex) → 부트로더 → 게스트 커널의 드라이버 순서예요. 막혔을 때 어느 단계인지부터 봐요.

## 더 읽을거리

- Proxmox VE Administration Guide: "Installing Proxmox VE", "Package Repositories", "QEMU/KVM Virtual Machines", "Proxmox VE Storage" 장 (pve.proxmox.com/pve-docs)
- `qm(1)` 매뉴얼과 `qm.conf(5)` 매뉴얼: 설정 키 전체 목록
- QEMU 문서: "Firmware Configuration (fw_cfg) Device", `-device ...,bootindex` 설명
- SeaBIOS 프로젝트 문서 (seabios.org), TianoCore OVMF 문서

## 관련 글

- 선수 지식: [B21] LVM과 device-mapper: PV, VG, LV, thin pool / [B22] PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs / [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [19] 스냅샷은 복사가 아니다
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치


---

# 027. NUMA와 CPU 토폴로지

> 분류: 가상화 · 기초 지식 B11 · 원문(티스토리): https://nyam-dh.tistory.com/61

> **한 줄 요약**: 요즘 서버의 "CPU"는 **소켓 → 코어 → 하드웨어 스레드(SMT)** 의 계층이고, 메모리도 **어느 소켓(또는 칩 안 구역)의 메모리 컨트롤러에 붙어 있느냐**에 따라 거리가 달라요. 이 거리 차이가 **NUMA**예요. OS는 펌웨어가 주는 **SRAT** 표로 이 지도를 받아서, 스레드와 그 스레드가 쓰는 메모리를 가까이 두려고 해요. VM의 `numa`, `affinity` 설정은 이 지도를 VM에도 맞추는 일이에요.

## 이 글에서 답할 질문

- `lscpu`가 말하는 소켓, 코어, 스레드는 각각 무엇이고, "CPU 32개"는 정확히 무엇을 센 걸까요?
- 같은 RAM인데 왜 어떤 CPU에서는 느리게 읽힐까요? NUMA 노드는 어떻게 정해질까요?
- L1/L2/L3 캐시는 누가 누구와 나눠 쓰고, 그게 왜 스레드 배치에 중요할까요?
- OS는 이 구조를 어떻게 알아내고(SRAT), 우리는 어떻게 들여다볼까요(`lscpu`, `numactl`)?

## 💡 비유로 먼저 잡기

**캠퍼스가 둘인 회사**를 떠올려 보세요.

- 캠퍼스(소켓)마다 건물이 있고, 건물마다 **사무실(코어)** 이 여러 개 있어요. 사무실 하나에는 **책상이 두 개(SMT 스레드)** 놓여 있어서 두 사람이 같은 사무실 장비를 나눠 써요.
- 사무실마다 **개인 서랍(L1/L2 캐시)** 이 있고, 캠퍼스마다 **공용 자료실(L3 캐시)** 이 있어요.
- 진짜 문서 보관소(**메모리**)도 캠퍼스마다 따로 있어요. 내 캠퍼스 보관소는 걸어서 가지만, 다른 캠퍼스 보관소는 **셔틀(소켓 간 연결)** 을 타야 해요. 이게 NUMA예요.
- 인사팀(OS)은 캠퍼스 지도(SRAT)를 보고, 사람을 **자기 문서가 있는 캠퍼스**에 앉히려고 해요.

비유가 깨지는 곳도 있어요. 회사에서 셔틀은 몇십 분이 걸리지만, 원격 메모리는 지역 메모리보다 **대략 수십 % 정도** 느린 수준이에요(구조와 세대에 따라 달라요). "못 쓸 만큼 느린" 게 아니라, **쌓이면 티가 나는** 차이예요.

## 1. CPU의 계층: 소켓, 코어, 하드웨어 스레드

| 단위 | 정체 | 나눠 쓰는 것 |
|---|---|---|
| **소켓**(socket, package) | 메인보드에 꽂히는 CPU 칩 하나 | 보통 L3 캐시, 메모리 컨트롤러, 소켓 간 연결 |
| **코어**(core) | 명령을 실제로 실행하는 독립된 실행 장치 | 자기 L1·L2 캐시 |
| **하드웨어 스레드**(SMT, 인텔 이름은 Hyper-Threading) | 코어 하나가 **두 개의 명령 흐름**을 동시에 받는 것 | 같은 코어의 실행 유닛, L1·L2 캐시 |

리눅스가 "CPU 0, CPU 1, …"이라고 부르는 **논리 CPU**는 하드웨어 스레드 하나예요. 그래서 이렇게 계산돼요.

```
논리 CPU 수 = 소켓 수 × 소켓당 코어 수 × 코어당 스레드 수
예) 2소켓 × 16코어 × 2스레드 = 논리 CPU 64개
```

**SMT의 정체**를 조금 더 볼게요. 코어 안에는 덧셈기, 곱셈기, 메모리 읽기 장치 같은 실행 유닛이 여러 개 있어요. 명령 흐름 하나로는 이걸 다 채우지 못하는 순간(메모리를 기다리는 동안 등)이 많아요. SMT는 레지스터 세트를 두 벌 두고, 비는 유닛을 다른 흐름이 쓰게 해요.

- 얻는 것: 같은 코어에서 처리량이 **조금** 늘어요. 워크로드에 따라 다르고, 두 배가 되지는 않아요.
- 잃는 것: 두 스레드가 **실행 유닛과 L1/L2를 나눠 써요.** 둘 다 바쁘면 각자는 코어를 혼자 쓸 때보다 느려요. 그래서 "논리 CPU 2개 = 물리 코어 2개"로 계산하면 틀려요.
- 보안: 같은 코어를 나눠 쓰는 두 스레드는 서로의 캐시 흔적을 관찰할 수 있어서, 일부 부채널 공격의 통로가 돼요. 그래서 SMT를 끄라는 권고가 나오기도 해요.

같은 코어의 두 논리 CPU를 **형제(sibling)** 라고 불러요. 번호는 연속이 아닐 수 있어요. 흔한 배치는 "CPU 0과 CPU 32가 형제"처럼 절반씩 떨어진 모양이지만, 머신마다 다르니 꼭 확인해야 해요(뒤의 `lscpu -e`).

## 2. 캐시 계층: 가까울수록 작고 빠르다

CPU는 메모리를 직접 읽지 않고 **캐시**를 거쳐요. 캐시는 **캐시 라인**(x86에서 64바이트) 단위로 메모리 내용을 담아 둬요.

| 계층 | 위치와 공유 범위 | 크기 감각 | 속도 감각 |
|---|---|---|---|
| L1 (명령/데이터 따로) | 코어마다. SMT 형제끼리 공유 | 수십 KB | 몇 사이클 |
| L2 | 보통 코어마다 | 수백 KB ~ 몇 MB | 십여 사이클 |
| L3 (LLC, 마지막 단계 캐시) | 소켓 전체, 또는 칩 안의 코어 묶음(AMD의 CCX/CCD 같은 단위) | 수십 ~ 수백 MB | 수십 사이클 |
| 메모리(DRAM) | 메모리 컨트롤러 너머 | GB 단위 | 수백 사이클 수준 |

(수치는 세대와 제품에 따라 크게 달라서 "자릿수 감각"으로만 보세요.)

여기서 스레드 배치에 중요한 사실 두 가지가 나와요.

1. **캐시는 따뜻해야 빨라요.** 어떤 스레드가 코어 3에서 돌며 L1/L2를 자기 데이터로 채워 놨는데, 스케줄러가 코어 9로 옮기면 그 캐시는 처음부터 다시 채워야 해요. 이걸 **캐시가 식는다**고 해요.
2. **L3를 공유하는 범위가 한 단위예요.** 같은 L3 안에서 옮기면 L3에서 다시 찾을 수 있지만, L3가 다른 곳으로 옮기면 메모리까지 가야 해요.

## 3. NUMA: 메모리에도 거리가 있다

### 왜 생겼나

옛날 PC는 모든 CPU가 **하나의 메모리 컨트롤러**(노스브리지)를 거쳐 메모리에 갔어요. 어느 CPU에서 읽든 거리가 같았어요. 이걸 **UMA**(Uniform Memory Access)라고 해요. 그런데 코어가 늘수록 그 하나의 길목이 막혔어요.

해결책은 **메모리 컨트롤러를 CPU 칩 안으로 넣고, 소켓마다 자기 메모리를 붙이는 것**이었어요. 소켓이 늘면 메모리 대역폭도 같이 늘어요. 대신 다른 소켓에 붙은 메모리를 읽으려면 **소켓 간 연결**(인텔은 QPI/UPI, AMD는 Infinity Fabric 계열)을 건너가야 해요. 이렇게 **접근 비용이 위치에 따라 다른** 구조가 **NUMA**(Non-Uniform Memory Access)예요.

![2소켓 서버의 CPU 토폴로지와 NUMA](assets/B11-numa-cpu-topology/numa-topology.png)

### NUMA 노드

**NUMA 노드**는 "같은 거리로 접근하는 CPU들과 메모리의 묶음"이에요.

- 가장 흔한 경우: **소켓 하나 = 노드 하나**. 2소켓 서버면 노드 0, 노드 1이에요.
- 소켓 하나를 여러 노드로 나누는 경우도 있어요. 큰 칩 안에서도 메모리 컨트롤러가 여러 개라, 칩 안에서조차 가까운 쪽과 먼 쪽이 생기거든요. BIOS 설정으로 이걸 노드로 드러낼 수 있어요(AMD EPYC의 NPS 설정, 인텔의 Sub-NUMA Clustering 같은 이름).
- 단일 소켓 데스크톱은 대부분 **노드가 하나**예요. 이러면 NUMA를 신경 쓸 일이 거의 없어요.

### 원격 접근의 비용

원격 메모리 접근은 두 가지 면에서 손해예요.

| 비용 | 설명 |
|---|---|
| **지연** | 소켓 간 연결을 건너가니 한 번 읽는 데 더 오래 걸려요. 지역 접근보다 대략 수십 % 이상, 구조에 따라 더 커요 |
| **대역폭** | 소켓 간 연결은 모든 원격 접근이 **함께 나눠 쓰는 길**이에요. 원격 접근이 몰리면 여기가 막혀요 |

캐시가 대부분의 접근을 받아 주면 차이가 잘 안 보여요. 메모리를 넓게, 많이 읽는 워크로드(DB, 큰 VM)에서 드러나요.

### OS는 어떻게 아나: SRAT와 SLIT

OS는 CPU와 메모리의 소속을 스스로 알아낼 수 없어요. 부팅 때 **펌웨어(BIOS/UEFI)가 주는 ACPI 표**로 받아요.

| 표 | 담는 것 |
|---|---|
| **SRAT**(System Resource Affinity Table) | "이 CPU(APIC ID)들은 노드 0", "이 물리 주소 범위의 메모리는 노드 0" 같은 **소속** |
| **SLIT**(System Locality Information Table) | 노드 사이의 **상대 거리 표**. 자기 자신은 10, 원격은 그보다 큰 값(흔히 20 안팎) |

리눅스는 이 표를 읽어 `/sys/devices/system/node/node*`를 만들고, `numactl --hardware`가 마지막에 보여 주는 거리 표가 바로 SLIT 값이에요. 이 값은 실제 나노초가 아니라 **상대적인 비율**이에요.

## 4. OS가 NUMA를 다루는 방법

리눅스는 NUMA 지도를 받으면 두 가지를 해요.

**메모리 할당: first-touch**

기본 정책에서 페이지는 **처음 그 페이지를 건드린 스레드가 도는 노드**에서 할당돼요. `malloc`이나 `mmap`은 주소만 잡고, 실제 물리 페이지는 처음 접근할 때 붙거든요([B03] 가상 메모리, [B06] 시스템 콜과 사용자/커널 공간). 그래서 "누가 먼저 만졌나"가 메모리 위치를 정해요.

정책은 바꿀 수 있어요.

| 정책 | 뜻 |
|---|---|
| local (기본) | 지금 도는 노드에서. 모자라면 다른 노드로 넘어감 |
| bind | 지정한 노드에서만. 모자라면 회수하거나 실패 |
| preferred | 지정한 노드를 우선, 모자라면 다른 노드 |
| interleave | 여러 노드에 페이지를 번갈아. 대역폭을 고르게 쓰지만 평균 거리는 중간 |

**스케줄링: 노드 안에 머물기**

스케줄러는 부하를 나눌 때 **같은 코어의 형제 → 같은 L3 → 같은 노드 → 다른 노드** 순으로 "가까운 곳부터" 옮기는 계층(스케줄링 도메인)을 써요. 또 **자동 NUMA 밸런싱**(`kernel.numa_balancing`)이 켜져 있으면, 커널이 가끔 페이지 접근을 표본 조사해서 스레드를 메모리 쪽으로, 또는 메모리를 스레드 쪽으로 옮기기도 해요. 이 조사와 이동 자체에도 비용이 있어요.

## 5. 고정하기: affinity와 메모리 정책

자동 배치가 마음에 안 들면 직접 고정할 수 있어요.

| 도구 | 고정하는 것 | 예 |
|---|---|---|
| `taskset` | 스레드가 돌 수 있는 **CPU 집합**(CPU affinity) | `taskset -c 0-7 명령` |
| `numactl` | CPU 노드와 **메모리 노드**를 함께 | `numactl --cpunodebind=0 --membind=0 명령` |
| cgroup cpuset | 그룹 단위로 CPU·메모리 노드 집합 | systemd의 `AllowedCPUs=` 같은 설정 |

affinity는 새로 만든 스레드에 **상속**돼요. 그래서 프로세스를 시작할 때 묶으면 그 안의 모든 스레드가 같은 집합에 들어가요.

## 대가: 지역성 vs 유연성

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| 아무것도 안 함 (기본) | 스케줄러가 부하를 자유롭게 분산 | 큰 프로세스는 노드를 넘나들며 원격 접근이 생길 수 있음 |
| CPU 고정 (affinity) | 캐시가 따뜻하게 유지, 지연의 흔들림 감소 | 묶은 CPU가 바쁘면 다른 CPU가 놀아도 못 감 |
| 메모리 bind | 원격 접근 제거 | 그 노드 메모리가 모자라면 스왑·OOM 위험. 다른 노드 메모리가 남아도 못 씀 |
| interleave | 대역폭 고르게 사용 | 모든 접근의 평균 거리가 늘어남 |
| SMT 끄기 | 형제 간 간섭·부채널 제거 | 처리량 일부 감소, 논리 CPU 수 절반 |

핵심 질문은 하나예요. **"이 작업이 노드 하나 안에 들어가나?"** 들어가면 한 노드 안에 모아 두는 게 이득이고, 안 들어가면 OS가 노드 구조를 알게 해 줘야 해요.

## 가상화와의 연결

VM에게 이 문제는 **두 겹**이에요. 호스트에서 vCPU 스레드와 게스트 메모리가 어느 노드에 있느냐, 그리고 게스트 OS가 자기 아래 구조를 어떻게 알고 있느냐예요.

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 소켓 × 코어 × 스레드 | [12] Proxmox의 `sockets × cores`는 **게스트가 보는 그림**일 뿐, 호스트에서는 vCPU 스레드 N개예요. QEMU가 CPUID 토폴로지 정보와 ACPI 표로 그림을 그려 줘요 |
| L3 공유, 캐시가 식는 문제 | [12] 게스트 스케줄러는 "같은 소켓 코어끼리 캐시 공유"를 가정하지만, vCPU가 실제로 어느 코어에서 도는지는 호스트가 바꾸니 피닝 없이는 그 가정이 맞지 않아요 |
| NUMA 노드, 원격 접근 비용 | [34] 가상화 비용 네 가지 중 하나가 원격 메모리예요. VM이 호스트 노드 하나보다 크면 문제가 돼요 |
| SRAT | [12] `numa: 1`을 켜면 QEMU가 **가상 SRAT**를 만들어 게스트에게 가상 NUMA 노드를 알려요. 물리 서버에서 BIOS가 하던 일을 QEMU가 해요 |
| 메모리 정책 bind | [12] `numa0: ...,hostnodes=0,policy=bind`는 "이 가상 노드의 메모리는 호스트 노드 0에서만"이라는 뜻이에요. 이 글의 bind 정책이에요 |
| affinity, 상속 | [12]·[34] `affinity: 0-7`은 qemu-server가 `taskset`으로 QEMU를 띄우는 것이라, vCPU뿐 아니라 QEMU의 모든 스레드가 그 집합을 상속해요 |
| SMT 형제 | [34] 피닝할 때 형제 관계를 모르고 두 vCPU를 한 코어의 두 스레드에 묶으면, "코어 2개"를 준 줄 알았는데 사실상 코어 하나를 나눠 쓰게 돼요 |

정리하면 큰 VM의 정석은 이래요. **호스트 노드 구조를 확인 → VM이 노드 하나에 들어가면 그 노드의 CPU로 묶기 → 넘치면 가상 NUMA를 켜서 게스트 노드를 호스트 노드에 하나씩 대응시키기**예요.

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요. `numactl`이 없으면 같은 이름의 패키지를 설치해요.

```bash
# 1) 요약: 소켓, 코어, 스레드, NUMA 노드
lscpu
#   → "Socket(s)", "Core(s) per socket", "Thread(s) per core"를 곱하면 "CPU(s)"가 돼요.
#     "NUMA node(s)"와 "NUMA node0 CPU(s): 0-15,32-47" 같은 줄이 노드별 논리 CPU 번호예요.
#     아래쪽 "L1d", "L2", "L3" 줄에 캐시 크기와 개수(instances)가 보여요.

# 2) 논리 CPU 하나하나의 소속
lscpu -e
#   → CPU, NODE, SOCKET, CORE 열이 보여요. CORE 값이 같은 두 CPU가 SMT 형제예요.
#     L1d:L1i:L2:L3 열은 캐시 번호예요. L3 번호가 같은 CPU끼리 L3를 공유해요.

# 3) 형제 관계를 직접 보기
cat /sys/devices/system/cpu/cpu0/topology/thread_siblings_list
#   → "0,32"나 "0-1" 같은 형태로, cpu0과 같은 코어를 쓰는 논리 CPU가 나와요.

# 4) NUMA 노드별 CPU, 메모리, 거리 표
numactl --hardware
#   → 노드마다 "cpus:", "size:", "free:" 줄이 나오고, 마지막에 거리 표(SLIT)가 나와요.
#     대각선이 10이고 나머지가 더 큰 값이면 NUMA 구조예요. 노드가 하나면 표도 한 칸이에요.

# 5) 노드별 메모리 할당 통계
numastat
#   → numa_hit(원하던 노드에서 할당), numa_miss/numa_foreign(다른 노드로 밀려남) 같은 카운터예요.
#     miss가 계속 늘면 노드 메모리가 모자라 원격 할당이 일어나고 있다는 신호예요.

# 6) 자동 NUMA 밸런싱이 켜져 있는지
cat /proc/sys/kernel/numa_balancing
#   → 1이면 켜짐(노드가 하나인 머신에서는 의미가 없어요).
```

Proxmox 노드에서 VM 하나를 켜 두고 보면 VM과 NUMA의 관계가 보여요. `100`은 VM ID예요.

```bash
PID=$(cat /var/run/qemu-server/100.pid)

# 7) VM 메모리가 어느 노드에 있나
numastat -p $PID
#   → 노드별로 이 프로세스가 쓰는 메모리(MB)가 나와요. 한 노드에 몰려 있는지,
#     여러 노드에 흩어져 있는지 보세요.

# 8) QEMU 스레드가 돌 수 있는 CPU 집합과, 지금 도는 CPU
taskset -cp $PID
ps -T -p $PID -o spid,psr,comm
#   → taskset은 허용 CPU 목록(affinity 미설정이면 전체)이에요.
#     psr 칸은 각 스레드가 마지막으로 돈 논리 CPU 번호예요. lscpu -e의 NODE 열과 맞춰 보면
#     vCPU 스레드가 어느 노드에서 돌고 있는지 알 수 있어요.
```

## 정리

- 리눅스의 "CPU"는 **하드웨어 스레드**예요. 논리 CPU 수는 소켓 × 코어 × 스레드이고, SMT 형제 둘은 코어 하나의 실행 유닛과 L1/L2를 나눠 써요.
- 캐시는 **L1/L2(코어) → L3(소켓이나 코어 묶음)** 순으로 넓게 공유돼요. 스레드를 멀리 옮길수록 캐시가 식어요.
- **NUMA**는 메모리 컨트롤러가 소켓(또는 칩 안 구역)마다 있어서 생기는 거리 차이예요. 원격 접근은 지연과 공유 대역폭 면에서 손해예요.
- OS는 펌웨어의 **SRAT**(소속)와 **SLIT**(거리)로 지도를 받고, first-touch 할당과 노드 단위 스케줄링으로 지역성을 지켜요. 필요하면 `taskset`/`numactl`로 고정해요.
- 고정은 지역성을 얻고 유연성을 내주는 거래예요. **작업이 노드 하나에 들어가는지**가 판단 기준이에요.

## 더 읽을거리

- 리눅스 man 페이지: `numactl(8)`, `taskset(1)`, `lscpu(1)`, `numa(7)`, `set_mempolicy(2)`
- 리눅스 커널 문서: *Documentation/admin-guide/mm/numa_memory_policy.rst*, *Documentation/mm/numa.rst*
- ACPI 스펙(UEFI Forum): SRAT, SLIT 절
- U. Drepper, *What Every Programmer Should Know About Memory*, 2007 (캐시와 NUMA의 고전 해설)

## 관련 글

- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트
- [B03] 가상 메모리: 페이지 테이블과 TLB
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B17] systemd, cgroup, 스케줄러 기초
- [B26] 부채널 공격 기초: Spectre, 타이밍, Rowhammer


---

# 028. 부채널 공격 기초: Spectre, 타이밍, Rowhammer

> 분류: 가상화 · 기초 지식 B26 · 원문(티스토리): https://nyam-dh.tistory.com/76

> **한 줄 요약**: **부채널 공격**(side-channel attack)은 데이터를 직접 읽지 않고, **얼마나 오래 걸렸나** 같은 부수 효과를 재서 비밀을 알아내는 공격이에요. CPU는 성능을 위해 **캐시**와 **투기 실행**을 쓰는데, 둘 다 흔적을 남겨요. Spectre·Meltdown·MDS 계열은 이 흔적으로 권한 경계(프로세스, 커널, **VM**)를 넘어 메모리를 엿봐요. 완화책은 흔적을 지우거나 공유를 끊는 것이라 **성능 비용**이 따르고, KSM 같은 메모리 공유나 SMT(하이퍼스레딩)도 같은 이유로 위험 요소가 돼요.

## 이 글에서 답할 질문

- 시간을 재는 것만으로 어떻게 남의 데이터를 알아낼 수 있을까요?
- 투기 실행은 무엇이고, Spectre와 Meltdown은 그걸 어떻게 악용할까요?
- KPTI, IBRS/IBPB, md-clear 같은 완화책은 무엇을 지우고, 왜 느려질까요?
- 같은 호스트의 VM끼리 메모리를 공유(KSM)하거나 코어를 공유(SMT)하면 왜 위험할까요? Rowhammer는 또 뭘까요?

## 💡 비유로 먼저 잡기

**호텔 금고 다이얼**을 떠올려 보세요.

- 금고의 비밀번호는 볼 수 없어요. 그런데 다이얼을 돌릴 때 **맞는 숫자에서만 아주 작게 "딸깍"** 소리가 난다면? 소리(부수 효과)만으로 번호를 알아낼 수 있어요. 이게 부채널이에요.
- **투기 실행**은 성격 급한 직원이에요. 손님이 금고를 열어도 되는 사람인지 확인이 끝나기도 전에 **일단 금고를 열어 물건을 꺼내 봐요.** 확인 결과 "안 되는 사람"이면 물건을 도로 넣고 없던 일로 해요. 그런데 **꺼내면서 바닥에 남은 발자국(캐시)** 은 그대로예요.
- 공격자는 그 발자국을 보고 어떤 물건이 꺼내졌는지 알아내요.

비유가 깨지는 곳도 있어요. 실제 공격은 "딸깍" 하나가 아니라 **수십~수백 나노초 차이**를 수없이 반복해 재서 통계로 비트를 뽑아내요. 그래서 느리지만, 자동화하면 충분히 실용적이에요.

## 1. 부채널이란: 정상 경로 밖으로 새는 정보

보안 경계는 보통 "읽을 권한이 있나"를 막아요. 페이지 테이블의 권한 비트([B03] 가상 메모리), 사용자/커널 모드([B01] CPU 권한 수준), VM 경계([04] VT-x와 메모리 가상화)가 그래요. 부채널은 이 문을 열지 않아요. 대신 **같은 하드웨어를 함께 쓰면서 생기는 부수 효과**를 관찰해요.

| 부채널 | 관찰하는 것 |
|---|---|
| **타이밍** | 연산이나 메모리 접근이 걸린 시간 |
| 전력, 전자기파 | 소비 전력 패턴 (주로 물리 접근이 필요) |
| 자원 경쟁 | 같은 코어·캐시·메모리 버스를 쓸 때 서로 느려지는 정도 |

가상화에서 문제가 되는 건 거의 **타이밍과 자원 경쟁**이에요. VM끼리 **같은 CPU 코어, 같은 캐시, 같은 메모리**를 나눠 쓰니까요.

## 2. 캐시 타이밍: 가장 기본적인 측정 도구

CPU 캐시에 있는 데이터는 수 나노초에 읽히고, 메모리(DRAM)까지 가면 그보다 수십 배 오래 걸려요(정확한 값은 CPU마다 달라요). 이 차이는 프로그램이 직접 잴 수 있어요. 그래서 **"어떤 주소가 캐시에 있나?"** 를 시간으로 알아낼 수 있어요.

대표적인 기법 두 가지예요.

| 기법 | 방법 | 전제 |
|---|---|---|
| **Flush+Reload** | ① 공유 메모리의 줄을 캐시에서 비움(`clflush`) ② 피해자가 일하게 둠 ③ 그 줄을 다시 읽으며 시간 측정. 빠르면 **피해자가 그 줄을 건드린 것** | 공격자와 피해자가 **같은 물리 페이지**를 공유해야 함 |
| **Prime+Probe** | ① 캐시의 한 구역(set)을 내 데이터로 채움 ② 피해자가 일하게 둠 ③ 내 데이터를 다시 읽음. 느려진 칸은 **피해자가 밀어낸 것** | 공유 메모리 불필요. 같은 캐시만 공유하면 됨 |

Flush+Reload의 전제가 중요해요. **물리 페이지를 공유**해야 해요. 다른 VM과 물리 페이지를 공유하는 일이 언제 생길까요? 바로 **KSM**이 같은 내용의 페이지를 합칠 때예요(6절).

## 3. 투기 실행: 흔적을 남기는 "되돌린 실행"

현대 CPU는 명령을 순서대로 하나씩 끝내지 않아요. 앞 명령의 결과를 기다리는 동안 **뒤의 명령을 미리 실행**해 둬요(비순차 실행, out-of-order). 분기(`if`)를 만나면 결과가 나오기 전에 **분기 예측기**가 고른 쪽을 미리 실행해요. 이걸 **투기 실행**(speculative execution)이라고 해요.

- 예측이 맞으면 미리 해 둔 결과를 그대로 써서 빨라요.
- 예측이 틀리면 결과를 **버리고**(레지스터를 되돌리고) 맞는 쪽을 다시 실행해요. 프로그램 입장에서는 아무 일도 없었던 것처럼 보여요.

문제는 "버린다"가 **아키텍처 상태**(레지스터, 메모리 값)만 되돌린다는 점이에요. 투기 실행 중에 메모리를 읽느라 **캐시에 올라온 줄**은 그대로 남아요. 이걸 **마이크로아키텍처 상태**라고 해요. 2절의 캐시 타이밍으로 이 흔적을 읽으면, 되돌려진 실행이 **무엇을 읽었는지** 알 수 있어요.

![투기 실행이 캐시에 남긴 흔적을 타이밍으로 읽는 과정 (Spectre v1)](assets/B26-side-channel-attacks/spectre-cache.png)

## 4. 주요 취약점 계열

2018년 1월 Spectre와 Meltdown이 공개된 뒤, 같은 뿌리의 변종이 계속 나왔어요. 세부 이름보다 **"무엇을 속여서, 어디의 데이터를"** 로 묶어 보면 정리가 돼요.

| 계열 | 원리 (한 줄) | 넘는 경계 | 대표 완화 |
|---|---|---|---|
| **Spectre v1** (bounds check bypass) | 분기 예측을 속여 배열 범위 검사 **전에** 범위 밖을 읽게 함 | 같은 주소 공간 안 (샌드박스, 커널 내부) | 코드 수정(배리어, 인덱스 마스킹) |
| **Spectre v2** (branch target injection) | 간접 분기 예측기를 훈련시켜 피해자가 **공격자가 고른 코드**로 투기 점프하게 함 | 프로세스↔프로세스, 사용자↔커널, **게스트↔호스트** | retpoline, IBRS/eIBRS, IBPB, STIBP |
| **Meltdown** (rogue data cache load) | 권한 검사 결과가 나오기 전에 **커널 메모리** 값이 투기로 쓰임 | 사용자→커널 | **KPTI** (사용자 모드에서 커널 매핑을 뺌) |
| **Spectre v4** (speculative store bypass) | 앞의 저장이 끝나기 전에 뒤의 읽기가 **옛 값**을 투기로 읽음 | 같은 주소 공간 안 | **SSBD** |
| **L1TF** (Foreshadow) | "없는" 페이지 테이블 항목으로도 **L1 캐시 내용**이 투기로 읽힘 | 게스트→호스트, VM↔VM, SGX | VM 진입 시 L1D 비우기, SMT 끄기 |
| **MDS** 계열 (RIDL, Fallout, ZombieLoad 등) | CPU 내부 **버퍼**(필 버퍼, 저장 버퍼 등)에 남은 남의 데이터가 투기로 샘 | 모든 경계. 같은 코어의 SMT 형제 사이도 | **md-clear**(경계를 넘을 때 `VERW`로 버퍼 비우기), SMT 끄기 |

여기에 이후 Retbleed, Downfall, Inception 같은 변종이 더 있어요. 어떤 CPU가 어떤 것에 취약한지는 **세대와 마이크로코드에 따라 달라서**, 리눅스 커널이 부팅 때 직접 판정해 보여 줘요(직접 확인 1번).

> 💡 가상화에서 특히 무서운 건 **게스트→호스트, VM↔VM** 줄이에요. 남의 VM이나 하이퍼바이저의 메모리를 엿볼 수 있으면, 클라우드의 가장 기본적인 약속(격리)이 깨지니까요.

## 5. 완화책과 그 비용

완화책은 크게 세 가지 방향이에요. **흔적을 지우기, 예측기를 격리하기, 공유를 끊기.**

| 완화책 | 하는 일 | 비용이 드는 이유 |
|---|---|---|
| **KPTI** | 사용자 모드에서 도는 동안 커널 매핑 대부분을 페이지 테이블에서 뺌 | 시스템 콜·인터럽트마다 **CR3를 바꿈** → TLB가 비워짐. **PCID**가 있으면 TLB 항목에 꼬리표를 달아 비우지 않아도 돼서 비용이 크게 줄어요([B03] 가상 메모리) |
| **retpoline** | 간접 분기를 예측기가 못 쓰는 형태로 컴파일 | 간접 분기가 조금 느려짐 |
| **IBRS / eIBRS** | 권한이 높은 쪽의 간접 분기 예측을 낮은 쪽 훈련에서 격리 | 옛 IBRS는 켜고 끄는 비용이 큼. 최신 CPU의 eIBRS는 상시 켜 두어 싸요 |
| **IBPB** | 분기 예측 기록을 **통째로 비움**. 프로세스나 VM을 바꿀 때 씀 | 비운 뒤 예측기가 다시 배워야 해서 전환 직후 느림 |
| **STIBP** | SMT 형제 스레드 사이의 예측기 공유를 막음 | 같은 코어의 두 스레드가 다 느려질 수 있음 |
| **SSBD** | 저장-적재 우회 투기를 끔 | 메모리 접근이 많은 코드가 느려짐. 보통 요청한 프로세스만 켬 |
| **md-clear** (`VERW`) | 커널→사용자, 호스트→게스트로 넘어갈 때 CPU 내부 버퍼를 비움 | 경계를 넘을 때마다 추가 명령 |
| **L1D flush** | VM에 들어갈 때 L1 데이터 캐시를 비움 | VM entry마다 캐시를 잃음 |
| **SMT 끄기** | 한 코어에 두 스레드를 같이 안 돌림 | 논리 CPU가 절반으로 |

비용은 워크로드에 따라 크게 달라요. **경계를 자주 넘는**(시스템 콜, 인터럽트, VM exit가 잦은) 워크로드일수록 많이 느려지고, 계산만 오래 하는 워크로드는 거의 차이가 없어요. 리눅스는 `mitigations=off` 커널 옵션으로 이걸 한꺼번에 끌 수 있지만, 신뢰할 수 없는 코드나 VM이 같이 도는 호스트에서는 쓰면 안 돼요.

### 게스트도 완화책을 써야 한다

게스트 커널도 **자기 안의 프로세스끼리** 지켜야 해요. 그런데 게스트 커널이 IBRS, SSBD, md-clear 같은 기능을 쓰려면 **CPU에 그 기능이 있다는 걸 CPUID로 알아야** 해요([B02] x86 레지스터 기초의 CPUID). 하이퍼바이저가 가상 CPU 모델에서 그 비트를 숨기면 게스트는 완화책을 못 켜거나, 더 비싼 대체 방법을 써요. 이게 [12]의 "보안 완화 플래그"가 존재하는 이유예요.

## 6. 메모리 공유와 부채널: KSM

KSM은 VM들 사이의 같은 페이지를 **물리 페이지 하나로** 합쳐요([B23] 리눅스 메모리 관리, [14]). 이건 두 가지 부채널을 열어요.

1. **쓰기 시간(CoW) 부채널.** 합쳐진 페이지에 쓰면 복사가 일어나 눈에 띄게 느려요. 공격자는 "피해자에게 있을 법한 페이지"를 만들어 두고, 시간이 지난 뒤 써 보며 시간을 재요. 느리면 **피해자에게도 그 페이지가 있다**는 뜻이에요. 어떤 소프트웨어·버전을 쓰는지 알아낼 수 있어요.
2. **Flush+Reload의 전제 충족.** 2절에서 Flush+Reload는 물리 페이지 공유가 필요했어요. KSM이 공격자와 피해자의 페이지를 합치면 그 전제가 생겨요. 공유 라이브러리 코드 페이지를 통해 암호 라이브러리의 실행 흐름을 엿보는 공격이 연구됐어요.

## 7. Rowhammer: 읽기만으로 남의 비트를 뒤집기

지금까지는 **읽어 내는** 공격이었어요. **Rowhammer**는 **바꾸는** 공격이에요.

- DRAM은 작은 축전기에 전하를 담아 비트를 저장하고, 셀들이 **행(row)** 으로 촘촘히 붙어 있어요.
- 한 행을 아주 빠르게 **반복해서 활성화**(읽기)하면, 전기적 간섭으로 **이웃 행의 비트가 뒤집힐** 수 있어요. 2014년 Kim 외의 논문(ISCA 2014)이 일반 DRAM 모듈에서 이걸 보였어요.
- 공격자는 **자기 메모리만 읽는데도** 옆에 있는 남의 메모리(예: 페이지 테이블, 다른 VM의 데이터)를 바꿀 수 있어요.

가상화와 엮이면 더 위험해요. 공격자가 "뒤집고 싶은 데이터가 내 메모리 바로 옆 행에 놓이도록" 만드는 게 어렵거든요. 그런데 **메모리 중복 제거**(KSM)를 쓰면, 공격자가 피해자의 페이지와 같은 내용을 만들어서 **합쳐진 물리 페이지**를 자기가 고른 위치에 오게 할 수 있어요. *Flip Feng Shui*(Razavi 외, USENIX Security 2016)가 이 방법으로 다른 VM의 암호 키 관련 데이터를 바꾸는 걸 보였어요.

완화책으로는 ECC 메모리(한 비트 오류 정정. 여러 비트가 뒤집히면 못 막을 수 있음), 메모리 컨트롤러의 갱신 주기 단축, DRAM 내부의 TRR(Target Row Refresh) 등이 있지만, **어느 것도 완전하다고 증명되지는 않았어요.**

## 대가: 성능을 위한 공유가 곧 공격 면

| 성능 기능 | 공유하는 것 | 생기는 부채널 | 끄면 잃는 것 |
|---|---|---|---|
| 캐시 | 캐시 줄 (특히 LLC는 코어 간 공유) | 캐시 타이밍 | 끌 수 없음. 파티셔닝(CAT 등)으로 일부 분리 |
| 투기 실행 | 분기 예측기, 내부 버퍼 | Spectre·MDS 계열 | 끌 수 없음. 완화책으로 경계마다 비용 |
| SMT | 한 코어의 L1 캐시·버퍼·예측기 | 같은 코어 형제 간 누출 (L1TF, MDS) | 논리 CPU 절반 |
| KSM | 물리 페이지 | CoW 타이밍, Flush+Reload, Rowhammer 조준 | 메모리 절약 |
| 촘촘한 DRAM | 이웃 셀 | Rowhammer | 대체로 선택지 없음 |

공통 원리는 하나예요. **공유는 성능을 주고, 공유는 관찰 통로를 준다.** 그래서 판단 기준도 하나예요. **같은 하드웨어 위의 이웃을 신뢰하는가?**

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 게스트도 CPUID로 완화 기능을 알아야 함 | [12] Proxmox CPU 타입에 `flags=+spec-ctrl;+pcid` 같은 플래그를 덧붙이는 이유. `spec-ctrl`은 IBRS·IBPB, `ssbd`는 Spectre v4 완화, `pcid`는 KPTI 비용 감소, `md-clear`는 MDS 완화예요 |
| `host` 타입과 완화책 | [12] `cpu: host`는 호스트의 완화 관련 비트를 그대로 보여 줘요. [34] 그래서 `host`가 보안 완화 비용을 줄이지만, 이종 CPU 간 마이그레이션은 어려워져요 |
| KPTI와 PCID | [34] `pcid` 플래그가 없으면 게스트의 KPTI가 시스템 콜마다 TLB를 비워서 비싸져요 |
| KSM의 CoW 타이밍, Flush+Reload, Rowhammer | [14] KSM 보안 절. 호스팅 서비스라면 KSM을 끄라는 Proxmox 문서의 권고, *Flip Feng Shui*와 *Dedup Est Machina* 논문이 6·7절 이야기예요 |
| SMT 형제 공유 | [34] pinning할 때 하이퍼스레딩 형제를 고려하라는 이야기는 성능뿐 아니라 L1TF·MDS 관점에서도 의미가 있어요. 신뢰하지 않는 두 VM을 같은 코어의 형제 스레드에 두지 않는 게 안전해요 |
| VM exit와 완화 비용 | [04] VM exit/entry가 경계 넘기라서, IBPB·md-clear·L1D flush 같은 비용이 VM 전환마다 더해질 수 있어요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드, 또는 VM 안에서 해 볼 수 있어요.

```bash
# 1) 이 CPU가 어떤 취약점에 해당하고, 어떤 완화가 켜졌나
grep -r . /sys/devices/system/cpu/vulnerabilities/
#   → 파일마다 "Not affected", "Vulnerable", "Mitigation: PTI" 같은 한 줄이 나와요.
#     meltdown, spectre_v1, spectre_v2, spec_store_bypass, l1tf, mds ... 항목을 보세요.
#     VM 안과 호스트에서 비교하면, CPU 타입에 따라 게스트의 판정이 달라지는 게 보여요.

# 2) 완화 관련 CPU 기능 비트
grep -o -w -E 'pcid|ibrs|ibpb|stibp|ssbd|md_clear|spec_ctrl|flush_l1d' /proc/cpuinfo | sort -u
#   → VM 안에서 이 목록이 호스트보다 짧다면, CPU 타입이 그 비트를 숨기고 있는 거예요.

# 3) SMT(하이퍼스레딩) 상태
cat /sys/devices/system/cpu/smt/control     # on / off / notsupported 등
lscpu | grep -i 'thread(s) per core'

# 4) 커널 부팅 옵션에 mitigations= 같은 설정이 있나
cat /proc/cmdline

# 5) KSM이 실제로 페이지를 합치고 있나 (Proxmox 노드)
cat /sys/kernel/mm/ksm/pages_sharing
#   → 0보다 크면 합쳐진 페이지가 있는 거예요. 이웃을 신뢰하지 않는 환경이라면 [14]의 방법으로 끄는 걸 검토해요.
```

## 정리

- **부채널 공격**은 권한 검사를 뚫지 않고, **시간 같은 부수 효과**로 비밀을 알아내요. 기본 도구는 **캐시 타이밍**(Flush+Reload, Prime+Probe)이에요.
- **투기 실행**은 틀린 예측의 결과를 레지스터에서는 되돌리지만 **캐시 흔적**은 남겨요. Spectre·Meltdown·L1TF·MDS는 이 흔적으로 프로세스, 커널, **VM** 경계를 넘어요.
- 완화책(KPTI, retpoline, IBRS/IBPB, SSBD, md-clear, L1D flush, SMT 끄기)은 흔적을 지우거나 공유를 끊는 대신, **경계를 넘을 때마다 비용**을 치러요. 게스트가 이걸 쓰려면 CPUID로 기능을 알아야 해요.
- **KSM**은 물리 페이지 공유로 CoW 타이밍과 Flush+Reload의 길을 열고, **Rowhammer**는 읽기만으로 이웃 메모리의 비트를 뒤집어요. 둘이 만나면 다른 VM의 데이터를 바꿀 수도 있어요.

## 더 읽을거리

- P. Kocher 외, *Spectre Attacks: Exploiting Speculative Execution*, IEEE S&P 2019
- M. Lipp 외, *Meltdown: Reading Kernel Memory from User Space*, USENIX Security 2018
- Y. Yarom, K. Falkner, *FLUSH+RELOAD: A High Resolution, Low Noise, L3 Cache Side-Channel Attack*, USENIX Security 2014
- Y. Kim 외, *Flipping Bits in Memory Without Accessing Them*, ISCA 2014 (Rowhammer)
- K. Razavi 외, *Flip Feng Shui: Hammering a Needle in the Software Stack*, USENIX Security 2016
- 리눅스 커널 문서 *Documentation/admin-guide/hw-vuln/* (취약점별 설명과 완화 옵션)

## 관련 글

- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트
- [B01] CPU 권한 수준: 링, 커널 모드, trap
- [B02] x86 레지스터 기초: RIP부터 CR3·MSR까지
- [B03] 가상 메모리: 페이지 테이블과 TLB
- [B23] 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable


---

# 029. vCPU와 CPU 타입: host를 고르면 안 되는 순간

> 분류: 가상화 · 본편 12 · 원문(티스토리): https://nyam-dh.tistory.com/83

> **한 줄 요약**: vCPU는 **호스트 리눅스 스케줄러가 돌리는 스레드 하나**이고, CPU 타입은 **게스트에게 "이 CPU에는 이런 기능이 있어요"라고 알려 주는 CPUID 목록**이에요. CPU 타입은 성능 설정처럼 보이지만 실제로는 **게스트와의 계약**이라서, 너무 많이 약속하면(`host`) 다른 노드로 옮길 수 없고, 너무 적게 약속하면(`kvm64`) 빠른 명령을 못 써요. Proxmox의 기본값 `x86-64-v2-AES`는 이 사이의 타협점이에요.

## 이 글에서 답할 질문

- vCPU 4개를 준다는 건 호스트에서 정확히 무슨 일인가요? 물리 코어 4개를 떼어 주는 건가요?
- 게스트는 자기 CPU에 어떤 기능이 있는지 어떻게 알고, 하이퍼바이저는 그걸 어떻게 바꾸나요?
- `host`가 가장 빠르다면서 왜 기본값이 아닐까요?
- 오버커밋, NUMA, 피닝(pinning)은 각각 어떤 문제를 풀고, 언제 오히려 손해일까요?

## 💡 비유로 먼저 잡기

vCPU와 CPU 타입을 **배달 기사와 자격증**으로 생각해 보세요.

- **vCPU는 배달 기사 한 명**이에요. 기사는 오토바이(물리 코어)를 **빌려 타고** 일해요. 오토바이보다 기사가 많아도 돼요. 모두가 동시에 달리지만 않으면요. 동시에 달리려 하면 누군가는 기다려요. 이게 오버커밋이에요.
- **CPU 타입은 기사에게 주는 자격증 목록**이에요. 회사(게스트 OS)는 자격증을 보고 일을 맡겨요. "대형 면허 있음(AVX2)"이라고 적혀 있으면 대형 트럭 일을 줘요.
- 그런데 기사가 **다른 지점(다른 노드)으로 전근**을 가면, 그 지점에 대형 트럭이 없을 수도 있어요. 자격증에 적힌 걸 못 하면 사고가 나요. 그래서 **모든 지점에 공통으로 있는 장비만 자격증에 적는 게** 안전해요.

비유가 깨지는 지점도 있어요. 진짜 자격증은 거짓말을 할 수 없지만, CPUID는 하이퍼바이저가 **마음대로 고쳐 쓸 수 있는 목록**이에요. 그리고 목록에서 지운다고 해서 기능이 물리적으로 사라지는 것도 아니에요. 이 미묘한 점은 아래에서 다시 봐요.

## vCPU의 정체: 스레드 하나

[05] KVM과 QEMU, I/O 가상화에서 QEMU가 vCPU마다 `KVM_RUN`을 부르는 스레드를 만든다고 했어요. 이걸 호스트 쪽에서 다시 보면 이래요.

- VM 하나 = QEMU **프로세스** 하나
- vCPU 하나 = 그 프로세스 안의 **스레드** 하나 (Proxmox에서는 `CPU 0/KVM`, `CPU 1/KVM` 같은 이름이 붙어요)
- vCPU 스레드는 `KVM_RUN` 안에서 게스트 코드를 실제 CPU에서 돌리다가, VM exit가 나면 커널(KVM)이나 QEMU가 처리한 뒤 다시 들어가요.

그리고 이 스레드는 **호스트 리눅스 스케줄러에게는 그냥 평범한 스레드**예요. 웹 서버 스레드나 컴파일러 프로세스와 똑같이 CPU 시간을 나눠 받아요.

### 게스트가 쉬면 스레드도 잔다

게스트 OS는 할 일이 없으면 `HLT` 같은 명령으로 CPU를 쉬게 해요. 가상화 환경에서는 이 명령이 VM exit를 일으키고, KVM은 그 vCPU 스레드를 **재워요**. 인터럽트가 오면 다시 깨워요. 그래서 vCPU 4개짜리 VM이 놀고 있으면 호스트 CPU를 거의 안 써요.

> 💡 KVM에는 **halt polling**이라는 최적화도 있어요. 게스트가 쉬자마자 바로 재우지 않고 아주 짧게 기다려 봐요. 곧 깨울 일이 생기면 재우고 깨우는 비용(수 마이크로초)을 아낄 수 있어서예요. 대신 그만큼 호스트 CPU를 약간 더 써요. 지연과 CPU 사용량을 맞바꾸는 전형적인 trade-off예요.

이 구조에서 바로 나오는 결론이 있어요. **vCPU는 물리 코어를 "할당"받는 게 아니라 "시간을 나눠" 받아요.** 그래서 오버커밋이 가능하고, 그래서 경쟁이 생겨요.

## CPU 타입의 정체: CPUID 목록

### 문제: 소프트웨어는 CPU에게 물어보고 코드 경로를 고른다

x86 CPU에는 `CPUID`라는 명령이 있어요. 프로그램이 이걸 실행하면 CPU가 "나는 어느 회사의 어떤 모델이고, SSE4.2·AVX2·AES-NI 같은 기능이 있다"는 정보를 레지스터에 돌려줘요.

> 📌 **리프(leaf)와 기능 비트**: CPUID는 질문 번호를 받아 대답해요. 실행 전에 EAX 레지스터에 넣는 이 번호를 **리프**라고 해요. 리프 0은 "제조사 이름", 리프 1은 "기본 기능 목록", 리프 7은 "확장 기능 목록"처럼 번호마다 묻는 내용이 정해져 있어요. 대답은 EAX·EBX·ECX·EDX 네 레지스터(각 32비트)에 담겨 오고, 각 **비트 하나가 기능 하나**를 뜻해요. 예를 들어 리프 1의 ECX 20번 비트가 1이면 "SSE4.2 있음"이에요. ([B02] x86 레지스터 기초)

소프트웨어는 이 정보로 **실행할 코드를 골라요.**

- 리눅스 커널은 부팅할 때 CPUID를 보고 어떤 기능을 켤지, 어떤 보안 완화(mitigation)를 쓸지 정해요.
- glibc, OpenSSL, 압축 라이브러리, 데이터베이스는 CPUID를 보고 AVX2 버전이나 AES-NI 버전 함수를 골라요.
- 일부 배포판과 OS는 **최소 요구 기능**을 CPUID로 확인해요. 예를 들어 RHEL 9는 x86-64-v2 수준을 요구하고, Windows 11 24H2는 SSE4.2와 POPCNT가 없으면 부팅하지 않아요.

여기서 위험이 생겨요. 게스트가 "AVX2가 있네" 하고 AVX2 코드 경로를 골랐는데, 나중에 **AVX2가 없는 호스트로 라이브 마이그레이션**되면 어떻게 될까요? 프로그램은 실행 중에 이미 고른 경로를 바꾸지 않아요. 다음 AVX2 명령에서 **잘못된 명령 예외(#UD)** 가 나고 프로세스나 커널이 죽어요.

### 원리: CPUID는 항상 하이퍼바이저가 대답한다

Intel VT-x에서 `CPUID`는 **무조건 VM exit를 일으키는 명령**이에요. 게스트가 CPUID를 실행하면 실제 CPU가 대답하지 않고 KVM이 대신 대답해요. KVM은 미리 받아 둔 **CPUID 표**를 보고 대답해요. AMD-V에서도 KVM은 CPUID를 가로채도록 설정해요.

그러면 그 표는 누가 만들까요? QEMU가 만들어서 `KVM_SET_CPUID2` ioctl로 KVM에 넘겨요. 과정을 단계별로 보면 이래요.

![CPUID 표가 만들어지는 과정](assets/12-vcpu-cpu-type/cpuid-pipeline.png)

1. **호스트가 줄 수 있는 것 묻기**: QEMU는 `KVM_GET_SUPPORTED_CPUID` ioctl로 "이 호스트 CPU에 있고, KVM이 게스트에게 안전하게 줄 수 있는 기능" 목록을 받아요. 호스트에 있어도 KVM이 가상화하지 못하는 기능은 빠져요.
2. **CPU 모델 정의 적용**: `-cpu x86-64-v2-AES`라면 그 모델이 정의한 기능 목록(벤더, family/model, 기능 비트)을 가져와요.
3. **추가/제거 플래그 적용**: `-cpu ...,+aes,-pcid`처럼 붙은 플래그를 더하거나 빼요.
4. **교집합 확인**: 모델이 요구한 기능 중 1단계 목록에 없는 게 있으면, 보통은 조용히 빼요. 하지만 **`enforce`** 가 붙어 있으면 **VM 시작을 실패**시켜요.
5. **KVM에 전달**: 완성된 표를 vCPU마다 `KVM_SET_CPUID2`로 넘겨요. 이후 게스트의 모든 CPUID 질문은 이 표에서 대답돼요.

[10] Proxmox란? 구조 한눈에에서 본 것처럼, qemu-server는 `host`가 아닌 CPU 타입에 **`enforce`를 자동으로** 붙여요. 이유는 분명해요. 조용히 기능을 빼면, **같은 설정의 VM이 노드마다 다른 CPU를 보게** 돼요. 그러면 마이그레이션 호환성이라는 약속 자체가 깨져요. 차라리 시작하지 못하게 해서 문제를 바로 드러내는 거예요.

### CPUID 말고도 하는 일

CPUID 표에는 기능 목록 말고도 몇 가지가 더 들어가요.

- **하이퍼바이저 비트**: 리프 1의 대답 중 ECX 레지스터의 31번 비트(맨 윗자리 비트)는 실제 CPU에서는 항상 0이에요. 하이퍼바이저는 이 비트를 1로 켜서 "너는 VM 안에 있다"고 알려요. 게스트 리눅스의 `lscpu`가 "Hypervisor vendor: KVM"을 보여 주는 근거예요.
- **하이퍼바이저 전용 리프**: `0x40000000`번대 리프에 "KVMKVMKVM" 서명과 KVM 반가상화 기능(kvmclock, steal time 등) 목록을 넣어요. Windows용 Hyper-V 서명도 같은 영역을 써요. ([13] Windows VM 제대로 만들기)
- **토폴로지**: 소켓·코어 구성을 CPUID 리프(0x4, 0xB 등)로 알려요. 아래에서 다시 봐요.

### 주의: CPUID에서 숨겨도 명령이 사라지지는 않는다

여기가 비유가 깨지는 지점이에요. CPUID는 **"광고"** 예요. 대부분의 명령은 CPUID에 없다고 해서 실행이 막히지 않아요. 호스트 CPU에 AES-NI가 있고 게스트 CPUID에서 숨겼더라도, 게스트 프로그램이 CPUID를 무시하고 AES 명령을 실행하면 실행될 수 있어요.

다만 AVX 계열은 사정이 조금 달라요. AVX 명령은 YMM·ZMM처럼 **큰 레지스터**를 써요. 그런데 OS가 문맥 전환 때 이 레지스터를 저장·복원해 주지 않으면, 프로세스끼리 레지스터 값이 섞여 버려요. 그래서 CPU는 OS가 "이 레지스터들은 내가 저장해 줄게"라고 **XCR0라는 제어 레지스터**에 표시해야만 AVX 명령을 허용해요. 표시가 없으면 AVX 명령은 #UD 예외로 막혀요.

게스트 OS가 XCR0에 값을 쓰는 동작은 KVM을 거쳐요. KVM은 게스트 CPUID에 없는 기능의 비트를 켜려는 시도를 거부해요. 그래서 AVX-512를 CPUID에서 숨기면 게스트 OS가 ZMM 레지스터를 켤 수 없고, AVX-512 명령도 실제로 막혀요. 이런 기능은 숨기면 대개 진짜로 못 써요. 그리고 정상적인 소프트웨어는 CPUID를 확인하고 나서 기능을 써요. 그래서 실무에서는 "CPUID에서 숨기면 게스트는 그 기능을 안 쓴다"로 생각해도 대부분 맞아요. **보안 경계로 기대하지는 말라**는 정도로 기억하면 돼요.

## CPU 타입의 분류: 무엇을 약속하나

CPU 타입은 크게 세 부류로 나뉘어요. 분류 기준은 **"게스트에게 약속하는 기능 목록을 무엇에 맞추나"** 예요.

| 부류 | 예 | 기능 목록의 기준 |
|---|---|---|
| 호스트 그대로 | `host` | 지금 이 호스트 CPU (KVM이 줄 수 있는 것 전부) |
| 실제 CPU 세대 모델 | `Skylake-Server`, `EPYC-Rome` 등 | 그 세대의 Intel/AMD CPU에 있던 기능 |
| 추상 기준 모델 | `kvm64`, `x86-64-v2-AES`, `x86-64-v3`, `x86-64-v4` | 특정 제품이 아니라 "이 수준 이상 CPU라면 다 있는 기능" |

### x86-64 마이크로아키텍처 레벨

`x86-64-v2`, `v3`, `v4`는 Proxmox가 지어낸 이름이 아니에요. x86-64 psABI(리눅스 ABI 문서)에서 정의한 **마이크로아키텍처 레벨**이에요. CPU 회사와 리눅스 배포판들이 "어느 세대 이상 CPU를 기준으로 컴파일할지"를 공통 언어로 말하려고 만든 등급이에요. Proxmox는 이 등급에 맞춘 내장 CPU 모델을 제공해요. 공식 문서 기준 내용은 이래요.

| CPU 타입 | 추가되는 대표 기능 | 대략 이 세대 이상이면 됨 |
|---|---|---|
| `kvm64` (≈ x86-64-v1) | 기본 x86-64 (SSE2까지) | Intel Pentium 4, AMD Phenom |
| `x86-64-v2` | cx16, lahf-lm, popcnt, pni(SSE3), ssse3, sse4.1, sse4.2 | Intel Nehalem, AMD Opteron_G3 |
| `x86-64-v2-AES` | v2 + aes (AES-NI) | Intel Westmere, AMD Opteron_G4 |
| `x86-64-v3` | v2-AES + avx, avx2, bmi1, bmi2, f16c, fma, movbe, xsave | Intel Haswell, AMD EPYC |
| `x86-64-v4` | v3 + avx512f, avx512bw, avx512cd, avx512dq, avx512vl | Intel Skylake(서버 계열), AMD EPYC Genoa |

`-AES`가 따로 붙은 이유가 있어요. AES-NI는 v2 정의에는 없지만 Westmere 이후 사실상 모든 CPU에 있고, **암호화 성능 차이가 아주 커요.** TLS, 디스크 암호화, SSH, VPN이 전부 AES를 써요. 그래서 v2 기준에 AES만 더한 모델을 둔 거예요.

### 왜 기본값이 `x86-64-v2-AES`인가

Proxmox 웹 UI는 새 VM의 CPU 타입 기본값으로 `x86-64-v2-AES`를 골라요. (설정 파일에 `cpu` 키가 아예 없으면 백엔드 기본값은 `kvm64`예요.) 이 선택의 근거를 기준별로 보면 이래요.

| 기준 | `kvm64` | `x86-64-v2-AES` | `x86-64-v3` | `host` |
|---|---|---|---|---|
| 최신 OS 요구 조건 (RHEL 9, Windows 11 24H2 등) | ❌ 못 맞춤 | ✅ | ✅ | ✅ |
| 암호화 성능 (AES-NI) | ❌ | ✅ | ✅ | ✅ |
| AVX2 활용 (압축, 미디어, 일부 DB) | ❌ | ❌ | ✅ | ✅ |
| 섞인 세대 클러스터에서 마이그레이션 | 거의 어디든 | 2010년 전후 이후 CPU면 대부분 | Haswell / 1세대 EPYC 이후 | **같은 CPU끼리만** |
| 보안 완화 플래그 노출 | 직접 추가 | 직접 추가 | 직접 추가 | 호스트 것 그대로 |

`x86-64-v2-AES`는 **"요즘 OS가 요구하는 최소선 + 체감이 큰 AES"** 를 약속하면서도 **거의 모든 현역 서버 사이에서 옮길 수 있는** 지점이에요. 기본값은 "모르는 사람이 골라도 사고가 나지 않는 값"이어야 하니까요.

![CPU 타입의 스펙트럼](assets/12-vcpu-cpu-type/cpu-type-spectrum.png)

### `host`는 언제 쓰나

`host`는 **호스트 CPU의 기능을 KVM이 줄 수 있는 만큼 전부** 보여 줘요. 성능은 가장 좋아요. AVX-512가 있으면 쓰고, 보안 완화 관련 플래그도 호스트 것이 그대로 보여요.

대가는 **이동성**이에요. 공식 문서도 "라이브 마이그레이션이 필요 없거나 모든 노드의 CPU가 똑같을 때" 쓰라고 해요. CPU가 다른 노드로 옮기면 게스트가 이미 쓰고 있던 기능이 없어서 QEMU 프로세스가 멈출 수 있어요. CPU 모델명이 같아도 마이크로코드나 BIOS 설정에 따라 노출되는 플래그가 다를 수 있다는 점도 주의해야 해요.

정리하면 이래요.

- **단일 노드 홈랩, 또는 완전히 같은 서버로 된 클러스터**: `host`가 합리적이에요.
- **세대가 섞인 클러스터**: 가장 오래된 노드가 지원하는 수준(`x86-64-v2-AES`나 `v3`, 또는 가장 오래된 세대의 실제 모델)으로 맞춰요.
- **Intel과 AMD가 섞인 클러스터**: 벤더별 실제 모델은 못 쓰고, 추상 기준 모델(`x86-64-vN`)로 맞춰요.

### 보안 완화 플래그

2018년에 공개된 Spectre/Meltdown은 **CPU가 성능을 위해 미리 실행해 보는 동작(투기적 실행)의 흔적**을 이용해 다른 프로세스나 커널의 메모리를 엿보는 공격이에요. 이후 CPU 회사들은 마이크로코드로 "투기적 실행을 잠깐 막는 스위치"를 추가했어요. 게스트 커널이 이 스위치를 쓰려면 **CPU에 그 기능이 있다는 걸 CPUID로 알아야** 해요. 예를 들어 `spec-ctrl`(분기 예측 제한 기능인 IBRS와 분기 예측 기록을 비우는 IBPB를 쓸 수 있음), `ssbd`(저장-적재 우회 공격 완화), `pcid`(Meltdown 완화의 성능 비용을 줄이는 기능) 같은 것들이에요.

> 💡 플래그 이름은 외울 필요 없어요. "보안 완화 기능도 CPUID 비트로 알려 줘야 게스트가 쓴다"는 것만 기억하면 돼요.

추상 모델에는 이런 플래그가 기본으로 없을 수 있어서, Proxmox는 CPU 타입에 플래그를 덧붙이는 기능을 줘요. 공식 문서에 나오는 플래그는 Intel의 `pcid`, `spec-ctrl`, `ssbd`, AMD의 `ibpb`, `virt-ssbd`, `amd-ssbd`, `amd-no-ssb` 등이에요. 설정 파일에서는 이런 형태예요.

```
cpu: x86-64-v2-AES,flags=+spec-ctrl;+pcid
```

물론 덧붙인 플래그도 CPUID 표의 일부라서, 모든 노드가 그 기능을 줄 수 있어야 해요. 그렇지 않으면 `enforce` 때문에 그 노드에서는 VM이 시작되지 않아요.

> 💡 클러스터에 맞는 조합을 자주 쓴다면 **사용자 정의 CPU 모델**을 만들 수 있어요. `/etc/pve/virtual-guest/cpu-models.conf`에 기본 모델과 추가 플래그를 묶어 이름을 붙이면, VM 설정에서 그 이름으로 고를 수 있어요. 형식은 관리자 가이드의 "Custom CPU Types"를 참고하세요.

## 토폴로지: 소켓과 코어는 거짓말이다 (대부분은)

Proxmox에서 vCPU 수는 `sockets × cores`예요. 소켓 2 × 코어 2와 소켓 1 × 코어 4는 둘 다 vCPU 4개예요. 무엇이 다를까요?

호스트 쪽에서는 **아무것도 다르지 않아요.** 둘 다 vCPU 스레드 4개예요. 차이는 **게스트가 보는 그림**뿐이에요. QEMU가 CPUID 토폴로지 리프와 ACPI 표로 "소켓 몇 개에 코어 몇 개"라고 알려 줘요.

그래도 이 그림이 영향을 주는 곳이 있어요.

- **소프트웨어 라이선스**: 일부 OS나 상용 소프트웨어는 소켓 수나 코어 수로 라이선스를 매기거나 제한해요. Windows 클라이언트 에디션도 지원하는 소켓 수에 제한이 있어서, 보통 **소켓 1개에 코어를 늘리는 쪽**이 안전해요.
- **게스트 스케줄러**: 게스트 OS는 "같은 소켓의 코어끼리는 캐시를 공유한다"고 가정하고 스레드를 배치해요. 그런데 vCPU가 실제로 어느 물리 코어에서 도는지는 호스트 스케줄러가 매 순간 바꾸니, 이 가정은 대개 맞지 않아요. 그래서 피닝 없이 토폴로지를 정교하게 맞추는 건 큰 의미가 없어요.

특별한 이유가 없으면 **`sockets: 1`, 필요한 만큼 `cores`** 가 무난해요. 예외는 아래의 NUMA예요.

## 오버커밋: vCPU 합이 물리 코어보다 많아도 되나

물리 스레드가 16개인 호스트에 vCPU 4개짜리 VM을 10대 올리면 vCPU 합은 40개예요. 될까요? **돼요.** vCPU는 시간을 나눠 받는 스레드이고, 대부분의 VM은 대부분의 시간 동안 쉬고 있으니까요.

문제는 **여러 VM이 동시에 바쁠 때**예요.

![vCPU는 스레드다: 오버커밋, 가중치, 피닝](assets/12-vcpu-cpu-type/vcpu-scheduling.png)

### 경쟁이 생기면 무슨 일이 일어나나

1. **steal time**: vCPU 스레드가 실행 대기열에서 기다리는 동안 게스트 시간은 흘러가요. 게스트 입장에서는 "CPU를 쓰려 했는데 누가 훔쳐 간" 시간이에요. KVM은 이 시간을 반가상화 인터페이스(steal time)로 게스트에 알려 주고, 게스트의 `top`에서 `st` 칸으로 보여요. **`st`가 꾸준히 높으면 호스트가 과밀하다**는 신호예요.
2. **락 보유자 선점(lock-holder preemption)**: 게스트 커널의 vCPU A가 스핀락을 잡은 채 호스트에서 밀려나면, 그 락을 기다리는 vCPU B, C는 **아무 의미 없이 돌기만** 해요. 물리 서버에서는 락을 잡은 CPU가 갑자기 사라지는 일이 없어서 생기지 않는 문제예요. 완화책으로 CPU의 **PLE**(Pause Loop Exiting, 스핀 루프를 감지해 VM exit), 반가상화 스핀락 같은 기법이 있어요.
3. **큰 VM이 더 손해**: vCPU가 많은 VM일수록 TLB 무효화나 IPI처럼 "모든 vCPU가 응답해야 끝나는" 작업이 많아요. 그중 하나라도 밀려나 있으면 전체가 기다려요.

그래서 경험칙은 **"VM에 필요한 만큼만 vCPU를 준다"** 예요. 많이 준다고 빨라지지 않고, 경쟁 상황에서는 오히려 느려질 수 있어요. 그리고 **VM 하나의 vCPU 수가 호스트의 물리 스레드 수를 넘으면 안 돼요.** 그 VM은 자기 vCPU끼리 경쟁하게 돼요.

### 가중치와 상한: cpuunits와 cpulimit

경쟁이 생겼을 때 누구에게 CPU를 더 줄지는 **cgroup**으로 정해요. [10] Proxmox란? 구조 한눈에에서 본 것처럼 VM은 `qemu.slice/<VMID>.scope`라는 cgroup 안에서 돌아요.

| 키 | cgroup v2 대응 | 의미 | 기본값 |
|---|---|---|---|
| `cpuunits` | `cpu.weight` | **경쟁할 때만** 적용되는 상대 가중치. 200인 VM은 100인 VM보다 두 배 많이 받음 | 100 (cgroup v1 호스트는 1024) |
| `cpulimit` | `cpu.max` | **항상** 적용되는 절대 상한. 1.0 = 물리 코어 1개분의 시간 | 제한 없음 |

둘의 성격이 다르다는 게 핵심이에요. `cpuunits`는 **여유가 있으면 아무 효과가 없어요.** 반면 `cpulimit`는 호스트가 놀고 있어도 상한을 넘지 못하게 막아요. vCPU 4개에 `cpulimit: 2`를 주면 게스트는 CPU 4개를 보지만, 넷을 합쳐 코어 2개분 시간만 써요. 게스트 입장에서는 각 vCPU가 느려진 것처럼(그리고 steal time이 늘어난 것처럼) 보여요.

그래서 게스트의 `st`가 높을 때 원인은 두 가지일 수 있어요. 그림에서도 두 줄로 나눠 그렸어요.

| | 경쟁 대기 | cpulimit 스로틀링 |
|---|---|---|
| 원인 | 호스트 코어가 모자라 실행 대기열에서 기다림 | 이번 주기(100ms)의 할당량을 다 써서 cgroup이 멈춤 |
| 호스트가 한가할 때 | 생기지 않음 | **그래도 생김** |
| 호스트에서 보는 곳 | 스케줄러 지연 (`/proc/<tid>/schedstat`의 대기 시간 등) | `cpu.stat`의 `nr_throttled`, `throttled_usec` |
| 해결 | VM 수·vCPU 수 줄이기, `cpuunits` 조정 | `cpulimit` 올리기 |

## NUMA: 메모리에도 거리가 있다

### 문제

소켓이 2개 이상인 서버는 소켓마다 **자기 메모리 컨트롤러와 메모리**가 붙어 있어요. 소켓 0의 코어가 소켓 1에 붙은 메모리를 읽으면 소켓 간 연결을 건너가야 해서 느려요. 이런 구조를 **NUMA**(Non-Uniform Memory Access)라고 해요. 단일 소켓이라도 일부 서버용 CPU는 설정에 따라 NUMA 노드를 여러 개로 보여 줄 수 있어요.

리눅스 같은 OS는 NUMA를 알면 **스레드와 그 스레드가 쓰는 메모리를 같은 노드에 두려고** 노력해요. 그런데 VM 안의 OS는 기본적으로 자기가 NUMA 위에 있다는 걸 몰라요.

### 원리: 가상 NUMA 토폴로지

`numa: 1`을 켜면 QEMU가 게스트에게 **가상 NUMA 노드**를 보여 줘요. 소켓마다 노드 하나씩, vCPU와 메모리를 나눠서요. 이 정보는 ACPI의 **SRAT** 표로 전달돼요.

> 📌 **SRAT**(System Resource Affinity Table): 펌웨어가 OS에게 주는 ACPI 표 중 하나로, "CPU 몇 번과 메모리 주소 몇~몇은 NUMA 노드 0" 같은 소속 정보를 담아요. 물리 서버에서는 BIOS가, VM에서는 QEMU가 만들어요. ([B11] NUMA와 CPU 토폴로지)

 공식 문서는 NUMA를 켤 때 **소켓 수를 호스트의 NUMA 노드 수에 맞추라**고 권해요.

하지만 이것만으로는 반쪽이에요. 게스트가 "vCPU 0~3과 메모리 앞 절반이 노드 0"이라고 믿어도, 호스트가 그 vCPU 스레드와 메모리를 **실제로 같은 호스트 노드에 두지 않으면** 그림은 허구예요. 그래서 Proxmox는 가상 노드를 호스트 노드에 묶는 키를 따로 줘요.

```
numa: 1
sockets: 2
cores: 4
numa0: cpus=0-3,hostnodes=0,memory=8192,policy=bind
numa1: cpus=4-7,hostnodes=1,memory=8192,policy=bind
```

`hostnodes`와 `policy=bind`가 "이 가상 노드의 메모리는 반드시 호스트 노드 0에서 할당하라"는 뜻이에요. 메모리 배치를 묶었으니 vCPU 스레드도 같은 노드의 코어에서 돌도록 아래의 `affinity`와 함께 쓰는 게 일반적이에요.

### 대가

| 얻는 것 | 잃는 것 |
|---|---|
| 큰 VM(소켓 하나를 넘는 vCPU·메모리)에서 원격 메모리 접근이 줄어 지연이 안정됨 | 메모리를 특정 노드에 묶으면 그 노드가 모자랄 때 유연성이 없음 |
| 메모리·CPU 핫플러그의 전제 조건 (`numa: 1`이 필요) | 설정이 복잡하고, 노드 구성이 다른 호스트로 옮기기 어려움 |

단일 소켓 데스크톱이나 작은 VM에서는 대부분 의미가 없어요. **VM 하나가 호스트 NUMA 노드 하나보다 클 때** 고민할 주제예요.

## 피닝: vCPU를 특정 코어에 묶기

Proxmox의 `affinity` 키는 VM이 쓸 수 있는 **호스트 CPU 집합**을 정해요.

```
affinity: 0-3
```

구현을 보면, qemu-server는 `kvm` 명령 앞에 `taskset --cpu-list --all-tasks <affinity>`를 붙여서 QEMU를 실행해요. 리눅스에서 CPU 집합은 새 스레드에 상속되므로, vCPU 스레드뿐 아니라 iothread와 메인 루프까지 **QEMU 프로세스의 모든 스레드**가 이 집합 안에서 돌아요. 반면 vTPM용 `swtpm`처럼 **별도 프로세스**로 뜨는 것은 이 집합에 들어가지 않아요.[^affinity] 주의할 점이 두 가지 있어요.

- **1:1 피닝이 아니에요.** "vCPU 0은 코어 0, vCPU 1은 코어 1" 식으로 묶는 게 아니라, VM의 스레드들이 **이 집합 안에서** 돌도록 제한하는 거예요. 집합 안에서의 배치는 여전히 호스트 스케줄러가 정해요.
- **배타적 할당이 아니에요.** 다른 프로세스나 다른 VM도 그 코어를 쓸 수 있어요. 정말 독점하려면 호스트 커널 파라미터(`isolcpus` 등)로 그 코어를 일반 스케줄링에서 빼야 해요. (`isolcpus=6,7`처럼 부팅 옵션에 적으면, 스케줄러가 그 코어에 일반 작업을 알아서 배치하지 않아요. 명시적으로 묶은 스레드만 거기서 돌아요.) 공식 문서도 이 기능이 **보안 기능이 아니라고** 밝혀요.

### 언제 득이고 언제 손해인가

| 득이 되는 경우 | 손해가 되는 경우 |
|---|---|
| NUMA 노드에 맞춰 메모리와 CPU를 함께 묶을 때 | 묶은 코어가 바쁜데 다른 코어가 놀아도 옮겨 가지 못함 |
| P-코어/E-코어가 섞인 하이브리드 CPU에서 지연에 민감한 VM을 P-코어에만 둘 때 | VM이 많아지면 수동 관리가 복잡해짐 |
| 지연 민감 워크로드(실시간 오디오, 게임 VM)에서 캐시 지역성과 예측 가능성이 필요할 때 | 일반 서버 워크로드에서는 스케줄러가 더 잘하는 경우가 많음 |

기본은 **피닝하지 않는 것**이에요. 리눅스 스케줄러는 캐시 지역성과 부하 균형을 이미 고려해요. 피닝은 측정해서 문제가 확인됐을 때 쓰는 도구예요.

## Proxmox에서는

| 설정 (`VMID.conf`) | 의미 | 원리 |
|---|---|---|
| `cpu: x86-64-v2-AES` | CPU 타입 | CPUID 표의 기준 모델 |
| `cpu: ...,flags=+spec-ctrl;+pcid` | 플래그 추가/제거 | CPUID 표 수정 (`enforce`로 검증) |
| `sockets`, `cores` | 토폴로지와 vCPU 수 | vCPU 스레드 수 + 게스트가 보는 그림 |
| `vcpus` | 시작 시 켜 둘 vCPU 수 (핫플러그용) | 최대값은 `sockets × cores` |
| `cpuunits` | 경쟁 시 상대 가중치 | cgroup `cpu.weight` |
| `cpulimit` | 절대 상한 | cgroup `cpu.max` |
| `numa`, `numaN` | 가상 NUMA, 호스트 노드 바인딩 | ACPI SRAT 표 + 메모리 정책 |
| `affinity` | 허용 호스트 CPU 집합 | `taskset` |

## 직접 확인해 보기

```bash
### 호스트에서 ###

# 1) vCPU가 스레드라는 것 확인 (VM 100)
PID=$(cat /var/run/qemu-server/100.pid)
ps -T -p $PID -o spid,comm,psr,pcpu
#   → comm 칸에 "CPU 0/KVM", "CPU 1/KVM" 같은 스레드가 vCPU 수만큼 보여요.
#   → psr 칸은 그 스레드가 마지막으로 돈 호스트 CPU 번호예요. 몇 번 반복해서 실행하면
#     피닝이 없을 때 이 값이 바뀌는 걸 볼 수 있어요.

# 2) qemu-server가 만든 -cpu 옵션 보기
qm showcmd 100 --pretty | grep -A1 -- '-cpu'
#   → 모델 이름 뒤에 +aes 같은 플래그, enforce가 붙어 있는지 보세요. (host라면 enforce가 없어요)

# 3) cgroup 가중치와 상한
cat /sys/fs/cgroup/qemu.slice/100.scope/cpu.weight
cat /sys/fs/cgroup/qemu.slice/100.scope/cpu.max
#   → cpu.weight는 cpuunits 값, cpu.max는 "max 100000"(제한 없음) 또는 "200000 100000"
#     (= 주기 100ms 중 200ms, 즉 코어 2개분)처럼 cpulimit에 해당하는 값이 나와요.

# 4) 피닝 확인
taskset -cp $PID
#   → affinity를 설정하지 않았다면 모든 CPU가, 설정했다면 그 집합이 보여요.

# 5) 호스트 NUMA 구성
lscpu | grep -i numa
#   → "NUMA node(s): 1"이면 NUMA 설정은 고민하지 않아도 돼요.

# 6) 클러스터 노드끼리 CPU 기능 비교 (노드마다 실행해서 비교)
grep -o -w -E 'aes|avx|avx2|avx512f|pcid|ssbd' /proc/cpuinfo | sort -u
#   → 노드마다 결과가 다르면 host 타입으로는 그 노드 사이를 옮길 수 없어요.

### 게스트 리눅스에서 ###

# 7) 게스트가 보는 CPU
lscpu
grep -m1 -o -w -E 'avx2|avx512f|aes' /proc/cpuinfo | sort -u
#   → CPU 타입을 x86-64-v2-AES로 두면 aes는 보이지만 avx2는 안 보여요.
#     host로 바꾸고 재부팅하면 호스트에 있는 avx2/avx512f가 보여요. 같은 하드웨어인데
#     CPUID 표만 바뀐 거예요.
#   → "Model name"이 실제 CPU 이름이 아니라 일반적인 이름이면 추상 모델을 쓰는 중이에요.

# 8) steal time 관찰
top    # 또는 vmstat 1
#   → %Cpu(s) 줄의 st(top) 또는 st 칸(vmstat)이 steal time이에요.
#     호스트에서 다른 VM에 부하를 걸면 이 값이 올라가는 걸 볼 수 있어요.
```

**실험 추천: CPU 타입에 따른 성능 차이 보기.** 같은 VM에서 CPU 타입을 `kvm64` → `x86-64-v2-AES` → `host`로 바꿔 가며 `openssl speed -evp aes-256-gcm`을 돌려 보세요. `kvm64`에서는 AES-NI가 CPUID에 없어서 OpenSSL이 소프트웨어 구현을 고르고, `x86-64-v2-AES`부터는 하드웨어 명령을 써요. "CPUID는 소프트웨어의 코드 경로 선택"이라는 이 글의 핵심을 숫자로 볼 수 있어요.

## 정리

- vCPU는 **호스트 스케줄러가 돌리는 스레드**예요. 물리 코어를 떼어 주는 게 아니라 시간을 나눠 줘요. 그래서 오버커밋이 되고, 경쟁하면 steal time과 락 보유자 선점이 생겨요.
- CPU 타입은 **CPUID 표**예요. QEMU가 모델 정의와 호스트 지원 범위를 합쳐 만들고, KVM이 게스트의 CPUID 질문에 대신 대답해요. qemu-server는 `enforce`로 "약속한 기능을 못 주면 시작하지 않는다"를 보장해요.
- `host`는 가장 빠르지만 **같은 CPU 사이에서만** 옮길 수 있어요. 기본값 `x86-64-v2-AES`는 최신 OS 요구 조건과 AES-NI를 챙기면서 이동성을 지키는 타협점이에요.
- `cpuunits`는 경쟁 시 가중치, `cpulimit`는 절대 상한이에요. NUMA와 피닝은 **큰 VM이나 지연 민감 워크로드에서 측정 후** 쓰는 도구예요.

## 더 읽을거리

- Proxmox VE Administration Guide, "QEMU/KVM Virtual Machines" → CPU 절 (CPU Type, Meltdown/Spectre related CPU flags, NUMA, Affinity, Custom CPU Types)
- Linux 커널 문서: `Documentation/virt/kvm/api.rst` (`KVM_GET_SUPPORTED_CPUID`, `KVM_SET_CPUID2`), `Documentation/virt/kvm/x86/cpuid.rst` (KVM 반가상화 CPUID 리프)
- QEMU 문서: "QEMU / KVM CPU model configuration" (qemu.org/docs/master/system/i386/cpu.html)
- x86-64 psABI 문서 (gitlab.com/x86-psABIs/x86-64-ABI): 마이크로아키텍처 레벨 정의
- Intel SDM Vol. 3, VMX 장: 무조건 VM exit를 일으키는 명령(CPUID 등), PAUSE-loop exiting

## 관련 글

- 선수 지식: [B02] x86 레지스터 기초: RIP부터 CR3·MSR까지 / [B11] NUMA와 CPU 토폴로지 / [B17] systemd, cgroup, 스케줄러 기초 / [B26] 부채널 공격 기초: Spectre, 타이밍, Rowhammer
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지
- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트

[^affinity]: Proxmox 관리자 가이드는 affinity 설명에서 "Peripheral VM processes, such as those for I/O, are not affected"라고 적어요. 그런데 위에서 본 구현대로라면 I/O를 처리하는 iothread도 QEMU 프로세스 안의 스레드라서 집합을 상속해요. 문서의 "주변 프로세스"는 swtpm 같은 별도 프로세스를 가리킨다고 읽는 게 구현과 맞아요. 실제로는 `taskset -cp <iothread의 TID>`로 직접 확인해 보세요.


---

# 030. 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM

> 분류: 가상화 · 기초 지식 B20 · 원문(티스토리): https://nyam-dh.tistory.com/70

> **한 줄 요약**: 암호 도구는 네 가지 질문에 하나씩 답해요. **해시**는 "내용이 같은가", **HMAC**은 "키를 아는 사람이 만든 게 맞나", **암호화**는 "남이 못 읽게", **전자서명**은 "누구나 확인할 수 있게, 특정인이 만들었다"예요. 인증서는 서명으로 "이 공개키는 누구 것"을 이어 붙인 사슬이고, TPM은 해시를 되돌릴 수 없게 쌓아서 "무엇이 부팅됐나"를 기록하는 칩이에요.

## 이 글에서 답할 질문

- CRC와 SHA-256은 둘 다 "체크섬"인데 무엇이 다를까요? 해시 충돌은 정말 걱정 안 해도 될까요?
- 해시에 비밀 키를 섞는다(HMAC)는 건 왜 필요하고, 그냥 이어 붙이면 안 될까요?
- AES-GCM의 "GCM"은 무엇을 더해 주고, 서명과 인증서는 어떻게 "누구 것"을 증명할까요?
- TPM의 PCR extend와 seal은 해시를 어떻게 쓰는 걸까요?

## 💡 비유로 먼저 잡기

**서류 업무**로 생각해 보세요.

- **해시**는 서류의 **지문**이에요. 서류가 한 글자만 달라도 지문이 완전히 달라지고, 지문만 보고 서류를 되살릴 수는 없어요.
- **CRC**는 **쪽수 세기**예요. 복사하다 한 장 빠졌는지는 잘 잡지만, 누가 일부러 내용을 바꾸고 쪽수를 맞춰 놓으면 못 잡아요.
- **HMAC**은 **우리 팀만 아는 도장**이에요. 도장을 가진 사람만 찍을 수 있고, 확인도 도장을 가진 사람만 해요.
- **암호화**는 **자물쇠 달린 봉투**예요. 열쇠가 있어야 내용을 봐요.
- **전자서명**은 **인감 도장과 인감 증명서**예요. 도장(개인키)은 본인만 갖고, 누구나 증명서(공개키)와 대조해 확인할 수 있어요. **인증서**는 "이 인감은 이 사람 것"이라고 구청(인증 기관)이 보증한 서류예요.

비유가 깨지는 곳도 있어요. 실제 도장은 위조가 어렵다는 "느낌"에 기대지만, 암호는 **계산량**에 기대요. "현재 알려진 방법으로는 우주의 나이만큼 계산해도 못 푼다"는 게 안전의 근거예요. 그래서 계산 기술이 발전하면 알고리즘이 은퇴해요(MD5, SHA-1처럼).

## 1. 해시: 내용의 지문

**해시 함수**는 아무 길이의 데이터를 받아 **고정 길이 값**(다이제스트, digest)을 내는 함수예요. SHA-256이면 항상 256비트(16진수 64자리)예요.

```
SHA-256("hello")  = 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
SHA-256("hellp")  = 완전히 다른 64자리
```

글자 하나만 바꿔도 출력 비트의 절반 정도가 바뀌어요. 이걸 **눈사태 효과**(avalanche effect)라고 해요.

### 암호 해시가 지켜야 할 세 성질

| 성질 | 뜻 | 깨지면 |
|---|---|---|
| **역상 저항** (preimage) | 해시값만 보고 원래 입력을 찾기 어려움 | 비밀번호 해시에서 비밀번호가 나옴 |
| **제2역상 저항** (second preimage) | 주어진 입력과 같은 해시를 내는 **다른** 입력을 찾기 어려움 | 정상 파일과 같은 해시의 악성 파일을 만듦 |
| **충돌 저항** (collision) | 같은 해시를 내는 **아무** 두 입력을 찾기 어려움 | 서명된 문서와 같은 해시의 다른 문서를 미리 준비 |

### CRC는 왜 해시가 아닌가

**CRC**(Cyclic Redundancy Check)도 데이터에서 짧은 값을 만들지만 목적이 달라요.

| | CRC-32 | SHA-256 |
|---|---|---|
| 목적 | **우연한** 오류 검출 (전송 잡음, 비트 뒤집힘) | **일부러 한** 조작까지 검출 |
| 길이 | 32비트 | 256비트 |
| 속도 | 매우 빠름. CPU 전용 명령도 있음 | 상대적으로 느림 (그래도 초당 수백 MB~GB 수준, CPU에 따라 다름) |
| 수학 구조 | **선형**. 데이터를 어떻게 바꾸면 CRC가 어떻게 바뀌는지 계산 가능 | 비선형. 출력을 원하는 값으로 맞출 방법이 알려지지 않음 |
| 위조 | 원하는 CRC를 갖도록 데이터를 쉽게 고칠 수 있음 | 현실적으로 불가능 |

그래서 CRC는 이더넷 프레임, 디스크 섹터, GPT 헤더처럼 **"실수로 깨졌나"** 를 볼 때 쓰고, 공격자가 있을 수 있는 곳에서는 암호 해시를 써요.

### 충돌과 생일 문제

해시는 무한한 입력을 유한한 출력에 담으니 **충돌은 반드시 존재**해요. 문제는 "찾을 수 있느냐"예요.

**생일 문제**: 한 반에 23명만 있어도 생일이 같은 두 사람이 있을 확률이 50%를 넘어요. 365일보다 훨씬 적은 수에서 충돌이 나는 이유는, "특정 날짜와 같은 사람"이 아니라 **"아무 둘이 같은 경우"** 를 세기 때문이에요.

해시도 같아요. 출력이 n비트면, 아무 두 입력이 충돌하는 걸 기대하려면 대략 **2^(n/2)개**를 해 봐야 해요.

| 해시 | 출력 | 충돌 찾기에 필요한 시도 (생일 한계) | 현재 상태 |
|---|---|---|---|
| CRC-32 | 32비트 | 약 2^16 = 6만여 개 | 암호용 아님 |
| MD5 | 128비트 | 2^64 (이론) | **충돌이 실제로 쉽게 만들어짐.** 보안 용도 금지 |
| SHA-1 | 160비트 | 2^80 (이론) | **2017년 실제 충돌 공개**(SHAttered). 서명 용도에서 퇴출 중 |
| SHA-256 | 256비트 | 2^128 | 알려진 실용적 공격 없음 |

2^128은 지구의 모든 컴퓨터를 동원해도 닿지 않는 수예요. 그래서 PBS가 "1 PiB를 채워도 충돌 확률이 약 3×10⁻⁶¹"이라고 계산하는 거예요.

> 💡 "SHA-1이 깨졌다"는 건 **공격자가 일부러 충돌 쌍을 만들 수 있다**는 뜻이에요. 공격자가 없는 곳에서 "내용이 바뀌었나"만 보는 용도라면 여전히 쓸 만해요. [15]에서 Proxmox가 cloud-init instance-id를 SHA-1로 만드는 게 이 경우예요. 목적은 보안이 아니라 **"설정이 바뀌었나"를 짧은 값으로 표시**하는 거예요.

## 2. HMAC: 키를 섞은 해시

해시는 **누구나** 계산할 수 있어요. 파일과 SHA-256을 함께 보내면, 중간에서 파일을 바꾼 공격자가 해시도 새로 계산해서 바꿔 끼우면 그만이에요. "**키를 아는 사람이 만든 게 맞나**"를 확인하려면 해시에 비밀을 섞어야 해요. 이런 값을 **MAC**(Message Authentication Code)이라고 해요.

가장 단순한 생각은 `SHA-256(키 || 메시지)`예요. 그런데 SHA-256 같은 해시는 내부 구조 때문에, 이 값만 알면 키를 몰라도 **메시지 뒤에 데이터를 덧붙인 것의 값**을 계산할 수 있는 약점(길이 확장 공격)이 있어요.

**HMAC**은 이걸 피하려고 해시를 두 번 감싸요.

```
HMAC(K, m) = H( (K ⊕ opad) || H( (K ⊕ ipad) || m ) )
             ipad, opad는 정해진 상수
```

| 성질 | 의미 |
|---|---|
| 같은 키 + 같은 메시지 → 항상 같은 값 | 결정적. 비교·중복 제거에 쓸 수 있음 |
| 키 없이는 값을 만들 수도, 예측할 수도 없음 | 위조 방지, 그리고 "이 평문의 값"을 남이 미리 계산 못 함 |
| 검증하는 쪽도 **같은 키**가 필요 | 대칭. 제3자에게 "이 사람이 만들었다"를 증명하진 못함 |

[27]의 PBS 암호화가 이 성질을 써요. 조각 이름을 평문과 비밀 키로 계산하니, **같은 키 안에서는 중복 제거가 되고**, 키가 없는 서버나 제3자는 "이 조각이 특정 공개 파일과 같은지" 알아낼 수 없어요.

## 3. 대칭 암호: AES와 GCM

**대칭 암호**는 암호화와 복호화에 **같은 키**를 써요. 지금 표준은 **AES**(Advanced Encryption Standard)예요.

- AES는 **블록 암호**예요. 128비트(16바이트) 블록 하나를 키(128/192/256비트)로 섞어 다른 128비트로 바꿔요.
- 실제 데이터는 훨씬 기니까, 블록을 어떻게 이어 쓸지 정하는 **운영 모드**(mode)가 필요해요.

| 모드 | 방식 | 문제 / 장점 |
|---|---|---|
| ECB | 블록마다 따로 암호화 | **같은 평문 블록 → 같은 암호문 블록.** 그림을 암호화해도 윤곽이 보임. 쓰면 안 됨 |
| CTR | 카운터를 암호화해 만든 난수열을 평문과 XOR | 병렬 처리 가능. 하지만 **변조를 못 잡음** (암호문 비트를 뒤집으면 평문 같은 자리가 뒤집힘) |
| **GCM** | CTR 암호화 + **인증 태그**(GHASH) | 기밀성 + 무결성을 한 번에. **AEAD**라고 불러요 |

**AEAD**(Authenticated Encryption with Associated Data)는 "암호화하면서, 암호문이 바뀌지 않았다는 **태그**(보통 128비트)도 함께 만드는" 방식이에요. 복호화할 때 태그가 안 맞으면 평문을 내놓지 않고 거부해요. 그래서 PBS의 AES-256-GCM 조각은 키가 있는 쪽에서 복원할 때 변조가 드러나요.

GCM의 대가는 **nonce**(한 번만 쓰는 값, IV)예요. 같은 키로 **같은 nonce를 두 번 쓰면** 두 평문의 XOR가 드러나고 인증도 깨져요. 그래서 구현은 nonce를 무작위로 뽑거나 카운터로 관리해요. 사용자가 직접 다룰 일은 거의 없지만, "AES-GCM은 nonce 재사용이 치명적"이라는 건 알아 두면 좋아요.

## 4. 공개키 암호: 서명과 인증서

대칭 암호의 근본 문제는 **키를 어떻게 나눠 갖느냐**예요. 처음 만나는 상대와 비밀 키를 미리 공유할 방법이 없어요.

**공개키 암호**는 키를 **한 쌍**으로 만들어요.

| 키 | 누가 갖나 | 쓰임 |
|---|---|---|
| **개인키** (private key) | 주인만 | 서명 만들기, (방식에 따라) 복호화 |
| **공개키** (public key) | 누구에게나 공개 | 서명 확인, (방식에 따라) 암호화 |

대표 알고리즘은 RSA, 타원곡선 계열(ECDSA, Ed25519)이에요.

### 전자서명

```
서명:  sig = Sign(개인키, Hash(문서))
검증:  Verify(공개키, Hash(문서), sig) → 참/거짓
```

- 문서 전체가 아니라 **해시에 서명**해요. 그래서 해시의 충돌 저항이 깨지면 서명도 깨져요(SHA-1이 서명에서 퇴출된 이유).
- 검증은 **공개키만 있으면 누구나** 해요. HMAC과 달리 검증자가 서명을 만들 수는 없어요. 그래서 "이 사람이 만들었다"를 제3자에게도 증명할 수 있어요.

### 인증서와 신뢰 사슬

서명을 확인하려면 공개키가 필요해요. 그런데 **그 공개키가 진짜 그 사람 것인지**는 어떻게 알죠? 답은 "믿을 만한 누군가가 서명해서 보증한다"예요. 이 보증서가 **인증서**(certificate, 보통 X.509 형식)예요.

인증서에 들어 있는 것:
- **주체**(subject): 이 키의 주인 (예: `pve1.example.com`, "Microsoft Windows Production PCA")
- 주체의 **공개키**
- **발급자**(issuer)와 **유효 기간**
- 발급자의 **서명**

![네 가지 암호 도구와 인증서 사슬](assets/B20-hash-and-crypto/crypto-tools.png)

발급자의 인증서는 또 그 위 발급자가 서명해요. 이렇게 올라가다 보면 **스스로 서명한 루트 인증서**에 닿아요. 루트는 증명할 방법이 없으니 **미리 믿기로 한 목록**(신뢰 저장소, trust store)에 넣어 둬요. 웹 브라우저의 루트 CA 목록, UEFI의 **db**가 이런 신뢰 저장소예요.

| 검증 단계 | 확인하는 것 |
|---|---|
| 1 | 받은 코드/인증서의 서명이 발급자 공개키로 맞나 |
| 2 | 발급자 인증서도 그 위 발급자 서명으로 맞나… (반복) |
| 3 | 사슬 끝이 **신뢰 저장소**에 있나 |
| 4 | (웹 TLS 등에서) 유효 기간 안인가, 폐기되지 않았나 |

[13]에 나오는 "UEFI 펌웨어는 부팅할 때 인증서 유효 기간을 보지 않는다"는 4단계를 펌웨어가 하지 않는다는 뜻이에요. 펌웨어에는 믿을 만한 시계가 없으니까요. 대신 폐기는 **dbx**(금지 목록)로 해요.

## 5. TPM: 해시를 되돌릴 수 없게 쌓는 칩

**TPM**(Trusted Platform Module)은 메인보드의 작은 보안 칩(또는 펌웨어로 구현된 기능)이에요. 키를 칩 안에서 만들고 **밖으로 꺼내지 않는** 게 핵심이고, 부팅 측정에 쓰는 **PCR**(Platform Configuration Register)을 가져요.

### PCR extend

PCR은 직접 값을 쓸 수 없고 **extend**로만 바꿀 수 있어요.

```
PCR_new = Hash(PCR_old || 측정값)      측정값 = 이번에 실행할 코드의 해시
```

해시의 성질 덕분에:
- **순서와 내용**이 모두 같아야 같은 최종값이 나와요.
- 역상 저항 때문에 원하는 값으로 **되돌리거나 맞출 수 없어요.** 재부팅해야 0으로 리셋돼요.

PC용 TPM 2.0은 보통 PCR 24개를 가지고, 번호마다 무엇을 측정할지 규격(TCG PC Client)이 정해 둬요. 예를 들어 PCR 0은 펌웨어 코드, PCR 4는 부트 관리자 코드, PCR 7은 Secure Boot 정책(켜짐 여부와 db/dbx 내용)이에요. 그리고 각 측정 내용은 **이벤트 로그**에 따로 남아서, 나중에 로그를 재생해 PCR 값을 다시 계산해 볼 수 있어요.

### seal / unseal

**봉인**(seal)은 데이터(예: 디스크 암호화 키)를 TPM의 키로 감싸면서 **"PCR이 이 값일 때만 풀 것"** 이라는 조건을 붙이는 거예요. 다음 부팅에 PCR 값이 같아야만 TPM이 풀어 줘요(unseal). BitLocker가 평소엔 비밀번호 없이 부팅되다가, 펌웨어나 Secure Boot 설정이 바뀌면 복구 키를 묻는 이유예요.

| | Secure Boot (서명 검증) | TPM 측정 부팅 (해시 누적) |
|---|---|---|
| 쓰는 도구 | 전자서명 + 인증서 사슬 (db/dbx) | 해시 + extend |
| 답하는 질문 | 이걸 실행해도 되나? | 실제로 무엇이 실행됐나? |
| 불일치 시 | 실행 거부 | 실행은 됨. 대신 seal된 비밀이 안 풀림 |

## 대가: 도구마다 얻는 것과 조건

| 도구 | 보장 | 키 | 비용 / 주의 |
|---|---|---|---|
| CRC | 우연한 오류 검출 | 없음 | 조작은 못 잡음 |
| 암호 해시 | 내용 동일성, 조작 검출(원본 해시를 믿을 수 있을 때) | 없음 | 해시값 자체를 안전하게 전달해야 의미가 있음 |
| HMAC | 키 보유자가 만든 것 | 대칭 (양쪽이 같은 키) | 제3자 증명 불가. 키가 새면 끝 |
| AES-GCM | 기밀성 + 무결성 | 대칭 | nonce 재사용 금지. 키를 잃으면 데이터도 잃음 |
| 전자서명 | 누구나 확인 가능한 출처 증명 | 개인키/공개키 | 공개키의 진위는 인증서 사슬과 신뢰 저장소에 기댐 |
| TPM | 부팅 경로 기록, 키를 칩 밖에 안 냄 | 칩 내부 | 측정할 뿐 막지는 않음. vTPM은 칩 격리가 없음 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 서명, 인증서 사슬, 신뢰 저장소 | [13] Secure Boot의 PK/KEK/db/dbx. db는 신뢰 저장소, dbx는 폐기 목록, 2011년 Microsoft 인증서 만료와 `ms-cert=2023k` |
| PCR extend, seal/unseal | [13] TPM 측정 부팅, BitLocker가 PCR 조건으로 키를 봉인. Secure Boot 키를 바꾸면 PCR 7 쪽 측정값이 달라져 복구 키를 묻는 이유 |
| TPM의 "키를 칩 밖으로 안 냄" | [13] vTPM(swtpm)은 상태가 호스트 볼륨에 있어서 이 보장이 없어요 |
| SHA-1, 변경 감지용 해시 | [15] instance-id = 생성한 user-data·network-config의 SHA-1. 보안이 아니라 "바뀌었나" 표시 |
| SHA-256, 내용 주소, 생일 문제 | [27] 조각 파일 이름 = SHA-256. 충돌 확률 계산, verify가 해시를 다시 계산해 이름과 비교 |
| 키를 섞은 해시 (HMAC 류) | [27] 암호화 백업의 조각 이름. 같은 키 안에서만 중복 제거 |
| AES-GCM, CRC-32 | [27] 조각 암호화, 서버가 키 없이 하는 verify는 CRC-32만 확인 |

## 직접 확인해 보기

평범한 리눅스 머신에서 해 볼 수 있어요.

```bash
# 1) 눈사태 효과: 글자 하나 차이
echo -n hello | sha256sum
echo -n hellp | sha256sum
#   → 64자리 16진수가 거의 전부 달라요.

# 2) CRC-32와 SHA-256 비교 (파이썬 표준 라이브러리)
python3 -c 'import zlib,hashlib; d=b"hello"; print(hex(zlib.crc32(d)), hashlib.sha256(d).hexdigest())'
#   → CRC는 8자리 16진수(32비트), SHA-256은 64자리예요.

# 3) HMAC: 같은 메시지라도 키가 다르면 값이 달라요
echo -n hello | openssl dgst -sha256 -hmac key1
echo -n hello | openssl dgst -sha256 -hmac key2

# 4) 인증서 들여다보기 (Proxmox 노드라면 웹 UI 인증서)
openssl x509 -in /etc/pve/local/pve-ssl.pem -noout -subject -issuer -dates -fingerprint -sha256
#   → subject(노드 이름), issuer(클러스터 CA), 유효 기간, SHA-256 지문이 나와요.
#     issuer가 subject와 다르면 다른 인증서(여기선 CA)가 서명한 거예요.
openssl x509 -in /etc/pve/pve-root-ca.pem -noout -subject -issuer
#   → 루트 CA는 subject와 issuer가 같아요 (스스로 서명).
#   일반 리눅스라면 아무 웹사이트로:
#   openssl s_client -connect example.com:443 -showcerts </dev/null
#   → 사슬의 인증서들이 차례로 나오고, 마지막에 "Verify return code: 0 (ok)" 같은 줄이 보여요.

# 5) Secure Boot 상태 (UEFI로 부팅한 머신)
mokutil --sb-state
#   → "SecureBoot enabled" 또는 "disabled"

# 6) TPM PCR 읽기 (TPM이 있고 tpm2-tools를 설치했다면)
ls /dev/tpm*
sudo tpm2_pcrread sha256:0,4,7
#   → PCR 번호별로 64자리 16진수가 보여요. 재부팅해도 부팅 경로가 같으면 같은 값이에요.
```

## 정리

- **CRC**는 우연한 오류를, **암호 해시**(SHA-256)는 조작까지 잡아요. 충돌은 생일 문제로 출력 비트의 절반(2^(n/2))에서 기대되고, SHA-256은 2^128이라 현실적으로 안전해요. SHA-1은 충돌이 실제로 만들어졌지만 변경 감지용으로는 아직 쓰여요.
- **HMAC**은 키를 섞은 해시예요. 같은 키·같은 입력이면 같은 값이라 비교에 쓰이고, 키 없이는 못 만들어요.
- **AES-GCM**은 암호화와 무결성 태그를 함께 주는 AEAD이고, nonce 재사용이 금기예요.
- **전자서명**은 개인키로 해시에 서명하고 공개키로 누구나 확인해요. **인증서 사슬**은 신뢰 저장소의 루트까지 이어져요. UEFI db가 그 저장소예요.
- **TPM**은 PCR extend로 부팅 경로를 되돌릴 수 없게 기록하고, **seal**로 그 값에 비밀을 묶어요.

## 더 읽을거리

- NIST FIPS 180-4 (SHA-2), FIPS 197 (AES), SP 800-38D (GCM)
- RFC 2104 (HMAC), RFC 5280 (X.509 인증서와 경로 검증)
- M. Stevens 외, *The first collision for full SHA-1* (CRYPTO 2017, shattered.io)
- Trusted Computing Group, *TCG PC Client Platform Firmware Profile Specification* (PCR 용도)
- UEFI Forum, *UEFI Specification* — Secure Boot 장
- Proxmox Backup Server 문서, *Technical Overview* (청크 해시와 암호화)

## 관련 글

- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [27] 매일 풀백업인데 용량은 그대로? PBS의 비밀
- [B22] PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs


---

# 031. Windows VM 제대로 만들기: UEFI, vTPM, virtio

> 분류: 가상화 · 본편 13 · 원문(티스토리): https://nyam-dh.tistory.com/84

> **한 줄 요약**: Windows VM이 리눅스 VM보다 까다로운 이유는 세 가지예요. **부팅 신뢰 사슬**(UEFI·Secure Boot·TPM)을 요구하고, **virtio 드라이버가 내장되어 있지 않고**, **자기가 Hyper-V 위에 있을 때만 쓰는 최적화 경로**가 있어요. Proxmox는 각각을 OVMF + EFI 디스크, swtpm 기반 vTPM, virtio-win 드라이버 ISO, 그리고 `ostype`에 따른 **Hyper-V enlightenment 자동 추가**로 풀어요.

## 이 글에서 답할 질문

- Windows 11은 왜 UEFI, Secure Boot, TPM 2.0을 요구하고, VM에서는 이걸 어떻게 흉내 내나요?
- 설치 화면에서 디스크가 안 보이는 이유는 정확히 무엇인가요?
- KVM은 Hyper-V가 아닌데, 왜 Windows VM에 Hyper-V 기능을 켜나요?
- `ostype: win11` 한 줄은 실제로 무엇을 바꾸나요?

## 💡 비유로 먼저 잡기

Windows는 **까다로운 외국인 손님**이에요.

- **입국 심사가 엄격해요(Secure Boot + TPM).** 여권(서명)이 없으면 들어오지 못하고, 입국 기록(측정값)이 금고(TPM)에 남아요. 기록이 달라지면 금고가 안 열려요(BitLocker 복구 키 요구).
- **자기 나라 말(드라이버)만 알아요.** 호텔(QEMU)이 virtio라는 효율적인 언어로 안내해도 못 알아들어요. 통역사(virtio-win 드라이버)를 붙여 줘야 해요.
- **자기 나라 호텔 체인(Hyper-V)의 VIP 서비스를 알아요.** 호텔이 "저희는 Hyper-V 체인 가맹점입니다"라고 간판을 걸면, 손님은 VIP 전용 빠른 통로(enlightenment)를 써요. KVM은 진짜 Hyper-V가 아니지만, 그 통로 몇 개를 똑같이 만들어 둔 거예요.

비유가 깨지는 지점은 TPM이에요. 진짜 금고는 물리적으로 따로 있지만, vTPM의 금고는 **호스트 디스크의 파일 하나**예요. 이 차이가 보안 의미를 바꿔요. 아래에서 다시 봐요.

## 1. 부팅 신뢰 사슬: OVMF, Secure Boot, vTPM

### 문제: "부팅한 코드가 진짜인가"를 어떻게 아나

OS 커널이 뜨기 전에 실행되는 코드(펌웨어, 부트로더)는 OS가 감시할 수 없어요. 여기에 악성 코드(부트킷)가 끼어들면 OS가 아무리 튼튼해도 소용없어요. 이 문제에 대한 답이 두 가지예요.

| 장치 | 방식 | 답하는 질문 |
|---|---|---|
| **Secure Boot** | **검증(verify)**: 다음 단계 코드의 서명을 확인하고, 신뢰 목록에 없으면 **실행을 거부** | "이 코드를 실행해도 되나?" |
| **TPM (측정 부팅)** | **측정(measure)**: 다음 단계 코드의 해시를 TPM의 PCR 레지스터에 **누적 기록**. 실행은 막지 않음 | "지금까지 실제로 무엇이 실행됐나?" |

둘은 경쟁 관계가 아니라 **짝**이에요. Secure Boot는 문을 지키고, TPM은 출입 기록을 남겨요.

TPM이 기록을 남기는 방식은 **extend**라는 연산 하나예요. PCR(Platform Configuration Register)은 직접 값을 쓸 수 없고, 이렇게만 바꿀 수 있어요.

```
PCR_new = Hash(PCR_old || 이번에_측정한_코드의_해시)
```

PCR은 부팅할 때 0으로 시작하고, 펌웨어 → 부트로더 → 커널 순서로 extend가 이어져요. 해시를 이어 붙여 다시 해시하니, **같은 코드가 같은 순서로 실행됐을 때만** 같은 최종값이 나와요. 중간에 한 바이트만 달라도, 순서만 바뀌어도 값이 완전히 달라지고, 원하는 값으로 되돌릴 방법도 없어요.

**봉인(seal)** 은 이 값을 자물쇠로 쓰는 기능이에요. BitLocker는 디스크 암호화 키를 TPM에 맡기면서 **"PCR 값이 지금과 같을 때만 풀어 줘"** 라는 조건을 붙여요. 다음 부팅 때 TPM은 현재 PCR 값이 조건과 맞는지 보고, 맞을 때만 키를 돌려줘요(unseal). 부팅 경로가 바뀌면 PCR 값이 달라져서 키가 안 풀리고, 복구 키를 물어봐요.

Windows 11이 TPM 2.0과 Secure Boot 가능한 UEFI를 요구하는 이유가 이 사슬을 전제로 보안 기능을 설계했기 때문이에요.

### VM에서는: 펌웨어도 TPM도 소프트웨어

![Windows VM의 부팅 신뢰 사슬](assets/13-windows-vm/boot-trust-chain.png)

**OVMF**(Open Virtual Machine Firmware)는 TianoCore EDK II 프로젝트의 UEFI 구현을 QEMU 가상 머신용으로 빌드한 펌웨어예요. Proxmox에서 `bios: ovmf`로 고르면 SeaBIOS 대신 OVMF가 게스트 메모리에 올라가요. ([11] Proxmox 설치와 첫 VM의 부팅 과정에서 2단계가 바뀌는 거예요.)

UEFI는 SeaBIOS와 달리 **상태를 저장**해요. 부팅 항목 목록과 Secure Boot 키가 NVRAM 변수에 들어가요. Secure Boot 키는 네 가지예요.

| 이름 | 무엇인가 | 역할 |
|---|---|---|
| **PK** (Platform Key) | 플랫폼 주인의 키 하나 | KEK를 바꿀 권한. 사슬의 꼭대기 |
| **KEK** (Key Exchange Key) | db/dbx를 고칠 수 있는 키 목록 | db·dbx 갱신에 서명 |
| **db** (허용 목록) | 믿는 인증서·해시 | 여기 있는 인증서로 서명된 코드만 실행 |
| **dbx** (금지 목록) | 폐기된 인증서·해시 | db에 있어도 여기 있으면 거부 (취약한 옛 부트로더 차단) |

실제 PC에서는 이 변수들이 메인보드의 플래시 칩에 있지만, VM에서는 저장할 곳이 따로 있어야 해요. 그게 **EFI 디스크**예요.

![OVMF와 vTPM의 연결](assets/13-windows-vm/firmware-wiring.png)

QEMU는 게스트에 **플래시 칩 두 개(pflash)** 를 보여 줘요. 하나는 펌웨어 코드가 든 **읽기 전용** 칩이고, 호스트의 공용 OVMF 파일을 그대로 붙여요. 다른 하나는 **쓰기 가능한** 변수 칩이고, VM마다 있는 EFI 디스크 볼륨을 붙여요. 그래서 펌웨어 패키지를 업데이트하면 모든 VM이 다음 시동부터 새 코드를 쓰고, Secure Boot 키와 부팅 항목은 VM마다 그대로 남아요.

```
bios: ovmf
efidisk0: local-lvm:vm-100-disk-1,efitype=4m,pre-enrolled-keys=1,size=4M
```

| 하위 옵션 | 의미 |
|---|---|
| `efitype=4m` | 4MB 크기 변수 저장소. Secure Boot를 지원하고 공간이 넉넉해서 새 VM에 권장되는 형식이에요. 옛 `2m` 형식은 Secure Boot를 쓰려면 EFI 디스크를 지우고 다시 만들어야 해요 |
| `pre-enrolled-keys=1` | 배포판과 Microsoft의 표준 Secure Boot 키를 미리 넣고 Secure Boot를 켠 상태로 시작해요. 끄고 싶으면 OVMF 설정 메뉴에서 끌 수 있어요 |

### Secure Boot 키와 2026년 인증서 만료

Secure Boot의 신뢰 목록(db)에는 보통 Microsoft 인증서 두 종류가 들어 있어요. 하나는 **Windows 부트 관리자**를 서명하는 인증서이고, 다른 하나는 리눅스 shim 같은 **서드파티 부트로더와 옵션 ROM**을 서명하는 인증서예요. 그 위에 db를 갱신할 권한을 가진 KEK가 있어요.

> 📌 **옵션 ROM**: 네트워크 카드나 GPU 같은 확장 카드에 들어 있는 작은 펌웨어 코드예요. 펌웨어가 부팅 중에 실행해서 그 장치를 초기화해요(예: PXE 네트워크 부팅). 펌웨어 단계에서 돌기 때문에 Secure Boot 검증 대상이에요.

여기서 시기적인 문제가 하나 있어요. Proxmox 공식 문서에 따르면 Microsoft의 **2011년 인증서들이 2026년 6월부터 만료**되고, 새 부트 구성 요소는 2023년 인증서로 서명돼요. UEFI 펌웨어는 부팅할 때 인증서 유효기간을 보지 않아서 기존에 서명된 부트로더가 갑자기 안 뜨지는 않아요. 하지만 **새 인증서가 db에 없으면 2023년 인증서로만 서명된 새 부트로더나 업데이트를 신뢰하지 못해요.**

Proxmox는 EFI 디스크에 어떤 인증서가 들어 있는지 `ms-cert=` 표시로 기록해요. 공식 문서 기준으로 `ms-cert=2023k`는 새 인증서가 모두 들어간 상태이고(`2023`, `2023w`는 일부만 들어갔을 수 있다는 표시예요), 최신 `pve-edk2-firmware`로 만든 EFI 디스크는 처음부터 이렇게 만들어져요. 옛 EFI 디스크는 웹 UI의 디스크 동작 메뉴나 `qm enroll-efi-keys <VMID>`(VM이 꺼진 상태에서)로 새 인증서를 넣을 수 있어요. BitLocker를 쓰는 VM이라면 Secure Boot 키가 바뀌면서 측정값이 달라지니, 먼저 BitLocker 보호기를 일시 중단해야 복구 키 요구를 피할 수 있어요.

### vTPM: swtpm과 tpmstate0

```
tpmstate0: local-lvm:vm-100-disk-2,size=4M,version=v2.0
```

Proxmox의 가상 TPM은 **swtpm**이라는 소프트웨어 TPM 에뮬레이터 프로세스예요. VM이 시작될 때 swtpm이 함께 뜨고, QEMU는 TPM 장치를 게스트에 보여 주면서 명령을 swtpm에 전달해요. (TIS와 CRB는 게스트가 TPM과 명령을 주고받는 **레지스터 규격** 두 가지예요. TIS는 옛 방식, CRB는 TPM 2.0용으로 더 단순한 방식이에요. 어느 쪽이든 명령 내용은 같아요.) TPM의 영속 상태(키 계층, NV 인덱스 등)는 `tpmstate0` 볼륨에 저장돼요.

- `version`은 `v1.2`와 `v2.0` 중 고르고, 공식 문서는 특별한 이유가 없으면 `v2.0`을 권해요. Windows 11은 2.0이 필요해요.
- `efidisk0`처럼 `tpmstate0`도 한 번 만들면 **바꿀 수는 없고 지웠다가 다시 만들 수만** 있어요. 다시 만들면 TPM 안의 키는 사라져요. BitLocker가 켜져 있었다면 복구 키가 필요해져요.

### 대가: vTPM은 무엇을 보장하고 무엇을 못 하나

물리 TPM은 키를 **칩 밖으로 내보내지 않는 것**이 핵심이에요. 그런데 vTPM의 상태는 호스트의 일반 볼륨에 있어요. 공식 문서도 에뮬레이션 TPM은 **실질적인 보안 이득이 없다**고 분명히 적어요. 호스트 root 권한이 있거나 스토리지를 읽을 수 있는 사람은 tpmstate 볼륨을 가져갈 수 있으니까요.

| vTPM이 해 주는 것 | vTPM이 못 하는 것 |
|---|---|
| Windows 11 설치 요구 조건 충족 | 호스트 관리자나 스토리지 접근자로부터 키 보호 |
| 게스트 안에서 측정 부팅, BitLocker, Windows Hello 같은 기능이 동작 | 물리 TPM 수준의 하드웨어 격리 |
| 게스트 내부 공격자(부트킷)에 대한 측정 부팅 방어 | 백업에서 tpmstate가 빠지면 BitLocker 키 복구 불가 |

그래서 vTPM을 쓰는 VM은 **EFI 디스크와 TPM 상태 볼륨까지 함께 백업**하고, **BitLocker 복구 키를 VM 밖에 따로 보관**하는 게 중요해요. vzdump는 VM 디스크와 함께 이 볼륨들도 백업 대상에 넣어요. (26편)

## 2. 드라이버: Windows는 virtio를 모른다

### 문제: 설치 화면에서 디스크가 안 보인다

[05] KVM과 QEMU, I/O 가상화에서 봤듯이, virtio는 가상화를 위해 설계한 **반가상화 장치**예요. 실제 하드웨어를 흉내 내지 않으니 게스트에 **전용 드라이버**가 있어야 해요.

리눅스 커널에는 virtio 드라이버가 기본으로 들어 있어요. 그래서 [11] Proxmox 설치와 첫 VM에서 리눅스는 그냥 됐어요. **Windows 설치 미디어에는 virtio 드라이버가 없어요.** Windows가 기본으로 아는 건 IDE, AHCI(SATA), Intel e1000 같은 실제 하드웨어예요.

![Windows는 virtio를 모른다](assets/13-windows-vm/driver-gap.png)

그래서 디스크를 `scsi0`(virtio-scsi)로 만들면, Windows 설치 프로그램이 "드라이브를 찾을 수 없습니다"라고 해요. 디스크가 없는 게 아니라 **컨트롤러를 다룰 드라이버가 없는** 거예요.

### 답: virtio-win 드라이버 ISO

Fedora 프로젝트가 배포하는 **virtio-win ISO**에 Windows용 virtio 드라이버가 모여 있어요. 주요 드라이버는 이래요.

| 드라이버 | 대상 장치 | Proxmox 설정 |
|---|---|---|
| `vioscsi` | virtio-scsi 컨트롤러 | `scsihw: virtio-scsi-single` (또는 `virtio-scsi-pci`) + `scsi0` |
| `viostor` | virtio-blk | `virtio0` |
| `NetKVM` | virtio-net | `net0: virtio=...` |
| `Balloon` | virtio-balloon | `balloon` (14편) |
| `vioserial` | virtio-serial | 게스트 에이전트 채널 (`agent: 1`, 14편) |
| `viorng` | virtio-rng | `rng0` |
| 게스트 에이전트 (qemu-ga) | - | 같은 ISO에 설치 프로그램 포함 (14편) |

설치 흐름은 이래요.

1. VM에 CD 드라이브를 하나 더 붙여 virtio-win ISO를 연결해요. (Windows ISO와 virtio-win ISO, 두 개)
2. Windows 설치 프로그램의 디스크 선택 화면에서 **"드라이버 로드"** 를 누르고, virtio-win CD의 `vioscsi` 폴더에서 해당 Windows 버전과 `amd64` 폴더를 골라요.
3. 디스크가 보이면 설치를 계속해요.
4. 설치가 끝나면 virtio-win CD의 통합 설치 프로그램(게스트 도구)으로 NetKVM, Balloon, 게스트 에이전트 등을 한 번에 설치해요.

> 💡 Windows 64비트는 **서명된 커널 드라이버만** 로드해요. Secure Boot가 켜져 있으면 더 엄격해요. 아무 데서나 받은 드라이버가 아니라 서명된 공식 배포본(virtio-win ISO)을 써야 하는 이유예요.

### 함정: 설치 후 컨트롤러를 바꾸면 부팅이 안 된다

"일단 SATA로 설치하고 나중에 virtio-scsi로 바꾸면 되지 않나?" 바꾸는 순간 Windows는 **INACCESSIBLE_BOOT_DEVICE** 블루스크린으로 멈춰요.

원리는 이래요. Windows는 부팅 초기에 **부팅 시작(boot-start)으로 표시된 드라이버만** 메모리에 올려요. 디스크 컨트롤러 드라이버가 이 목록에 없으면, 커널이 시스템 디스크를 읽을 방법이 없어요. 드라이버 파일이 디스크에 있어도 그 디스크를 읽을 드라이버가 없으니 닭과 달걀 문제예요.

그래서 컨트롤러를 바꿔야 한다면 순서가 중요해요.

1. 기존 컨트롤러로 부팅한 상태에서, **작은 임시 디스크를 virtio-scsi로 추가**해요.
2. Windows가 새 장치를 발견하면 virtio-win에서 `vioscsi` 드라이버를 설치해요. 이제 드라이버가 "이 시스템에서 쓰는 드라이버"로 등록돼요.
3. 종료하고, 부팅 디스크를 virtio-scsi로 옮기고, 임시 디스크를 지워요.

처음부터 설치 단계에서 `vioscsi`를 로드하는 게 가장 깔끔해요.

### 왜 이 고생을 하나: virtio를 쓰는 이유

| | 에뮬레이션 (SATA/AHCI, e1000) | virtio (vioscsi, NetKVM) |
|---|---|---|
| 드라이버 | Windows 내장 | 별도 설치 필요 |
| 동작 | 실제 하드웨어 레지스터를 흉내. 레지스터 접근마다 VM exit | 공유 메모리 링(virtqueue)으로 요청을 모아 전달 (07편) |
| 성능 | 낮음, CPU 사용 많음 | 높음 |
| 기능 | 제한적 | discard/TRIM, 멀티큐, iothread 등 (18편) |

설치 편의 대신 성능과 기능을 고르는 trade-off예요. 운영할 Windows VM이라면 virtio가 맞아요.

## 3. Hyper-V enlightenment: KVM이 Hyper-V인 척하는 이유

### 문제: Windows는 "진짜 하드웨어"를 가정하면 느리다

전가상화에서 게스트는 자기가 진짜 하드웨어 위에 있다고 가정해요. 그 가정 때문에 생기는 비효율이 있어요.

- **타이머와 시간 읽기**: Windows가 시간을 읽거나 타이머를 걸 때마다 가상 하드웨어(APIC 타이머, HPET 등)에 접근하면 VM exit가 나요.
- **APIC 접근**: 인터럽트 처리 끝(EOI)을 알릴 때마다 APIC 레지스터를 써야 하고, 이것도 exit예요. (06편)
- **스핀락**: 락을 잡은 vCPU가 호스트에서 밀려나 있으면 다른 vCPU는 하염없이 돌아요. ([12] vCPU와 CPU 타입의 락 보유자 선점)
- **감시 타이머(watchdog)**: Windows는 "CPU가 일정 시간 응답하지 않으면 문제"라고 판단해요. 그런데 VM에서는 vCPU가 호스트 스케줄러 때문에 잠깐 멈추는 게 정상이에요. 이걸 하드웨어 고장으로 오해하면 블루스크린이 날 수 있어요.

Microsoft는 자기 하이퍼바이저인 Hyper-V 위에서 이런 비효율을 없애려고, **Windows가 Hyper-V를 감지하면 쓰는 반가상화 인터페이스**를 만들었어요. 이 인터페이스를 Microsoft는 **enlightenment**라고 부르고, 명세(Hyper-V TLFS, Top Level Functional Specification)로 공개했어요.

### 원리: CPUID 서명 하나로 Windows의 코드 경로가 바뀐다

[12] vCPU와 CPU 타입에서 본 CPUID 표의 `0x40000000`번대 리프가 여기서 쓰여요.

1. Windows는 부팅할 때 CPUID로 하이퍼바이저 비트를 보고, `0x40000000` 리프에서 **하이퍼바이저 서명**을 읽어요.
2. QEMU는 Hyper-V enlightenment가 하나라도 켜지면 이 리프에 **"Microsoft Hv"** 서명과 Hyper-V 기능 목록을 넣어요. KVM 자신의 서명은 `0x40000100`번대로 옮겨요.
3. Windows는 "Hyper-V 위에 있구나" 하고 **기능 목록에 있는 enlightenment만** 골라 써요. 합성 MSR(Synthetic MSR)을 쓰거나 하이퍼콜을 불러요.

> 📌 **합성 MSR**: 실제 CPU에는 없고 Hyper-V 명세가 정의한 MSR 번호예요. 게스트가 여기에 읽고 쓰면 VM exit가 나고, 하이퍼바이저가 명세대로 처리해요.
>
> 📌 **하이퍼콜(hypercall)**: 게스트가 하이퍼바이저에 일부러 거는 "함수 호출"이에요. 시스템 콜이 앱→커널이라면, 하이퍼콜은 게스트 커널→하이퍼바이저예요. exit 한 번에 여러 일을 한꺼번에 부탁할 수 있어요.

4. KVM은 그 MSR과 하이퍼콜을 **Hyper-V 명세대로 구현**해 두었어요. Windows 입장에서는 Hyper-V와 구별할 필요가 없어요.

이건 [03] 전가상화 vs 반가상화에서 말한 반가상화예요. 다만 게스트 OS를 고치는 대신, **게스트 OS에 이미 들어 있는 반가상화 경로**를 하이퍼바이저가 맞춰 주는 방식이에요.

![Hyper-V enlightenment의 동작](assets/13-windows-vm/hyperv-enlightenments.png)

### 각 enlightenment가 줄이는 것

QEMU 문서 기준으로 Proxmox가 자동으로 켜는 것들의 역할을 정리하면 이래요.

| 플래그 | 무엇을 하나 | 줄이는 비용 / 막는 문제 |
|---|---|---|
| `hv_relaxed` | "하이퍼바이저 위에 있으니 감시 타이머 시간 초과를 끄라"고 알림 | vCPU가 잠깐 밀려났을 때의 오탐 블루스크린 |
| `hv_vapic` | VP Assist 페이지(vCPU마다 게스트와 하이퍼바이저가 함께 보는 메모리 한 페이지)로 APIC를 효율적으로 사용 (exit 없는 EOI 등) | 인터럽트마다의 APIC 접근 exit |
| `hv_spinlocks=0x1fff` | 스핀을 이 횟수만큼 시도한 뒤 하이퍼바이저에 알림 | 밀려난 락 보유자를 기다리며 헛도는 시간 |
| `hv_time` | 참조 TSC 페이지(TSC 값을 시간으로 바꾸는 배율·오프셋을 하이퍼바이저가 적어 두는 공유 페이지) 제공. TSC와 이 페이지만 읽어 시간 계산 | 시간 읽기마다의 exit |
| `hv_vpindex` | 각 vCPU의 번호를 MSR로 제공 | 다른 enlightenment(synic, stimer, ipi)의 전제 조건 |
| `hv_runtime` | vCPU가 실제로 돈 시간을 MSR로 제공 | 게스트가 "도둑맞은 시간"을 알 수 있게 함 |
| `hv_synic`, `hv_stimer` | 합성 인터럽트 컨트롤러와 vCPU당 합성 타이머 | 타이머 관련 exit, 유휴 상태 CPU 사용량 |
| `hv_ipi` | 하이퍼콜 한 번으로 여러 vCPU에 IPI 전송 | vCPU마다 APIC에 쓰는 exit |
| `hv_reset` | MSR로 게스트 리셋 | (보조 기능) |
| `hv_evmcs` | Enlightened VMCS. Windows 안에서 Hyper-V(중첩 가상화)를 돌릴 때 사용 | 중첩 가상화의 L2 exit 비용 (09편) |

의존 관계도 있어요. `hv_synic`과 `hv_ipi`는 `hv_vpindex`가 필요하고, `hv_stimer`는 `hv_vpindex`, `hv_synic`, `hv_time`이 모두 필요해요. (`hv_ipi`의 하이퍼콜은 "몇 번 vCPU들에 보내라"고 번호로 대상을 지정하니, 번호 체계인 `hv_vpindex`가 먼저 있어야 해요.) 하나하나 켜기보다 Proxmox가 알아서 묶어 켜 주는 게 편한 이유예요.

### `ostype`이 하는 일

Proxmox는 이 플래그를 사용자가 직접 고르게 하지 않아요. qemu-server 코드를 보면, `ostype`에서 Windows 버전을 읽고 그 버전과 **머신 타입 버전**에 따라 enlightenment 목록을 정해요.

> 📌 **머신 타입 버전**: `pc-q35-9.0`처럼 칩셋 종류(q35) 뒤에 QEMU 버전을 붙인 이름이에요. "QEMU 9.0 시절의 가상 하드웨어 구성 그대로"라는 약속이라, QEMU가 업그레이드돼도 같은 이름을 쓰면 게스트가 보는 장치 구성이 바뀌지 않아요.

- Vista 미만(`wxp`, `w2k` 등)이면 **아무 플래그도 붙지 않아요.** 또 `bios: ovmf`인데 Windows 8 미만이면 역시 전부 빠져요.
- Vista 이상 Windows 계열 `ostype`(`win11`, `win10`, `win8`, `win7`, `wvista` 등)이면 `hv_spinlocks`, `hv_vapic`, `hv_time`, `hv_reset`, `hv_vpindex`, `hv_runtime`이 붙어요.
- Windows 7 이상이면 `hv_relaxed`, `hv_synic`, `hv_stimer`, `hv_ipi`가 추가돼요.
- Windows 11이고 호스트가 Intel이면 `hv_evmcs`도 붙어요.
- GPU 패스스루를 하면 NVIDIA 드라이버 문제를 피하려고 `hv_vendor_id`를 설정해요. (33편)

그래서 **Windows VM의 `ostype`을 `l26`(리눅스)이나 `other`로 두면 이 최적화가 전부 빠져요.** Windows가 느리거나 유휴 상태에서도 CPU를 많이 쓴다면 가장 먼저 확인할 곳이에요. 실제로 붙은 플래그는 `qm showcmd`의 `-cpu` 줄에서 볼 수 있어요.

`ostype`은 이것 말고도 Windows용 기본값 몇 가지를 정해요. 예를 들어 Windows는 하드웨어 변화에 민감해서, **Windows VM의 머신 타입 버전은 만든 시점의 버전으로 고정**돼요. (리눅스 VM은 기본적으로 최신 버전을 써요.) Proxmox 업그레이드 후에도 Windows가 보는 칩셋이 그대로 유지되도록 하는 장치예요.

### 대가

| 얻는 것 | 잃는 것 |
|---|---|
| 타이머·APIC·IPI 관련 VM exit 감소, 유휴 CPU 사용량 감소 | Hyper-V 서명 때문에 일부 소프트웨어가 "Hyper-V 위"라고 인식 |
| 감시 타이머 오탐 방지 | 플래그 조합이 QEMU·머신 버전에 묶여 있어 수동 조정이 까다로움 |
| Windows가 이미 가진 경로를 써서 게스트 수정이 필요 없음 | 리눅스 게스트에는 해당 없음 (리눅스는 KVM 자체의 반가상화 인터페이스를 씀) |

## 종합: Windows 11 VM 설정 한 장

위 내용을 모으면, Windows 11 VM의 설정은 대략 이런 모양이에요. (값과 볼륨 이름은 예시예요.)

```
agent: 1
bios: ovmf
boot: order=scsi0;ide2
cores: 4
cpu: x86-64-v2-AES
efidisk0: local-lvm:vm-100-disk-0,efitype=4m,pre-enrolled-keys=1,size=4M
ide0: local:iso/virtio-win.iso,media=cdrom
ide2: local:iso/Win11.iso,media=cdrom
machine: pc-q35-...
memory: 8192
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0
ostype: win11
scsi0: local-lvm:vm-100-disk-1,discard=on,iothread=1,size=64G
scsihw: virtio-scsi-single
sockets: 1
tpmstate0: local-lvm:vm-100-disk-2,size=4M,version=v2.0
```

| 줄 | 이 글의 어느 부분 |
|---|---|
| `bios: ovmf`, `efidisk0` | 1. UEFI와 Secure Boot 키 저장소 |
| `tpmstate0` | 1. vTPM 상태 |
| `machine: pc-q35-...` | Windows는 만든 시점의 머신 버전으로 고정 |
| `ide0: virtio-win.iso` | 2. 설치 중 드라이버 로드 |
| `scsihw`, `scsi0`, `net0: virtio` | 2. virtio 장치 (vioscsi, NetKVM 필요) |
| `ostype: win11` | 3. Hyper-V enlightenment 자동 추가 |
| `cpu: x86-64-v2-AES` | Windows 11 24H2의 SSE4.2·POPCNT 요구 충족 ([12] vCPU와 CPU 타입) |
| `agent: 1` | 게스트 에이전트 채널 (14편) |
| `sockets: 1`, `cores: 4` | Windows 클라이언트 에디션의 소켓 수 제한 회피 ([12] vCPU와 CPU 타입) |

## Proxmox에서는

웹 UI의 Create VM 마법사에서 OS 종류를 Windows 11로 고르면, 이 글의 설정 상당수가 자동으로 맞춰져요. System 탭에서 OVMF, EFI 디스크, TPM을 추가하는 칸이 나오고, 최근 버전에서는 OS 탭에서 virtio 드라이버 ISO를 두 번째 CD로 붙이는 옵션도 있어요. 마법사가 무엇을 해 주는지 알고 쓰면, 문제가 생겼을 때 어느 줄을 봐야 할지 알 수 있어요.

CLI로 하나씩 붙인다면 이런 형태예요.

```bash
qm set 100 --bios ovmf --machine q35
qm set 100 --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1
qm set 100 --tpmstate0 local-lvm:1,version=v2.0
qm set 100 --ostype win11
qm set 100 --ide0 local:iso/virtio-win.iso,media=cdrom
```

`local-lvm:1`처럼 `스토리지:크기`를 주면 새 볼륨을 만들어요. EFI 디스크와 TPM 상태는 크기가 정해져 있어서 숫자는 형식상 값이에요.

## 직접 확인해 보기

```bash
### 호스트에서 ###

# 1) ostype이 -cpu 옵션을 어떻게 바꾸나
qm showcmd 100 --pretty | grep -- '-cpu'
#   → win11 VM이면 hv_relaxed, hv_vapic, hv_spinlocks=0x1fff, hv_time, hv_synic,
#     hv_stimer, hv_ipi 같은 항목이 쉼표로 이어져 보여요.
#   → 테스트용 VM에서 ostype을 l26으로 바꾸고 다시 실행하면 hv_ 항목이 사라지는 걸 볼 수 있어요.

# 2) OVMF 펌웨어와 EFI 디스크가 어떻게 연결되나
qm showcmd 100 --pretty | grep -i -E 'pflash|ovmf|efidisk'
#   → 읽기 전용 펌웨어 코드와, EFI 디스크 볼륨을 쓰기 가능한 변수 저장소로 붙이는
#     두 개의 플래시 장치가 보여요. "코드는 공용, 변수는 VM마다"라는 구조예요.

# 3) vTPM 프로세스
ps aux | grep [s]wtpm
#   → TPM을 붙인 VM이 켜져 있으면 VM마다 swtpm 프로세스가 하나씩 보여요.

# 4) EFI 디스크의 인증서 상태
qm config 100 | grep efidisk0
#   → ms-cert=2023k 같은 표시가 있는지 보세요. 없거나 다른 값이면 공식 문서의
#     인증서 갱신 절차를 확인하세요.

### Windows 게스트에서 ###

# 5) Secure Boot와 TPM 상태
#   - Win+R → msinfo32 → "보안 부팅 상태"가 "켜짐", "BIOS 모드"가 "UEFI"인지
#   - Win+R → tpm.msc → TPM 제조업체 정보와 "사양 버전 2.0"이 보이는지

# 6) Windows는 자기가 하이퍼바이저 위에 있다고 아는가
#   - 작업 관리자 → 성능 → CPU 화면에 "가상 머신: 예"가 보이면
#     Windows가 CPUID의 하이퍼바이저 정보를 읽은 거예요.

# 7) virtio 드라이버
#   - 장치 관리자 → 저장소 컨트롤러에 "Red Hat VirtIO SCSI pass-through controller",
#     네트워크 어댑터에 "Red Hat VirtIO Ethernet Adapter"가 보이는지
#   - 노란 느낌표가 있는 "PCI 장치"나 "기타 장치"가 있으면 아직 드라이버가 없는
#     virtio 장치예요 (balloon, serial 등).
```

**실험 추천: enlightenment의 효과 보기.** 테스트용 Windows VM을 유휴 상태로 두고, 호스트에서 `top -p $(cat /var/run/qemu-server/100.pid)`로 QEMU 프로세스의 CPU 사용률을 지켜보세요. 그다음 `ostype`을 `other`로 바꿔 재부팅하고 같은 걸 보세요. 유휴 상태 CPU 사용률이 달라지는지 비교하면, 타이머 관련 enlightenment가 줄여 주는 비용을 체감할 수 있어요. (차이의 크기는 Windows 버전과 호스트에 따라 달라요.)

## 정리

- Windows 11의 부팅 신뢰 사슬은 **Secure Boot(검증)** 와 **TPM(측정)** 이 짝이에요. Proxmox는 OVMF + `efidisk0`(키와 변수 저장), swtpm + `tpmstate0`(TPM 상태)으로 이걸 소프트웨어로 만들어요. vTPM은 호환성을 주지만 물리 TPM 수준의 보호는 아니에요.
- Microsoft 2011년 Secure Boot 인증서가 2026년에 만료되면서, EFI 디스크에 **2023년 인증서**가 들어 있는지(`ms-cert=2023k`) 확인해야 해요.
- Windows는 virtio 드라이버가 없어서, **virtio-win ISO**의 `vioscsi`를 설치 중에 로드해야 해요. 설치 후 컨트롤러를 바꿀 땐 boot-start 드라이버 문제를 피하는 순서가 필요해요.
- **Hyper-V enlightenment**는 Windows가 이미 가진 반가상화 경로를 KVM이 Hyper-V 명세대로 맞춰 주는 거예요. `ostype`을 Windows로 두면 qemu-server가 버전에 맞게 자동으로 켜요.

## 더 읽을거리

- Proxmox VE Administration Guide, "QEMU/KVM Virtual Machines" → BIOS and UEFI, Trusted Platform Module (TPM), OS Type 절
- Proxmox VE Wiki: "Windows 11 guest best practices", "Windows VirtIO Drivers"
- QEMU 문서: "Hyper-V Enlightenments" (qemu.org/docs/master/system/i386/hyperv.html), "TPM Device Emulation"
- Microsoft: Hypervisor Top Level Functional Specification (TLFS)
- virtio-win 프로젝트 (github.com/virtio-win/kvm-guest-drivers-windows)
- TianoCore EDK II / OVMF 문서, swtpm 프로젝트 (github.com/stefanberger/swtpm)

## 관련 글

- 선수 지식: [B22] PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs / [B20] 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM
- [03] 전가상화 vs 반가상화, 왜 또 나눌까?
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법


---

# 032. 블록 장치, 파일시스템, 마운트, Copy-on-Write

> 분류: 가상화 · 기초 지식 B08 · 원문(티스토리): https://nyam-dh.tistory.com/58

> **한 줄 요약**: 디스크는 **번호 붙은 칸(블록)의 긴 줄**일 뿐이고, "파일"과 "폴더"는 **파일시스템**이 그 칸들 위에 만든 약속이에요. 파일시스템을 디렉터리 트리의 한 자리에 붙이는 게 **마운트**이고, 리눅스는 이 마운트 표를 프로세스마다 다르게 보여 줄 수도 있어요. 스냅샷과 클론의 공통 원리는 **Copy-on-Write**예요. "같은 블록을 함께 쓰다가, 누가 고치려는 순간에만 갈라진다"는 생각이에요.

## 이 글에서 답할 질문

- 블록 장치와 파일시스템은 무엇이 다르고, inode·extent·저널은 무슨 역할을 할까요?
- 마운트, 바인드 마운트, `pivot_root`는 각각 무엇을 바꿀까요? `/proc`이나 FUSE처럼 디스크가 없는 파일시스템은 어떻게 동작할까요?
- atime과 relatime은 왜 본편 [27]의 "24시간 5분"과 이어질까요?
- Copy-on-Write와 Redirect-on-Write는 무엇이 다르고, 참조 카운트·B-tree·머클 트리는 어디에 쓰일까요?

## 💡 비유로 먼저 잡기

**거대한 창고**를 떠올려 보세요.

- **블록 장치** = 번호만 붙은 선반 칸이 끝없이 늘어선 창고예요. 칸에는 이름이 없어요. "37,201번 칸 꺼내 줘"만 통해요.
- **파일시스템** = 창고 입구의 **장부**예요. "보고서.txt는 37,201~37,240번 칸"이라고 적어 둬요. 장부 덕분에 이름으로 물건을 찾아요.
- **마운트** = 회사 건물 안내도의 "3층 B구역"에 **이 창고로 가는 문**을 다는 거예요. 바인드 마운트는 같은 창고의 한 구역으로 가는 **문을 하나 더** 다는 거고요.
- **Copy-on-Write** = 두 부서가 한 권의 매뉴얼을 같이 보다가, 한 부서가 **고치려는 순간에만** 그 쪽을 복사해 자기 것으로 만드는 거예요.

비유가 깨지는 곳도 있어요. 창고 장부는 사람이 천천히 고치지만, 컴퓨터는 장부를 고치다 **전원이 나갈 수 있어요.** 장부와 칸이 어긋나지 않게 하는 장치(저널, CoW)가 필요한 이유예요.

## 1. 블록 장치: 번호 붙은 칸의 줄

**블록 장치**(block device)는 고정 크기 칸을 번호로 읽고 쓰는 장치예요. 칸 하나를 **섹터**(보통 512바이트나 4KiB)라고 하고, 번호를 **LBA**(Logical Block Address)라고 해요. HDD, SSD, USB 메모리가 모두 이렇게 보이고, 리눅스에서는 `/dev/sda`, `/dev/nvme0n1` 같은 파일로 나타나요.

블록 장치가 아는 건 "몇 번 칸부터 몇 칸 읽기/쓰기"뿐이에요. 파일 이름도, 폴더도, 권한도 몰라요.

블록 장치는 **쌓을 수 있다**는 게 중요해요. 파티션(`/dev/sda1`)도, LVM 논리 볼륨도, ZFS의 zvol(`/dev/zvol/...`)도, Ceph RBD를 커널로 붙인 `/dev/rbd0`도, VM 안의 `/dev/vda`도 모두 블록 장치예요. 겉모습이 같아서 위에 무엇이든 올릴 수 있어요.

## 2. 파일시스템: 칸 위에 만든 장부

**파일시스템**(filesystem)은 블록 장치 위에 "이름 → 칸"의 장부를 만들어요. ext4, XFS, Btrfs, ZFS, FAT, ISO9660(CD 형식)이 모두 파일시스템이에요. 장부의 주요 부품은 이래요.

| 부품 | 하는 일 |
|---|---|
| **슈퍼블록**(superblock) | 파일시스템 전체 정보. 종류, 크기, **볼륨 라벨**, UUID |
| **inode** | 파일 하나의 **메타데이터**. 소유자, 권한, 크기, 시각(atime·mtime·ctime), 그리고 **데이터가 있는 칸의 위치** |
| **디렉터리 항목**(dentry) | "이름 → inode 번호"의 표. 파일 이름은 inode가 아니라 디렉터리에 있어요 |
| **extent** | "시작 칸 번호 + 길이"로 연속된 칸 묶음을 한 줄로 적는 방식. 칸 하나하나를 적는 것보다 장부가 훨씬 작아요 |
| **빈 칸 지도** | 어느 칸이 비었는지 (비트맵 등) |

예를 들어 `/home/a/report.txt`를 읽으면, 파일시스템은 `/` 디렉터리에서 `home`의 inode를 찾고, 거기서 `a`, 다시 `report.txt`의 inode를 찾아요. inode의 extent 목록을 보고 "LBA 37,201부터 40칸"을 블록 장치에 요청해요.

> 💡 파일 이름이 inode 밖에 있어서, 한 inode에 이름을 여러 개 붙일 수 있어요(하드 링크). 반대로 이름 없이 inode만 남는 경우도 있어요. 열려 있는 파일을 지우면 이름은 사라지지만, 마지막 사용자가 닫을 때까지 inode와 데이터는 남아요.

### 저널링: 장부를 고치다 전원이 나가면

파일 하나를 만들려면 여러 곳을 고쳐야 해요. inode 할당, 빈 칸 지도, 디렉터리 항목, 데이터 칸이에요. 이 중간에 전원이 나가면 "디렉터리에는 있는데 inode는 빈" 식의 모순이 생겨요. 예전에는 부팅 때 `fsck`로 디스크 전체를 훑어 고쳤어요.

**저널링**(journaling)은 고치기 전에 **"이렇게 고칠 거예요"를 저널이라는 별도 구역에 먼저** 적어요. 저널 기록이 끝난 뒤 제자리를 고쳐요. 중간에 끊기면, 재시작 때 저널을 보고 **끝난 기록은 다시 적용, 덜 쓴 기록은 버려요.** ext4의 기본 동작은 메타데이터만 저널에 쓰고, 데이터는 메타데이터보다 먼저 디스크에 쓰도록 순서만 맞춰요(`data=ordered`).

저널은 "제자리에 덮어쓰기"를 안전하게 만드는 방법이에요. 아예 **제자리를 덮어쓰지 않는** 방법도 있는데, 그게 6장의 Copy-on-Write 파일시스템(ZFS, Btrfs)이에요.

## 3. 마운트: 장부를 트리의 한 자리에 붙이기

리눅스에는 드라이브 문자(C:, D:)가 없어요. **디렉터리 트리 하나**만 있고, 파일시스템을 그 트리의 한 디렉터리에 **붙여요.** 이게 **마운트**(mount)예요.

```bash
mount /dev/sdb1 /mnt/data     # sdb1의 파일시스템을 /mnt/data 자리에 붙임
```

이제 `/mnt/data/x`를 열면 커널의 **VFS**(Virtual File System) 계층이 "이 경로는 sdb1의 ext4가 맡는다"를 알고 그 파일시스템에 요청을 넘겨요. 원래 `/mnt/data`에 있던 내용은 마운트를 떼기 전까지 가려져요.

![블록 장치에서 파일까지: 파일시스템, 마운트, 바인드 마운트](assets/B08-block-filesystem-mount-cow/fs-mount-layers.png)

### 바인드 마운트

**바인드 마운트**(bind mount)는 이미 트리에 있는 **디렉터리 하나를 다른 자리에도** 보이게 해요.

```bash
mount --bind /srv/share /var/lib/lxc/101/rootfs/share
```

복사도 링크도 아니에요. **같은 inode들**이 두 경로로 보여요. 한쪽에서 쓰면 다른 쪽에서도 바로 보여요. 파일의 소유자(UID 숫자)도 그대로 보이니, 보는 쪽이 UID를 다르게 해석하면 소유자가 이상하게 보일 수 있어요(본편 [25]의 `nobody`).

### mount namespace와 pivot_root

마운트 표는 원래 시스템에 하나였어요. 리눅스의 **mount namespace**는 이 표를 **프로세스 그룹마다 따로** 가지게 해요. 새 namespace 안에서 마운트하거나 떼어도 바깥에는 안 보여요.

컨테이너는 이걸로 자기만의 `/`를 만들어요.

1. 새 mount namespace를 만들어요. 처음엔 바깥 표의 복사본이에요.
2. 컨테이너의 루트 파일시스템을 어딘가에 마운트해요.
3. **`pivot_root`** 로 그 파일시스템을 새 `/`로 올리고, 옛 `/`는 다른 자리로 옮겨요.
4. 옛 `/`를 떼어(umount) 버려요. 이 namespace의 표에서 호스트 `/`가 사라져요.

비슷한 옛 도구인 `chroot`는 프로세스의 "루트 디렉터리" 기준만 바꿔요. 마운트 표에는 호스트 `/`가 그대로 남아 있어서, 권한이 있으면 빠져나갈 길이 있어요. `pivot_root` + umount는 그 길 자체를 없애요.

### 디스크가 없는 파일시스템: procfs, sysfs, FUSE

파일시스템이 꼭 블록 장치 위에 있어야 하는 건 아니에요. VFS에게 "이 경로의 읽기/쓰기는 내가 처리할게"라고 말하기만 하면 돼요.

| 종류 | 내용은 어디서 오나 | 예 |
|---|---|---|
| **procfs** (`/proc`) | 커널이 읽는 순간 만들어 줌. 프로세스 정보와 각종 커널 상태 | `/proc/meminfo`, `/proc/<pid>/status` |
| **sysfs** (`/sys`) | 커널의 장치·드라이버·모듈 객체를 디렉터리로 보여 줌 | `/sys/block/sda/queue/...` |
| **tmpfs** | 메모리(페이지 캐시) | `/run`, `/dev/shm` |
| **FUSE** | **사용자 공간 프로세스**가 대답함 | pmxcfs의 `/etc/pve`, sshfs |

**FUSE**(Filesystem in Userspace)는 커널에 작은 중계 모듈만 두고, 실제 파일시스템 로직은 일반 프로그램이 맡게 해요. 경로는 이래요.

```
앱: open("/etc/pve/storage.cfg") → read()
  → 커널 VFS: "이 마운트는 FUSE"
  → /dev/fuse를 통해 담당 프로세스에 "storage.cfg 읽어 줘" 요청
  → 프로세스가 자기 방식(메모리, DB, 네트워크)으로 내용을 만들어 응답
  → 커널이 앱에게 돌려줌
```

장점은 커널 코드를 안 짜고 파일시스템을 만들 수 있다는 것, 대가는 요청마다 커널과 사용자 공간을 오가는 비용과 POSIX 기능을 다 구현하지 않을 수 있다는 점이에요.

## 4. atime과 relatime

inode에는 시각이 세 개 있어요.

| 시각 | 언제 바뀌나 |
|---|---|
| **mtime** (modify) | 파일 **내용**이 바뀔 때 |
| **ctime** (change) | inode(권한, 소유자, 링크 수 등)나 내용이 바뀔 때 |
| **atime** (access) | 파일을 **읽을 때** |

atime이 문제예요. 원래 뜻대로라면 **읽을 때마다 inode를 고쳐 써야** 해요. 읽기가 쓰기를 부르는 거라 성능에 나빠요. 그래서 마운트 옵션이 있어요.

| 옵션 | 동작 |
|---|---|
| `strictatime` | 읽을 때마다 atime 갱신 (원래 뜻) |
| `noatime` | atime을 갱신하지 않음 |
| **`relatime`** | atime이 mtime이나 ctime보다 이전이거나, **마지막 갱신에서 24시간이 지났을 때만** 갱신 |

리눅스는 오래전부터 `relatime`을 기본으로 써요. "이 파일을 마지막으로 읽은 뒤 수정됐나"를 판단하는 프로그램은 계속 동작하면서, 대부분의 atime 쓰기를 없애요.

대가는 **"atime이 최근 접근을 반영한다"는 보장이 24시간 단위로 흐려진다**는 점이에요. 어떤 파일을 방금 읽었어도, atime은 최대 24시간 전 값일 수 있어요. 본편 [27]의 PBS 가비지 컬렉션이 "24시간 5분 전"보다 오래된 조각만 지우는 이유가 이거예요.

## 5. Copy-on-Write와 Redirect-on-Write

스냅샷, 클론, KSM, 심지어 `fork()`까지 같은 원리를 써요. **"공유하다가, 쓸 때 갈라진다."** 그런데 갈라지는 방식이 두 가지예요.

![Copy-on-Write와 Redirect-on-Write](assets/B08-block-filesystem-mount-cow/cow-vs-row.png)

| | 고전 CoW (copy-before-write) | RoW (Redirect-on-Write) |
|---|---|---|
| 스냅샷 뒤 블록 X에 쓰기 | ① 옛 X를 **스냅샷 구역에 복사** ② 원래 자리 X에 새 데이터를 덮어씀 | 새 데이터를 **빈 자리에 씀**, 현재 지도만 새 자리를 가리키게 고침 |
| 첫 쓰기 비용 | 읽기 1 + 쓰기 2 | 쓰기 1 (+ 지도 갱신) |
| 현재 데이터의 위치 | 원래 자리에 연속 그대로 | 점점 흩어짐(단편화) |
| 스냅샷 지우기 | 스냅샷 구역만 버리면 끝 | 스냅샷만 쓰던 블록을 찾아 해제해야 함 |
| 예 | 옛 LVM(thick) 스냅샷 | qcow2, LVM-thin, ZFS, Btrfs |

이름이 헷갈리는 이유가 있어요. ZFS·Btrfs·qcow2처럼 표의 오른쪽 방식을 쓰는 시스템도 흔히 "Copy-on-Write"라고 불러요. 넓게는 "쓸 때 갈라진다"는 뜻으로 CoW라고 부르고, 좁게 나누면 왼쪽이 CoW, 오른쪽이 RoW예요. 본편 [19]는 둘을 함께 "CoW 또는 그 변형인 RoW"로 불러요.

**부분 쓰기**는 둘을 섞어요. qcow2 클러스터가 64KiB인데 4KiB만 쓰면, 새 클러스터를 할당(RoW)하고 **나머지 60KiB는 옛 클러스터에서 복사**해 와야 해요. 이 복사가 스냅샷 직후 쓰기가 느려지는 이유예요.

### 공유를 어떻게 아나: 참조 카운트

"이 블록을 지금 몇 군데서 쓰고 있나"를 세는 숫자가 **참조 카운트**(reference count, refcount)예요.

- 스냅샷을 찍으면 공유하게 된 블록들의 refcount가 늘어요.
- 쓰기 전에 refcount가 1이면 **혼자 쓰는 중**이니 제자리에 써도 돼요. 2 이상이면 갈라져야 해요.
- 스냅샷을 지우면 refcount가 줄고, **0이 된 블록만** 해제해요.

qcow2는 이 숫자를 refcount 표에 명시적으로 적어요. 다른 시스템은 같은 질문에 다른 방법으로 답해요. ZFS는 블록이 만들어진 시점(birth txg)과 스냅샷 시점을 비교하고, PBS는 별도 카운트 없이 atime 표시로 "아직 쓰는 조각"을 가려요([27]).

### 메모리에서의 CoW: fork와 KSM

같은 원리가 메모리 페이지에도 있어요. 두 가상 페이지가 **같은 물리 페이지**를 가리키게 하고, 페이지 테이블에서 **쓰기 금지**로 표시해요([B03] 가상 메모리: 페이지 테이블과 TLB). 누가 쓰려 하면 page fault가 나고, 커널이 그 페이지를 **복사해 쓰는 쪽에만** 새 물리 페이지를 줘요. `fork()`가 부모 메모리를 실제로 복사하지 않고도 빠른 이유이고, 본편 [14]의 KSM이 합친 페이지를 지키는 방법이에요.

## 6. 장부를 담는 트리: B-tree와 머클 트리

CoW 시스템의 "지도"는 보통 트리예요. 두 가지 트리가 자주 나와요.

**B-tree**: 한 노드에 키를 수백 개씩 담는 **넓고 낮은** 정렬 트리예요. 노드 하나를 디스크 블록 하나에 맞추면, 수십억 개 항목도 **몇 단계만** 내려가면 찾아요. 디스크는 한 번 읽을 때 블록 단위로 읽으니, 단계 수가 곧 I/O 횟수예요. 파일시스템 색인(ext4의 extent 트리, Btrfs), 데이터베이스, dm-thin의 매핑 메타데이터에 쓰여요.

CoW와 트리는 궁합이 좋아요. 잎 블록 하나를 새 자리에 쓰면, 그걸 가리키는 부모도 새로 써야 하고, 그게 뿌리까지 올라가요. 마지막에 **뿌리 포인터 하나만 바꾸면** 새 트리가 한 번에 "현재"가 돼요. 옛 뿌리를 버리지 않고 두면 그게 곧 스냅샷이에요. 본편 [17]에서 본 ZFS의 uberblock 구조예요.

**머클 트리**(Merkle tree): 부모가 자식 블록의 **해시(체크섬)** 를 들고 있는 트리예요.

- 블록을 읽을 때 부모가 가진 해시와 비교하면, 디스크가 **틀린 데이터를 조용히** 돌려줘도 잡아요.
- 뿌리의 해시 하나가 트리 전체 내용을 대표해요. 두 트리의 뿌리 해시가 같으면 내용 전체가 같아요.

ZFS가 블록 포인터에 자식의 체크섬을 넣는 게 머클 트리 구조예요. 해시 자체는 [B20] 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM에서 다뤄요.

## 가상화와의 연결

| 이 글의 개념 | 본편에서 쓰이는 곳 |
|---|---|
| 페이지 단위 CoW (쓰기 금지 + fault 시 복사) | [14] KSM이 합친 페이지에 게스트가 쓰면 그 순간 갈라져요 |
| 슈퍼블록의 볼륨 라벨 | [15] cloud-init NoCloud는 **라벨이 `cidata`인 파일시스템**(ISO9660)을 찾아요 |
| RoW와 백킹 파일 | [15] 링크드 클론의 qcow2 백킹 체인. 없는 클러스터는 백킹 파일에서 읽고, 쓰기는 자기 파일에 |
| zvol, CoW 트리, 머클 트리, 체크섬 | [17] ZFS의 원리 1·2 |
| CoW vs RoW, refcount, B-tree, 부분 쓰기 복사 | [19] qcow2 refcount와 COPIED 플래그, LVM-thin 청크 공유, ZFS 스냅샷 |
| mount namespace, `pivot_root`, `/proc`·`/sys` 재마운트 | [24] 컨테이너의 루트 파일시스템 |
| 바인드 마운트와 UID 숫자 | [25] `mp0:` 바인드 마운트가 `nobody`로 보이는 이유 |
| atime, `relatime` | [27] PBS GC의 mark/sweep과 "24시간 5분" |
| FUSE | [29] `/etc/pve`가 pmxcfs의 FUSE 마운트 |
| 객체 단위 CoW | [32] RBD 스냅샷은 RADOS 객체 스냅샷 위에서 동작해요. 스냅샷 뒤 처음 고치는 객체만 갈라져요 |
| 블록 장치 위에 블록 장치 | VM의 `/dev/vda` → QEMU → 호스트의 파일·LV·zvol·RBD. 층마다 이 글의 개념이 반복돼요 ([16], [18]) |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) 블록 장치와 그 위의 파일시스템, 마운트 위치
lsblk -f
#   → NAME / FSTYPE / LABEL / UUID / MOUNTPOINTS 열이 보여요.
#     파티션, LVM, zvol이 트리로 쌓인 모습과 각 층의 파일시스템 종류를 볼 수 있어요.

# 2) 파일 하나의 inode와 세 시각
stat /etc/hostname
#   → Inode 번호, Links(하드 링크 수), Access/Modify/Change 시각이 나와요.

# 3) 파일의 extent (ext4 등에서)
sudo filefrag -v /usr/bin/bash | head
#   → "logical_offset ... physical_offset ... length" 표가 extent 목록이에요.
#     ZFS처럼 지원하지 않는 파일시스템에서는 오류가 나거나 다르게 보일 수 있어요.

# 4) 마운트 표와 옵션 (relatime 확인)
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS | head -20
#   → OPTIONS에 rw,relatime 같은 값이 보여요. proc, sysfs, tmpfs, fuse 같은 디스크 없는 FS도 섞여 있어요.

# 5) 바인드 마운트 해 보기 (실험용 디렉터리)
sudo mkdir -p /tmp/a /tmp/b && echo hi | sudo tee /tmp/a/f >/dev/null
sudo mount --bind /tmp/a /tmp/b && ls -i /tmp/a/f /tmp/b/f
#   → 두 경로의 inode 번호가 같아요. 같은 파일이 두 자리에 보이는 거예요.
sudo umount /tmp/b

# 6) mount namespace: 안에서 한 마운트는 밖에 안 보여요
sudo unshare --mount sh -c 'mount -t tmpfs none /mnt && findmnt /mnt; sleep 1'
findmnt /mnt
#   → 안에서는 tmpfs가 보이고, 밖에서는 아무것도 안 나와요.

# 7) 라벨로 파일시스템 찾기 (cloud-init VM 안이라면)
sudo blkid -t LABEL=cidata
#   → /dev/sr0: LABEL="cidata" TYPE="iso9660" 같은 형태로 나와요.
```

## 정리

- **블록 장치**는 번호 붙은 칸의 줄이고, **파일시스템**은 그 위에 슈퍼블록·inode·디렉터리·extent로 "이름 → 칸" 장부를 만들어요. **저널**은 제자리 덮어쓰기를 전원 장애에서 지켜요.
- **마운트**는 파일시스템을 디렉터리 트리에 붙이는 일이고, **바인드 마운트**는 같은 디렉터리를 다른 자리에도 보이게 해요. **mount namespace**와 **`pivot_root`** 로 컨테이너는 자기만의 `/`를 가져요.
- `/proc`, `/sys`, **FUSE**처럼 디스크 없이 커널이나 사용자 프로세스가 대답하는 파일시스템도 있어요.
- `relatime`은 atime 갱신을 24시간 단위로 줄여요. atime을 표시로 쓰는 프로그램은 이 오차를 감안해야 해요.
- 스냅샷과 클론의 원리는 **CoW/RoW**예요. 공유 여부는 **참조 카운트** 같은 방법으로 알고, 지도는 **B-tree**로, 무결성은 **머클 트리**로 지켜요.

## 더 읽을거리

- 리눅스 커널 문서: *Documentation/filesystems/vfs.rst*, *Documentation/filesystems/fuse.rst*
- man 페이지: `mount(8)`의 atime 옵션 설명, `pivot_root(2)`, `mount_namespaces(7)`
- ext4 문서: *Documentation/filesystems/ext4/* (inode, extent, 저널)
- R. Bayer, E. McCreight, *Organization and Maintenance of Large Ordered Indexes*, 1972 (B-tree)
- QEMU 문서: *docs/interop/qcow2.txt* (refcount, 백킹 파일)

## 관련 글

- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [19] 스냅샷은 복사가 아니다
- [24] 컨테이너는 가벼운 VM이 아니다
- [25] 컨테이너 안의 root는 진짜 root일까
- [27] 매일 풀백업인데 용량은 그대로? PBS의 비밀
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
- [B03] 가상 메모리: 페이지 테이블과 TLB
- [B07] RAID와 이레이저 코딩
- [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring
- [B21] LVM과 device-mapper: PV, VG, LV, thin pool


---

# 033. 게스트와 대화하는 법: Guest Agent, Ballooning, KSM

> 분류: 가상화 · 본편 14 · 원문(티스토리): https://nyam-dh.tistory.com/85

> **한 줄 요약**: 하이퍼바이저는 게스트 **안쪽 사정**을 모르기 때문에, 알아내려면 게스트의 협조가 필요해요. Guest Agent는 **명령과 정보**를, 풍선(balloon) 드라이버는 **메모리 반납**을 협조받는 통로예요. KSM은 반대로 **협조 없이** 호스트가 혼자 메모리를 아끼는 방법이고, 그 대가로 보안 위험이 생겨요.

## 이 글에서 답할 질문

- 호스트는 VM에 메모리를 줬는데, 왜 그 메모리를 **쉽게 돌려받지 못할까요?**
- Proxmox는 게스트의 IP 주소를 어떻게 알아낼까요? 백업할 때 "파일시스템을 얼린다"는 건 정확히 무슨 일일까요?
- 풍선 드라이버는 메모리를 "빼앗는" 걸까요, "돌려받는" 걸까요?
- 똑같은 페이지를 합치면 메모리가 줄어드는데, Proxmox는 왜 호스팅 환경에서 KSM을 끄라고 할까요?

## 💡 비유로 먼저 잡기

호텔(호스트)과 투숙객(게스트)을 떠올려 보세요.

- **Guest Agent**는 객실에 있는 **인터폰**이에요. 프런트가 "체크아웃 준비해 주세요", "지금 몇 분 계세요?"라고 물을 수 있어요. 투숙객이 수화기를 들어야(에이전트가 설치돼 있어야) 통해요.
- **풍선(ballooning)**은 프런트가 "방 하나 비워 주실 수 있나요?"라고 **부탁**하는 거예요. 투숙객은 어느 방이 비었는지 알고 있으니 스스로 골라서 열쇠를 반납해요.
- **KSM**은 투숙객 몰래 프런트가 **똑같은 비품을 한 세트만 남기는** 거예요. 손님 열 명이 같은 신문을 받았다면 한 부만 두고 같이 보게 해요. 누가 신문에 낙서하려는 순간에만 새 신문을 줘요.

비유가 깨지는 지점도 있어요. 실제 KSM은 "누가 같은 신문을 보고 있는지"가 **시간 차이로 새어 나갈 수 있어요.** 그게 KSM의 보안 문제예요.

## 출발점: 의미의 간극(semantic gap)

[01] 가상화란? VM의 조건과 분류 지도에서 본 것처럼 VM은 **기계 한 대 전체**를 흉내 내요. 그래서 하이퍼바이저가 보는 건 "기계 수준"의 정보뿐이에요.

| 하이퍼바이저가 보는 것 | 하이퍼바이저가 **모르는** 것 |
|---|---|
| 게스트 물리 메모리의 어느 페이지에 **한 번이라도 쓰였는지** | 그 페이지가 지금 **쓰이는 중인지**, 해제된 빈 페이지인지 |
| 가상 디스크의 어느 섹터에 쓰기가 왔는지 | 그 쓰기가 파일시스템 기준으로 **완결된 상태**인지 |
| 가상 NIC로 나가는 패킷 | 게스트 OS가 그 NIC에 붙인 **IP 주소** |
| ACPI 전원 버튼을 눌렀다는 사실 | 게스트가 그걸 **무시했는지** |

이 간극을 학계에서는 **의미의 간극(semantic gap)**이라고 불러요. 하이퍼바이저는 비트를 보지만, 비트의 **의미**는 게스트 OS만 알아요.

가장 아픈 곳은 메모리예요. 게스트 리눅스는 남는 메모리를 페이지 캐시로 꽉 채우고, 프로세스가 끝나서 해제한 페이지도 **"내 빈 페이지 목록"에만 올려 둘 뿐** 하드웨어에 알리지 않아요. 진짜 하드웨어에는 "메모리를 반납한다"는 개념 자체가 없으니까요. 그 결과 호스트 입장에서 VM의 메모리는 **아무 장치 없이 두면 한 번 커진 뒤 잘 줄지 않아요.** (뒤에서 볼 balloon 장치의 free page reporting이 이 문제를 상당 부분 풀어 줘요.)

이 간극을 메우는 방법은 두 방향이에요.

| 방향 | 방법 | 이 글의 주제 |
|---|---|---|
| **게스트에게 물어보기** (협조형) | 게스트 안에 우리 편 프로그램/드라이버를 둔다 | Guest Agent, 풍선 드라이버 |
| **호스트가 스스로 추측하기** (비협조형) | 메모리 내용을 직접 훑어서 알아낸다 | KSM |

[03] 전가상화 vs 반가상화의 언어로 말하면, 앞의 둘은 **게스트가 가상화 사실을 알고 협조하는** 반가상화적 장치이고, KSM은 게스트가 전혀 몰라도 되는 투명한 기법이에요.

## Guest Agent: 게스트 안의 대리인

### 왜 별도 채널이 필요할까

게스트에게 무언가를 시키려면 **게스트 OS 안에서 실행되는 프로그램**이 있어야 해요. 그 프로그램과 호스트가 대화할 길도 필요해요. 네트워크를 쓰면 될까요? 안 돼요.

- 게스트 네트워크 설정이 깨져 있으면 연결할 수 없어요. 그런데 IP를 알아내는 것 자체가 에이전트의 일이에요.
- 게스트 네트워크는 사용자 영역이에요. 호스트 관리 트래픽이 거기 섞이면 방화벽, 보안 경계가 꼬여요.

그래서 QEMU Guest Agent(QGA)는 **네트워크와 무관한 전용 가상 장치**를 써요. 바로 **virtio-serial**이에요([07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O). 게스트에게는 시리얼 포트처럼 보이는 단순한 바이트 통로이고, 호스트 쪽 끝은 유닉스 소켓이에요.

### 채널의 구조

![Guest Agent 채널: 호스트 소켓에서 게스트 ioctl까지](assets/14-guest-agent-balloon-ksm/qga-channel.png)

VM 설정에서 에이전트를 켜면(`agent: 1`), Proxmox가 만드는 QEMU 명령줄에 대략 이런 장치들이 추가돼요. (`qm showcmd <vmid> --pretty`로 실제 명령줄을 볼 수 있어요.)

```
-chardev socket,path=/var/run/qemu-server/<vmid>.qga,server=on,wait=off,id=qga0
-device virtio-serial,...
-device virtserialport,chardev=qga0,name=org.qemu.guest_agent.0
```

한 줄씩 보면 이래요.

1. **chardev socket**: 호스트에 유닉스 소켓 `/var/run/qemu-server/<vmid>.qga`를 열어요. Proxmox(qemu-server)는 이 소켓에 JSON을 쓰고 읽어요.
2. **virtio-serial**: 게스트에게 virtio 시리얼 컨트롤러를 하나 꽂아요.
3. **virtserialport**: 그 컨트롤러에 **이름표가 붙은 포트**를 만들어요. 이름이 `org.qemu.guest_agent.0`이에요.

게스트 리눅스의 virtio_console 드라이버는 이 포트를 `/dev/virtio-ports/org.qemu.guest_agent.0`으로 보여줘요. `qemu-guest-agent` 데몬은 이 장치 파일을 열고 명령을 기다려요. 즉, **Proxmox → 유닉스 소켓 → QEMU → virtqueue → 게스트 드라이버 → 장치 파일 → 에이전트 데몬**이 전체 경로예요.

> 💡 그래서 에이전트를 켜거나 끄는 설정은 **VM을 껐다 켜야** 반영돼요. 실행 중인 VM에 장치를 새로 꽂아야 하는 일이니까요. Proxmox 문서도 "fresh start"가 필요하다고 해요.

### 프로토콜: JSON 한 줄짜리 명령

통로 위로 오가는 말은 QMP(QEMU Machine Protocol)와 비슷한 JSON이에요.

```json
→ {"execute": "guest-ping"}
← {"return": {}}

→ {"execute": "guest-network-get-interfaces"}
← {"return": [{"name": "eth0", "ip-addresses": [...], "hardware-address": "..."}]}
```

에이전트가 하는 일은 명령마다 **게스트 OS의 평범한 API를 대신 호출**하는 거예요.

| 명령 | 에이전트가 게스트 안에서 하는 일 (리눅스 기준) | Proxmox에서 쓰는 곳 |
|---|---|---|
| `guest-ping` | 아무것도 안 하고 응답만 | 에이전트가 살아 있는지 확인 |
| `guest-network-get-interfaces` | 인터페이스와 주소 목록 조회 | VM Summary의 IP 표시 |
| `guest-shutdown` | 게스트의 종료 명령 실행 | 종료 버튼 (ACPI 대신) |
| `guest-fsfreeze-freeze` / `-thaw` | 마운트된 파일시스템마다 `FIFREEZE` / `FITHAW` ioctl | 백업, 스냅샷, 클론, 복제 |
| `guest-fstrim` | 파일시스템마다 `FITRIM` ioctl | 디스크 이동/마이그레이션 후 trim |
| `guest-set-time` | 시스템 시계 설정 | 재개 후 시간 맞추기 (`agent`의 `sync-time-on-resume` 옵션을 켰을 때만, 기본 꺼짐) |

중요한 점은 **에이전트가 하이퍼바이저 기능이 아니라는 것**이에요. 그냥 게스트 안의 루트 권한 데몬이에요. 그래서 에이전트가 없거나 멈춰 있으면 Proxmox는 이 기능들을 쓸 수 없고, ACPI 같은 "기계 수준" 방법으로 돌아가요.

### 종료: ACPI와 에이전트의 차이

에이전트가 없을 때 Proxmox의 "Shutdown"은 **가상 ACPI 전원 버튼**을 눌러요. 진짜 PC의 전원 버튼을 짧게 누르는 것과 같아요. 게스트 OS가 이 이벤트를 받아서 종료 절차를 시작할지는 **게스트 마음**이에요. 최소 설치 리눅스에 ACPI 이벤트 처리기가 없거나, Windows가 잠금 화면 정책으로 무시하면 아무 일도 안 일어나요.

에이전트가 있으면 `guest-shutdown` 명령으로 **게스트 안에서 직접 종료 명령을 실행**해요. 이벤트를 "알리는" 게 아니라 "시키는" 거예요.

### fs-freeze: 백업을 위한 "잠깐 멈춤"

에이전트의 가장 중요한 역할은 **일관된 백업**이에요.

실행 중인 VM의 디스크를 스냅샷 찍는 순간을 생각해 보세요. 디스크 블록만 보면 그 순간을 정확히 잘라 낼 수 있어요. 하지만 게스트 커널의 **페이지 캐시에는 아직 디스크로 안 내려간 쓰기**가 남아 있을 수 있어요. 파일시스템 저널도 반쯤 쓰인 상태일 수 있어요. 이렇게 찍힌 스냅샷은 **전원을 갑자기 뽑은 디스크**와 같아요. 이를 **crash-consistent**라고 해요. 저널링 파일시스템은 대개 복구하지만, 데이터베이스는 마지막 트랜잭션을 잃을 수 있어요.

fs-freeze는 이걸 한 단계 끌어올려요.

1. Proxmox가 `guest-fsfreeze-freeze`를 보내요.
2. (설정했다면) 에이전트가 **fsfreeze hook 스크립트**를 먼저 실행해요. 여기서 DB에 "체크포인트 하고 쓰기 멈춰"를 시킬 수 있어요. 리눅스 qemu-ga는 `-F`(`--fsfreeze-hook`) 옵션으로 이 훅을 켜요.
3. 에이전트가 마운트된 파일시스템마다 `FIFREEZE` ioctl을 호출해요. 커널은 **더러운 페이지를 모두 디스크로 내리고(sync)**, 저널을 정리하고, 이후 들어오는 **새 쓰기를 막아 둬요**(쓰는 프로세스는 잠듦).
4. 이 시점의 디스크는 "깨끗하게 언마운트한 것과 같은" 상태예요. Proxmox가 이때 스냅샷/백업 시작점을 잡아요.
5. `guest-fsfreeze-thaw` → `FITHAW`로 쓰기를 다시 풀어요.

Windows에는 `FIFREEZE`가 없어요. 대신 Windows 에이전트는 **VSS(Volume Shadow Copy Service)**를 불러요. VSS는 SQL Server 같은 앱의 "writer"에게도 알려서 앱 수준까지 일관성을 맞춰요.

이걸 **application-consistent**(또는 filesystem-consistent)라고 불러요.

| 수준 | 언제 | 복구 시 |
|---|---|---|
| crash-consistent | 에이전트 없이 스냅샷 | 전원 장애 후 부팅과 같음. 저널 재생, DB 복구 필요 |
| filesystem-consistent | fs-freeze로 페이지 캐시까지 비움 | 파일시스템은 깨끗함. 앱 내부 메모리 상태는 모름 |
| application-consistent | hook 스크립트나 VSS writer가 앱까지 정리 | 앱도 깨끗한 상태 |

**대가**: 얼려 둔 동안 게스트의 쓰기는 **멈춰요.** 그래서 freeze 구간은 짧아야 해요. Proxmox의 snapshot 모드 백업은 freeze 상태에서 **백업 작업의 시작점만 잡고** 바로 thaw해요. 실제 데이터 복사는 thaw 이후에 진행돼요. (이 "시작점만 잡고 나중에 복사"가 어떻게 가능한지는 [26] vzdump 백업의 원리에서 다뤄요.) 또 에이전트가 freeze 도중 죽으면 파일시스템이 **언 채로 남을 수 있어요.** freeze/thaw를 짝지어 관리하는 쪽(Proxmox)이 책임지고 thaw를 보내는 이유예요.

> 💡 Windows에서 SQL Server를 쓰면 freeze가 VSS를 부르면서 SQL Server의 **차등 백업 체인을 끊는** 문제가 알려져 있어요. Proxmox 문서는 이럴 때 게스트 쪽 VSS 설정을 바꾸거나, 에이전트 옵션에서 freeze를 끄는 방법을 안내해요.

## Ballooning: 메모리를 "돌려받는" 방법

### 문제: 주기는 쉬운데 돌려받기는 어렵다

[04] VT-x와 메모리 가상화에서 본 것처럼, 게스트 물리 메모리는 호스트 입장에서 **QEMU 프로세스의 가상 메모리 영역**이에요. 게스트가 처음 건드리는 순간 호스트 커널이 실제 페이지를 할당해요(지연 할당). 그런데 기본적으로 반대 방향은 없어요. 게스트가 페이지를 해제해도 호스트는 그 사실을 모르니까, 할당된 호스트 페이지는 계속 남아요.

그럼 호스트가 강제로 회수하면 안 될까요? 호스트 커널이 그 페이지를 **스왑으로 내보낼** 수는 있어요. 하지만 이건 최악의 선택이에요.

- 호스트는 어느 페이지가 게스트에게 **중요한지 몰라요.** 게스트 커널 코드가 들어 있는 페이지를 내보낼 수도 있어요.
- 게스트도 자기 메모리가 스왑된 줄 몰라요. 게스트가 **자기도 그 페이지를 스왑하려고** 읽는 순간, 호스트가 디스크에서 다시 읽어 와야 해요. 같은 데이터가 디스크를 두 번 왕복하는 **이중 페이징(double paging)** 이 생겨요.

결국 "어느 페이지를 내줘도 되는지"는 **게스트 OS만** 알아요. 그래서 게스트에게 고르게 하는 게 정답이에요.

### 원리: 게스트 안에 "풍선"을 불기

이 아이디어는 VMware ESX가 2002년 논문(Carl Waldspurger, *Memory Resource Management in VMware ESX Server*, OSDI 2002)에서 널리 알렸어요. KVM에서는 **virtio-balloon** 장치가 같은 역할을 해요.

![virtio-balloon: 풍선을 부풀리고 줄이는 과정](assets/14-guest-agent-balloon-ksm/balloon-flow.png)

**부풀리기(inflate)** — 호스트가 메모리를 돌려받을 때

1. 호스트(QEMU)가 balloon 장치의 설정 공간에 **목표 크기**(`num_pages`, "풍선이 이만큼 커져야 해")를 써요.
2. 게스트의 balloon 드라이버가 그 값을 보고, 게스트 커널에게 **평범하게 페이지를 할당받아요.** 다른 프로그램이 `malloc`하는 것과 같은 경로라서, 게스트 커널은 필요하면 캐시를 버리거나 자기 스왑을 써서 페이지를 만들어 줘요. **어떤 페이지를 내줄지는 게스트 커널이 골라요.**
3. 드라이버는 그 페이지들을 손대지 않고 쥐고 있으면서, 페이지 번호(PFN) 목록을 **inflate virtqueue**로 호스트에 보내요.

   > 📌 **PFN(Page Frame Number)**: 물리 메모리를 4KiB 페이지로 잘랐을 때의 페이지 번호예요. 물리 주소를 페이지 크기로 나눈 값이에요. 여기서는 **게스트 물리** 페이지 번호예요.

4. QEMU는 그 게스트 물리 주소에 해당하는 호스트 메모리를 버려요. 리눅스에서는 `madvise(MADV_DONTNEED)` 같은 방식으로 **실제 호스트 페이지를 해제**해요.
5. 드라이버가 현재 크기를 `actual` 필드에 적어서 알려 줘요.

게스트 입장에서 보면 "드라이버가 메모리를 쥐고 안 놓는" 상태예요. 게스트가 쓸 수 있는 양은 줄고, 호스트에서는 그만큼의 실제 RAM이 비어요.

**줄이기(deflate)** — 게스트에게 메모리를 다시 줄 때

1. 호스트가 목표 크기를 낮춰요.
2. 드라이버가 쥐고 있던 페이지 목록을 **deflate virtqueue**로 알리고, 게스트 커널에 그 페이지들을 **반환**해요.
3. 게스트가 그 페이지를 다시 건드리면 호스트에서 새 페이지가 지연 할당돼요.

> 💡 그래서 풍선은 **메모리를 빼앗는 게 아니라, 게스트가 직접 고른 페이지를 빌려 가는 것**이에요. 게스트 OS의 메모리 관리 정책을 그대로 존중하기 때문에 이중 페이징이 생기지 않아요.

### balloon 장치가 하는 다른 일들

virtio 스펙의 balloon 장치에는 큐가 여러 개 있어요. 기능 비트(feature bit)로 협상해서 켜요.

| 기능 | 하는 일 |
|---|---|
| inflate / deflate 큐 | 위의 기본 동작 |
| **stats 큐** (`VIRTIO_BALLOON_F_STATS_VQ`) | 게스트가 **자유 메모리, 사용 가능 메모리, 스왑 입출력** 같은 통계를 주기적으로 보고 |
| deflate-on-OOM (`VIRTIO_BALLOON_F_DEFLATE_ON_OOM`) | 게스트가 메모리 부족(OOM) 직전이면 드라이버가 **알아서** 풍선을 줄임 |
| free page reporting (`VIRTIO_BALLOON_F_REPORTING`) | 게스트가 해제된 빈 페이지 범위를 **자발적으로** 알려 줌. 호스트는 그 메모리를 바로 회수. **Proxmox 기본값**: 머신 타입 6.2 이상이면 qemu-server가 `free-page-reporting=on`을 붙여요 |

deflate-on-OOM은 게스트에 보이는 숫자도 바꿔요. 리눅스 드라이버는 이 기능이 꺼져 있으면 풍선이 쥔 만큼을 **총 메모리(`MemTotal`)에서 아예 빼서** 보여 주고, 켜져 있으면 `MemTotal`은 그대로 두고 "사용 중"으로 보이게 해요.

free page reporting 덕분에 "한 번 커지면 줄지 않는다"는 말은 요즘 리눅스 게스트에서는 절반만 맞아요. 게스트가 해제한 페이지는 호스트가 회수할 수 있어요. 다만 게스트가 **페이지 캐시로 꽉 채워 둔** 메모리는 해제된 게 아니니 그대로 남아요.

특히 **stats 큐**가 Proxmox에서 중요해요. 이게 없으면 Proxmox는 게스트 메모리 사용량을 **QEMU 프로세스가 차지한 호스트 메모리**로만 볼 수 있어요. 이 값은 게스트의 페이지 캐시까지 포함하고, free page reporting이 없으면 잘 줄지도 않아요. 그래서 Proxmox 문서는 메모리를 고정으로 줘도 **balloon 장치는 켜 두라고** 해요. 게스트가 실제로 얼마나 쓰는지 알려 주니까요.

### Proxmox의 자동 ballooning

Proxmox VE의 VM 설정에서 메모리는 두 값이에요.

| 설정 키 | GUI 이름 | 의미 |
|---|---|---|
| `memory` | Memory | 최대 메모리. 게스트가 보는 `MemTotal` |
| `balloon` | Minimum memory | 최소 보장 메모리. `0`이면 balloon 장치 자체를 빼요 |
| `shares` | Shares | 남는 메모리를 나눌 때의 가중치. 기본 1000, `0`이면 자동 ballooning 제외 |

- `memory`와 `balloon`이 같으면 **고정 할당**이에요. 장치는 붙지만 풍선은 쓰지 않아요.
- `balloon`이 더 작으면 **자동 할당**이에요. 이 조정은 노드마다 도는 **pvestatd** 데몬이 해요([10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지).

pvestatd가 하는 계산은 대략 이래요. 호스트 메모리 사용률이 **목표치(기본 80%)** 아래면, 남는 양을 자동 할당 VM들에게 **shares 비율대로** 나눠 줘요(최대 `memory`까지). 목표치를 넘으면 풍선을 부풀려서 각 VM을 최소 `balloon` 쪽으로 줄여요. 목표치는 노드 옵션에서 바꿀 수 있어요(`pvenode config set --ballooning-target 90`).

Proxmox 문서의 예를 그대로 계산해 보면 이래요. 호스트 32GB, 현재 16GB 사용, 목표 80%라면 VM들에게 더 줄 수 있는 양은 `32 × 0.8 − 16 = 9.6GB`, 문서에서는 대략 9GB로 잡아요. DB VM의 shares가 3000이고 웹 서버 세 대가 1000씩이면, DB VM은 `9 × 3000/6000 = 4.5GB`, 웹 서버는 각각 1.5GB를 최소치 위에 더 받아요.

### 대가와 함정

| 함정 | 이유 |
|---|---|
| **게스트 안에서 스왑, OOM** | 풍선이 부풀면 게스트는 진짜로 메모리가 부족해져요. 문서도 "필요하면 프로세스를 스왑하고, 최후에는 OOM killer"라고 경고해요 |
| **반응이 느림** | 풍선은 게스트 드라이버가 페이지를 모아야 커져요. 호스트가 갑자기 부족할 때 즉시 해결해 주지 않아요 |
| **Windows는 드라이버 필요** | virtio-win의 balloon 드라이버와 서비스를 설치해야 해요. 문서는 중요한 시스템에서는 권하지 않아요 |
| **PCI 패스스루와 충돌** | 패스스루 장치는 게스트 메모리에 직접 DMA하므로 메모리가 **고정(pin)** 돼야 해요. 풍선으로 페이지를 뺐다 넣었다 할 수 없어요 ([33] PCI 패스스루와 SR-IOV) |
| **오버커밋의 착시** | 최소치 합계가 호스트 RAM을 넘으면, 모두가 동시에 바쁠 때 풍선으로도 해결이 안 돼요 |

그래서 ballooning은 **"남는 메모리를 똑똑하게 나눠 쓰는" 도구**이지, **"없는 메모리를 만들어 내는" 도구가 아니에요.** 최소 메모리의 합은 호스트 RAM 안에 들어가게 잡는 게 안전해요. 문서는 호스트용으로 최소 1GB는 남기라고 해요.

## KSM: 같은 내용의 페이지를 하나로

### 원리: 몰래 훑어서 합치기

같은 OS를 설치한 VM 열 대를 띄우면 커널 코드, 공유 라이브러리, 0으로 채워진 페이지처럼 **내용이 똑같은 페이지**가 아주 많아요. **KSM(Kernel Samepage Merging)**은 이런 페이지를 찾아 **물리 페이지 하나만 남기고 나머지를 해제**하는 리눅스 커널 기능이에요. 게스트 협조는 필요 없어요.

![KSM: 같은 페이지 병합과 쓰기 시 복사](assets/14-guest-agent-balloon-ksm/ksm-merge.png)

동작은 이래요.

1. **대상 등록**: KSM은 모든 메모리를 보지 않아요. 프로세스가 `madvise(MADV_MERGEABLE)`로 "이 영역은 합쳐도 돼"라고 표시한 영역만 봐요. QEMU는 게스트 RAM 영역을 이렇게 표시해요. (QEMU에는 이를 끄는 `mem-merge` 머신 옵션이 있어요.)
2. **스캔**: 커널 스레드 **ksmd**가 깨어날 때마다 정해진 개수(`pages_to_scan`)의 페이지를 훑고, 정해진 시간(`sleep_millisecs`)만큼 잠들어요. CPU를 너무 쓰지 않으려는 장치예요.
3. **두 개의 트리**: 이미 합쳐진 페이지는 **stable tree**에, 아직 짝을 못 찾은 후보는 **unstable tree**에 있어요. 둘 다 페이지 **내용**을 기준으로 정렬한 검색 트리예요. 새 페이지를 보면 먼저 stable tree에서 같은 내용을 찾고, 없으면 unstable tree에서 찾아요.
4. **자주 바뀌는 페이지 거르기**: 내용이 계속 바뀌는 페이지를 합치면 금방 다시 쪼개져서 손해예요. 그래서 ksmd는 페이지의 체크섬을 기억해 두고, **지난번 스캔 때와 체크섬이 같을 때만** unstable tree에 넣어요.
5. **병합**: 짝을 찾으면 두 가상 페이지가 **같은 물리 페이지를 가리키게** 페이지 테이블을 바꾸고, 그 페이지를 **쓰기 금지(write-protect)**로 표시해요. 남은 물리 페이지는 해제돼요.
6. **쓰기 시 복사(CoW)**: 어느 VM이 합쳐진 페이지에 쓰려고 하면 쓰기 금지 때문에 페이지 폴트가 나요. 커널은 그 VM에게만 **새 복사본**을 만들어 주고 쓰기를 진행시켜요.

### 비용

| 비용 | 내용 |
|---|---|
| CPU | ksmd가 계속 페이지를 비교해요. 메모리가 클수록 한 바퀴(full scan)가 오래 걸려요 |
| 쓰기 지연 | 합쳐진 페이지에 처음 쓸 때 **폴트 + 복사**가 생겨요 |
| 예측 어려움 | 절약량이 워크로드에 따라 크게 달라요. 같은 OS, 같은 앱일수록 효과가 커요 |
| 갑작스런 메모리 증가 | 합쳐진 페이지가 대량으로 쪼개지면 메모리 사용량이 **갑자기 늘어요.** KSM 절약분을 믿고 오버커밋하면 위험해요 |

### 보안: 쓰기 시간이 정보를 흘린다

KSM의 진짜 문제는 6번 단계의 **시간 차이**예요. 합쳐진 페이지에 쓰면 복사 때문에 **눈에 띄게 느려요.** 공격자는 이걸 이용할 수 있어요.

1. 공격자 VM이 "피해자 VM에 있을 법한 페이지"와 **똑같은 내용**의 페이지를 만들어요. 예를 들어 특정 버전 라이브러리의 코드 페이지요.
2. ksmd가 한 바퀴 돌 때까지 기다려요.
3. 그 페이지에 써 보고 **시간을 재요.** 느리면 합쳐졌다는 뜻이고, 곧 **피해자 VM에도 같은 페이지가 있다**는 뜻이에요.

이렇게 다른 VM이 어떤 소프트웨어를 돌리는지, 어떤 버전인지 같은 정보를 알아낼 수 있어요. 연구는 더 나아갔어요. 메모리 중복 제거와 Rowhammer를 엮어서 다른 VM의 메모리 비트를 뒤집는 공격(Razavi 외, *Flip Feng Shui*, USENIX Security 2016), 중복 제거를 정보 유출 통로로 쓰는 공격(Bosman 외, *Dedup Est Machina*, IEEE S&P 2016)이 발표됐어요.

그래서 Proxmox 문서는 **"호스팅 서비스를 제공한다면 KSM을 끄는 걸 고려하라"**고 해요. 나라에 따라 규제상 꺼야 할 수도 있다고까지 적어 두었어요. 기준은 간단해요. **같은 호스트의 VM들이 서로를 신뢰하는가?** 내 홈랩의 VM들이라면 KSM은 이득이고, 남의 VM과 섞인다면 위험이에요.

### Proxmox에서 KSM이 켜지는 방식

Proxmox에서 KSM은 기본으로 켜져 있지만, **항상 스캔하지는 않아요.** `ksmtuned` 서비스가 호스트의 빈 메모리를 지켜보다가, 빈 메모리가 정해진 비율 아래로 떨어지면 ksmd를 켜고 스캔 속도를 조절해요. 이 기준은 `/etc/ksmtuned.conf`에서 정해요. 메모리가 넉넉한 호스트에서 KSM 숫자가 0인 건 고장이 아니라 **아직 필요 없어서**예요.

| 끄는 범위 | 방법 |
|---|---|
| 노드 전체 | `systemctl disable --now ksmtuned` 후, 이미 합쳐진 페이지를 풀려면 `echo 2 > /sys/kernel/mm/ksm/run` |
| VM 하나 | `qm set <vmid> --allow-ksm 0` (설정 키 `allow-ksm`, 기본 1) |

## 세 기술을 한 축으로 정리하면

| | Guest Agent | Ballooning | KSM |
|---|---|---|---|
| 게스트 협조 | 필요 (데몬) | 필요 (드라이버) | **불필요** |
| 통로 | virtio-serial | virtio-balloon | 없음 (호스트 커널 내부) |
| 메우는 간극 | 게스트 상태와 명령 | "어느 페이지가 비었나" | "어느 페이지가 같은가" |
| 주된 이득 | 일관된 백업, 깔끔한 종료, IP 조회 | 메모리를 VM 사이에 재분배 | 같은 페이지 중복 제거 |
| 주된 대가 | 게스트 안 루트 권한 데몬이 하나 더 | 게스트 성능 저하, OOM 위험 | CPU 사용, 쓰기 지연, **부채널 공격** |

메모리 쪽 두 기술은 서로 다른 질문에 답해요. ballooning은 "**누가** 메모리를 더 가져야 하나"(분배), KSM은 "**같은 걸 두 번** 저장하고 있지 않나"(중복)예요. 둘 다 켜 둘 수 있고, Proxmox 기본값도 그래요.

## Proxmox에서는

| 무엇 | 어디서 |
|---|---|
| 에이전트 켜기 | Options → QEMU Guest Agent, 또는 `qm set <vmid> --agent 1` (VM 재시작 필요) |
| freeze 끄기 | 같은 대화상자의 "Freeze/thaw guest filesystems..." 체크 해제. 설정 키는 `agent`의 하위 옵션이에요. 이름이 버전에 따라 바뀌어 왔으니(`freeze-fs-on-backup` → `freeze-fs`) `man qm`에서 확인하세요 |
| 디스크 이동 후 trim | `agent` 하위 옵션 `fstrim_cloned_disks=1` (GUI: Run guest-trim) |
| 메모리 최대/최소 | Hardware → Memory의 Memory, Minimum memory, Shares (설정 키 `memory`, `balloon`, `shares`) |
| 자동 ballooning 목표치 | `pvenode config set --ballooning-target <퍼센트>` (기본 80) |
| KSM | 노드: `ksmtuned` 서비스 / VM: `allow-ksm` |

VM 설정 파일 `/etc/pve/qemu-server/<vmid>.conf`에서는 이런 줄로 보여요.

```
agent: 1,fstrim_cloned_disks=1
memory: 8192
balloon: 2048
shares: 2000
```

## 직접 확인해 보기

**1) 에이전트 채널이 실제로 있는지 (호스트)**

```bash
qm showcmd <vmid> --pretty | grep -E 'qga|virtserialport|virtio-serial'
#   → chardev 소켓 경로(/var/run/qemu-server/<vmid>.qga)와 name=org.qemu.guest_agent.0 포트가 보이면
#     호스트 쪽 통로는 준비된 거예요. 안 보이면 agent 옵션이 꺼져 있어요.

qm agent <vmid> ping
#   → 아무 출력 없이 끝나면 게스트 에이전트까지 왕복 성공이에요.
#     에러가 나면 게스트 안에 에이전트가 없거나 서비스가 멈춘 거예요.

qm guest cmd <vmid> network-get-interfaces
#   → 게스트가 보고하는 인터페이스 이름, MAC, IP 목록이 JSON으로 나와요.
#     GUI Summary의 IP가 바로 이 값이에요.
```

**2) 게스트 쪽 끝 (게스트 안에서)**

```bash
ls -l /dev/virtio-ports/
#   → org.qemu.guest_agent.0 이 virtio 포트 장치(/dev/vportNpM)로 연결돼 있어요.
systemctl status qemu-guest-agent
#   → active (running) 이어야 해요.
```

**3) freeze를 눈으로 보기**

```bash
qm guest cmd <vmid> fsfreeze-status     # → "thawed" 형태의 상태 문자열
qm guest cmd <vmid> fsfreeze-freeze     # → 얼린 파일시스템 개수
#   이 상태에서 게스트 콘솔에서 파일을 쓰면 명령이 멈춰서 안 끝나요. 쓰기가 막힌 거예요.
qm guest cmd <vmid> fsfreeze-thaw       # → 풀린 개수. 멈췄던 쓰기가 바로 끝나요.
```

> ⚠️ 운영 중인 VM에서는 하지 마세요. 얼려 둔 동안 게스트의 모든 쓰기가 멈춰요.

**4) 풍선 크기 보기와 조절**

```bash
qm monitor <vmid>
qm> info balloon
#   → "balloon: actual=..." 형태로 지금 게스트가 쓸 수 있는 메모리(MB)가 나와요.
#     자동 ballooning 중이면 이 값이 memory보다 작을 수 있어요.
```

게스트 안에서 `free -m`을 함께 보면, 풍선이 부풀 때 `total`이 줄어드는 모습을 볼 수 있어요. (앞에서 말했듯 deflate-on-OOM이 켜진 구성이라면 `total` 대신 `used`가 늘어요.)

**5) KSM이 얼마나 합치고 있나 (호스트)**

```bash
grep -H '' /sys/kernel/mm/ksm/{run,pages_shared,pages_sharing,pages_unshared,pages_volatile,full_scans}
```

| 파일 | 의미 | 보는 법 |
|---|---|---|
| `run` | 0 정지, 1 실행, 2 정지하면서 병합 해제 | ksmtuned가 켰는지 확인 |
| `pages_shared` | 합쳐져서 **남은** 물리 페이지 수 | |
| `pages_sharing` | 그 페이지들을 **가리키는** 추가 사용처 수 | 대략 이만큼(×4KiB)이 절약된 양이에요 |
| `pages_unshared` | 훑었지만 짝이 없는 페이지 | 이게 크면 스캔 비용 대비 효과가 낮아요 |
| `pages_volatile` | 너무 자주 바뀌어서 후보에서 빠진 페이지 | |
| `full_scans` | 대상 메모리 전체를 몇 바퀴 돌았나 | 0이면 아직 한 바퀴도 못 돈 거예요 |

GUI의 노드 Summary에 보이는 "KSM sharing" 값도 이 숫자에서 나와요.

## 정리

- 하이퍼바이저는 게스트 메모리와 디스크의 **비트**는 보지만 **의미**는 몰라요(semantic gap). 그래서 게스트가 해제한 메모리를 호스트가 스스로 알아채지 못해요. free page reporting(Proxmox 기본, 머신 6.2 이상)이 이 일부를 메워요.
- **Guest Agent**는 virtio-serial 위에서 JSON 명령을 받아 게스트 OS API를 대신 부르는 데몬이에요. fs-freeze로 백업을 crash-consistent에서 filesystem/application-consistent로 끌어올려요.
- **Ballooning**은 게스트 드라이버가 스스로 고른 페이지를 호스트에 빌려주는 방식이라 이중 페이징이 없어요. Proxmox에서는 pvestatd가 목표치(기본 80%)와 shares로 자동 조정해요.
- **KSM**은 협조 없이 같은 페이지를 합치고 쓰기 때 복사해요. 쓰기 시간 차이가 **부채널**이 되므로, 서로 신뢰하지 않는 VM이 섞인 호스트에서는 꺼야 해요.

## 더 읽을거리

- C. Waldspurger, *Memory Resource Management in VMware ESX Server*, OSDI 2002 (ballooning과 내용 기반 페이지 공유의 원조)
- OASIS, *Virtual I/O Device (VIRTIO) Specification*, Memory Balloon Device 절
- QEMU 문서, *QEMU Guest Agent Protocol Reference* (qemu.org)
- Linux 커널 문서, *Kernel Samepage Merging* (docs.kernel.org, admin-guide/mm/ksm)
- K. Razavi 외, *Flip Feng Shui: Hammering a Needle in the Software Stack*, USENIX Security 2016
- E. Bosman 외, *Dedup Est Machina: Memory Deduplication as an Advanced Exploitation Vector*, IEEE S&P 2016
- Proxmox VE 관리자 가이드, *QEMU Guest Agent*, *Memory*, *Kernel Samepage Merging (KSM)* 절

## 관련 글

- 선수 지식: [B23] 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B26] 부채널 공격 기초: Spectre, 타이밍, Rowhammer
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트


---

# 034. VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리

> 분류: 가상화 · 본편 15 · 원문(티스토리): https://nyam-dh.tistory.com/86

> **한 줄 요약**: VM을 빠르게 찍어 내려면 **"모두에게 같은 것"(이미지)**과 **"VM마다 다른 것"(정체성과 설정)**을 떼어 내야 해요. 이미지는 **템플릿과 클론**이, 정체성은 **cloud-init**이 맡아요. 링크드 클론은 데이터를 복사하지 않고 **"원본을 읽고, 바뀐 것만 따로 쓰는" 백킹 체인**이에요.

## 이 글에서 답할 질문

- 잘 돌던 VM을 그냥 복사하면 왜 문제가 생길까요?
- Proxmox는 메타데이터 서버도 없는데 cloud-init에게 설정을 어떻게 건네줄까요?
- IP만 바꿨는데 cloud-init이 "처음 부팅"처럼 다시 동작하는 건 왜일까요?
- 링크드 클론은 어떻게 몇 초 만에 만들어지고, 그 대가는 무엇일까요?

## 💡 비유로 먼저 잡기

신축 아파트 단지를 생각해 보세요.

- **템플릿**은 **견본 세대**예요. 모든 세대가 같은 구조와 마감재를 가져요. 견본 세대 자체에는 아무도 살지 않아요.
- **클론**은 견본대로 지은 **실제 세대**예요. 풀 클론은 자재를 새로 사서 똑같이 짓는 것이고, 링크드 클론은 "기본 마감은 견본 세대 것을 같이 쓰고, 입주자가 고친 부분만 따로 기록"하는 방식이에요.
- **cloud-init**은 입주 날 **현관 앞에 놓인 봉투**예요. 안에 동 호수, 도어락 비밀번호, 우편함 번호가 들어 있어요. 입주자는 첫날 봉투를 열어 자기 집을 자기 집으로 만들어요.

비유가 깨지는 지점: 실제 아파트는 견본 세대를 허물어도 다른 세대가 멀쩡하지만, 링크드 클론은 **템플릿이 사라지면 같이 무너져요.**

## 문제: VM을 복사하면 정체성까지 복사된다

설치를 마친 VM의 디스크를 통째로 복사해서 새 VM을 만들면 빠르긴 해요. 하지만 디스크 안에는 "이 기계가 누구인지"를 나타내는 값들이 들어 있어요.

| 복사되면 곤란한 것 | 어디에 있나 | 겹치면 생기는 일 |
|---|---|---|
| 호스트 이름 | `/etc/hostname` | 모니터링, 로그에서 구분 불가 |
| SSH **호스트 키** | `/etc/ssh/ssh_host_*` | 모든 VM이 같은 신원. 하나가 털리면 전부 위장 가능 |
| **machine-id** | `/etc/machine-id` | systemd-networkd 같은 DHCP 클라이언트는 이 값으로 **클라이언트 식별자**(DUID)를 만들어요. DHCP 서버는 MAC 대신 이 식별자로 손님을 구분하기도 하니, MAC이 달라도 "같은 손님"으로 보고 **같은 IP를 줄 수 있어요** |
| 고정 IP 설정 | 네트워크 설정 파일 | IP 충돌 |
| 사용자 비밀번호, 인증 키 | `/etc/shadow`, `~/.ssh/authorized_keys` | 원하는 키를 넣을 방법이 없음 |

반대로, 매번 OS를 새로 설치하면 정체성 문제는 없지만 **느리고 손이 많이 가요.**

해결책은 두 층으로 나누는 거예요.

| 층 | 성격 | 담당 |
|---|---|---|
| **이미지** | 모든 VM에 똑같음. 크고, 거의 안 바뀜 | 템플릿 + 클론 (스토리지 수준의 복사/공유) |
| **인스턴스 설정** | VM마다 다름. 작음 | cloud-init (첫 부팅 때 게스트 안에서 적용) |

이 분리는 클라우드에서 왔어요. Amazon EC2 같은 곳에서는 수천 명이 **같은 이미지(AMI)**로 VM을 띄우는데, 각자 다른 SSH 키와 호스트 이름이 필요했어요. 그 문제를 풀려고 Ubuntu 쪽에서 만든 게 **cloud-init**이에요. 지금은 거의 모든 리눅스 배포판의 "클라우드 이미지"에 들어 있는 사실상의 표준이에요.

## cloud-init의 원리

### 데이터소스: 설정을 어디서 받아 오나

cloud-init은 게스트 안에서 돌아요. 첫 질문은 **"내 설정이 어디 있지?"**예요. 이 출처를 **데이터소스(datasource)**라고 해요. 크게 두 갈래예요.

| 방식 | 예 | 원리 | 장단점 |
|---|---|---|---|
| **메타데이터 서버** | EC2, OpenStack | 링크 로컬 주소(`169.254.169.254`)로 HTTP 요청 (라우터를 넘지 않는 주소라, 클라우드가 VM 바로 옆에서 응답해 줘요) | 네트워크가 먼저 살아야 함. 클라우드 쪽에 서버가 필요 |
| **붙인 디스크** | **NoCloud**, ConfigDrive | 특정 라벨의 작은 디스크(보통 ISO)를 읽음 | 네트워크 없이도 동작. 네트워크 설정 자체를 건넬 수 있음 |

Proxmox에는 메타데이터 서버가 없어요. 그래서 **디스크 방식**을 써요. 리눅스 게스트의 기본은 **NoCloud**, Windows(cloudbase-init)의 기본은 **ConfigDrive2** 형식이에요. 설정 키 `citype`으로 정해요(`nocloud`, `configdrive2`, `opennebula`).

NoCloud의 약속은 단순해요. **볼륨 라벨이 `cidata`인 파일시스템**이 보이면 그 안의 파일을 설정으로 읽어요.

| 파일 | 내용 |
|---|---|
| `meta-data` | 인스턴스 메타데이터. 가장 중요한 건 **`instance-id`** |
| `user-data` | 사용자, 비밀번호, SSH 키, 패키지, 실행할 명령 (`#cloud-config` YAML) |
| `network-config` | 네트워크 설정 (어느 NIC에 어떤 IP를) |
| `vendor-data` | 배포자가 넣는 기본값. user-data가 우선 |

### 부팅 단계: 네트워크보다 먼저 시작한다

cloud-init은 부팅 중 여러 번, 단계별로 실행돼요. systemd 서비스 네 개로 나뉘어 있어요.

| 단계 | systemd 유닛 | 하는 일 |
|---|---|---|
| (판단) | systemd generator + `ds-identify` | 어떤 데이터소스가 있는지 빠르게 확인. 없으면 cloud-init을 아예 끔 |
| **local** | `cloud-init-local.service` | **네트워크가 뜨기 전에** 로컬 데이터소스(NoCloud 디스크)를 읽고, **네트워크 설정 파일을 써 둠** |
| **network** | `cloud-init.service` (최근 버전에서는 `cloud-init-network.service`로 이름이 바뀌었어요) | 네트워크가 뜬 뒤. 호스트 이름, SSH 키 같은 초기 모듈 실행 |
| **config** | `cloud-config.service` | 나머지 설정 모듈 |
| **final** | `cloud-final.service` | 패키지 설치/업그레이드, `runcmd`처럼 맨 마지막에 할 일 |

> 📌 **systemd generator**: 부팅 아주 초기에 systemd가 실행하는 작은 프로그램이에요. 상황을 보고 "이번 부팅에 어떤 유닛을 켤지"를 동적으로 정해요. cloud-init의 generator는 **`ds-identify`** 스크립트를 불러, 데이터소스 흔적(예: `cidata` 라벨 디스크, DMI 정보)이 있는지 빠르게 훑어요. 아무것도 없으면 cloud-init 유닛을 아예 켜지 않아서, 일반 PC에서 부팅이 느려지지 않아요.

**local 단계가 네트워크보다 먼저**라는 게 핵심이에요. 고정 IP를 받아야 하는 VM은 네트워크 설정이 있어야 네트워크가 떠요. 디스크 데이터소스는 네트워크 없이 읽을 수 있으니, cloud-init이 네트워크 설정을 먼저 써 놓고 OS의 네트워크 서비스가 그걸 읽어서 올라와요. 메타데이터 서버 방식으로는 할 수 없는 일이에요.

### instance-id: "처음 부팅"을 판단하는 기준

cloud-init은 모든 부팅마다 모든 걸 다시 하지 않아요. 모듈마다 **실행 빈도(frequency)**가 있어요.

| 빈도 (코드상 이름) | 의미 | 예 |
|---|---|---|
| `once-per-instance` | **인스턴스마다** 한 번 | 사용자 만들기, SSH 키 설정, 호스트 키 생성 |
| `always` | 매 부팅 | 일부 네트워크/디스크 관련 작업 |
| `once` | 이 디스크에서 평생 한 번 | |

`per-instance`, `per-boot`, `per-once`라는 이름도 자주 보이는데, 이건 사용자 스크립트를 넣는 디렉터리(`/var/lib/cloud/scripts/per-*`) 이름이에요. 의미는 위 표와 같아요.

"인스턴스가 바뀌었나?"는 **`meta-data`의 `instance-id`가 지난번과 다른가**로 판단해요. cloud-init은 상태를 `/var/lib/cloud/instances/<instance-id>/` 아래에 기록하고, `/var/lib/cloud/instance`가 지금 인스턴스를 가리키는 링크예요. 부팅 때 데이터소스의 instance-id가 이 기록과 다르면 **새 기계로 태어난 것**으로 보고 per-instance 모듈을 다시 실행해요.

그래서 같은 디스크 이미지를 복사해도, 각 VM에 **다른 instance-id**를 주기만 하면 각자 "내가 처음 부팅됐다"고 인식해요. 이게 템플릿과 cloud-init이 맞물리는 지점이에요.

## Proxmox는 cloud-init 디스크를 어떻게 만드나

![Proxmox가 cloud-init 설정을 게스트에 건네는 경로](assets/15-cloud-init-template-clone/cloudinit-flow.png)

### 1) 설정은 VM 설정 파일에

Proxmox에서 cloud-init 값은 그냥 VM 설정의 키예요.

```
ide2: local-lvm:vm-123-cloudinit,media=cdrom
ciuser: admin
sshkeys: ssh-ed25519%20AAAA...
ipconfig0: ip=10.0.10.123/24,gw=10.0.10.1
nameserver: 10.0.10.1
```

| 키 | 의미 |
|---|---|
| `ide2: <storage>:cloudinit` | cloud-init 드라이브. CD-ROM으로 붙어요(IDE든 SCSI든 상관없음) |
| `ciuser`, `cipassword` | 기본 사용자와 비밀번호. 비밀번호는 해시로 저장돼요(단, `ostype`이 Windows면 cloudbase-init을 위해 평문으로 저장) |
| `sshkeys` | 공개 키 목록 (URL 인코딩되어 저장) |
| `ipconfig0`, `ipconfig1`, ... | `net0`, `net1`, ...에 대응하는 IP 설정. `ip=dhcp`도 가능 |
| `nameserver`, `searchdomain` | DNS |
| `citype` | 데이터소스 형식 |
| `cicustom` | 자동 생성 대신 쓸 파일 (아래에서 설명) |
| `ciupgrade` | 첫 부팅 후 패키지 업그레이드 여부 |

### 2) Proxmox가 ISO를 굽는다

VM이 시작될 때(또는 `qm cloudinit update`를 실행할 때), qemu-server가 이 키들을 읽어서 **NoCloud 형식의 파일 네 개**를 만들고, `genisoimage`로 **볼륨 라벨 `cidata`인 ISO**를 구워서 cloud-init 볼륨에 써요. 이 볼륨은 몇 MiB짜리 작은 디스크예요.

자동 생성되는 `user-data`는 대략 이런 형태예요. 아래 "Proxmox에서는"의 클론 예시(VM 123, 이름 `web1`) 기준이에요. 호스트 이름은 VM의 `name`을 쓰고, `name`이 없을 때만 `VM<vmid>` 형태가 돼요.

```yaml
#cloud-config
hostname: web1
manage_etc_hosts: true
fqdn: web1.example.lan
user: admin
password: <해시>
ssh_authorized_keys:
  - ssh-ed25519 AAAA...
chpasswd:
  expire: False
users:
  - default
package_upgrade: true
```

`network-config`는 cloud-init의 network config **version 1** 형식이고, NIC를 **MAC 주소로** 지정해요.

```yaml
version: 1
config:
    - type: physical
      name: eth0
      mac_address: 'bc:24:11:...'
      subnets:
      - type: static
        address: '10.0.10.123'
        netmask: '255.255.255.0'
        gateway: '10.0.10.1'
```

MAC으로 지정한다는 게 중요해요. 게스트 안에서 NIC 이름이 `eth0`인지 `ens18`인지 몰라도, **이 MAC을 가진 카드에 이 IP**라고 정확히 짚을 수 있어요. 그리고 클론할 때 Proxmox가 **새 MAC을 부여**하니까, 같은 템플릿에서 나온 VM들도 각자 자기 카드에 맞는 설정을 받아요.

### 3) instance-id는 설정의 해시

Proxmox가 만드는 `meta-data`는 한 줄이에요.

```
instance-id: <40자리 16진수>
```

이 값은 qemu-server가 **생성한 user-data와 network-config 내용을 합쳐 SHA-1 해시**한 거예요. 그래서 두 가지가 동시에 성립해요.

- 클론마다 호스트 이름, MAC, IP가 다르니 **instance-id가 달라요** → 각 클론이 첫 부팅으로 인식해요.
- 같은 VM이라도 **IP나 SSH 키를 바꾸면 instance-id가 바뀌어요** → cloud-init이 "새 인스턴스"로 보고 per-instance 모듈을 다시 돌려요.

두 번째가 편리하면서도 함정이에요. 설정 변경이 반영되는 이유가 이것이고, 동시에 **SSH 호스트 키가 다시 만들어지는 것처럼** 예상하지 못한 per-instance 동작이 다시 일어날 수 있어요. 어떤 모듈이 다시 도는지는 이미지의 cloud-init 버전과 설정에 따라 달라요. 운영 중인 VM의 cloud-init 값을 바꾸기 전에 `qm cloudinit dump <vmid> meta`로 바뀔 instance-id를 확인해 보면 좋아요.

> 💡 Proxmox는 cloud-init 값을 바꾸면 바로 ISO를 굽지 않고 **"보류(pending)"** 상태로 기억해 둬요. 다음 시작 때, 또는 `qm cloudinit update <vmid>`로 다시 구워요. `qm cloudinit pending <vmid>`로 현재 값과 보류 값을 함께 볼 수 있어요.

### 4) 자동 생성이 부족하면: cicustom

자동 생성은 사용자, 키, 네트워크 정도만 다뤄요. 패키지 설치나 `runcmd`가 필요하면 직접 쓴 YAML을 넣어요.

```bash
qm set 9000 --cicustom "user=local:snippets/userconfig.yaml"
```

- 파일은 **content 타입 `snippets`**를 허용한 스토리지에 있어야 해요. ([16] Proxmox 스토리지 모델)
- `user=`, `network=`, `meta=`(그리고 `vendor=`)를 따로 바꿀 수 있고, 지정하지 않은 종류는 자동 생성을 그대로 써요.
- 파일은 VM이 옮겨 갈 수 있는 **모든 노드에서 보여야** 해요. 아니면 그 노드에서 VM이 시작되지 않아요.
- `user=`를 직접 주면 Proxmox의 `ciuser`, `sshkeys` 값은 그 파일에 들어가지 않아요. 직접 써야 해요. 시작점으로는 `qm cloudinit dump 9000 user` 출력을 복사해서 고치면 편해요.

## 템플릿: "읽기 전용 원본"으로 고정하기

`qm template <vmid>`는 VM을 템플릿으로 바꿔요. 하는 일은 세 가지예요.

1. VM 설정에 `template: 1`이 붙어요. 이 VM은 **더 이상 시작할 수 없어요.**
2. 디스크 이름이 `vm-<vmid>-disk-N`에서 **`base-<vmid>-disk-N`**으로 바뀌어요.
3. 스토리지가 그 디스크를 **바뀌지 않게** 고정해요. 방법은 스토리지마다 달라요. 디렉터리 스토리지는 파일 권한을 0444로 바꾸고 가능하면 `chattr +i`(immutable)까지 걸어요. LVM-thin은 `lvchange -pr`로 LV를 읽기 전용으로 바꿔요. ZFS는 읽기 전용 속성을 걸지 않고, 클론의 기준점이 될 스냅샷 `@__base__`를 만들어요(스냅샷은 원래 바뀌지 않으니까요).

왜 이렇게까지 할까요? 링크드 클론들이 **이 디스크(또는 그 스냅샷)를 직접 읽기 때문**이에요. 원본이 한 바이트라도 바뀌면 모든 클론의 디스크 내용이 몰래 바뀌어요. 시작을 막고 읽기 전용으로 고정하는 건 이 사고를 원천 차단하는 장치예요.

### 템플릿 만들기 전 정리할 것

클라우드 이미지를 받아서 바로 템플릿으로 만들면 대부분 문제없어요. 이런 이미지는 `/etc/machine-id`가 비어 있고 cloud-init이 아직 한 번도 안 돈 상태로 배포되거든요. 하지만 **템플릿을 한 번이라도 부팅해서** 패키지를 깔았다면, 그 사이에 정체성이 생겼어요. 템플릿으로 바꾸기 전에 게스트 안에서 이렇게 정리해요.

```bash
sudo cloud-init clean          # cloud-init 상태(/var/lib/cloud) 삭제 → 다음 부팅이 첫 부팅
sudo truncate -s 0 /etc/machine-id   # 비워 두면 다음 부팅 때 새로 만들어요
```

## 클론: 풀 클론 vs 링크드 클론

### 분류 기준: 데이터를 복사하나, 공유하나

| | 풀 클론 (full clone) | 링크드 클론 (linked clone) |
|---|---|---|
| 데이터 | **전부 복사** | 템플릿 디스크를 **공유**, 바뀐 블록만 따로 저장 |
| 만드는 시간 | 디스크 크기에 비례 | 거의 즉시 (메타데이터만 생성) |
| 처음 공간 | 원본만큼 | 거의 0 |
| 템플릿과의 관계 | **독립** | **의존**. 템플릿을 지울 수 없음 |
| 스토리지 | 아무 데나 (다른 스토리지로도 가능) | 템플릿과 **같은 스토리지**, 그리고 스토리지가 지원해야 함 |
| 원본 | 일반 VM, 템플릿 모두 가능 | **템플릿만** 가능 |

Proxmox의 기본값도 이 기준을 따라요. `qm clone`은 일반 VM을 클론하면 **항상 풀 클론**이고, 템플릿을 클론하면 **링크드 클론을 먼저 시도**해요. `--full`을 주면 템플릿에서도 풀 클론을 만들어요.

왜 일반 VM에서는 링크드 클론이 안 될까요? 일반 VM의 디스크는 **계속 바뀌기 때문**이에요. 공유할 원본이 움직이면 클론이 깨져요. 템플릿의 읽기 전용 고정이 링크드 클론의 전제 조건이에요.

### 원리: 백킹 체인과 CoW

![풀 클론과 링크드 클론, 스토리지별 구현](assets/15-cloud-init-template-clone/clone-backing-chain.png)

링크드 클론의 핵심은 **"읽을 때는 아래로 내려가고, 쓸 때는 위에만 쓴다"**예요. qcow2 파일로 보면 가장 명확해요.

**qcow2 백킹 파일 (디렉터리, NFS 같은 파일 스토리지)**

클론 디스크는 **비어 있는 qcow2 파일**이고, 헤더에 "내 백킹 파일은 `base-9000-disk-0.qcow2`"라고 적혀 있어요.

- **읽기**: qcow2는 L1/L2 테이블(주소 → 파일 안 위치를 찾는 2단계 색인. [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부, [19] 스냅샷은 복사가 아니다에서 자세히)로 "이 클러스터가 내 파일에 있나"를 찾아요. 있으면 자기 파일에서 읽고, **없으면 백킹 파일에서** 읽어요.
- **쓰기**: 해당 클러스터를 **자기 파일에 새로 할당**하고 써요. 백킹 파일은 절대 건드리지 않아요.

Proxmox는 링크드 클론용 qcow2를 만들 때 `-o extended_l2=on,cluster_size=128k`를 줘요. **클러스터는 128KiB**이고, 그 안을 **4KiB 서브클러스터** 32개로 나눠 각각 "내 파일에 있음/없음"을 따로 기록해요. 그래서 4KiB만 써도 128KiB 전체를 백킹 파일에서 복사해 올 필요 없이, **서브클러스터 단위로만** 할당과 copy-on-write가 일어나요. (일반 qcow2의 기본 클러스터는 64KiB이고 서브클러스터가 없어요.)

Proxmox는 이 관계를 볼륨 ID에 그대로 적어요. 디렉터리 스토리지의 링크드 클론 디스크는 이런 모양이에요.

```
local:9000/base-9000-disk-0.qcow2/123/vm-123-disk-0.qcow2
      └─ 템플릿 VMID / 원본 볼륨 ─┘ └─ 클론 VMID / 클론 볼륨 ─┘
```

**스토리지 자체의 기능을 쓰는 경우 (블록, ZFS, Ceph)**

블록 스토리지에는 qcow2 파일이 없어요. 대신 스토리지가 가진 **스냅샷 + 쓰기 가능한 복제** 기능을 써요. 원리는 같아요. 공유 블록은 원본을 가리키고, 쓰기가 오면 그 단위만 새로 할당해요.

| 스토리지 | 링크드 클론을 만드는 방법 | 공유/복사 단위 |
|---|---|---|
| Directory, NFS, CIFS (qcow2) | 백킹 파일을 가리키는 새 qcow2 | 128KiB 클러스터 안의 4KiB 서브클러스터 |
| LVM-thin | base LV의 **thin 스냅샷**을 쓰기 가능하게 생성 | thin pool 청크 |
| ZFS | base zvol의 스냅샷(`@__base__`)에서 **`zfs clone`** | ZFS 블록 (volblocksize, [17] 참고) |
| Ceph RBD | base 이미지의 보호된 스냅샷에서 **RBD clone** | RADOS 객체 (Ceph의 저장 단위, 기본 4MiB. [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지) |
| LVM (thick) | **불가.** 풀 클론만 | |

LVM-thin과 ZFS의 볼륨 ID에도 `base-9000-disk-0/vm-123-disk-0`처럼 원본 이름이 함께 들어가요. 어느 템플릿에 기대고 있는지 이름만 봐도 알 수 있게 한 거예요. thin 스냅샷과 ZFS 클론이 블록을 어떻게 공유하는지는 [17] LVM-thin vs ZFS에서 자세히 봐요.

### 대가

| 대가 | 설명 |
|---|---|
| **템플릿에 묶임** | 링크드 클론이 하나라도 있으면 템플릿을 지울 수 없어요. 템플릿 디스크가 깨지면 모든 클론이 깨져요 |
| **같은 스토리지에 묶임** | 클론은 템플릿과 같은 스토리지에 있어야 해요. 로컬 스토리지라면 템플릿이 있는 **그 노드**에 묶여요 |
| **템플릿 갱신이 전파되지 않음** | 템플릿을 고쳐도 기존 클론은 옛 원본을 계속 봐요. 실제로는 원본이 읽기 전용이라 고칠 수도 없고, 새 템플릿을 만들어야 해요 |
| **읽기 경로가 한 단계 깊어짐** | qcow2는 클론에 없는 클러스터를 찾을 때 백킹 파일까지 내려가요. 대신 여러 클론이 같은 원본 블록을 읽으니 호스트 캐시에 잘 맞기도 해요 |
| **처음 쓰기 비용** | 원본 블록 위에 처음 쓸 때 할당(과 부분 쓰기라면 복사)이 일어나요 |

링크드 클론을 템플릿에서 떼어 내 독립시키고 싶으면, 디스크를 다른 스토리지로 옮기면 돼요(Move Disk). 옮기는 과정에서 원본 데이터까지 합쳐진 **완전한 복사본**이 만들어져요.

### 클론이 새로 만들어 주는 것

디스크 바깥의 "가상 하드웨어 정체성"은 Proxmox가 클론 때 새로 만들어요.

| 항목 | 설정 키 | 클론 시 |
|---|---|---|
| NIC MAC 주소 | `net0: virtio=<MAC>,...` | 새로 생성 |
| SMBIOS UUID | `smbios1: uuid=...` | 새로 생성 |
| 이름 | `name` | `--name`으로 지정 |

**디스크 안의 정체성**(호스트 키, machine-id, 호스트 이름)은 Proxmox가 건드릴 수 없어요. 그건 cloud-init이 첫 부팅 때 맡아요. 이렇게 **가상 하드웨어는 Proxmox가, OS 정체성은 cloud-init이** 나눠서 처리해요.

## Proxmox에서는

템플릿 만들기부터 배포까지 전체 흐름이에요. (관리자 가이드의 예와 같은 순서예요.)

```bash
# 1) VM 껍데기 만들기 (virtio-scsi 컨트롤러)
qm create 9000 --name debian-tpl --memory 2048 --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci

# 2) 배포판 클라우드 이미지를 디스크로 가져오기
qm set 9000 --scsi0 local-lvm:0,import-from=/root/debian-12-genericcloud-amd64.qcow2

# 3) cloud-init 드라이브(= NoCloud ISO가 들어갈 자리) 붙이기
qm set 9000 --ide2 local-lvm:cloudinit

# 4) 이 디스크로만 부팅, 시리얼 콘솔 (많은 클라우드 이미지가 시리얼 콘솔을 가정)
qm set 9000 --boot order=scsi0
qm set 9000 --serial0 socket --vga serial0

# 5) 템플릿으로 고정
qm template 9000

# 6) 배포: 링크드 클론 + 인스턴스 설정
qm clone 9000 123 --name web1
qm set 123 --sshkeys ~/.ssh/id_ed25519.pub --ipconfig0 ip=10.0.10.123/24,gw=10.0.10.1
qm resize 123 scsi0 +20G      # 클라우드 이미지는 작아요. 디스크만 키우면 게스트가 첫 부팅에 늘려 줘요(아래 설명)
qm start 123
```

몇 가지 포인트를 짚으면 이래요.

- 2번의 `import-from`은 이미지 파일을 **스토리지 형식에 맞게 변환하면서** 복사해요. LVM-thin이면 raw 볼륨으로 들어가요.
- 3번에서 고른 스토리지(`local-lvm`)에 `vm-9000-cloudinit` 같은 작은 볼륨이 생겨요. 클론하면 클론의 cloud-init 볼륨이 따로 생겨요.
- 6번의 `qm clone`은 템플릿이니까 링크드 클론이에요. 독립된 복사본이 필요하면 `--full`을 붙여요.
- `qm resize`는 **가상 디스크**만 키워요. 그 안의 파티션과 파일시스템은 그대로예요. cloud-init의 `growpart` 모듈이 첫 부팅 때 마지막 파티션을 디스크 끝까지 늘리고, `resizefs` 모듈이 파일시스템을 그 크기로 키워요.

## 직접 확인해 보기

**1) Proxmox가 건넬 설정 미리 보기 (호스트)**

```bash
qm cloudinit dump 123 user      # #cloud-config 로 시작하는 user-data
qm cloudinit dump 123 network   # version: 1 과 mac_address 가 보여요. MAC이 net0의 MAC과 같은지 확인
qm cloudinit dump 123 meta      # instance-id 한 줄
```

`ipconfig0`을 바꾼 뒤 `meta`를 다시 보세요. **instance-id가 바뀌는 걸** 확인할 수 있어요. 이게 "설정을 바꾸면 cloud-init이 다시 동작하는" 이유예요.

**2) 게스트가 본 데이터소스 (게스트 안에서)**

```bash
blkid -t LABEL=cidata          # cidata 라벨의 iso9660 장치(/dev/sr0 등)가 보여요
cloud-init status --long       # status: done 과 사용한 데이터소스(DataSourceNoCloud ...)
cat /var/lib/cloud/data/instance-id   # 호스트의 qm cloudinit dump meta 값과 같아야 해요
ls /var/lib/cloud/instances/   # 지금까지 거쳐 온 instance-id 목록. 설정을 바꿀 때마다 하나씩 늘어요
```

**3) 링크드 클론의 백킹 체인 (디렉터리 스토리지라면)**

```bash
qemu-img info --backing-chain $(pvesm path local:9000/base-9000-disk-0.qcow2/123/vm-123-disk-0.qcow2)
#   → 첫 번째 이미지(클론)의 "backing file:" 줄에 base-9000-disk-0.qcow2 가 보이고,
#     이어서 base 이미지의 정보가 나와요. "disk size"(실제 사용량)가 클론 쪽이 훨씬 작은 걸 보세요.
```

LVM-thin이라면 `lvs -o lv_name,origin,data_percent pve`에서 클론 LV의 `Origin` 열에 `base-9000-disk-0`이 보여요. ZFS라면 `zfs get origin rpool/data/vm-123-disk-0`에서 `base-9000-disk-0@__base__` 형태의 원본 스냅샷이 보여요.

**4) 템플릿 원본이 정말 잠겼나 (디렉터리 스토리지라면)**

```bash
ls -l /var/lib/vz/images/9000/        # 권한이 r--r--r-- (0444)
lsattr /var/lib/vz/images/9000/*      # 파일시스템이 지원하면 i(immutable) 플래그
```

## 정리

- VM을 빨리 찍어 내려면 **이미지(공통)**와 **인스턴스 설정(개별)**을 나눠야 해요. 디스크 복사만으로는 호스트 키, machine-id 같은 정체성까지 복사돼요.
- Proxmox는 VM 설정의 `ci*` 키로 **NoCloud ISO(라벨 `cidata`)**를 구워 CD-ROM으로 붙여요. cloud-init은 네트워크보다 먼저 이걸 읽어 네트워크 설정까지 적용해요.
- **instance-id는 생성된 설정의 해시**예요. 클론마다 달라서 각자 첫 부팅이 되고, 설정을 바꾸면 다시 바뀌어서 per-instance 모듈이 다시 돌아요.
- 템플릿은 **시작 금지 + 읽기 전용** 원본이에요. 링크드 클론은 그 위에 **바뀐 블록만 쓰는 백킹 체인**이라 즉시 만들어지지만, 템플릿과 스토리지에 묶여요.

## 더 읽을거리

- cloud-init 공식 문서 (cloudinit.readthedocs.io): *Boot stages*, *Datasources → NoCloud*, *Network configuration*
- QEMU 문서, *qcow2 이미지 형식* (docs/interop/qcow2.txt)과 `qemu-img(1)`
- Proxmox VE 관리자 가이드, *Cloud-Init Support*, *Copies and Clones* 절
- `lvmthin(7)`, `zfs-clone(8)` 매뉴얼

## 관련 글

- 선수 지식: [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B22] PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs / [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [19] 스냅샷은 복사가 아니다


---

# 035. SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭

> 분류: 가상화 · 기초 지식 B24 · 원문(티스토리): https://nyam-dh.tistory.com/74

> **한 줄 요약**: SSD는 **제자리에 덮어쓸 수 없어서** 내부에 주소 번역표(FTL)를 두고 늘 새 자리에 써요. 그래서 "이 블록은 이제 안 써요"라는 정보(**TRIM/discard**)가 없으면 쓰레기를 계속 옮기느라 **쓰기 증폭**이 생겨요. 씬 프로비저닝 디스크(sparse 파일, LVM-thin, ZFS, qcow2)도 같은 구조라서, 같은 정보가 있어야 공간을 돌려받아요. 가상화에서는 이 한 줄짜리 정보가 게스트 파일시스템부터 물리 SSD까지 **여러 층을 뚫고** 내려가야 해요.

## 이 글에서 답할 질문

- SSD는 왜 덮어쓰기를 못 하고, 그게 왜 쓰기 증폭으로 이어질까요?
- TRIM/discard는 정확히 누구에게 무엇을 알려 주는 명령일까요?
- sparse 파일과 씬 프로비저닝은 무슨 관계일까요? 왜 "꽉 차면" 위험할까요?
- VM 안에서 파일을 지우면, 그 정보가 물리 디스크까지 어떻게 내려갈까요?

## 💡 비유로 먼저 잡기

**연필로 못 지우는 공책**을 떠올려 보세요.

- 공책(SSD)은 **볼펜으로만** 써요. 한 줄을 고치려면 그 줄에 줄을 긋고, 새 줄에 다시 써요. 그리고 앞쪽 **목차(FTL)** 에 "3번 항목은 이제 17쪽 5줄"이라고 고쳐요.
- 줄 그은 줄이 쌓이면 공책이 꽉 차요. 그러면 **한 장을 통째로** 새 공책에 옮겨 적고(아직 유효한 줄만), 옛 장은 찢어서 새 종이로 바꿔요. 이게 **가비지 컬렉션**(GC)이에요. 옮겨 적는 만큼 펜을 더 쓰니 **쓰기 증폭**이에요.
- 그런데 공책 주인(파일시스템)이 "이 항목은 이제 필요 없어"라고 말해 주지 않으면, 공책은 그 줄도 유효하다고 믿고 **계속 옮겨 적어요.** 그 말이 **TRIM**이에요.

비유가 깨지는 곳도 있어요. 진짜 SSD는 종이 한 장(erase block)이 수백 줄(page)로 되어 있고, 찢는 횟수(지우기 횟수)에 수명 한계가 있어요.

## 1. SSD 내부: 덮어쓸 수 없는 저장 장치

HDD는 같은 자리(섹터)에 자기를 다시 칠하면 덮어써져요. NAND 플래시는 달라요.

| 단위 | 대략 크기 | 할 수 있는 일 |
|---|---|---|
| **페이지** (page) | 수 KiB~십수 KiB | 읽기와 쓰기(program)의 단위. **빈 페이지에만** 쓸 수 있음 |
| **지우기 블록** (erase block) | 수백 페이지, 수 MiB 수준 | 지우기(erase)의 단위. 지워야 그 안의 페이지에 다시 쓸 수 있음 |

정확한 크기는 제품과 NAND 세대마다 달라요. 중요한 건 **쓰는 단위는 작고, 지우는 단위는 크다**는 점이에요. 그리고 지우기 횟수에는 수명 한계가 있어요.

그래서 SSD 컨트롤러는 **FTL**(Flash Translation Layer)이라는 펌웨어로 이렇게 해요.

1. OS가 "LBA 1000번에 써 줘"라고 하면, 그 자리를 덮어쓰지 않고 **빈 페이지 아무 데나** 써요.
2. FTL의 매핑표를 "LBA 1000 → 새 페이지"로 고치고, 옛 페이지는 **무효(invalid)** 로 표시해요.
3. 빈 페이지가 모자라면 **GC**가 무효 페이지가 많은 블록을 골라, 아직 유효한 페이지만 다른 곳으로 **옮겨 쓰고**, 블록을 지워 빈 블록으로 만들어요.
4. 모든 블록이 고르게 닳도록 쓰는 위치를 돌려요(**웨어 레벨링**, wear leveling).

이 구조는 [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write의 **CoW/Redirect-on-Write**와 같은 발상이에요. "제자리에 고치지 않고, 새 자리에 쓰고, 표를 고친다."

![SSD 내부: FTL, 무효 페이지, 가비지 컬렉션과 TRIM](assets/B24-ssd-thin-provisioning/ssd-ftl.png)

## 2. 쓰기 증폭: 쓴 것보다 더 많이 쓰인다

**쓰기 증폭**(write amplification)은 "호스트가 쓴 양" 대비 "NAND에 실제로 쓰인 양"의 비율이에요(WAF, Write Amplification Factor).

```
WAF = NAND에 실제로 쓴 바이트 / 호스트가 쓰라고 한 바이트
```

GC가 유효 페이지를 옮겨 쓸 때마다 WAF가 올라가요. WAF를 키우는 요인은 이래요.

| 요인 | 이유 |
|---|---|
| 디스크가 거의 꽉 참 | 빈 블록이 적어서 GC가 자주, 유효 페이지가 많은 블록을 골라야 함 |
| 작은 무작위 쓰기 | 무효 페이지가 여러 블록에 흩어짐 |
| **TRIM 없음** | 지운 파일의 페이지도 "유효"로 믿고 계속 옮김 |
| 작은 쓰기 단위 vs 큰 내부 단위 | 페이지보다 작은 쓰기도 페이지 하나를 다 씀 |

줄이는 방법도 같은 축이에요. 제조사는 사용자에게 보이지 않는 여분 공간(**오버프로비저닝**, over-provisioning)을 둬서 GC에 숨 쉴 틈을 줘요. 사용자는 TRIM을 보내고, 디스크를 끝까지 채우지 않아요.

WAF가 높으면 두 가지가 나빠져요. GC가 앞에서 일하는 동안 **쓰기 지연이 튀고**, NAND가 빨리 닳아 **수명**이 줄어요. SSD 사양의 TBW(총 기록 가능량)나 DWPD(하루에 전체 용량 몇 번 쓰기)는 이 수명 한계를 나타내요.

> 📌 "쓰기 증폭"이라는 말은 층마다 따로 있어요. SSD 내부(GC), 파일시스템이나 ZFS의 CoW([17] LVM-thin vs ZFS의 쓰기 증폭 절), RAID 패리티([B07] RAID와 이레이저 코딩), 씬 풀의 청크 할당이 모두 각자의 증폭을 만들고, **층마다 곱해져요.**

## 3. TRIM/discard: "이 범위는 이제 안 써요"

파일시스템에서 파일을 지우면, 파일시스템은 **자기 장부(비트맵 등)에서만** "빈 공간"이라고 표시해요. 블록 장치에는 아무 말도 안 해요. 옛날 HDD에는 알릴 필요가 없었거든요. 그 결과 SSD는 그 페이지를 여전히 유효하다고 믿어요.

**TRIM**은 이 간극을 메우는 명령이에요. 이름은 인터페이스마다 달라요.

| 인터페이스 | 명령 이름 |
|---|---|
| ATA (SATA) | TRIM (DATA SET MANAGEMENT) |
| SCSI (SAS, virtio-scsi) | UNMAP |
| NVMe | Deallocate (Dataset Management) |
| virtio-blk | DISCARD |
| 리눅스 블록 계층 | **discard** (`REQ_OP_DISCARD`), 사용자 공간에서는 `BLKDISCARD` ioctl |

리눅스에서는 이걸 통틀어 **discard**라고 불러요. 보내는 방법은 두 가지예요.

| 방식 | 어떻게 | 대가 |
|---|---|---|
| 온라인 discard | `mount -o discard`. 파일을 지울 때마다 바로 보냄 | 삭제마다 I/O가 늘어 지연이 생길 수 있음 |
| 주기적 discard | `fstrim`(대개 `fstrim.timer`로 주 1회 등). 빈 공간을 한꺼번에 알림 | 공간 반환이 늦음. 대신 부담이 몰려서 한 번에 |

discard 후에 그 범위를 읽으면 무엇이 나올지는 장치마다 달라요. 0이 나온다고 보장하는 장치도 있고, 아닌 장치도 있어요. 그래서 "0으로 만들어 줘"라는 별도 명령(**write zeroes**)이 따로 있어요. discard는 **"보관할 필요 없음"** 이라는 힌트이고, "지워라"가 아니에요.

## 4. sparse 파일과 hole punch: 파일 안의 구멍

파일시스템에도 같은 구조가 있어요. **sparse 파일**(희소 파일)은 크기는 크지만 **실제로 쓴 부분에만** 디스크 블록이 붙은 파일이에요. 안 쓴 부분은 **구멍**(hole)이고, 읽으면 0이 나와요.

```bash
truncate -s 10G disk.raw      # 10GB짜리 파일, 실제 블록은 거의 0
ls -lh disk.raw               # → 10G (논리 크기)
du -h disk.raw                # → 0 근처 (실제로 붙은 블록)
```

`ls`는 **논리 크기**, `du`는 **실제로 할당된 블록**을 보여 줘요. 둘의 차이가 구멍이에요.

이미 쓴 부분을 다시 구멍으로 만드는 것도 돼요. `fallocate(FALLOC_FL_PUNCH_HOLE)` 시스템 콜이 그 범위의 블록을 파일시스템에 돌려줘요(**hole punch**). 명령으로는 `fallocate --punch-hole`, 이미 0으로 채워진 범위를 찾아 구멍으로 바꾸는 `fallocate --dig-holes`가 있어요. ext4, XFS, Btrfs 같은 주요 파일시스템이 지원해요.

조심할 점이 있어요. sparse 파일을 `cp`나 `rsync`로 아무 옵션 없이 복사하면, 도구에 따라 구멍을 0으로 **꽉 채운** 파일이 될 수 있어요. 요즘 `cp`는 대개 구멍을 알아서 살리지만, 네트워크 복사나 오래된 도구에서는 `--sparse` 같은 옵션을 챙겨야 해요.

## 5. 씬 프로비저닝: 약속은 크게, 할당은 쓸 때

**씬 프로비저닝**(thin provisioning)은 볼륨에 **약속한 크기**(가상 크기)만큼 공간을 미리 잡지 않고, **실제로 쓸 때** 블록을 붙이는 방식이에요. 반대는 처음부터 다 잡는 **씩**(thick) 프로비저닝이에요.

| 구현 | 단위 | 장부 |
|---|---|---|
| sparse 파일 (raw 이미지) | 파일시스템 블록 (대개 4KiB) | 파일시스템의 extent 정보 |
| qcow2 | 클러스터 (기본 64KiB) | qcow2의 L1/L2 테이블과 refcount |
| LVM-thin | 청크 (64KiB~1GiB) | thin pool 메타데이터 B-트리 |
| ZFS zvol (`sparse`) | 레코드/블록 | ZFS 블록 포인터 트리 |
| Ceph RBD | 객체 (기본 4MiB) | 객체가 있나 없나 |

모두 본질은 SSD의 FTL과 같아요. **"가상 주소 → 실제 위치" 장부를 두고, 없으면 할당한다.** 그리고 모두 같은 약점이 있어요. **게스트가 지운 걸 모르면 공간을 돌려받지 못해요.** 그래서 씬 디스크는 시간이 지나면 최대 크기까지 부풀어요. 해결책도 똑같이 discard예요.

### 과할당(overcommit)의 위험

씬 프로비저닝의 진짜 이점은 **과할당**이에요. 1TB 풀에 100GB 디스크 20개(약속 2TB)를 만들 수 있어요. 다들 절반도 안 쓸 테니까요. 이건 [B23] 리눅스 메모리 관리의 메모리 overcommit과 똑같은 도박이에요.

| | 메모리 overcommit | 스토리지 과할당 |
|---|---|---|
| 약속 | `malloc` 성공 | 디스크 생성 성공 |
| 실제 할당 | 처음 건드릴 때 | 처음 쓸 때 |
| 바닥나면 | OOM killer가 프로세스 하나를 죽임 | 풀 전체의 **쓰기가 실패**. 그 풀을 쓰는 **모든** 볼륨이 I/O 에러 |

스토리지 쪽이 더 나빠요. 희생자를 하나 고르지 않고, 풀을 쓰는 모두가 동시에 쓰기 에러를 받아요. 게스트 파일시스템은 쓰기 도중 에러를 받으면 읽기 전용으로 바뀌거나 망가질 수 있어요. 그래서 과할당한 씬 풀은 **사용률 감시**가 필수예요.

## 6. discard가 가상 디스크를 뚫고 내려가는 길

가상화에서는 "이 범위는 안 써요"라는 정보가 **여러 층**을 지나야 해요. 한 층이라도 막히면 거기서 끝나요.

![discard가 게스트 파일시스템에서 물리 SSD까지 내려가는 경로](assets/B24-ssd-thin-provisioning/discard-path.png)

| 층 | 하는 일 | 막히는 경우 |
|---|---|---|
| 게스트 파일시스템 | `fstrim`이나 `discard` 마운트 옵션으로 빈 범위를 알림 | 게스트가 디스크를 discard 미지원으로 봄 |
| 게스트 드라이버 | virtio-scsi UNMAP / virtio-blk DISCARD로 virtqueue에 넣음 | |
| QEMU (가상 디스크 장치) | 요청을 받아 블록 계층으로 넘김 | **discard 옵션이 꺼져 있으면** 무시 |
| 이미지 형식 (qcow2) | 클러스터를 해제하고 refcount를 내림 | |
| 호스트 저장소 | 파일이면 **hole punch**, 블록 장치면 **BLKDISCARD** | 파일시스템·장치가 미지원 |
| 씬 계층 (LVM-thin, ZFS, RBD) | 장부에서 매핑을 지우고 공간 반환 | 단위(청크)보다 작은 조각은 반환 못 함 |
| 물리 SSD | FTL이 페이지를 무효로 표시 | 하드웨어 RAID 컨트롤러가 TRIM을 안 넘기는 경우 등 |

마지막 줄이 재미있어요. 씬 계층이 SSD 위에 있으면, 씬 계층도 공간을 돌려받으면서 **아래 SSD에도 discard를 다시 보낼 수 있어요.** 게스트의 한 번의 `fstrim`이 씬 풀 공간 반환과 SSD 쓰기 증폭 감소를 동시에 이뤄요.

반대 방향의 요령도 있어요. 게스트가 0으로 가득 찬 데이터를 쓰면(예: 전체 포맷), QEMU가 이를 알아채서 실제 쓰기 대신 "이 범위는 0" 요청으로 바꾸고, discard가 켜져 있으면 공간 반환으로까지 바꿀 수 있어요. 0을 쓰는 동작이 씬 디스크를 부풀리지 않게 하는 장치예요.

## 대가: 씬 프로비저닝과 discard의 손익

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| 씬 프로비저닝 | 공간 효율, 과할당, 스냅샷·클론과 같은 장부 | 처음 쓸 때 할당 비용, 꽉 차면 **모두가** 에러 |
| 씩 프로비저닝 | 공간이 보장됨, 할당 비용 없음 | 안 쓰는 공간도 묶임 |
| discard 켜기 | 공간 반환, SSD 쓰기 증폭과 수명 개선 | discard 자체도 I/O. 돌려받은 곳에 다시 쓰면 할당 비용을 또 치름 |
| 온라인 discard | 즉시 반환 | 삭제가 많은 워크로드에서 지연 |
| 주기적 fstrim | 부담을 한 번에 몰아서 처리 | 반환이 늦음 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 씬 프로비저닝 = 장부, 과할당 위험 | [16] 스냅샷을 지원하는 스토리지는 모두 씬 프로비저닝도 지원해요. 씬 스토리지가 꽉 차면 **모든 게스트가 I/O 에러**라는 경고가 바로 5절의 이야기예요 |
| 청크 단위 반환, 쓰기 증폭 | [17] LVM-thin은 discard가 **청크 전체**를 덮어야 반환해요. 청크 크기와 ZFS `volblocksize`가 각자의 쓰기 증폭을 좌우해요. 메타데이터 고갈은 데이터 고갈보다 나빠요 |
| sparse, 예약 | [17] ZFS `sparse` 속성은 zvol의 공간 예약(refreservation)을 끄는 것, 즉 씬 프로비저닝을 켜는 거예요 |
| discard 경로 전체 | [18] Proxmox 디스크 옵션 `discard=on`이 QEMU 층의 문을 열어요. 이미지 형식 층(qcow2 클러스터 해제), protocol 층(hole punch / BLKDISCARD)이 6절의 표 그대로예요 |
| 게스트에게 SSD라고 알리기 | [18] `ssd=1`은 게스트가 "회전하지 않는 디스크"로 보게 해서 TRIM을 보내도록 유도해요. 실제 저장소가 SSD일 필요는 없어요 |
| 0 쓰기 감지 | [18] `detect_zeroes`가 6절 끝의 요령이에요 |
| 씬 + discard가 필요한 임시 공간 | [26] fleecing 이미지는 백업 동안만 잠깐 쓰고 버려요. 그래서 문서가 **씬 프로비저닝과 discard를 지원하는 빠른 로컬 스토리지**를 권해요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) 내 디스크가 discard를 지원하나
lsblk --discard
#   → DISC-GRAN(discard 단위), DISC-MAX(한 번에 보낼 수 있는 최대)가 0이 아니면 지원해요.
#     VM 안에서 보면, Proxmox discard=on일 때만 0이 아니게 보여요.

# 2) 회전 디스크인가 (게스트 안에서 ssd=1 효과 확인)
cat /sys/block/sda/queue/rotational
#   → 0이면 SSD처럼(비회전), 1이면 HDD처럼 보이는 거예요.

# 3) 주기적 TRIM이 켜져 있나, 수동으로 돌려 보기
systemctl status fstrim.timer
sudo fstrim -av
#   → 마운트 지점마다 "/: 12.3 GiB (...) trimmed" 형태로 알린 양이 나와요.

# 4) sparse 파일 만들고 논리 크기와 실제 크기 비교
truncate -s 1G /tmp/sparse.img
ls -lh /tmp/sparse.img ; du -h /tmp/sparse.img
dd if=/dev/urandom of=/tmp/sparse.img bs=1M count=100 conv=notrunc
du -h /tmp/sparse.img      # → 약 100M로 늘어요
fallocate --punch-hole --offset 0 --length 50M /tmp/sparse.img
du -h /tmp/sparse.img      # → 약 50M로 줄어요 (구멍을 뚫었으니까)
rm /tmp/sparse.img
```

Proxmox 노드에서는 씬 풀이 실제로 돌려받는지 봐요.

```bash
# 5) LVM-thin 사용률 (Data%, Meta% 열)
lvs -o lv_name,lv_size,data_percent,metadata_percent pve

# 6) qcow2/raw 이미지의 논리 크기와 실제 크기
qemu-img info /var/lib/vz/images/100/vm-100-disk-0.qcow2
#   → virtual size(약속)와 disk size(실제 할당)가 따로 나와요.

# 7) SSD의 남은 수명 (smartmontools 필요)
smartctl -a /dev/nvme0n1 | grep -i -E 'percentage used|data units written'
#   → NVMe는 Percentage Used(수명 소모율), Data Units Written(누적 기록량)을 보여 줘요.
```

게스트 안에서 큰 파일을 지우고 `fstrim -av`를 돌린 뒤 5)를 다시 보면, `discard=on`인 디스크는 `Data%`가 줄어들어요.

## 정리

- NAND 플래시는 **쓰는 단위(페이지)가 작고 지우는 단위(블록)가 커서** 덮어쓰기를 못 해요. SSD의 FTL은 늘 새 자리에 쓰고 표를 고치며, GC가 유효 페이지를 옮기는 만큼 **쓰기 증폭**이 생겨요.
- **TRIM/discard**는 "이 범위는 보관할 필요 없음"이라는 힌트예요. 이게 없으면 지운 데이터도 유효하다고 믿고 계속 옮겨요.
- **sparse 파일**, qcow2, LVM-thin, ZFS, RBD는 모두 "쓸 때 할당하는 장부"를 가진 **씬 프로비저닝**이고, 같은 이유로 discard가 있어야 공간을 돌려받아요.
- 과할당한 씬 풀이 꽉 차면 희생자 하나가 아니라 **모든 볼륨이 쓰기 에러**를 받아요.
- 가상화에서 discard는 게스트 파일시스템 → virtio → QEMU → 이미지 형식 → 씬 계층 → SSD까지 **모든 층이 통과시켜야** 효과가 있어요.

## 더 읽을거리

- 리눅스 man 페이지: `fstrim(8)`, `fallocate(1)`, `fallocate(2)`, `lseek(2)`(SEEK_HOLE/SEEK_DATA)
- 리눅스 커널 문서 *Documentation/admin-guide/device-mapper/thin-provisioning.rst*
- QEMU 문서, 블록 장치 옵션의 `discard`, `detect-zeroes`
- X.-Y. Hu 외, *Write Amplification Analysis in Flash-Based Solid State Drives*, SYSTOR 2009
- NVM Express Base Specification, Dataset Management 명령 절

## 관련 글

- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [B07] RAID와 이레이저 코딩
- [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [B21] LVM과 device-mapper: PV, VG, LV, thin pool
- [B23] 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable


---

# 036. 네트워크 스토리지 프로토콜: NFS, SMB, iSCSI, NVMe-oF

> 분류: 가상화 · 기초 지식 B25 · 원문(티스토리): https://nyam-dh.tistory.com/75

> **한 줄 요약**: 네트워크 스토리지는 **무엇을 빌려주느냐**로 갈려요. **NFS·SMB**는 서버가 파일시스템을 갖고 **파일**을 빌려주고(NAS), **iSCSI·FC·NVMe-oF**는 서버가 **디스크(블록 장치)** 를 빌려주고 파일시스템은 받는 쪽이 올려요(SAN). 여러 호스트가 같은 디스크를 볼 수 있으면, 라이브 마이그레이션은 디스크를 옮기지 않고 RAM만 옮기면 되고, 노드가 죽어도 다른 노드가 그 디스크로 VM을 다시 켤 수 있어요.

## 이 글에서 답할 질문

- "파일 프로토콜"과 "블록 프로토콜"은 정확히 무엇이 다를까요? 파일시스템은 어디에 있을까요?
- iSCSI의 타깃, 이니시에이터, LUN은 무엇일까요? FC와 NVMe-oF는 iSCSI와 뭐가 다를까요?
- 같은 블록 디스크를 여러 호스트가 함께 붙이면 왜 위험할까요?
- 공유 스토리지는 왜 라이브 마이그레이션과 HA의 전제 조건일까요?

## 💡 비유로 먼저 잡기

**도서관과 창고 임대**를 떠올려 보세요.

- **NFS·SMB는 도서관**이에요. 책(파일)은 도서관이 정리하고 관리해요. 여러분은 "『운영체제』 3장 빌려주세요"처럼 **이름으로** 부탁해요. 여러 사람이 같은 도서관을 써도 사서가 질서를 잡아요.
- **iSCSI·FC·NVMe-oF는 빈 창고 임대**예요. 창고 주인은 "17번 칸의 3번째 선반"처럼 **위치만** 알아요. 안에 무엇을 어떻게 정리할지(파일시스템)는 **빌린 사람이** 정해요.
- 창고 하나를 두 사람이 각자 자기 방식으로 정리하면? 서로의 정리를 망가뜨려요. 그래서 공유 창고에는 **"누가 어느 선반을 쓰는지"** 정하는 별도 규칙이 필요해요.

비유가 깨지는 곳도 있어요. 도서관에서도 같은 책을 두 사람이 동시에 고치면 문제가 생겨요. 파일 프로토콜도 잠금(lock)과 캐시 일관성이라는 숙제가 있어요.

## 1. 출발점: 파일 수준 vs 블록 수준

로컬 디스크를 쓸 때 스택은 이래요([B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write).

```
앱 → 시스템 콜(open/read/write) → 파일시스템(ext4, XFS) → 블록 계층 → 디스크 드라이버 → 디스크
```

네트워크 스토리지는 이 스택의 **어느 지점을 네트워크로 잘라 내느냐**로 나뉘어요.

| | 파일 프로토콜 (NAS) | 블록 프로토콜 (SAN) |
|---|---|---|
| 자르는 위치 | 파일시스템 **위** | 파일시스템 **아래** |
| 네트워크로 오가는 말 | "`/vm/disk.qcow2`의 4096번째 바이트부터 읽어 줘" | "LBA 81920부터 8개 블록 읽어 줘" |
| 파일시스템은 | **서버**가 가짐 | **클라이언트(받는 호스트)** 가 올림 |
| 여러 호스트가 동시에 | 기본적으로 됨. 서버가 조율 | 블록만 공유됨. 조율은 **위에서 따로** 해야 함 |
| 예 | NFS, SMB/CIFS | iSCSI, Fibre Channel, NVMe-oF, (Ceph RBD도 블록 인터페이스) |

![파일 프로토콜과 블록 프로토콜: 네트워크가 스택의 어디를 자르나](assets/B25-network-storage-protocols/file-vs-block.png)

NAS(Network Attached Storage)와 SAN(Storage Area Network)이라는 말은 원래 장비나 네트워크의 종류를 가리키지만, 실제로는 "파일을 빌려주는가, 블록을 빌려주는가"로 이해하면 대부분 맞아요.

## 2. 파일 프로토콜: NFS와 SMB

### NFS

**NFS**(Network File System)는 1980년대 Sun이 만든 유닉스 계열의 표준 파일 공유 프로토콜이에요. 서버가 디렉터리를 **내보내고**(export), 클라이언트가 그걸 **마운트**하면 로컬 디렉터리처럼 보여요.

| 버전 | 특징 |
|---|---|
| NFSv3 | 서버가 클라이언트 상태를 거의 기억하지 않는(stateless) 설계. 잠금은 별도 프로토콜(NLM)이 맡아요 |
| NFSv4.x | 서버가 열린 파일과 잠금을 기억하는(stateful) 설계. 잠금이 프로토콜 안에 들어오고, 포트 하나(2049)로 동작해요. 4.1에서 세션과 pNFS가 추가됐어요 |

가상화에서 중요한 성질 두 가지가 있어요.

- **서버가 응답하지 않을 때의 동작.** 기본인 `hard` 마운트는 서버가 돌아올 때까지 I/O가 **무한정 기다려요.** 프로세스가 `D` 상태(중단 불가 대기)로 멈춰요. `soft` 마운트는 일정 시간 뒤 에러를 돌려주지만, VM 디스크처럼 쓰기 도중 에러가 나면 데이터가 깨질 수 있어서 보통 `hard`를 써요.
- **쓰기 안정성.** 클라이언트가 "디스크에 확실히 써 줘"(`fsync`)를 하면 NFS는 서버에 COMMIT을 보내서, 서버가 안정 저장소에 쓸 때까지 기다려요. 서버 쪽 export를 `async`로 설정하면 이 약속을 깨고 빨라지는 대신 정전 때 데이터를 잃을 수 있어요([B12] 디스크 I/O와 이벤트 루프의 `fsync` 이야기).

### SMB/CIFS

**SMB**(Server Message Block)는 Windows의 파일 공유 프로토콜이에요. CIFS는 옛 SMB1 방언을 부르던 이름인데, 리눅스나 Proxmox에서는 지금도 SMB 공유 전체를 습관적으로 CIFS라고 불러요. 요즘은 SMB 2.x/3.x를 써요. SMB3는 암호화와 여러 연결을 묶는 기능(multichannel)이 있어요. 리눅스 쪽에서는 Samba가 서버, 커널의 `cifs` 모듈이 클라이언트예요.

가상화 호스트 입장에서 NFS와 SMB는 같은 범주예요. **원격 디렉터리를 마운트하고, 그 안에 디스크 이미지 파일(qcow2, raw)을 둬요.** 그래서 qcow2의 스냅샷과 씬 프로비저닝을 그대로 쓸 수 있어요.

## 3. 블록 프로토콜: iSCSI, FC, NVMe-oF

블록 프로토콜은 결국 **디스크 명령을 네트워크로 실어 나르는** 방법이에요. 차이는 **어떤 명령 세트를, 어떤 네트워크에** 싣느냐예요.

| 프로토콜 | 싣는 명령 | 네트워크 |
|---|---|---|
| **iSCSI** | SCSI | 보통의 TCP/IP 이더넷 (기본 포트 3260) |
| **Fibre Channel** (FC) | SCSI (또는 NVMe) | 전용 FC 네트워크 (FC 스위치, FC HBA) |
| **NVMe-oF** | NVMe | RDMA(RoCE, InfiniBand), TCP, FC |

### iSCSI의 용어

| 용어 | 뜻 |
|---|---|
| **타깃** (target) | 디스크를 내주는 쪽. 스토리지 장비나 리눅스 서버(LIO) |
| **이니시에이터** (initiator) | 디스크를 받는 쪽. 가상화 호스트. 리눅스에서는 보통 `open-iscsi`(`iscsiadm`) |
| **IQN** | 타깃과 이니시에이터의 이름. `iqn.2003-01.org.linux-iscsi.server:storage1` 같은 형태 |
| **LUN** (Logical Unit Number) | 타깃 하나가 내주는 **디스크 한 개**. 타깃 하나에 LUN이 여러 개일 수 있어요 |
| 로그인 / 세션 | 이니시에이터가 타깃에 접속해 맺는 연결. 로그인하면 LUN이 `/dev/sdX`로 나타나요 |

흐름은 이래요. 이니시에이터가 타깃을 **찾고**(discovery), **로그인**하면, 커널의 SCSI 계층에 새 디스크가 생겨요. 그다음부터 그 디스크에 대한 읽기·쓰기는 SCSI 명령이 되어 TCP로 타깃까지 갔다 와요. 호스트 입장에서는 **로컬 디스크와 구분이 안 되는 블록 장치**예요.

누가 어떤 LUN을 볼 수 있는지는 타깃 쪽 **접근 제어**(이니시에이터 IQN 목록, LUN 마스킹)와, 선택적으로 CHAP 인증으로 정해요. FC에서는 스위치의 **조닝**(zoning)과 장치 이름 **WWN**이 같은 역할을 해요.

### NVMe-oF: SCSI를 건너뛰기

NVMe SSD는 SCSI보다 훨씬 단순하고 큐가 많은 명령 체계(NVMe)를 써요([B12] 디스크 I/O와 이벤트 루프의 큐 깊이). iSCSI로 NVMe SSD를 내주면 **NVMe → SCSI 번역**이 끼어서 그 장점을 잃어요. **NVMe-oF**(NVMe over Fabrics)는 NVMe 명령을 그대로 네트워크에 실어서 이 번역을 없애요. 이름 체계는 NQN, 디스크 단위는 **네임스페이스**(namespace)예요. RDMA를 쓰면 CPU 개입이 적어 지연이 가장 낮고, NVMe/TCP는 보통 이더넷에서도 돼요.

## 4. 멀티패스: 길을 여러 개로

공유 스토리지가 멈추면 그걸 쓰는 VM이 **전부** 멈춰요. 그래서 블록 스토리지는 보통 호스트와 스토리지 사이에 **경로를 둘 이상** 둬요(NIC 두 개, 스위치 두 대, 스토리지 컨트롤러 두 개).

문제는 경로가 둘이면 같은 LUN이 **`/dev/sdb`와 `/dev/sdc` 두 번** 보인다는 거예요. 둘을 따로 쓰면 큰일 나요. **멀티패스**(multipath)는 이걸 하나로 묶어요.

- 리눅스는 **dm-multipath**(device-mapper 타깃, `multipathd` 데몬)로 같은 LUN의 경로들을 `/dev/mapper/<이름>` 하나로 묶어요([B21] LVM과 device-mapper).
- 한 경로가 끊기면 다른 경로로 넘기고(failover), 설정에 따라 여러 경로에 나눠 보내요(load balancing).
- 스토리지 컨트롤러마다 "이 LUN에 더 가까운 경로"가 있을 수 있는데, 이걸 알려 주는 표준이 **ALUA**예요.
- NVMe-oF는 NVMe 자체의 멀티패스(native multipath)를 쓰기도 해요.

## 5. 블록을 함께 쓰면 생기는 문제

여러 호스트가 **같은 LUN**을 붙일 수 있어요. 그런데 위에 **ext4나 XFS 같은 일반 파일시스템**을 올리고 두 호스트가 동시에 마운트하면 반드시 깨져요. 각 호스트가 자기 메모리에 파일시스템 메타데이터를 캐시하고, 상대가 바꾼 걸 모른 채 덮어쓰거든요. 일반 파일시스템은 "디스크는 나 혼자 쓴다"고 가정해요.

함께 쓰는 방법은 세 가지예요.

| 방법 | 설명 | 예 |
|---|---|---|
| 클러스터 파일시스템 | 노드 간 분산 잠금으로 메타데이터를 조율 | OCFS2, GFS2, VMware VMFS |
| **잘게 나누고, 한 번에 한 노드만** | LUN 위에 LVM을 올리고, 각 LV(VM 디스크)는 **그 VM이 도는 노드에서만** 활성화 | Proxmox의 공유 LVM |
| 스토리지가 객체 단위로 조율 | 클라이언트가 블록 장치처럼 쓰지만 뒤에서는 분산 객체 저장소가 일관성을 지킴 | Ceph RBD |

두 번째 방법에는 한계가 있어요. LV를 만들거나 지우는 **메타데이터 변경**은 여러 노드가 동시에 하면 안 되니 클러스터 차원의 잠금이 필요하고, **thin pool은 공유할 수 없어요.** thin pool의 장부(메타데이터)는 한 노드의 커널이 메모리에 들고 고치는 구조라서, 두 노드가 같은 풀을 동시에 활성화하면 장부가 깨져요. 그래서 공유 LUN 위에는 thick LVM을 써요.

이 문제는 [B09] 분산 시스템 기초의 **펜싱**과도 이어져요. 죽은 줄 알았던 노드가 아직 같은 디스크에 쓰고 있다면, 다른 노드가 VM을 다시 켜는 순간 같은 디스크에 두 VM이 쓰게 돼요.

## 6. 왜 공유 스토리지가 라이브 마이그레이션과 HA의 전제인가

VM의 상태는 크게 **CPU·장치 상태(작음), RAM(큼, 계속 바뀜), 디스크(아주 큼)** 예요.

| | 공유 스토리지 | 로컬 스토리지 |
|---|---|---|
| 라이브 마이그레이션 | 두 호스트가 **같은 디스크**를 보니 디스크는 그대로. RAM과 장치 상태만 보냄 | 디스크 **전체를 복사**하면서 그사이 바뀐 블록도 따라 보내야 함. 수십 배 오래 걸림 |
| HA (노드 장애 후 재시작) | 다른 노드가 같은 디스크로 바로 VM을 켬 | 디스크가 죽은 노드 안에 있으니 **불가능**. 미리 복제해 둔 사본이 있으면 마지막 복제 시점으로 |
| 비용 | 스토리지 장비·네트워크, 스토리지 자체가 단일 장애점이 될 위험 | 빠르고 쌈 |

라이브 마이그레이션의 마지막 순간에 "원본에서 멈추고 대상에서 켠다"가 일어나요. 이때 원본 호스트가 캐시에 들고 있던 쓰기가 디스크에 다 내려가 있어야, 대상 호스트가 **같은 내용**을 봐요. 그래서 마이그레이션은 전환 직전에 원본 쪽 디스크 쓰기를 비우고(flush), 대상이 디스크를 넘겨받는 순서를 지켜요. 공유 블록 장치에서 "한 번에 한 노드만 활성화"하는 규칙이 이 순서와 맞물려요.

## 대가: 무엇을 빌릴 것인가

| | 파일 (NFS/SMB) | 블록 (iSCSI/FC/NVMe-oF) |
|---|---|---|
| 설정 | 쉬움. 마운트하면 끝 | 타깃·LUN·접근 제어·멀티패스 |
| 디스크 형식 | qcow2 가능 → 스냅샷·씬이 형식에서 | 대개 raw. 스냅샷은 그 위 계층(LVM 등)이 해 줘야 ([16]의 Proxmox VE 9 볼륨 체인 방식은 예외) |
| 여러 호스트 동시 사용 | 서버가 조율 | 위에서 따로 조율해야 함 |
| 경로 길이 | 게스트 FS → qcow2 → NFS 클라이언트 → 네트워크 → 서버 FS → 디스크 | 게스트 FS → 블록 → 네트워크 → 디스크 (더 짧음) |
| 장애 시 | `hard` 마운트면 I/O가 멈춰 기다림 | 멀티패스가 다른 길로. 모든 길이 끊기면 I/O 에러나 대기 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 파일 수준 vs 블록 수준 | [16] 축 1. NFS·CIFS는 파일 수준이라 qcow2를 쓸 수 있고, iSCSI·RBD는 블록 수준이라 raw만 돼요. NFS 스토리지는 `/mnt/pve/<ID>`에 마운트되고, 서버가 죽으면 그 스토리지만 "unknown"이 돼요 |
| 로컬 vs 공유 | [16] 축 2. `shared` 속성은 공유를 **만들어 주지 않고 표시만** 해요. 진짜로 같은 디스크를 보는지는 이 글의 프로토콜이 정해요 |
| 공유 LUN 위의 LVM, 활성화 규칙 | [16] 공유 LVM에서 Proxmox는 VM이 도는 노드에서만 LV를 활성화해요. 5절의 "잘게 나누고 한 번에 한 노드만" 방식이에요 |
| 공유 스토리지 = 디스크를 안 옮김 | [30] 라이브 마이그레이션의 기본 형태가 "디스크는 공유, RAM은 복사"인 이유예요. 공유가 없으면 NBD와 drive-mirror로 디스크를 복사해요 |
| HA의 전제 | [31] 죽은 노드의 VM을 다른 노드에서 켜려면 디스크가 거기서도 보여야 하고, 죽은 노드가 정말 멈췄다는 보장(펜싱)도 필요해요 |
| SAN/NAS의 한계 | [32] 중앙 스토리지는 단일 장애점, scale-up 한계, 비용이 문제예요. Ceph는 블록 인터페이스(RBD)를 주면서 중앙 장비를 없애는 답이에요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요. 네트워크 스토리지가 연결되어 있지 않으면 출력이 비어 있을 뿐이에요.

```bash
# 1) 지금 마운트된 네트워크 파일시스템
findmnt -t nfs,nfs4,cifs
#   → SOURCE에 서버:/경로, OPTIONS에 vers=4.2, hard 같은 마운트 옵션이 보여요.

# 2) NFS 마운트별 통계와 옵션 (nfs-common 필요)
nfsstat -m

# 3) 블록 장치가 어디서 왔는지 (TRAN 열: sata, nvme, iscsi, fc ...)
lsblk -o NAME,SIZE,TYPE,TRAN,MODEL
#   → iSCSI LUN이면 TRAN이 iscsi로 보여요.

# 4) iSCSI 세션 (open-iscsi 필요)
iscsiadm -m session
#   → tcp: [1] 192.0.2.10:3260,1 iqn.... 형태로 타깃 주소와 IQN이 나와요.
cat /etc/iscsi/initiatorname.iscsi     # 이 호스트(이니시에이터)의 IQN

# 5) 멀티패스로 묶인 장치 (multipath-tools 필요)
multipath -ll
#   → 장치 하나 아래에 경로(sdb, sdc ...)가 여러 개, 각각 active/enabled 상태로 보여요.

# 6) NVMe-oF 연결 (nvme-cli 필요)
nvme list-subsys
```

Proxmox 노드라면 스토리지가 공유로 표시됐는지 이렇게 봐요.

```bash
pvesm status
cat /etc/pve/storage.cfg
#   → nfs, cifs, iscsi, rbd 타입은 원래 공유예요. lvm 항목에 shared 1이 있으면
#     그 VG가 공유 LUN 위에 있다고 관리자가 보증한 거예요.
```

## 정리

- 네트워크 스토리지는 **파일을 빌려주느냐(NFS·SMB, 파일시스템은 서버에)**, **블록을 빌려주느냐(iSCSI·FC·NVMe-oF, 파일시스템은 받는 쪽에)** 로 갈려요.
- iSCSI는 SCSI 명령을 TCP에 실어요. **타깃**이 **LUN**을 내주고 **이니시에이터**가 받아요. NVMe-oF는 NVMe 명령을 그대로 실어서 번역 비용을 없애요.
- 같은 블록 장치를 여러 호스트가 쓰려면 **클러스터 파일시스템, 노드별 활성화(공유 LVM), 분산 저장소(Ceph)** 중 하나로 조율해야 해요. thin pool은 공유할 수 없어요.
- 경로가 여럿이면 **멀티패스**가 하나로 묶고 장애 때 넘겨요.
- 공유 스토리지가 있으면 라이브 마이그레이션은 **RAM만** 옮기면 되고, HA는 다른 노드에서 **같은 디스크로** VM을 다시 켤 수 있어요.

## 더 읽을거리

- RFC 7530 (NFSv4), RFC 8881 (NFSv4.1), RFC 1813 (NFSv3)
- RFC 7143 (iSCSI Protocol, Consolidated)
- NVM Express, *NVMe over Fabrics* / *NVMe/TCP Transport* 명세
- 리눅스 man 페이지: `nfs(5)`, `iscsiadm(8)`, `multipath(8)`, `nvme(1)`
- Proxmox VE Administration Guide, Storage 장 (NFS, CIFS, iSCSI, LVM 백엔드)

## 관련 글

- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지
- [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft
- [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring
- [B21] LVM과 device-mapper: PV, VG, LV, thin pool


---

# 037. Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID

> 분류: 가상화 · 본편 16 · 원문(티스토리): https://nyam-dh.tistory.com/87

> **한 줄 요약**: QEMU에게 디스크는 그냥 **경로 하나**예요. Proxmox는 그 위에 **스토리지(풀) → 볼륨 ID → 플러그인**이라는 추상화를 얹어서, 디렉터리든 LVM이든 Ceph든 **같은 방식으로** 만들고, 지우고, 스냅샷 찍고, 옮겨요. 스토리지 종류를 고를 때는 **파일 vs 블록**, **로컬 vs 공유**, **스냅샷과 클론을 누가 해 주나**의 세 축을 봐요.

## 이 글에서 답할 질문

- `local`에는 왜 VM 디스크를 못 만들고, `local-lvm`에는 왜 ISO를 못 올릴까요?
- `local-lvm:vm-100-disk-0` 같은 이름은 무엇이고, 실제로 어디를 가리킬까요?
- "공유(shared)" 체크박스를 켜면 스토리지가 공유될까요?
- LVM, ZFS, NFS, Ceph를 Proxmox는 어떻게 한 가지 방식으로 다룰까요?

## 💡 비유로 먼저 잡기

**물류 회사**를 생각해 보세요.

- 창고(**스토리지**)는 여러 종류예요. 선반이 있는 일반 창고(디렉터리), 팔레트만 들어가는 대형 랙 창고(LVM), 여러 지점이 함께 쓰는 공동 물류센터(NFS, Ceph).
- 물건마다 **송장 번호(볼륨 ID)**가 붙어요. `창고이름:물건이름` 형식이라서, 송장만 보면 어느 창고의 무엇인지 알아요.
- 창고마다 운영 방식은 다르지만, 본사는 **표준 업무 매뉴얼(플러그인 인터페이스)**로 지시해요. "입고해", "출고해", "사진 찍어 둬(스냅샷)". 창고 담당자가 자기 방식으로 그 지시를 수행해요.
- 창고마다 **받는 물건 종류(content type)**가 정해져 있어요. 랙 창고에는 작은 소포(ISO)를 낱개로 둘 수 없어요.

비유가 깨지는 지점: 진짜 공동 물류센터는 장부에 "공동"이라고 적으면 공동이 되지 않아요. Proxmox의 `shared` 표시도 마찬가지예요. 이건 아래에서 다시 봐요.

## 문제: QEMU는 경로만 알고, 관리는 모른다

[05] KVM과 QEMU, I/O 가상화에서 본 것처럼 QEMU에게 VM의 디스크는 명령줄 옵션 하나예요. 오래된 방식은 `-drive`이고, Proxmox VE 9에서 머신 타입 10.0 이상인 VM은 더 세밀한 `-blockdev`(JSON)를 써요.

```
# 옛 머신 타입
-drive file=/dev/pve/vm-100-disk-0,if=none,id=drive-scsi0,format=raw,...
# 머신 타입 10.0 이상 (대략 이런 형태)
-blockdev '{"driver":"raw","file":{"driver":"host_device","filename":"/dev/pve/vm-100-disk-0",...},...}'
```

어느 쪽이든 QEMU는 이 경로(또는 접속 정보)를 열어서 읽고 쓸 뿐이에요. 그런데 가상화 플랫폼은 그보다 훨씬 많은 일을 해야 해요.

| 해야 하는 일 | QEMU가 해 주나? |
|---|---|
| 새 디스크 공간 **할당** (파일 만들기? LV 만들기? zvol 만들기?) | ✗ |
| VM을 지울 때 그 VM의 디스크만 골라서 **삭제** | ✗ |
| 스냅샷, 클론 (qcow2 기능? LVM-thin 기능? ZFS 기능?) | 일부(qcow2만) |
| 스토리지 **연결 준비** (NFS 마운트, iSCSI 로그인, LV 활성화) | ✗ |
| 클러스터의 다른 노드에서도 **같은 디스크가 보이는지** 판단 | ✗ |
| 남은 용량 조회, 내용물 목록 | ✗ |

이 일들은 백엔드마다 명령이 완전히 달라요. 디렉터리는 `qemu-img create`, LVM은 `lvcreate`, ZFS는 `zfs create -V`, Ceph는 `rbd create`예요. 이걸 VM 관리 코드 곳곳에 `if`문으로 넣으면 감당이 안 돼요. 그래서 Proxmox는 **세 개의 추상화**를 둬요.

![Proxmox 스토리지 모델: 설정 → 볼륨 ID → 플러그인 → 실제 경로](assets/16-proxmox-storage-model/storage-layers.png)

## 추상화 1: 스토리지 = storage.cfg의 한 항목

### 파일 하나에 모든 스토리지

Proxmox의 스토리지 정의는 전부 **`/etc/pve/storage.cfg`** 한 파일에 있어요. 기본 설치 직후에는 대략 이래요.

```
dir: local
        path /var/lib/vz
        content iso,vztmpl,backup

lvmthin: local-lvm
        thinpool data
        vgname pve
        content rootdir,images
```

형식은 단순해요. `<타입>: <스토리지 ID>` 줄로 시작하고, 들여쓴 속성이 이어져요. ZFS로 설치했다면 `local-lvm` 대신 이런 항목이 있어요.

```
zfspool: local-zfs
        pool rpool/data
        sparse
        content images,rootdir
```

이 파일이 `/etc/pve/` 아래에 있다는 게 중요해요. `/etc/pve`는 클러스터 파일시스템(pmxcfs)이라서 **모든 노드가 같은 storage.cfg를 봐요.** ([29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체)

그럼 `local`처럼 노드마다 따로 있는 디스크는 어떻게 될까요? Proxmox 문서의 표현이 정확해요. 로컬 스토리지도 설정은 모든 노드에 똑같이 보이지만, **물리적으로는 노드마다 다른 디스크이고 내용도 완전히 다를 수 있어요.** 같은 이름 `local`이 노드 A에서는 A의 `/var/lib/vz`, 노드 B에서는 B의 `/var/lib/vz`를 뜻해요. 특정 노드에만 있는 스토리지라면 `nodes` 속성으로 범위를 좁혀요.

### 공통 속성

| 속성 | 의미 |
|---|---|
| `content` | 이 스토리지에 **무엇을 둘지** (아래 표) |
| `nodes` | 이 스토리지를 쓸 수 있는 노드 목록 |
| `shared` | 모든 노드에서 **같은 내용이 보이는 스토리지라고 알림** |
| `disable` | 스토리지 끄기 |
| `format` | 파일 스토리지의 기본 이미지 형식 (`raw`, `qcow2`, `vmdk`) |
| `prune-backups` | 백업 보존 규칙 (예: `keep-last=7`) |

### content type: 무엇을 담을 수 있나

| content | 무엇 | 디렉터리 스토리지의 하위 폴더 |
|---|---|---|
| `images` | VM 디스크 | `images/<VMID>/` |
| `rootdir` | 컨테이너 루트 디스크 | (디렉터리면 `images/<VMID>/` 아래 raw 또는 subvol) |
| `iso` | ISO 이미지 | `template/iso/` |
| `vztmpl` | 컨테이너 템플릿 | `template/cache/` |
| `backup` | vzdump 백업 파일 | `dump/` |
| `snippets` | 훅 스크립트, cloud-init 사용자 설정 | `snippets/` |
| `import` | 가져올 OVA, 디스크 이미지 | `import/` |

최신 버전(9.2 이후)에서는 `images`를 `vm-vol`(VM 디스크)과 `vm-state`(RAM 포함 스냅샷과 최대 절전 상태)로, `rootdir`를 `ct-vol`로 더 잘게 고를 수도 있어요. 개념은 같아요.

**content가 왜 필요할까요?** 두 가지 이유예요.

1. **물리적으로 불가능한 조합을 막아요.** LVM 같은 블록 스토리지에는 파일시스템이 없어요. ISO "파일"이나 백업 "파일"을 둘 곳이 없죠. 그래서 블록 스토리지의 content는 `images`, `rootdir`뿐이에요.
2. **운영 의도를 표시해요.** 같은 디렉터리 스토리지라도 백업 전용으로 쓰고 싶으면 `content backup`만 켜요. 그러면 VM 디스크 생성 화면에 그 스토리지가 아예 안 나와요.

처음 질문의 답이 여기 있어요. 기본 `local`은 `content iso,vztmpl,backup`이라서 VM 디스크가 안 보이고(켜면 가능해요), `local-lvm`은 블록 스토리지라서 ISO를 원천적으로 못 담아요.

## 추상화 2: 볼륨 ID = `스토리지:볼륨이름`

스토리지 안의 물건 하나하나를 **볼륨(volume)**이라고 하고, 그 이름이 **볼륨 ID**예요.

```
<스토리지 ID>:<볼륨 이름>
```

| 볼륨 ID 예 | 무엇 |
|---|---|
| `local:iso/debian-12.iso` | `local`의 ISO |
| `local:100/vm-100-disk-0.qcow2` | `local`에 있는 VM 100의 qcow2 디스크 |
| `local-lvm:vm-100-disk-0` | `local-lvm` thin pool의 LV |
| `local-zfs:vm-100-disk-0` | `rpool/data` 아래 zvol |
| `local-lvm:base-9000-disk-0/vm-123-disk-0` | 템플릿 9000에 기댄 링크드 클론 ([15] cloud-init 템플릿과 클론) |

VM 설정 파일에는 경로가 아니라 **볼륨 ID**가 적혀요.

```
scsi0: local-lvm:vm-100-disk-0,iothread=1,size=32G
```

이게 왜 좋을까요?

- **경로가 노드와 상황마다 달라도 설정은 그대로예요.** NFS가 어디에 마운트되든, Ceph에 커널 드라이버로 붙든 라이브러리로 붙든, VM 설정은 바뀌지 않아요.
- **소유권이 이름에 들어 있어요.** `vm-100-...`은 VM 100의 것이에요. VM을 지우면 Proxmox는 이 규칙으로 **그 VM이 소유한 볼륨**을 찾아서 같이 지워요. 템플릿 디스크가 `base-`로 시작하는 것도 같은 명명 규칙의 일부예요.

> 💡 같은 실제 디스크를 가리키는 스토리지 항목을 두 개 만들면(예: 같은 디렉터리를 이름만 다르게 두 번 등록), 같은 디스크에 볼륨 ID가 두 개 생겨요. 소유권 판단이 꼬일 수 있어서 Proxmox 문서는 이걸 피하라고 해요.

### 볼륨 ID → 실제 경로

QEMU 명령줄을 만들 때, qemu-server는 스토리지 계층에 "이 볼륨 ID를 QEMU에 어떻게 넘기면 돼?"라고 물어요. 머신 타입 10.0 이상이면 플러그인의 `qemu_blockdev_options` 메서드가 `-blockdev`에 들어갈 옵션(드라이버 종류와 경로 또는 접속 정보)을 돌려주고, 옛 머신 타입이면 `path` 메서드가 `-drive file=`에 들어갈 **경로**를 돌려줘요. 어느 쪽이든 핵심 정보는 같은 경로예요. `pvesm path`로 이 질문을 직접 해 볼 수 있어요. 답은 스토리지 종류마다 달라요.

| 스토리지 | `pvesm path`가 돌려주는 것 (형태) |
|---|---|
| Directory | `/var/lib/vz/images/100/vm-100-disk-0.qcow2` |
| NFS | `/mnt/pve/<스토리지 ID>/images/100/vm-100-disk-0.qcow2` |
| LVM / LVM-thin | `/dev/<VG>/vm-100-disk-0` |
| ZFS | `/dev/zvol/<pool>/vm-100-disk-0` |
| Ceph RBD (기본) | `rbd:<pool>/vm-100-disk-0:mon_host=...:id=...` 같은 **QEMU용 URL 문자열** |
| Ceph RBD (`krbd` 켬) | 커널 RBD 장치 경로 |

> 📌 **librbd / krbd**: Ceph RBD 이미지에 붙는 두 가지 길이에요. **librbd**는 사용자 공간 라이브러리라서 QEMU 프로세스 안에 들어가 Ceph와 직접 통신해요. **krbd**는 리눅스 커널의 RBD 드라이버로, 이미지를 `/dev/rbd*` 블록 장치로 만들어 줘요.

마지막 두 줄이 흥미로워요. "경로"가 꼭 파일시스템 경로는 아니에요. QEMU에는 Ceph를 직접 말하는 블록 드라이버(librbd)가 들어 있어서, 호스트 커널을 거치지 않고 **QEMU 프로세스가 네트워크로 Ceph와 직접** 대화할 수 있어요. 볼륨 ID 추상화 덕분에 이런 차이를 VM 설정은 전혀 몰라도 돼요.

## 추상화 3: 플러그인 = 표준 업무 매뉴얼

### 인터페이스

Proxmox의 스토리지 코드는 Perl 모듈 `PVE::Storage`와 그 아래 **타입별 플러그인**(`PVE::Storage::DirPlugin`, `LvmThinPlugin`, `ZFSPoolPlugin`, `RBDPlugin`, ...)으로 되어 있어요. 모든 플러그인은 같은 기본 클래스(`PVE::Storage::Plugin`)를 상속해서 **같은 이름의 메서드**를 구현해요.

| 메서드 | 질문 | Directory의 답 | LVM-thin의 답 |
|---|---|---|---|
| `alloc_image` | 디스크 하나 만들어 줘 | `qemu-img create` | `lvcreate -V` (thin LV) |
| `free_image` | 지워 줘 | 파일 삭제 | `lvremove` |
| `path` | 경로가 뭐야? | 파일 경로 | `/dev/<VG>/<LV>` |
| `qemu_blockdev_options` | QEMU `-blockdev`에 뭘 넣지? (머신 10.0+) | `file` 드라이버 + 파일 경로 | `host_device` 드라이버 + LV 경로 |
| `activate_storage` | 쓸 준비 해 줘 | 디렉터리 확인 | VG 확인 |
| `activate_volume` | 이 볼륨 쓸 준비 | 할 일 없음 | LV 활성화 |
| `volume_snapshot` | 스냅샷 찍어 줘 | qcow2 내부 스냅샷 | thin 스냅샷 LV 생성 |
| `create_base` | 템플릿 원본으로 고정 | `base-` 이름 변경, 읽기 전용 | `base-` 이름 변경, 읽기 전용 |
| `clone_image` | 링크드 클론 | 백킹 파일 qcow2 | thin 스냅샷 |
| `volume_has_feature` | 이거 할 수 있어? | qcow2면 snapshot 가능 | snapshot, clone 가능 |
| `status` | 용량은? | 파일시스템 용량 | thin pool 사용률 |

VM 관리 코드는 "스냅샷 찍어"라고만 하고, 실제 명령은 플러그인이 골라요. GUI에서 스냅샷 버튼이 회색으로 비활성화되는 것도 `volume_has_feature`가 "못 해요"라고 답했기 때문이에요.

이 구조는 바깥에도 열려 있어요. `/usr/share/perl5/PVE/Storage/Custom/` 디렉터리에 같은 인터페이스를 구현한 모듈을 넣으면 Proxmox가 **서드파티 스토리지 플러그인**으로 읽어 들여요. 플러그인은 자기가 맞춘 스토리지 API 버전을 밝히고, 너무 오래되거나 새로우면 Proxmox가 거부해요. 스토리지 벤더들이 자체 플러그인을 내놓을 수 있는 이유예요.

### 활성화: "연결"은 필요할 때만

`activate_storage`와 `activate_volume`이 따로 있다는 게 중요해요.

- NFS 스토리지는 `activate_storage`에서 `/mnt/pve/<ID>`에 마운트돼요. 그래서 NFS 서버가 죽으면 그 스토리지만 "unknown"이 되고 나머지는 멀쩡해요.
- LVM에서 LV를 **활성화**한다는 건 커널의 device-mapper(여러 디스크 조각을 엮어 가상 블록 장치 하나로 보여 주는 커널 계층)에 그 LV의 장치(`/dev/<VG>/<LV>`)를 만든다는 뜻이에요. Proxmox는 VM이 시작될 때 그 VM의 볼륨만 활성화하고, 자기가 만든 LV의 **자동 활성화를 꺼 둬요.**

특히 **공유 LVM**(여러 노드가 같은 iSCSI/FC LUN을 보는 경우. LUN은 스토리지 장비가 네트워크 너머로 내주는 **디스크 한 개**예요)에서는 이게 안전장치예요. 일반 LVM은 클러스터를 모르는 도구라서, 두 노드가 같은 LV를 동시에 쓰면 데이터가 깨져요. Proxmox는 **VM이 도는 노드에서만** 그 LV를 활성화하고, 마이그레이션할 때 원래 노드에서 비활성화한 뒤 새 노드에서 활성화해요.

### 잠금: 이름 충돌 막기

두 작업이 동시에 "다음 빈 이름"(`vm-100-disk-1`)을 고르면 충돌해요. 그래서 플러그인은 할당, 삭제 같은 작업을 **잠금 안에서** 해요. 로컬 스토리지는 노드의 `/var/lock/pve-manager/` 아래 파일 잠금을, `shared` 스토리지는 **클러스터 전체 잠금**을 써요. 이 잠금은 pmxcfs가 제공해요. pmxcfs는 corosync로 모든 노드가 같은 내용을 보도록 맞추는 파일시스템이라, 한 노드가 잡은 잠금을 다른 노드도 봐요([29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체). 같은 공유 스토리지를 서로 다른 두 클러스터에 등록하면 안 되는 이유도 이거예요. 클러스터 간에는 잠금이 통하지 않아요.

## 분류 축: 스토리지를 무엇으로 고르나

![스토리지 분류: 파일/블록, 로컬/공유, 스냅샷을 누가 하나](assets/16-proxmox-storage-model/storage-classification.png)

### 축 1: 파일 수준 vs 블록 수준

| | 파일 수준 (file level) | 블록 수준 (block level) |
|---|---|---|
| Proxmox가 받는 것 | 완전한 POSIX **파일시스템** | **원시 블록 장치**(LV, zvol, LUN, RBD 이미지) |
| 예 | Directory, NFS, CIFS, CephFS, BTRFS | LVM, LVM-thin, iSCSI, Ceph RBD, ZFS over iSCSI |
| 디스크 형식 | `raw`, `qcow2`, `vmdk` 중 선택 | **`raw`만** (블록 장치 자체가 디스크) |
| 담을 수 있는 것 | 모든 content type | VM/CT 디스크만 |
| 스냅샷 | 스토리지가 못 하면 **qcow2가 대신** | **스토리지가 직접** (지원하는 경우) |
| 사이에 끼는 계층 | 호스트 파일시스템 + (qcow2면) 이미지 형식 | 거의 없음 |

ZFS(로컬, `zfspool`)는 양쪽에 걸쳐요. VM 디스크는 **zvol**(블록 장치)로, 컨테이너는 **ZFS 파일시스템(subvol)**으로 만들어요. subvol은 컨테이너마다 따로 만든 ZFS 데이터셋(독립된 작은 파일시스템)이라, 디스크 이미지 없이 그 디렉터리를 컨테이너 루트로 바로 써요. 관리자 가이드의 표에도 "both"로 나와요.

**대가**: 파일 수준은 유연해요. 무엇이든 담고, qcow2 덕분에 아무 파일시스템에서나 스냅샷과 씬 프로비저닝이 돼요. 대신 게스트의 쓰기가 **게스트 파일시스템 → qcow2 → 호스트 파일시스템 → 디스크**를 거쳐요. 블록 수준은 계층이 얇아서 경로가 짧지만, 스냅샷 같은 기능은 스토리지가 해 주는 만큼만 돼요. (이 경로의 비용은 [18] 디스크 I/O 경로에서 봐요.)

### 축 2: 로컬 vs 공유

| | 로컬 | 공유 |
|---|---|---|
| 의미 | 그 노드에서만 보임 | 여러 노드가 **같은 데이터**를 봄 |
| 예 | Directory, LVM, LVM-thin, ZFS(로컬), BTRFS | NFS, CIFS, Ceph RBD, CephFS, iSCSI/FC/NVMe-oF 위의 LVM (NVMe-oF는 NVMe 명령을 네트워크로 보내는 스토리지 프로토콜) |
| 라이브 마이그레이션 | **디스크까지 복사**해야 함 (느림) | 디스크는 그대로, 메모리만 옮김 |
| HA (노드 장애 시 다른 노드에서 재시작) | 디스크가 죽은 노드에 있음 → 불가 (ZFS 복제로 우회) | 가능 |
| 성능, 비용 | 빠르고 쌈 | 네트워크와 스토리지 장비가 필요 |

여기서 `shared` 속성을 정확히 이해해야 해요. Proxmox 문서의 말 그대로, **`shared`는 로컬 스토리지를 다른 노드에서 보이게 해 주지 않아요. 이미 공유된 스토리지를 "공유됐다"고 표시할 뿐이에요.**

- NFS, Ceph 같은 타입은 원래 공유라서 따로 켤 필요가 없어요.
- 디렉터리 스토리지에 `shared 1`을 켜는 건, 그 경로가 **각 노드에서 실제로 같은 곳**(예: 직접 마운트한 클러스터 파일시스템)이라고 관리자가 **보증하는** 거예요.
- 이 보증이 거짓이면 사고가 나요. Proxmox는 "공유니까 디스크 복사 없이 마이그레이션"하는데, 새 노드에는 디스크가 없거나 **다른 디스크**가 있어요.

### 축 3: 스냅샷과 클론을 누가 해 주나

| 구현 위치 | 스토리지 | 방식 |
|---|---|---|
| **이미지 형식** | Directory, NFS, CIFS (qcow2 사용 시) | qcow2 내부 스냅샷, 백킹 파일 |
| **스토리지 자체** | LVM-thin, ZFS, Ceph RBD, BTRFS | thin 스냅샷, ZFS 스냅샷/클론, RBD 스냅샷/클론 |
| **Proxmox가 볼륨을 쌓아서** | LVM(thick), 파일 스토리지 (Proxmox VE 9부터) | 스냅샷마다 볼륨을 따로 두고 qcow2 백킹 체인으로 연결하는 "snapshot as volume chain" |
| 없음 | raw 형식의 Directory 디스크, (설정 안 한) LVM | 스냅샷 불가 |

관리자 가이드는 "스냅샷 기능이 있는 스토리지는 모두 **씬 프로비저닝**도 지원한다"고 적어요. 둘 다 **"블록을 쓸 때 할당하고, 누가 어느 블록을 쓰는지 장부로 관리하는"** 능력에서 나오기 때문이에요. 다만 PVE 9의 volume chain 스냅샷은 예외예요. LVM(thick)은 이 방식으로 스냅샷을 찍을 수 있어도 볼륨 자체는 여전히 크기만큼 미리 잡히는 thick이에요. 또 Directory 같은 파일 스토리지의 `snapshot-as-volume-chain`은 **스토리지를 만들 때만** 정할 수 있고 나중에 바꿀 수 없어요. 그 장부의 실제 구조는 [17] LVM-thin vs ZFS에서, 스냅샷이 실제로 어떻게 동작하는지는 [19] 스냅샷의 실제 동작에서 봐요.

> ⚠️ 씬 프로비저닝 스토리지가 꽉 차면, 그 스토리지를 쓰는 **모든 게스트가 I/O 에러**를 받아요. 문서도 파일시스템이 깨질 수 있다고 경고해요. 과할당(over-provisioning)했다면 사용률을 꼭 지켜봐야 해요.

### 세 축으로 본 주요 스토리지

| 스토리지 (`타입`) | 수준 | 공유 | 스냅샷 | 링크드 클론 |
|---|---|---|---|---|
| Directory (`dir`) | 파일 | 아니요 | qcow2로 | qcow2로 |
| NFS (`nfs`) / CIFS (`cifs`) | 파일 | 예 | qcow2로 | qcow2로 |
| LVM (`lvm`) | 블록 | iSCSI/FC 위면 가능 | 9부터 volume chain | 아니요 |
| LVM-thin (`lvmthin`) | 블록 | 아니요 | 예 | 예 |
| ZFS (`zfspool`) | 둘 다 | 아니요 | 예 | 예 |
| Ceph RBD (`rbd`) | 블록 | 예 | 예 | 예 |
| iSCSI (`iscsi`) | 블록 | 예 | LUN 자체로는 아니요 (위에 얹은 LVM으로) | 아니요 |
| Proxmox Backup (`pbs`) | (백업 전용) | 예 | 해당 없음 | 해당 없음 |

iSCSI 줄을 보면 계층을 쌓는 방식이 보여요. iSCSI LUN은 **큰 디스크 하나**일 뿐이고, iSCSI 표준에는 그 안을 나눠 쓰는 관리 방법이 없어요. 그래서 LUN 위에 **LVM을 얹어서** VM마다 LV를 잘라 써요. 스토리지 항목이 두 개(iSCSI + 그 위의 LVM) 생기는 이유예요.

## Proxmox에서는

VM 디스크 하나가 만들어져서 QEMU에 연결되기까지를 따라가 볼게요. GUI에서 `local-lvm`에 32GB 디스크를 추가하면 이렇게 흘러가요.

1. API가 `local-lvm` 항목을 storage.cfg에서 읽어요. 타입이 `lvmthin`이니 **LvmThinPlugin**을 골라요.
2. content에 `images`가 있는지 확인해요.
3. 잠금을 잡고 `alloc_image`를 불러요. 플러그인은 다음 빈 이름 `vm-100-disk-0`을 고르고 thin LV를 만들어요.
4. VM 설정에 `scsi0: local-lvm:vm-100-disk-0,size=32G`가 적혀요.
5. VM을 시작하면 `activate_volume`으로 LV를 활성화하고, `qemu_blockdev_options`(옛 머신 타입이면 `path`)로 `/dev/pve/vm-100-disk-0`을 얻어서 QEMU의 `-blockdev`(옛 머신 타입이면 `-drive file=...`)에 넣어요.

명령줄 도구는 `pvesm`(Proxmox VE Storage Manager)이에요.

| 명령 | 하는 일 |
|---|---|
| `pvesm status` | 모든 스토리지의 타입, 상태, 용량 |
| `pvesm list <ID>` | 스토리지 안의 볼륨 목록 (`--vmid`, `--content`로 거르기) |
| `pvesm path <볼륨 ID>` | 볼륨 ID → 실제 경로 |
| `pvesm alloc <ID> <VMID> '' 4G` | 볼륨 직접 할당 (이름은 자동) |
| `pvesm free <볼륨 ID>` | 볼륨 삭제 (데이터가 정말 지워져요) |
| `pvesm add <타입> <ID> ...` | 스토리지 추가 (예: `pvesm add nfs ...`) |
| `pvesm set <ID> --content iso,backup` | 속성 변경 |
| `pvesm remove <ID>` | 스토리지 **설정만** 삭제. 데이터는 그대로 |
| `pvesm scan <nfs/lvm/lvmthin/zfs/iscsi ...>` | 붙일 수 있는 대상 찾기 |

`pvesm remove`가 데이터를 지우지 않는다는 점은 꼭 기억하세요. 설정 항목만 사라지고 디스크, LV, 파일은 그대로 남아요. 반대로 `pvesm free`는 진짜로 지워요.

## 직접 확인해 보기

**1) 스토리지 전체 보기**

```bash
cat /etc/pve/storage.cfg
pvesm status
#   → Name, Type, Status, Total, Used, Available, % 열이 나와요.
#     Type 열에서 dir/lvmthin/zfspool 같은 플러그인 타입을, Status가 active인지 보세요.
#     NFS 서버가 내려가 있으면 그 줄만 inactive(또는 에러)가 돼요.
```

**2) 볼륨 ID가 어디를 가리키나**

```bash
pvesm list local-lvm
#   → Volid, Format, Type, Size, VMID 열. Volid가 VM 설정의 scsi0: 값과 같은 형식이에요.
pvesm path local-lvm:vm-100-disk-0
#   → /dev/pve/vm-100-disk-0
ls -l /dev/pve/vm-100-disk-0
#   → /dev/dm-N 으로 가는 링크. LVM 볼륨이 device-mapper 장치라는 걸 볼 수 있어요.
```

**3) QEMU가 실제로 받는 경로**

```bash
qm showcmd 100 --pretty | grep -E -- '-blockdev|-drive'
#   → 머신 타입 10.0 이상이면 -blockdev JSON 안의 "filename":"/dev/pve/vm-100-disk-0"처럼,
#     옛 머신 타입이면 -drive file=/dev/pve/vm-100-disk-0처럼 볼륨 ID가 아닌 "경로"가 들어가 있어요.
#     -drive만 grep하면 새 머신 타입에서는 디스크가 안 보일 수 있어요(CD-ROM 같은 것만 보이기도 해요).
#     Ceph RBD(기본 설정)라면 경로 대신 rbd 드라이버와 pool/image 정보가 보여요.
```

**4) LV 활성화 상태 보기 (LVM 계열)**

```bash
lvs -o lv_name,lv_attr,pool_lv pve
#   → lv_attr 다섯째 글자가 a 면 활성(active)이에요.
#     꺼진 VM의 디스크가 비활성으로 보이기도 하는데, 시작할 때 Proxmox가 활성화해요.
```

**5) 디렉터리 스토리지의 폴더 구조**

```bash
ls /var/lib/vz /var/lib/vz/template
#   → images, dump, template(iso, cache), snippets 같은 표준 하위 폴더가 보여요.
```

## 정리

- QEMU는 디스크를 **경로(또는 접속 정보) 하나**로만 알아요. 할당, 삭제, 스냅샷, 활성화, 공유 판단은 Proxmox의 스토리지 계층이 맡아요.
- 추상화는 세 단계예요. **storage.cfg의 스토리지 항목**(클러스터 전체가 공유) → **볼륨 ID**(`스토리지:이름`, 소유권 포함) → **타입별 플러그인**(같은 메서드, 다른 구현).
- **content type**은 물리적으로 불가능한 조합을 막고 용도를 표시해요. 블록 스토리지에는 파일(ISO, 백업)을 둘 수 없어요.
- 스토리지를 고르는 축은 **파일/블록**, **로컬/공유**, **스냅샷을 누가 하나**예요. `shared`는 공유를 **만들지 않고 표시만** 해요.

## 더 읽을거리

- Proxmox VE 관리자 가이드, *Proxmox VE Storage* 장 (스토리지 타입 표, 공통 속성, 볼륨, 백엔드별 절)
- `pvesm(1)` 매뉴얼
- pve-storage 소스 저장소 (git.proxmox.com), `PVE/Storage/Plugin.pm`: 플러그인 인터페이스의 실제 정의
- `lvm(8)`, `lvmthin(7)` 매뉴얼

## 관련 글

- 선수 지식: [B21] LVM과 device-mapper: PV, VG, LV, thin pool / [B25] 네트워크 스토리지 프로토콜: NFS, SMB, iSCSI, NVMe-oF / [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring / [B24] SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭
- [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [19] 스냅샷은 복사가 아니다
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지


---

# 038. RAID와 이레이저 코딩

> 분류: 가상화 · 기초 지식 B07 · 원문(티스토리): https://nyam-dh.tistory.com/57

> **한 줄 요약**: 디스크는 언젠가 반드시 고장 나요. **RAID**는 여러 디스크에 데이터를 **나눠 쓰거나(스트라이프), 똑같이 쓰거나(미러), 복원용 계산 값(패리티)을 함께 써서** 디스크 하나둘이 죽어도 데이터를 지켜요. 패리티의 핵심은 **XOR** 한 줄이에요. **이레이저 코딩**은 이 생각을 "k개 조각 + m개 패리티"로 일반화해서 여러 서버에 흩어 놓는 방식이에요. ZFS와 Ceph가 하드웨어 RAID 컨트롤러를 싫어하는 이유는, **각 디스크를 직접 봐야** 어느 디스크가 틀렸는지 알 수 있기 때문이에요.

## 이 글에서 답할 질문

- RAID 0/1/5/6/10은 무엇으로 갈리고, 각각 무엇을 얻고 잃을까요?
- 패리티 하나로 어떻게 잃어버린 디스크를 통째로 되살릴까요?
- 재구축(rebuild)과 write hole은 왜 위험할까요? ZFS의 RAIDZ는 무엇이 다를까요?
- 이레이저 코딩의 k+m은 무슨 뜻이고, ZFS·Ceph는 왜 RAID 컨트롤러 대신 HBA를 원할까요?

## 💡 비유로 먼저 잡기

중요한 장부를 지키는 방법을 떠올려 보세요.

- **RAID 0(스트라이프)** = 장부를 쪽수별로 나눠서 직원 여러 명이 동시에 적어요. 빠르지만, 한 명이 장부를 잃으면 전체가 구멍 나요.
- **RAID 1(미러)** = 똑같은 장부를 두 권 써요. 한 권을 잃어도 괜찮지만, 종이가 두 배 들어요.
- **RAID 5(패리티)** = 장부 세 권에 더해, "세 권의 숫자를 특별한 규칙으로 합친 값"만 적은 **검산 장부**를 한 권 둬요. 어느 한 권을 잃어도 나머지 두 권과 검산 장부로 잃은 권을 다시 계산해 낼 수 있어요.

비유가 깨지는 곳도 있어요. 사람은 장부에 오타가 나면 눈치챌 수 있지만, 전통 RAID는 디스크가 **에러 없이 틀린 값**을 돌려주면 눈치채지 못해요. 이 빈틈을 메우는 게 ZFS의 체크섬이에요(5장).

## 1. 왜 필요한가: 디스크는 고장 나는 부품이다

HDD는 회전하는 원판과 움직이는 헤드가 있는 기계라 결국 닳아요. SSD도 플래시 셀의 쓰기 수명이 있고, 컨트롤러가 갑자기 죽기도 해요. 디스크가 수십 개인 서버라면 **"언제 고장 나나"가 아니라 "이번 달에 몇 개 고장 나나"** 의 문제예요.

고장은 두 종류로 나눠 생각하면 쉬워요.

| 고장 | 모습 | 누가 알아채나 |
|---|---|---|
| **디스크 전체 고장** | 디스크가 아예 응답하지 않음 | 컨트롤러와 OS가 바로 알아요 |
| **섹터 읽기 오류** (URE, Unrecoverable Read Error) | 특정 위치를 읽으면 "못 읽겠어요" 에러 | 읽으려고 할 때 알아요 |
| **조용한 손상** (silent corruption) | 에러 없이 **틀린 데이터**를 돌려줌 (펌웨어 버그, 잘못된 위치 쓰기, 비트 반전) | 데이터에 체크섬이 없으면 **아무도 몰라요** |

**RAID**(Redundant Array of Independent Disks)는 1987년 버클리의 Patterson, Gibson, Katz 논문에서 정리된 개념이에요. 여러 디스크를 묶어 OS에게는 **하나의 큰 디스크**처럼 보이게 하면서, 속도와 내고장성을 함께 얻는 방법이에요.

## 2. 세 가지 재료: 스트라이프, 미러, 패리티

모든 RAID 레벨은 이 세 재료의 조합이에요.

- **스트라이프**(striping): 데이터를 일정 크기 조각(stripe unit, chunk)으로 잘라 디스크마다 번갈아 써요. 여러 디스크가 동시에 일하니 빨라요. 중복은 없어요.
- **미러**(mirroring): 같은 데이터를 두 디스크(또는 그 이상)에 똑같이 써요.
- **패리티**(parity): 데이터 조각들로 계산한 값을 따로 써 두고, 조각 하나를 잃으면 계산으로 되살려요.

![RAID 레벨별 데이터 배치](assets/B07-raid-and-erasure-coding/raid-layouts.png)

| 레벨 | 구성 | 최소 디스크 | 쓸 수 있는 용량 (디스크 N개) | 견디는 고장 | 특징 |
|---|---|---|---|---|---|
| **RAID 0** | 스트라이프만 | 2 | N개 전부 | **0개** | 가장 빠르고 가장 위험. 한 개만 죽어도 전체 손실 |
| **RAID 1** | 미러 | 2 | 1개 분량 | N−1개 | 단순하고 읽기 빠름. 용량 효율 낮음 |
| **RAID 5** | 스트라이프 + 패리티 1개 | 3 | N−1개 | 1개 | 용량 효율 좋음. 작은 쓰기와 재구축이 약점 |
| **RAID 6** | 스트라이프 + 패리티 2개 | 4 | N−2개 | 2개 | 큰 디스크 시대의 RAID 5 대안 |
| **RAID 10** | 미러 쌍들을 스트라이프 | 4 | 절반 | 쌍마다 1개 | 빠르고 재구축이 짧음. 용량은 절반 |

RAID 5와 6에서 패리티는 한 디스크에 몰아 두지 않고 **스트라이프마다 다른 디스크에 돌려 가며** 둬요. 패리티 디스크 하나에 쓰기가 몰리는 병목을 피하려는 거예요. (패리티 전용 디스크를 두는 RAID 4는 이 병목 때문에 잘 안 써요.)

RAID 10은 "미러를 먼저 만들고, 그 미러들을 스트라이프"한 구조예요. 디스크 4개라면 (A, A') (B, B') 두 쌍이에요. A와 B가 동시에 죽어도 괜찮지만, A와 A'가 함께 죽으면 데이터를 잃어요. 그래서 "최소 1개, 운이 좋으면 쌍마다 1개"를 견딘다고 말해요.

## 3. 패리티의 원리: XOR 한 줄

### XOR의 성질

XOR(배타적 논리합, ⊕)은 두 비트가 **다르면 1, 같으면 0**이에요. 패리티에 쓰이는 성질은 두 가지예요.

- **자기 자신과 XOR하면 0**: A ⊕ A = 0
- **0과 XOR하면 그대로**: A ⊕ 0 = A

그래서 P = D1 ⊕ D2 ⊕ D3 라고 계산해 두면, D2를 잃었을 때 이렇게 되살려요.

```
P ⊕ D1 ⊕ D3
= (D1 ⊕ D2 ⊕ D3) ⊕ D1 ⊕ D3
= D2 ⊕ (D1 ⊕ D1) ⊕ (D3 ⊕ D3)
= D2 ⊕ 0 ⊕ 0
= D2
```

바이트로 해 보면 이래요.

| | 값 (2진수) |
|---|---|
| D1 | 1010 0101 |
| D2 | 0011 1100 |
| D3 | 1111 0000 |
| **P = D1 ⊕ D2 ⊕ D3** | **0110 1001** |
| D2를 잃음 → P ⊕ D1 ⊕ D3 | 0011 1100 ← D2 복원 |

디스크 전체에 대해 같은 위치의 바이트마다 이 계산을 하면, 죽은 디스크 하나를 통째로 다시 만들 수 있어요. 단, XOR 패리티 하나로는 **어느 위치가 빠졌는지 알고 있을 때** 하나만 복원할 수 있어요. 디스크가 응답하지 않으면 위치를 아니까 괜찮지만, 어느 디스크가 조용히 틀렸는지는 패리티만으로 알 수 없어요.

RAID 6의 두 번째 패리티(Q)는 단순 XOR이 아니라 **갈루아 체(Galois field) 위의 계산**(Reed–Solomon 계열)이에요. P와 Q가 서로 다른 방정식이라, 미지수(잃은 디스크) 두 개를 풀 수 있어요.

### 대가 1: 작은 쓰기 비용 (read-modify-write)

스트라이프 전체를 새로 쓰면 패리티를 바로 계산해서 함께 쓰면 돼요. 그런데 **조각 하나만 바꾸는 작은 쓰기**는 어떨까요? 패리티도 고쳐야 하니 이렇게 돼요.

```
1. 옛 데이터 D2 읽기
2. 옛 패리티 P 읽기
3. 새 패리티 P' = P ⊕ D2(옛) ⊕ D2(새)   ← 옛 값을 빼고 새 값을 더하는 셈
4. 새 데이터 D2 쓰기
5. 새 패리티 P' 쓰기
```

쓰기 한 번이 디스크 I/O 4번(읽기 2, 쓰기 2)이 돼요. RAID 6은 Q까지 고치니 6번이에요. 이걸 **쓰기 페널티**(write penalty)라고 해요. 작은 무작위 쓰기가 많은 VM 디스크가 패리티 RAID와 잘 안 맞는 이유예요.

### 대가 2: write hole

4번과 5번 사이에 전원이 나가면 어떻게 될까요? **데이터는 새것, 패리티는 옛것**인 스트라이프가 남아요. 평소에는 티가 안 나요. 그러다 나중에 다른 디스크가 죽어서 이 패리티로 복원하면 **틀린 데이터가 조용히** 만들어져요. 이게 **write hole**이에요.

막는 방법은 "데이터와 패리티를 원자적으로 쓰는 것처럼" 만드는 거예요.

| 방법 | 원리 |
|---|---|
| 하드웨어 RAID의 배터리/플래시 보호 캐시 (BBU) | 쓰기를 컨트롤러 캐시에 받고, 전원이 나가도 배터리나 플래시로 보존했다가 나중에 마저 써요 |
| 리눅스 md의 저널 / PPL | 스트라이프를 고치기 전에 기록을 먼저 남겨, 재시작 때 마무리해요 |
| ZFS RAIDZ | 덮어쓰지 않고 **항상 새 자리에 전체 스트라이프를 써요.** 반쯤 고친 스트라이프가 생기지 않아요(4장) |

## 4. 재구축: 가장 위험한 시간

디스크 하나가 죽은 RAID 5는 **degraded**(성능 저하) 상태로 계속 동작해요. 죽은 디스크의 데이터를 읽을 때마다 나머지 디스크를 모두 읽어 XOR로 계산해요. 새 디스크를 넣으면 **재구축**(rebuild)이 시작돼요.

- 남은 디스크의 **전체 용량을 처음부터 끝까지** 읽어서 새 디스크를 채워요. 전통 RAID는 어느 블록이 실제로 쓰였는지 모르니 빈 공간까지 다 읽어요.
- 요즘 HDD는 용량이 수 TB~수십 TB라, 재구축이 몇 시간에서 하루 이상 걸릴 수 있어요. 그동안 남은 디스크들은 평소보다 훨씬 혹사당해요.
- RAID 5는 이 시간 동안 **더는 여유가 없어요.** 두 번째 디스크가 죽거나, 남은 디스크에서 **섹터 읽기 오류** 하나만 나도 그 스트라이프는 복원할 수 없어요.
- 같은 시기에 산 같은 모델의 디스크는 비슷한 때에 고장 나는 경향도 있어요.

그래서 큰 HDD로 패리티 RAID를 꾸릴 때는 RAID 6(또는 RAIDZ2 이상)을 권하는 경우가 많아요. RAID 10은 재구축 때 **짝 디스크 하나만** 복사하면 되니 시간이 짧고 다른 디스크를 덜 괴롭혀요.

## 5. ZFS의 RAIDZ와 dRAID는 무엇이 다른가

ZFS는 파일시스템과 RAID를 한 몸으로 합쳤어요. 그래서 전통 RAID가 모르는 걸 알아요. **어느 블록이 쓰였는지, 그 블록의 체크섬이 무엇인지**예요. ([17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학)

| | 전통 RAID 5/6 | ZFS RAIDZ1/2/3 |
|---|---|---|
| 스트라이프 폭 | 고정 (디스크 수만큼) | **블록마다 가변.** 블록 하나가 자기만의 스트라이프 |
| 쓰기 방식 | 제자리 덮어쓰기 → read-modify-write | 항상 새 자리에 전체 스트라이프 → **write hole 없음** |
| 조용한 손상 | 모름 | 블록 체크섬이 틀리면 패리티로 조합을 바꿔 가며 **어느 디스크가 틀렸는지 찾아 고침** |
| 재구축 (ZFS는 resilver) | 디스크 전체 | **실제로 쓰인 블록만** |
| 패리티 개수 | 5는 1개, 6은 2개 | RAIDZ1/2/3 = 1/2/3개 |

가변 폭에는 대가도 있어요. 작은 블록에도 패리티가 붙고, 디스크 섹터 단위로 맞추느라 **패딩**이 생겨요. 본편 [17]에서 본 "RAIDZ2에서 8KiB 블록이 16K를 쓴다"가 이 얘기예요. 또 블록 하나를 읽으려면 그 블록이 걸친 디스크들을 함께 읽어야 해서, **RAIDZ vdev 하나의 무작위 IOPS는 대략 디스크 한 개 수준**이에요. VM 용도에 mirror를 권하는 이유예요.

**dRAID**(distributed RAID)는 RAIDZ의 변형이에요. 예비 디스크(spare)를 따로 놀려 두지 않고 **모든 디스크에 예비 공간을 조금씩 나눠** 둬요. 디스크가 죽으면 모든 디스크가 나눠서 복원하니 재구축이 빨라요. 디스크가 수십 개인 큰 풀을 위해 만든 방식이에요. 대신 스트라이프 폭이 고정이라 작은 블록의 공간 효율이 RAIDZ보다 나쁠 수 있어요.

## 6. 이레이저 코딩: k+m

RAID 5와 6을 일반화하면 **이레이저 코딩**(Erasure Coding, EC)이 돼요.

- 데이터를 **k개 조각**으로 나눠요.
- 그걸로 **m개의 코딩(패리티) 조각**을 계산해요. 보통 Reed–Solomon 계열 코드를 써요.
- k+m개 조각 중 **아무 k개만 있으면** 원본을 복원할 수 있어요. 즉 **아무 m개를 잃어도** 괜찮아요.

RAID 5는 k+1, RAID 6은 k+2인 셈이에요. 차이는 **조각을 어디에 두느냐**예요. RAID는 한 서버 안의 디스크들에, 분산 스토리지의 EC는 **서로 다른 서버(또는 랙)** 에 둬요. 그래서 디스크가 아니라 서버 하나가 통째로 죽어도 버텨요.

| | 3중 복제 | EC k=4, m=2 |
|---|---|---|
| 원시 용량 / 실제 데이터 | 3배 | (4+2)/4 = 1.5배 |
| 견디는 고장 | 2개 | 2개 |
| 조각을 둘 장애 영역 | 최소 3 | 최소 6 |
| 작은 쓰기 | 사본에 그대로 | 조각 계산이 필요 (read-modify-write와 비슷한 문제) |
| 조각 하나 복구 | 사본 하나 복사 | **k개 조각을 읽어** 다시 계산 → 네트워크와 디스크 부담이 큼 |

같은 내고장성에서 용량은 훨씬 적게 들지만, CPU·지연·복구 트래픽이 늘어요. 그래서 큰 순차 데이터(백업, 미디어, 아카이브)에 어울리고, 작은 무작위 쓰기가 많은 VM 디스크와는 궁합이 덜 좋아요. ([32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지)

## 7. 하드웨어 RAID 컨트롤러 vs HBA

RAID를 **누가** 하느냐도 갈림길이에요.

![하드웨어 RAID 컨트롤러와 HBA의 차이](assets/B07-raid-and-erasure-coding/raid-vs-hba.png)

| | 하드웨어 RAID 컨트롤러 | HBA (IT 모드) |
|---|---|---|
| OS에 보이는 것 | 컨트롤러가 만든 **논리 디스크** 하나 | **진짜 디스크 각각** |
| RAID 계산 | 컨트롤러 칩 | 없음. 소프트웨어(md, ZFS, Ceph)가 함 |
| 캐시 | 자체 쓰기 캐시 + 배터리/플래시 보호(BBU)가 흔함 | 보통 없음 |
| 디스크 정보 (SMART, 에러) | 컨트롤러 뒤에 가려지거나 별도 도구로만 보임 | OS가 직접 봄 |
| 장점 | OS와 무관, CPU 부담 없음, 보호 캐시로 동기 쓰기가 빠름 | 단순, 투명, 소프트웨어가 모든 걸 앎 |

**HBA**(Host Bus Adapter)는 디스크를 컴퓨터에 **그냥 연결만** 해 주는 카드예요. SAS RAID 카드 중에는 펌웨어를 바꿔(또는 설정으로) RAID 기능을 끄고 디스크를 그대로 넘기는 모드가 있는데, 이걸 흔히 **IT 모드**(Initiator Target 모드)라고 불러요. RAID 펌웨어 상태는 IR 모드라고 부르기도 해요.

ZFS와 Ceph가 HBA를 원하는 이유는 세 가지예요.

1. **어느 디스크가 틀렸는지 알아야 해요.** ZFS는 체크섬이 틀리면 "디스크 2번의 이 블록이 틀렸으니 다른 사본으로 고친다"를 해요. 컨트롤러가 디스크 여러 개를 하나로 합쳐 버리면, ZFS 눈에는 디스크가 하나뿐이라 고칠 사본이 없어요.
2. **에러와 장애를 정확히 봐야 해요.** Ceph OSD는 디스크 하나당 하나예요. 디스크가 느려지거나 에러를 내면 OSD가 알아채고 클러스터가 복구를 시작해요. 컨트롤러가 재시도하며 에러를 숨기면 판단이 늦어져요.
3. **쓰기가 정말 디스크에 닿았는지(flush) 믿을 수 있어야 해요.** 둘 다 "이 쓰기는 영구 저장됐다"는 보장 위에 일관성을 쌓아요. 컨트롤러 캐시가 이 약속을 어떻게 다루는지는 컨트롤러와 설정에 따라 달라서, 소프트웨어가 확신할 수 없어요.

거꾸로, LVM-thin처럼 **스스로 중복성을 갖지 않는** 스토리지는 아래에 하드웨어 RAID가 있는 게 자연스러워요. 본편 [17]의 결론 "데이터를 지키는 일을 누구에게 맡길 것인가"가 바로 이 갈림길이에요.

> 💡 일부 RAID 컨트롤러는 "JBOD"나 디스크별 RAID 0으로 디스크를 하나씩 보여 줄 수 있어요. 하지만 이 경우에도 컨트롤러 캐시나 펌웨어가 중간에 끼어 있을 수 있어서, 진짜 HBA/IT 모드와 똑같다고 보기는 어려워요. 컨트롤러 문서에서 "HBA 모드"나 "패스스루"가 무엇을 보장하는지 확인하세요.

## 가상화와의 연결

| 이 글의 개념 | 본편에서 쓰이는 곳 |
|---|---|
| mirror, RAIDZ1/2/3, dRAID | [17] ZFS의 vdev 종류. Proxmox 설치 화면에서 ZFS를 고르면 RAID0/1/10/RAIDZ-1/2/3 중에서 골라요 |
| 쓰기 페널티, RAIDZ IOPS | [17] VM 디스크에 mirror(RAID10)를 권하는 이유. 작은 무작위 쓰기가 많기 때문이에요 |
| RAIDZ 패딩 | [17] volblocksize와 RAIDZ의 공간 효율 |
| 조용한 손상과 체크섬 | [17] ZFS가 하드웨어 RAID 위에서 쓰지 말라고 하는 이유 |
| 이레이저 코딩 k+m | [32] Ceph EC 풀. `--erasure-coding k=2,m=1` 같은 값의 뜻, EC 풀이 VM 디스크와 덜 맞는 이유 |
| HBA / IT 모드 | [17], [32] ZFS와 Ceph 모두 디스크를 직접 보길 원해요 |
| 하드웨어 RAID + BBU | [17] 하드웨어 RAID 서버에서는 LVM-thin을 고르는 이유 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) XOR 패리티를 셸 산술로 확인 (아무 리눅스에서나)
D1=$((0xA5)); D2=$((0x3C)); D3=$((0xF0))
P=$(( D1 ^ D2 ^ D3 ))
printf 'P = 0x%02X\n' $P               # → P = 0x69
printf 'D2 복원 = 0x%02X\n' $(( P ^ D1 ^ D3 ))   # → D2 복원 = 0x3C

# 2) 디스크가 어떻게 보이나: 진짜 디스크 각각인가, 논리 디스크 하나인가
lsblk -o NAME,SIZE,TYPE,MODEL,TRAN
#   → MODEL에 실제 디스크 모델명이 보이면 직접 연결(HBA나 메인보드 SATA)이에요.
#     컨트롤러 이름이 붙은 큰 "디스크" 하나만 보이면 하드웨어 RAID 뒤에 있는 거예요.

# 3) 어떤 스토리지 컨트롤러가 꽂혀 있나
lspci | grep -i -E 'raid|sas|sata|nvme'
#   → "RAID bus controller"라고 나오면 RAID 기능이 있는 카드예요.
#     "Serial Attached SCSI controller"나 "SATA controller"는 보통 HBA 역할이에요.

# 4) 리눅스 소프트웨어 RAID(md)가 있다면 상태
cat /proc/mdstat
#   → "md0 : active raid1 sdb1[1] sda1[0]" 같은 줄과 [UU](둘 다 정상) / [U_](하나 빠짐)가 보여요.
#     재구축 중이면 recovery 진행률이 나와요.

# 5) ZFS 풀이 있다면 vdev 구성과 체크섬 오류
zpool status
#   → mirror-0, raidz2-0 같은 vdev 이름 아래에 디스크들이 보여요.
#     READ / WRITE / CKSUM 열에서 CKSUM이 0이 아니면 조용한 손상을 잡아 고친 기록이에요.

# 6) Ceph가 있다면 EC 프로필
ceph osd erasure-code-profile ls
ceph osd erasure-code-profile get <프로필 이름>
#   → k=..., m=..., crush-failure-domain=host 같은 줄이 보여요. 조각을 호스트 단위로 흩는다는 뜻이에요.
```

## 정리

- RAID는 **스트라이프(속도), 미러(복사), 패리티(계산으로 복원)** 의 조합이에요. 0은 중복 없음, 1은 복사, 5/6은 패리티 1/2개, 10은 미러의 스트라이프예요.
- 패리티의 원리는 **XOR**예요. P = D1 ⊕ D2 ⊕ D3 이면 잃은 하나를 나머지와 P로 되살려요. 대가는 작은 쓰기의 **read-modify-write**와 **write hole**이에요.
- 재구축은 남은 디스크를 끝까지 읽는 가장 위험한 시간이에요. ZFS RAIDZ는 가변 폭 스트라이프와 체크섬으로 write hole과 조용한 손상을 막고, 쓰인 블록만 resilver해요.
- **이레이저 코딩 k+m**은 RAID 5/6의 일반화예요. 조각을 서로 다른 서버에 흩어 서버 단위 고장을 견디고, 용량을 얻는 대신 CPU·지연·복구 트래픽을 내요.
- ZFS와 Ceph는 디스크를 **직접** 봐야 해서 RAID 컨트롤러 대신 **HBA/IT 모드**를 원해요.

## 더 읽을거리

- D. A. Patterson, G. Gibson, R. H. Katz, *A Case for Redundant Arrays of Inexpensive Disks (RAID)*, SIGMOD 1988
- H. P. Anvin, *The mathematics of RAID-6* (리눅스 커널의 RAID 6 P/Q 계산 설명)
- OpenZFS 문서: *RAIDZ*, *dRAID* (openzfs.github.io)
- Ceph 문서: *Erasure Code* (docs.ceph.com)
- Proxmox VE 관리자 가이드: *ZFS on Linux* (하드웨어 RAID 관련 주의)

## 관련 글

- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft


---

# 039. LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학

> 분류: 가상화 · 본편 17 · 원문(티스토리): https://nyam-dh.tistory.com/88

> **한 줄 요약**: 둘 다 "**쓸 때 할당하고, 장부로 블록을 공유하는**" 씬 프로비저닝이에요. LVM-thin은 **블록 매핑만 하는 얇은 계층**이라 가볍고 빠르지만 데이터를 지켜 주지는 않아요. ZFS는 **항상 새 자리에 쓰는(CoW) 트랜잭션 저장소**라서 체크섬, 압축, 복제까지 해 주지만, 그 대가로 메모리와 쓰기 증폭을 가져가요.

## 이 글에서 답할 질문

- 32GB 디스크를 만들었는데 왜 3GB만 차지할까요? 그 "장부"는 어디에 있을까요?
- 씬 풀이 꽉 차면 정확히 무슨 일이 일어날까요?
- ZFS는 왜 메모리를 그렇게 많이 쓰고, ZIL과 SLOG는 무엇을 빠르게 해 줄까요?
- 게스트가 4KiB를 썼는데 디스크에는 왜 더 많이 쓰일까요?

## 💡 비유로 먼저 잡기

두 가지 **장부 쓰는 방식**을 비교해 볼게요.

- **LVM-thin**은 **연필 장부**예요. "3번 칸의 내용은 창고 812번 선반에 있음"이라는 **위치표**만 관리해요. 같은 칸을 고칠 때는 그 선반의 물건을 그대로 바꿔요(공유 중이 아닐 때). 장부가 단순해서 빨라요. 대신 선반의 물건이 몰래 상해도 장부는 몰라요.
- **ZFS**는 **볼펜 회계 장부**예요. 절대 지우지 않아요. 고칠 일이 있으면 **새 줄에 새로 쓰고**, 요약 페이지를 새로 만들고, 맨 앞의 "현재 페이지는 여기" 표시를 마지막에 한 번에 옮겨요. 각 줄 옆에는 **검산 값(체크섬)**이 있어요. 느리고 종이를 많이 쓰지만, 중간에 정전돼도 장부가 깨지지 않고 위조도 들통나요.

비유가 깨지는 지점: LVM-thin도 **스냅샷이 공유 중인** 블록은 덮어쓰지 않고 새 자리에 써요. "항상 새 자리"냐, "공유 중일 때만 새 자리"냐가 진짜 차이예요.

## 출발점: 씬 프로비저닝은 "주소 번역"이다

[16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID에서 본 것처럼, 스냅샷을 지원하는 스토리지는 대개 씬 프로비저닝도 지원해요. 둘 다 같은 능력에서 나오기 때문이에요. (예외는 PVE 9의 volume chain 스냅샷이에요. LVM thick은 이 방식으로 스냅샷을 찍어도 볼륨은 여전히 thick이에요.)

전통적인 **두꺼운(thick) 할당**은 단순해요. 32GB 볼륨을 만들면 디스크의 연속된(또는 몇 조각의) 32GB를 **미리 떼어 줘요**. 볼륨의 N번째 블록은 항상 디스크의 정해진 위치예요. 계산으로 바로 찾을 수 있으니 장부가 필요 없어요.

**씬 할당**은 이걸 뒤집어요.

1. 볼륨을 만들 때는 **아무것도 떼어 주지 않아요.** "이 볼륨은 32GB라고 말해 둔다"뿐이에요.
2. 게스트가 볼륨의 N번째 블록에 **처음 쓸 때**, 풀(pool)의 빈 블록 하나를 골라 주고 **"볼륨 X의 N번 → 풀의 M번"을 장부에 적어요.**
3. 읽을 때는 장부를 봐요. 적힌 게 없으면 **0을 돌려줘요.**

결국 씬 프로비저닝의 본질은 **가상 블록 주소 → 물리 블록 주소 번역 테이블**이에요. 그리고 이 테이블이 있으면 공짜로 따라오는 게 있어요. **두 볼륨이 같은 물리 블록을 가리키게** 할 수 있어요. 그게 스냅샷과 클론이에요.

| 장부 기능 | 씬 프로비저닝 | 스냅샷/클론 |
|---|---|---|
| 처음 쓸 때 할당 | ✓ (공간 절약) | |
| 여러 볼륨이 한 블록을 가리킴 | | ✓ (복사 없이 공유) |
| 공유 블록에 쓸 때 새 블록 할당 | | ✓ (CoW) |
| 블록별 참조 횟수 | 해제 판단 | 해제 판단 |

LVM-thin과 ZFS는 **이 장부를 어떻게 설계했느냐**가 달라요.

## LVM-thin: 블록 매핑만 하는 얇은 계층

### 구조

LVM-thin의 실체는 리눅스 커널의 **device-mapper `thin-pool` 타깃**이에요. LVM은 이걸 편하게 다루게 해 주는 도구이고요.

![LVM-thin 풀의 구조와 스냅샷의 블록 공유](assets/17-lvm-thin-vs-zfs/lvmthin-mapping.png)

thin pool은 두 개의 숨은 LV로 이루어져요.

| 구성 | 내용 |
|---|---|
| **data** LV (`data_tdata`) | 실제 데이터 블록이 들어가는 큰 공간 |
| **metadata** LV (`data_tmeta`) | 장부. **B-트리**로 "thin 볼륨 ID + 가상 블록 → 데이터 블록" 매핑과, 데이터 블록별 **참조 횟수**를 저장 |

그 위의 각 VM 디스크(`vm-100-disk-0`)는 **thin LV**예요. 자기 공간이 없는 "가상 볼륨"이고, 모든 읽기/쓰기가 풀의 장부를 거쳐요.

할당 단위는 **청크(chunk)**, 커널 용어로 data block이에요. 커널 문서에 따르면 64KiB에서 1GiB 사이, 64KiB의 배수이고, **풀을 만든 뒤에는 바꿀 수 없어요.** 커널 문서는 씬 프로비저닝 위주라면 512KiB 정도, 스냅샷을 많이 쓴다면 64KiB 같은 작은 값을 권해요. 이 숫자가 아래의 쓰기 증폭을 좌우해요.

### 쓰기 경로

게스트가 4KiB를 쓰면 dm-thin은 이렇게 판단해요.

1. **장부에 매핑이 없다** (처음 쓰는 곳) → 빈 청크를 할당하고 매핑을 적어요. 청크 크기보다 작은 쓰기라면, 청크의 나머지는 **0으로 채워요**(zeroing). 안 그러면 예전에 다른 VM이 쓰던 데이터가 새어 나오니까요. Proxmox 문서의 "새 볼륨은 자동으로 0으로 초기화된다"는 말이 이거예요.
2. **매핑이 있고, 참조 횟수가 1** (나만 쓰는 청크) → 그 자리에 **그대로 덮어써요.** 장부는 안 바뀌어요.
3. **매핑이 있고, 참조 횟수가 2 이상** (스냅샷과 공유 중) → 새 청크를 할당하고, 원래 청크 내용을 **복사**한 뒤 4KiB를 반영하고, 내 매핑만 새 청크로 바꿔요. 이게 **copy-on-write**예요.

스냅샷을 찍는 건 장부에서 **매핑을 통째로 공유하는 새 thin 볼륨을 하나 만드는 것**이에요. 데이터 복사는 없고, 메타데이터 연산뿐이라 즉시 끝나요. 커널 문서가 강조하는 점은, 옛 LVM 스냅샷이 스냅샷마다 조회 테이블을 줄줄이 이어 붙여서 **깊이에 비례해 느려졌던** 것과 달리, thin은 **하나의 자료 구조**로 모든 스냅샷을 관리해서 깊이가 깊어져도 느려지지 않는다는 거예요. (그래서 Proxmox는 일반 LVM에서는 네이티브 스냅샷을 쓰지 않아요.)

### 메타데이터 커밋과 전원 장애

커널 문서에 따르면 dm-thin은 메타데이터를 **FLUSH나 FUA 요청이 올 때마다**(FLUSH는 "지금까지 쓴 것을 전부 영구 저장해", FUA(Force Unit Access)는 "이 쓰기 하나만은 캐시를 거치지 말고 영구 저장한 뒤 완료해"라는 요청이에요), 그런 요청이 없으면 **1초마다** 디스크에 커밋해요. 즉 thin 볼륨은 **휘발성 쓰기 캐시가 있는 디스크**처럼 동작해요. 게스트가 flush를 보내지 않은 최근 쓰기는 정전 때 잃을 수 있지만, 메타데이터 자체는 항상 일관된 상태를 유지하도록 설계돼 있어요. 게스트 OS는 원래 디스크 캐시를 가정하고 flush를 보내니까 문제없어요. ([18] 디스크 I/O 경로의 cache 모드 이야기와 이어져요.)

### 풀이 꽉 차면

과할당한 thin pool이 실제로 꽉 차는 순간이 가장 위험해요. 두 경우가 달라요.

| 무엇이 찼나 | 커널 동작 (문서 기준) | 결과 |
|---|---|---|
| **데이터** 공간 | 기본은 I/O를 **큐에 쌓고 기다림**. `no_space_timeout`(기본 60초)이 지나면 에러. 설정에 따라 즉시 에러 | 게스트가 멈췄다가 I/O 에러. 새 블록이 필요한 쓰기만 실패 |
| **메타데이터** 공간 | 풀 전체가 I/O 에러를 내고 **복구(repair) 필요** 상태가 됨 | 풀을 내리고 `thin_check`/`thin_repair` 같은 도구로 복구해야 함 |

메타데이터 고갈이 훨씬 나빠요. 그래서 `lvs`에서는 `Data%`와 함께 **`Meta%`를 꼭** 봐야 해요. LVM은 `dmeventd`(device-mapper 장치의 이벤트를 지켜보는 LVM 데몬)가 풀을 감시하다가 사용률이 임계치를 넘으면 자동으로 늘리는 기능(`lvm.conf`의 `thin_pool_autoextend_threshold`)도 있지만, VG에 남은 공간이 있어야 의미가 있어요. Proxmox 기본 설치는 VG 대부분을 thin pool에 줘 버리니까, 결국 **사용률 감시**가 현실적인 방어예요.

### discard: 공간 돌려받기

게스트가 파일을 지워도 thin pool은 모르는 상태로 청크를 계속 쥐고 있어요. [14] Guest Agent, ballooning, KSM의 메모리 이야기와 똑같은 "의미의 간극"이에요. 해결책도 비슷해요. 게스트가 **TRIM/discard**로 "이 범위는 이제 안 써"라고 알리면, dm-thin이 그 범위에 해당하는 **청크 전체**의 매핑을 지우고 참조 횟수를 줄여요. 0이 되면 풀에 반환돼요.

Proxmox VM 디스크 옵션 `discard=on`이 이 통로를 열어요. 단, 청크보다 작은 조각을 discard하면 그 청크는 반환되지 않아요. 청크가 클수록 돌려받기 어려워요.

### LVM-thin이 하지 않는 것

| 하지 않는 것 | 의미 |
|---|---|
| 데이터 체크섬 | 디스크가 몰래 비트를 뒤집어도(silent corruption) 모름 |
| 중복성(RAID) | 아래에 하드웨어 RAID나 md RAID를 따로 둬야 함 |
| 압축 | 없음 |
| 원격 복제 | 없음 (Proxmox 스토리지 복제는 ZFS 전용) |
| 공유 | thin pool은 **한 노드에서만** 쓸 수 있음 |

이게 결점이라기보다 **설계 철학**이에요. LVM-thin은 "주소 번역과 공유"라는 한 가지 일만 해요. 나머지는 다른 계층에 맡겨요. 그래서 CPU와 메모리를 거의 안 쓰고, 경로가 짧아요.

## ZFS: 항상 새 자리에 쓰는 트랜잭션 저장소

ZFS는 볼륨 관리자, RAID, 파일시스템을 **하나로 합친** 시스템이에요. Sun Microsystems가 2000년대 중반 Solaris용으로 만들었고, 지금 리눅스에서 쓰는 건 그 후속인 **OpenZFS**예요.

### 구조: pool, vdev, dataset, zvol

| 계층 | 의미 |
|---|---|
| **vdev** | 디스크 묶음 하나. 단일 디스크, mirror, RAIDZ1/2/3, dRAID(예비 디스크 공간까지 모든 디스크에 흩어 두어 재구축을 빠르게 하는 RAIDZ 변형). 만들 때 **ashift**(이 vdev가 쓰는 최소 섹터 크기를 2의 지수로 적은 값. 12면 2¹²=4KiB)가 정해지고 바꿀 수 없어요 |
| **pool** (zpool) | vdev 여러 개. 데이터는 vdev들에 **스트라이프**로 나눠 써요 |
| **dataset** | 풀 안의 파일시스템. 컨테이너 디스크(`subvol-...`)가 이것 |
| **zvol** | 풀 안의 **블록 장치**. VM 디스크(`vm-100-disk-0`)가 이것. `/dev/zvol/<pool>/...`로 보여요 |

Proxmox 기본 설치에서 VM 디스크는 `rpool/data/vm-100-disk-0` 같은 zvol이에요.

### 원리 1: 절대 덮어쓰지 않는다 (CoW)

![ZFS의 copy-on-write: 새 블록을 쓰고 위로 포인터를 갱신한다](assets/17-lvm-thin-vs-zfs/zfs-cow-tree.png)

ZFS의 모든 데이터와 메타데이터는 **블록 포인터의 트리**예요. 맨 위에 **uberblock**이 있고, 그 아래로 메타데이터 블록, 맨 아래에 데이터 블록이 있어요. 블록을 하나 바꾸면 이렇게 돼요.

1. 바뀐 데이터 블록을 **빈 자리에 새로** 써요. 원래 블록은 그대로 둬요.
2. 그 블록을 가리키던 부모 블록도 포인터가 바뀌었으니 **새로** 써요.
3. 이게 트리 위로 계속 올라가서, 마지막에 **uberblock을 새로 써요.**
4. uberblock이 바뀌는 순간, 새 트리 전체가 "현재 상태"가 돼요.

uberblock 하나를 바꾸는 건 원자적(atomic)이에요. 그래서 중간에 전원이 나가면 **옛 트리 전체**가 남거나 **새 트리 전체**가 남아요. 반쯤 쓰인 상태가 없어요. 전통 파일시스템처럼 부팅 때 `fsck`로 구조를 검사할 필요가 없는 이유예요.

여기서 **스냅샷**이 공짜로 나와요. 스냅샷은 "**그 시점 데이터셋의 뿌리를 버리지 말고 보관하라**"는 표시예요. 정확히는 uberblock이 아니라, 그 데이터셋(또는 zvol)의 **루트 블록 포인터(objset)**를 기록해 둬요. 옛 블록이 해제되지 않을 뿐, 아무것도 복사하지 않아요. 클론은 그 스냅샷을 출발점으로 하는 **쓰기 가능한 새 트리**예요.

LVM-thin과 비교하면 차이가 분명해요. LVM-thin은 **공유 중일 때만** 새 자리에 쓰고, ZFS는 **항상** 새 자리에 써요. 항상 새로 쓰니까 스냅샷이 있든 없든 쓰기 경로가 똑같아요.

### 원리 2: 부모가 자식의 체크섬을 들고 있다

각 블록 포인터에는 가리키는 블록의 **체크섬**이 함께 들어 있어요. 부모가 자식을 검증하는 구조(머클 트리, Merkle tree)라서, 블록을 읽을 때마다 부모가 가진 체크섬과 비교해요.

- 디스크가 에러 없이 **엉뚱한 데이터**를 돌려줘도(펌웨어 버그, 비트 반전, 잘못된 위치 쓰기) 잡아내요.
- mirror나 RAIDZ라면 **다른 사본으로 고치고**, 깨진 사본도 다시 써 줘요(self-healing).
- `zpool scrub`은 모든 블록을 읽어서 이걸 미리 해요.

LVM-thin 아래의 하드웨어 RAID는 디스크가 "에러"라고 말해야만 다른 디스크를 써요. 디스크가 **조용히 틀리면** 모르고 그 데이터를 돌려줘요. 이게 ZFS가 하드웨어 RAID 위에서 쓰지 말라고 하는 이유이기도 해요. ZFS가 **각 디스크를 직접** 봐야 어느 디스크가 틀렸는지 알 수 있어요. Proxmox 문서도 자체 캐시를 가진 하드웨어 RAID 컨트롤러 위의 ZFS를 지원하지 않는다고 해요.

### 원리 3: 쓰기는 모아서 한 번에 (TXG)

항상 새 자리에 쓰고 트리를 위로 갱신한다면, 4KiB 쓰기마다 uberblock까지 새로 쓰는 걸까요? 아니에요. ZFS는 쓰기를 **트랜잭션 그룹(TXG)**으로 모아요.

1. 비동기 쓰기는 일단 **메모리의 더러운(dirty) 데이터**로 쌓여요. 게스트에게는 바로 "완료"라고 답해요.
2. 몇 초마다(OpenZFS 매뉴얼의 `zfs_txg_timeout` 기본 5초), 또는 더러운 데이터가 한도를 넘으면 TXG를 **한꺼번에** 디스크에 써요.
3. 그 사이 같은 블록이 여러 번 바뀌어도 디스크에는 마지막 것만 가요. 메타데이터 트리 갱신도 TXG당 한 번이라 비용이 나눠져요.

### 원리 4: 동기 쓰기는 ZIL이 받아 준다

그럼 데이터베이스가 `fsync`를 부르면요? "디스크에 확실히 남았다"고 답해야 하는데, 다음 TXG까지 몇 초를 기다릴 수는 없어요. 여기서 **ZIL(ZFS Intent Log)**이 나와요.

![ZFS 쓰기 경로: 비동기는 TXG로, 동기는 ZIL을 먼저 거친다](assets/17-lvm-thin-vs-zfs/zfs-write-path.png)

- 동기 쓰기는 **ZIL에 "이런 쓰기가 있었다"는 기록을 먼저** 남기고 바로 완료를 답해요. ZIL은 순차적으로 덧붙이는 로그라 빨라요.
- 그 데이터는 **동시에 메모리에도** 있어서, 다음 TXG 때 원래 자리에 정식으로 써져요.
- ZIL은 평소에 **읽히지 않아요.** 정전으로 TXG가 못 써진 경우에만, 다음 부팅 때 ZIL을 **재생(replay)**해서 잃어버린 동기 쓰기를 복구해요.

ZIL은 기본적으로 **풀 안에** 있어요. 그래서 동기 쓰기가 많으면 풀 디스크가 ZIL 쓰기와 TXG 쓰기를 둘 다 감당해요. **SLOG(Separate intent LOG)**는 ZIL을 **별도의 빠른 장치**로 빼는 거예요.

| 오해 | 사실 |
|---|---|
| SLOG는 쓰기 캐시다 | 아니에요. **동기 쓰기의 응답 시간**만 줄여요. 비동기 쓰기는 SLOG를 거치지 않아요 |
| 크면 좋다 | 몇 초 분량의 동기 쓰기만 담으면 돼요. Proxmox 문서도 설치 메모리의 절반 이상은 의미 없다고 해요 |
| 아무 SSD나 된다 | 응답이 빠르려면 **전원 손실 보호(PLP)**가 있는 SSD여야 해요. PLP가 없는 SSD는 flush를 진짜로 끝내야 해서 느려요 |
| SLOG가 죽으면 풀이 죽는다 | 아니에요. 문서에 따르면 로그 장치가 모두 고장 나면 풀이 다시 ZIL을 직접 써요. 다만 고장과 정전이 겹치면 마지막 몇 초의 동기 쓰기를 잃을 수 있어서 미러로 두기도 해요 |

### 원리 5: ARC, 메모리를 먹는 이유

ZFS는 리눅스의 페이지 캐시를 쓰지 않고 자기 캐시 **ARC(Adaptive Replacement Cache)**를 써요. "최근에 쓴 것(MRU)"과 "자주 쓴 것(MFU)" 두 목록의 크기를 워크로드에 맞춰 **스스로 조절**하는 게 이름의 유래예요. 블록은 처음 읽히면 MRU에 들어가고, **두 번 이상** 읽혀야 MFU로 올라가요. 백업처럼 모든 블록을 한 번씩만 훑는 읽기는 MRU만 채우고 지나가니, MFU에 있는 자주 쓰는 데이터는 밀려나지 않아요. 단순한 LRU 캐시였다면 백업 한 번에 캐시가 통째로 갈아엎였을 거예요.

CoW 구조에서 ARC는 사치가 아니라 **필수**예요. 블록을 찾으려면 메타데이터 트리를 타고 내려가야 하고, 일부만 고치는 쓰기는 원래 블록을 먼저 읽어야 하니까(아래 쓰기 증폭) 이 읽기들이 메모리에서 끝나야 빨라요.

| ARC 관련 사실 (Proxmox 관리자 가이드 기준) | |
|---|---|
| 기본 한도 | Proxmox VE 8.1 이후 새로 설치하면 **호스트 메모리의 10%, 최대 16GiB**. 설치 때 `/etc/modprobe.d/zfs.conf`에 기록 |
| 그 이전 설치 | ZFS 자체 기본값. 예전에는 메모리의 50%였어요. Proxmox 문서는 "ZFS 2.3부터 62.5%"라고 적지만, OpenZFS 2.3 소스의 리눅스 기본값은 `MAX(RAM의 5/8, RAM − 1GiB)`라서 메모리가 몇 GiB만 넘어도 사실상 **RAM − 1GiB**예요. 그래서 위의 설치기 상한(10%)이 없는 호스트라면 한도를 직접 정하는 게 더 중요해졌어요 |
| 권장 크기 | 대략 **2GiB + 스토리지 1TiB당 1GiB** |
| 바꾸는 법 | `zfs_arc_max` 모듈 파라미터. 루트가 ZFS면 `update-initramfs -u -k all` 필요 |

가상화 호스트에서는 **ARC와 VM이 같은 RAM을 두고 경쟁**해요. ARC는 메모리 압박이 오면 줄어들지만, 그 반응이 VM의 갑작스러운 요구보다 늦을 수 있어요. ballooning 목표치나 KSM 판단([14] Guest Agent, ballooning, KSM)도 ARC가 차지한 메모리를 "사용 중"으로 봐요. 그래서 ZFS 호스트에서는 ARC 한도를 명시적으로 정해 두는 게 좋아요.

L2ARC는 ARC의 **2단계 읽기 캐시**를 SSD에 두는 거예요. 다만 L2ARC에 있는 블록의 목록을 ARC(RAM)에 들고 있어야 해서, RAM이 부족한 상태에서 L2ARC를 붙이면 오히려 ARC가 줄어들 수 있어요.

## 쓰기 증폭: 4KiB가 왜 더 크게 쓰이나

게스트가 쓴 양보다 디스크에 실제로 쓰이는 양이 많아지는 걸 **쓰기 증폭(write amplification)**이라고 해요. 두 스토리지 모두 원인이 있지만 종류가 달라요.

### ZFS의 증폭

| 원인 | 설명 |
|---|---|
| **volblocksize 단위 읽기-수정-쓰기** | zvol은 고정 블록 크기(`volblocksize`)로 데이터를 관리해요. OpenZFS 매뉴얼 기준 현재 기본값은 **16KiB**예요(옛 버전은 8KiB). 게스트가 4KiB만 써도 ZFS는 16KiB 블록 전체를 **새 자리에 새로** 써야 해요. 원래 블록이 ARC에 없으면 먼저 **읽어 와야** 해요 |
| **메타데이터 트리 갱신** | 블록이 새 자리로 가면 부모 포인터들도 새로 써요. TXG로 모아서 줄이지만 0은 아니에요 |
| **ZIL 이중 쓰기** | 작은 동기 쓰기는 ZIL에 한 번, TXG 때 원래 자리에 또 한 번 써요. SLOG가 없으면 둘 다 풀 디스크에 가요 |
| **RAIDZ 패리티와 패딩** | RAIDZ는 블록마다 패리티를 붙여요. Proxmox 문서의 예: ashift=12(4KiB 섹터)인 RAIDZ2에서 8KiB 블록은 `8K + 4K + 4K = 16K`를 써요. 블록이 작을수록 패리티 비율이 커져요 |

`volblocksize`는 **zvol을 만들 때 정해지고 바꿀 수 없어요.** Proxmox에서는 `zfspool` 스토리지의 `blocksize` 속성이 새로 만드는 디스크의 기본값이에요. 키우면 RAIDZ 패리티 효율과 압축률이 좋아지지만, 작은 무작위 쓰기의 읽기-수정-쓰기 비용이 커져요. Proxmox 문서의 표현대로, 블록 크기를 바꾸면 **쓰기 증폭 문제가 ZFS 층에서 게스트 층으로 옮겨 갈 뿐**일 수 있어요. 그래서 문서는 VM 용도로 **mirror(RAID1/10)** vdev를 권해요. VM 워크로드에서는 대역폭보다 **IOPS**가 중요한데, RAIDZ vdev는 IOPS 기준으로 디스크 한 개처럼 동작하거든요.

### LVM-thin의 증폭

| 원인 | 설명 |
|---|---|
| **새 청크 zeroing** | 처음 쓰는 청크는 쓰지 않은 부분을 0으로 채워요. 청크가 크면 4KiB 쓰기가 청크 크기만큼의 쓰기가 될 수 있어요 |
| **스냅샷 후 CoW** | 공유 중인 청크에 처음 쓰면 **청크 전체를 복사**해요. 64KiB 청크라면 4KiB 쓰기가 64KiB 읽기 + 64KiB 쓰기가 돼요 |
| **메타데이터 갱신** | 새 할당 때만. 이미 할당된 내 청크를 덮어쓸 때는 0이에요 |

핵심 차이는 **증폭이 언제 생기느냐**예요. LVM-thin은 **처음 쓸 때와 스냅샷 직후에만** 증폭되고, 할당이 끝난 블록을 덮어쓰는 평상시에는 거의 원래 크기대로 써요. ZFS는 CoW라서 **모든 쓰기**가 새 블록 할당이고, 대신 그 비용으로 체크섬과 원자성을 얻어요.

> 💡 SSD 수명 이야기가 나오는 이유도 이거예요. 동기 쓰기가 많은 워크로드를 ZFS 위에서 돌리면 ZIL과 TXG의 이중 쓰기, 블록 단위 재작성이 겹쳐요. PLP가 있는 엔터프라이즈 SSD를 권하는 데는 수명과 동기 쓰기 응답 시간이라는 두 가지 이유가 있어요.

## 씬/씩 선택: ZFS의 `sparse`

ZFS zvol은 기본적으로 **refreservation**을 잡아요. 볼륨 크기(+ 예상 패리티)만큼을 풀에서 **예약**해 두는 거예요. 블록 할당은 쓸 때 하지만, 다른 dataset이 그 공간을 가져가지 못하게 해서 **씩 프로비저닝처럼 공간을 보장**해요.

Proxmox `zfspool` 스토리지의 `sparse` 속성을 켜면 이 예약을 하지 않아요(refreservation이 0). 진짜 씬 프로비저닝이 되고, 과할당이 가능해지고, 그만큼 **풀이 꽉 찰 위험**을 떠안아요. Proxmox 설치 프로그램이 만드는 `local-zfs`에는 `sparse`가 켜져 있어요.

LVM-thin은 이런 예약 개념이 없어서 **항상 씬**이에요.

## 한눈에 비교

| | LVM-thin | ZFS |
|---|---|---|
| 정체 | device-mapper thin-pool (블록 매핑 계층) | 볼륨 관리 + RAID + 파일시스템 통합 |
| 쓰기 방식 | **공유 중일 때만** CoW, 아니면 제자리 덮어쓰기 | **항상** CoW |
| 할당 단위 | 청크 (64KiB~1GiB, 풀 생성 시 고정) | 블록 (zvol은 volblocksize, 생성 시 고정) |
| 데이터 체크섬 | ✗ | ✓ (머클 트리, self-healing, scrub) |
| 중복성 | 아래에 별도 RAID 필요 | 내장 (mirror, RAIDZ, dRAID) |
| 압축 | ✗ | ✓ |
| 스냅샷 | 즉시, 깊이에 따른 저하 없음 | 즉시, CoW라 공짜 |
| 원격 복제 | ✗ | `zfs send/recv` → Proxmox **스토리지 복제** |
| 메모리 | 거의 안 씀 | ARC (기본 10%, 최대 16GiB) + 권장 최소 8GB 시스템 |
| CPU | 거의 안 씀 | 체크섬, 압축 |
| 꽉 찼을 때 | 데이터 고갈: 큐 후 에러 / **메타데이터 고갈: 풀 복구 필요** | CoW라 삭제에도 공간이 필요. 꽉 차기 전에 여유를 둬야 함 |
| 하드웨어 RAID 위 | 괜찮음 (오히려 그게 전제) | **지원 안 함** (HBA/IT 모드 권장. RAID 기능 없이 디스크를 OS에 그대로 보여 주는 컨트롤러, 또는 RAID 카드를 그렇게 동작시키는 펌웨어 모드) |

## 선택 기준

| 상황 | 추천 | 이유 |
|---|---|---|
| 하드웨어 RAID 컨트롤러(BBU 캐시)가 있는 서버 | **LVM-thin** | ZFS는 RAID 위에서 쓰면 안 돼요. RAID가 중복성을 맡고, LVM-thin은 가볍게 매핑만 |
| 메모리가 작은 홈랩 (8GB 이하) | **LVM-thin** | ARC에 줄 메모리가 없어요 |
| 디스크 여러 개를 HBA로 직접 연결 | **ZFS (mirror)** | 체크섬과 self-healing을 제대로 쓸 수 있어요 |
| 노드 2~3대, 공유 스토리지 없이 빠른 장애 복구 | **ZFS** | Proxmox 스토리지 복제가 ZFS 전용이에요. 주기적으로 다른 노드에 증분 복제 |
| 데이터 무결성이 최우선 | **ZFS** | 조용한 데이터 손상을 잡는 건 체크섬뿐이에요 |
| 동기 쓰기가 많은 DB를 소비자 SSD에서 | **LVM-thin**, 또는 ZFS + PLP SSD로 SLOG | ZFS의 ZIL 이중 쓰기와 flush 비용이 그대로 드러나요 |
| 압축이 잘 되는 데이터(로그, 텍스트) | **ZFS** | lz4 같은 가벼운 압축으로 공간과 I/O를 함께 줄여요 |

한 문장으로 줄이면 이래요. **"데이터를 지키는 일을 누구에게 맡길 것인가?"** 하드웨어 RAID나 다른 계층에 맡기겠다면 LVM-thin, 스토리지 스스로 지키게 하겠다면 ZFS예요.

## Proxmox에서는

| 항목 | LVM-thin | ZFS |
|---|---|---|
| 설치 시 | 루트 파일시스템을 ext4/xfs로 고르면 `pve` VG 안에 `data` thin pool이 생기고 `local-lvm`으로 등록 | ZFS를 고르면 `rpool`이 생기고, `rpool/data`가 `local-zfs`로 등록 (`sparse` 켜짐) |
| storage.cfg 타입 | `lvmthin` (`vgname`, `thinpool`) | `zfspool` (`pool`, `sparse`, `blocksize`) |
| VM 디스크 | thin LV `vm-<VMID>-disk-N` | zvol `vm-<VMID>-disk-N` |
| 스냅샷 | thin 스냅샷 LV | ZFS 스냅샷 (`@<스냅샷 이름>`) |
| 템플릿/링크드 클론 | thin 스냅샷 ([15] cloud-init 템플릿과 클론) | `@__base__` 스냅샷의 `zfs clone` |
| 노드 간 복제 | 없음 | Datacenter → Replication |
| 공간 회수 | VM 디스크 `discard=on` + 게스트 TRIM | 같음 |

스냅샷을 되돌리는 동작에도 차이가 있어요. ZFS는 **가장 최근 스냅샷으로만** 바로 롤백할 수 있어서(더 오래된 것으로 가려면 그 사이 스냅샷을 지워야 해요), Proxmox도 ZFS에서는 최신 스냅샷이 아니면 롤백을 막아요. 자세한 동작은 [19] 스냅샷의 실제 동작에서 다뤄요.

## 직접 확인해 보기

**1) LVM-thin 풀의 장부 사용률**

```bash
lvs -a -o lv_name,lv_size,data_percent,metadata_percent,chunk_size,pool_lv,origin pve
```

| 볼 곳 | 의미 |
|---|---|
| `data` 줄의 `Data%` | 풀의 실제 데이터 사용률. 과할당이라면 이 숫자가 생명줄이에요 |
| `data` 줄의 `Meta%` | 장부(메타데이터) 사용률. **이게 차면 풀 전체가 멈춰요** |
| `[data_tdata]`, `[data_tmeta]` | 숨은 데이터/메타데이터 LV (`-a`로 보여요) |
| `Chunk` | 할당 단위. CoW와 discard의 단위예요 |
| `vm-...` 줄의 `Data%` | 그 디스크가 가상 크기 중 얼마나 실제로 할당받았나 |
| `Origin` | 스냅샷이나 링크드 클론이 공유하는 원본 |

게스트 안에서 큰 파일을 지우고 `fstrim -av`를 실행한 뒤(VM 디스크에 `discard=on`이 켜져 있어야 해요) 다시 보면, 그 VM 디스크와 풀의 `Data%`가 줄어드는 걸 볼 수 있어요.

**2) ZFS 풀과 zvol**

```bash
zpool status rpool
#   → vdev 구성(mirror-0 등)과 각 디스크의 READ/WRITE/CKSUM 에러 수.
#     CKSUM이 0이 아니면 체크섬이 조용한 손상을 잡아낸 거예요.

zfs get volsize,volblocksize,refreservation,used,compressratio rpool/data/vm-100-disk-0
#   → volblocksize로 블록 크기를, refreservation이 0인지(sparse)를,
#     used와 volsize를 비교해 실제 차지 공간을 봐요.
```

**3) ARC가 얼마나 차지하나**

```bash
arc_summary | head -40
#   → ARC의 현재 크기, 목표 크기, 최대 크기(zfs_arc_max), 히트율이 나와요.
cat /sys/module/zfs/parameters/zfs_arc_max
#   → 바이트 단위 한도. 0이면 ZFS 기본값을 따른다는 뜻이에요.
```

`arcstat 1`을 띄워 두고 VM에서 큰 파일을 읽어 보면, 처음에는 miss가 많다가 두 번째 읽기에서 hit로 바뀌는 걸 볼 수 있어요.

**4) 동기 쓰기와 ZIL 체감하기 (실험용 VM에서)**

게스트 안에서 같은 양을 두 번 써 보세요. `/dev/zero`를 그대로 쓰면 안 돼요. ZFS 압축이 켜져 있으면(Proxmox 기본) 0으로만 채운 블록은 디스크에 쓰지 않고 빈 구멍(hole)으로 처리해서 결과가 왜곡돼요. 무작위 데이터를 미리 만들어 두고 그걸 써요.

```bash
head -c 80M /dev/urandom > /root/rand.bin                                       # 압축 안 되는 원본 (약 80MiB)
dd if=/root/rand.bin of=/root/test bs=4k count=20000 oflag=dsync   # 매 쓰기마다 동기
dd if=/root/rand.bin of=/root/test bs=4k count=20000               # 비동기
```

`fio`가 있다면 `fio --name=sync --rw=randwrite --bs=4k --size=256M --fsync=1`처럼 쓰는 편이 더 정확해요(fio는 기본으로 무작위 데이터를 써요).

첫 번째가 훨씬 느려요. 매번 ZIL(또는 thin pool의 flush)까지 내려가야 하기 때문이에요. 같은 실험을 LVM-thin VM과 ZFS VM에서 비교하면, 동기 쓰기에서 두 스토리지의 차이가 가장 크게 드러나요. 호스트에서 `zpool iostat -v rpool 1`을 함께 띄우면 쓰기가 어느 vdev(또는 log 장치)로 가는지 보여요.

## 정리

- 씬 프로비저닝의 본질은 **가상 블록 → 물리 블록 번역 장부**예요. 이 장부가 있으면 여러 볼륨이 블록을 공유할 수 있고, 그게 스냅샷과 클론이에요.
- **LVM-thin**은 B-트리 장부와 참조 횟수만 관리하는 얇은 계층이에요. 공유 중일 때만 CoW하고, 체크섬, 중복성, 압축은 하지 않아요. **메타데이터 고갈**이 가장 위험해요.
- **ZFS**는 항상 새 자리에 쓰고 uberblock을 원자적으로 바꾸는 트랜잭션 저장소예요. 부모가 자식의 체크섬을 들고 있어서 조용한 손상을 잡아요. 비동기 쓰기는 TXG로, 동기 쓰기는 **ZIL(SLOG)**로 받고, **ARC**가 메타데이터와 읽기를 받쳐 줘요.
- 쓰기 증폭은 ZFS가 **모든 쓰기**에서(volblocksize 재작성, ZIL 이중 쓰기, RAIDZ 패리티), LVM-thin은 **첫 쓰기와 스냅샷 직후**에(zeroing, 청크 복사) 생겨요.
- 선택 기준은 "**데이터 보호를 누구에게 맡기나**"예요. 하드웨어 RAID와 적은 메모리라면 LVM-thin, 직접 연결한 디스크와 무결성, 복제가 필요하면 ZFS예요.

## 더 읽을거리

- Linux 커널 문서, *Device-mapper: thin provisioning* (admin-guide/device-mapper/thin-provisioning)
- `lvmthin(7)` 매뉴얼: thin pool 생성, 자동 확장, 메타데이터 관리
- OpenZFS 문서 (openzfs.github.io): `zfsprops(7)`(volblocksize, refreservation), `zfs(4)`(zfs_txg_timeout, zfs_arc_max 등 모듈 파라미터), `zpoolconcepts(7)`(vdev, log, cache)
- J. Bonwick 외, *The Zettabyte File System*, 2003 (ZFS 설계 논문)
- N. Megiddo, D. Modha, *ARC: A Self-Tuning, Low Overhead Replacement Cache*, USENIX FAST 2003
- Proxmox VE 관리자 가이드, *ZFS on Linux* 절, *Proxmox VE Storage* 장의 LVM thin / ZFS 백엔드 절

## 관련 글

- 선수 지식: [B07] RAID와 이레이저 코딩 / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B21] LVM과 device-mapper: PV, VG, LV, thin pool / [B24] SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [19] 스냅샷은 복사가 아니다
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트


---

# 040. VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부

> 분류: 가상화 · 본편 18 · 원문(티스토리): https://nyam-dh.tistory.com/89

> **한 줄 요약**: 게스트의 `write()` 한 번은 게스트 페이지 캐시 → virtio 큐 → QEMU 스레드 → 이미지 형식(qcow2/raw) → 호스트 시스템 콜 → 호스트 페이지 캐시 → 디스크로 내려가요. Proxmox의 디스크 옵션 `cache`, `aio`, `iothread`, `discard`는 **이 경로의 서로 다른 층을 하나씩 바꾸는 스위치**예요. 어느 층을 바꾸는지 알면 "왜 기본값이 그 값인지"가 보여요.

## 이 글에서 답할 질문

- 게스트가 "디스크에 썼다"고 믿는 순간, 데이터는 실제로 어디에 있을까요?
- `cache=none`인데 왜 "No cache"가 아니라 "쓰기 캐시 있음"으로 게스트에게 보일까요?
- qcow2는 왜 raw보다 느릴 수 있고, 언제 차이가 거의 없을까요?
- `aio=io_uring`과 `iothread=1`은 이름이 비슷한데 무엇이 다를까요?

## 💡 비유로 먼저 잡기

택배를 보낸다고 해 볼게요. 상자는 집 → 동네 집하장 → 지역 허브 → 배송 캠프 → 받는 사람 순서로 움직여요.

- 각 거점은 상자를 **잠깐 쌓아 두었다가 모아서** 보내요. 그래야 트럭이 꽉 차서 효율이 좋아요. 이게 **캐시**예요.
- 보내는 사람에게 "접수 완료"를 언제 알려 줄지는 선택이에요. 집하장에 들어온 순간 알려 주면 빠르지만, 그날 밤 집하장에 불이 나면 상자가 사라져요. 받는 사람 손에 들어간 뒤 알려 주면 안전하지만 느려요. 이게 **cache 모드**예요.
- 중요한 서류라면 보내는 사람이 "이 상자 꼭 도착 확인해 주세요"라고 따로 요청할 수 있어요. 이게 **FLUSH**예요.

비유가 깨지는 지점도 있어요. 택배는 한 번 도착하면 끝이지만, 디스크는 **순서**가 중요해요. 파일시스템 저널은 "데이터가 먼저, 커밋 기록이 나중"에 내려가야 일관성이 지켜져요. FLUSH는 단순한 확인 요청이 아니라 **순서를 보장하는 장벽(barrier)** 이기도 해요.

## 출발점: 디스크 가상화가 풀어야 하는 문제

[05] KVM과 QEMU, I/O 가상화에서 봤듯이 KVM은 CPU와 메모리만 가상화해요. 디스크는 **QEMU가 사용자 공간에서 흉내 내는 장치**예요. 게스트가 "섹터 2048부터 8개 써 줘"라고 하면, 그 요청을 받아서 호스트의 **파일이나 블록 장치에 대한 시스템 콜**로 바꾸는 게 QEMU의 일이에요.

이 번역에는 세 가지 긴장이 있어요.

| 긴장 | 한쪽 | 다른 쪽 |
|---|---|---|
| 속도 vs 안전 | 중간에 캐시를 두면 빠름 | 전원이 나가면 캐시에 있던 데이터가 사라짐 |
| 기능 vs 단순함 | 이미지 형식이 스냅샷·씬 프로비저닝을 제공 (qcow2) | 주소 번역과 메타데이터 갱신 비용이 생김 |
| 동시성 vs 일관성 | 디스크마다 스레드를 따로 두면 병렬로 처리 | 스레드 간 동기화와 CPU 사용이 늘어남 |

Proxmox 디스크 옵션은 이 세 긴장을 어디서 타협할지 고르는 스위치예요. 하나씩 경로를 따라가 볼게요.

## 전체 경로: write() 한 번의 여행

![게스트 write()가 디스크에 닿기까지의 층](assets/18-disk-io-path/io-path-layers.png)

> 📌 **용어 먼저** (자세한 건 [B12] 디스크 I/O와 이벤트 루프)
> - **dirty page**: 메모리(페이지 캐시)에서 내용이 바뀌었지만 아직 디스크에 안 쓴 페이지
> - **writeback**: dirty page를 나중에 모아서 디스크로 내려보내는 일
> - **bio / request**: 리눅스 블록 계층의 I/O 단위. bio는 "이 섹터 범위를 이 메모리와 주고받아라" 한 건이고, 여러 bio를 합쳐 장치에 보내는 단위가 request예요
> - **O_DSYNC**: 파일을 열 때 주는 플래그. 매 `write()`가 데이터가 디스크에 닿은 뒤에야 돌아와요
> - **fdatasync()**: 지금까지 쓴 데이터를 디스크까지 내려 달라는 시스템 콜(파일 크기 같은 필수 메타데이터 포함, 수정 시각 같은 건 생략)
> - **barrier**: "이 앞의 쓰기가 다 내려간 뒤에 뒤의 쓰기를 해라"라는 순서 보장. 요즘 리눅스는 FLUSH와 FUA(이 쓰기 하나만 바로 매체에 기록) 명령으로 구현해요
> - **큐 깊이(queue depth)**: 장치에 동시에 걸려 있는(아직 완료 안 된) 요청 수

### 1단계: 게스트 안 (게스트 커널의 일)

1. 앱이 `write()`를 부르면 데이터는 **게스트의 페이지 캐시**에 복사되고, 시스템 콜은 바로 돌아와요. 이 시점에 데이터는 게스트 RAM에만 있어요.
2. 나중에 게스트 커널의 writeback 스레드가 dirty page를 모아 블록 계층으로 내려보내요. 앱이 `fsync()`를 불렀다면 바로 내려보내고, 이어서 **FLUSH 요청**도 보내요.
3. virtio-blk 또는 virtio-scsi 드라이버가 요청을 **virtqueue**에 넣고 호스트에 알려요(kick). virtqueue의 구조는 [07] virtio 깊이 보기에서 다뤄요.

여기서 중요한 사실이 하나 있어요. **게스트가 FLUSH를 보낼지 말지는 게스트가 본 디스크 정보로 정해요.** 디스크가 "나에게는 휘발성 쓰기 캐시가 있어요(write cache enabled)"라고 알리면 게스트는 fsync 때 FLUSH를 보내요. "쓰기 캐시 없음"이라고 알리면 게스트는 FLUSH를 보내지 않고, 대신 모든 쓰기가 끝까지 내려간 뒤에야 완료되길 기대해요. 이 신호를 QEMU의 cache 모드가 정해요. 뒤에서 다시 봐요.

### 2단계: 경계를 넘어 QEMU로

kick은 보통 MMIO나 PIO 쓰기라서 VM exit이 일어나요. 하지만 KVM은 이걸 매번 QEMU까지 끌고 오지 않고 **ioeventfd**로 처리해요. KVM이 eventfd에 신호만 넣고 vCPU는 바로 게스트로 돌아가요. 그러면 QEMU 쪽 스레드가 깨어나서 virtqueue에서 요청을 꺼내요. ([05]편의 ioeventfd/irqfd 참조)

**어느 스레드가 깨어나느냐**가 `iothread` 옵션의 영역이에요.

### 3단계: QEMU 블록 계층

QEMU 블록 계층은 **드라이버를 쌓은 그래프**예요. Proxmox VM의 디스크 하나는 보통 이렇게 생겼어요.

```
virtio-blk / scsi-hd 장치 (게스트가 보는 디스크)
        │
   format 드라이버: qcow2 또는 raw   ← 게스트 주소를 이미지 안 위치로 번역
        │
   protocol 드라이버: file 또는 host_device (또는 rbd 등)  ← 실제 시스템 콜을 냄
```

- **format 층**은 "게스트의 몇 번째 바이트가 이미지의 어디에 있나"를 계산해요. raw는 계산이 없어요. qcow2는 표를 찾아요.
- **protocol 층**은 그 위치에 대해 실제 I/O를 제출해요. 여기서 `aio`(어떤 시스템 콜로 낼지)와 `cache`(O_DIRECT로 열지)가 작동해요.

### 4단계: 호스트 커널과 하드웨어

- 이미지를 **O_DIRECT 없이** 열었다면 데이터는 **호스트 페이지 캐시**에 들어가요. 같은 데이터가 게스트 페이지 캐시와 호스트 페이지 캐시에 두 번 들어가는 **이중 캐싱**이 생겨요.
- O_DIRECT로 열었다면 호스트 페이지 캐시를 건너뛰고 바로 블록 계층으로 가요.
- 마지막으로 디스크 장치 자체에도 **휘발성 쓰기 캐시**가 있는 경우가 많아요(전원 보호 회로가 없는 SSD, 일반 HDD). FLUSH 명령이 와야 이 캐시가 비휘발성 매체로 내려가요.

즉 경로 위에는 **캐시가 최대 세 겹**(게스트 페이지 캐시, 호스트 페이지 캐시, 디스크 쓰기 캐시) 있어요. 데이터 안전성은 "**FLUSH가 이 세 겹을 모두 관통하느냐**"로 결정돼요.

## cache 모드: 세 개의 스위치

QEMU의 cache 모드 이름(none, writeback, ...)은 오해를 부르기 쉬워요. QEMU 문서는 각 모드를 **세 개의 독립된 동작**의 조합으로 정의해요.

![cache 모드는 세 스위치의 조합](assets/18-disk-io-path/cache-modes.png)

| 스위치 | 뜻 | 바뀌는 층 |
|---|---|---|
| `cache.writeback` | 게스트에게 **휘발성 쓰기 캐시가 있다고 알릴지**. on이면 쓰기는 캐시에 들어가면 완료, off면 매 쓰기를 동기화(O_DSYNC 상당)한 뒤 완료 | 게스트와의 계약 |
| `cache.direct` | 이미지를 **O_DIRECT로 열지** (호스트 페이지 캐시 우회) | 호스트 커널 |
| `cache.no-flush` | 게스트가 보낸 **FLUSH를 무시할지** | 일관성 계약 자체 |

이렇게 보면 오해가 풀려요.

- **`cache=none`은 "캐시가 하나도 없다"는 뜻이 아니에요.** 호스트 페이지 캐시만 안 쓸 뿐, 게스트에게는 "쓰기 캐시가 있는 디스크"로 보여요. 그래서 게스트는 FLUSH를 보내고, QEMU는 그걸 받아 `fdatasync()`류 호출로 바꿔 디스크 쓰기 캐시까지 비워요.
- **`writeback`과 `none`은 안전성 면에서 같은 계약이에요.** 둘 다 게스트가 FLUSH를 보내면 그 시점까지의 데이터는 디스크에 있어요. 차이는 호스트 페이지 캐시를 쓰느냐, 즉 **성능 특성과 호스트 메모리 사용**이에요.
- **진짜 위험한 건 `unsafe` 하나뿐이에요.** FLUSH를 무시하니까, 게스트 파일시스템이 "커밋 완료"라고 믿은 저널이 호스트 장애 때 사라질 수 있어요. 게스트 입장에서는 계약 위반이라 파일시스템이 깨질 수 있어요.

> 💡 "안전한 cache 모드"의 정확한 뜻은 "**게스트가 FLUSH를 제대로 보내면** 호스트 전원이 나가도 일관성이 지켜진다"예요. 게스트 OS가 FLUSH를 보내지 않도록 설정돼 있으면(예: 파일시스템을 barrier 없이 마운트), 어떤 cache 모드도 데이터를 지켜 주지 못해요.

### 왜 Proxmox 기본값은 none인가

Proxmox 관리자 가이드는 기본값 "No cache"를 **안전성과 속도의 균형**이라고 설명해요. 원리로 풀면 이래요.

1. **이중 캐싱 제거**: 게스트는 이미 자기 페이지 캐시를 가지고 있어요. 호스트까지 같은 데이터를 캐시하면 메모리를 두 번 쓰고, 호스트 메모리 압박이 다른 VM에 번져요.
2. **예측 가능한 지연 시간**: 호스트 페이지 캐시는 dirty page가 쌓였다가 한꺼번에 내려가면서 다른 VM의 I/O 지연을 흔들 수 있어요. O_DIRECT는 이런 간섭이 적어요.
3. **라이브 마이그레이션과 공유 스토리지**: 호스트 페이지 캐시에 데이터가 남아 있으면, 다른 노드가 같은 디스크를 열 때 그 데이터를 못 봐요. O_DIRECT면 이 문제를 줄일 수 있어요. ([30] 라이브 마이그레이션의 원리)
4. **aio=native의 전제 조건**: Linux AIO(`io_submit`)는 O_DIRECT일 때만 진짜 비동기로 동작해요. QEMU도 `aio=native`에는 `cache.direct=on`을 요구해요.

그렇다고 `writeback`이 나쁜 선택은 아니에요. 호스트 메모리가 넉넉하고, 같은 데이터를 반복해서 읽는 VM이라면 호스트 페이지 캐시가 읽기 성능을 크게 올려 줘요. 대가는 호스트 메모리 사용과, 그 메모리를 대시보드에서 "사용 중"으로 보게 되는 혼란이에요.

### writethrough와 directsync는 언제 쓰나

둘 다 `cache.writeback=off`라서 게스트는 "쓰기 캐시 없는 디스크"를 봐요. 게스트가 FLUSH를 제대로 보내지 않는 오래된 OS라도 안전하다는 장점이 있어요. 대가는 **모든 쓰기가 동기 쓰기**가 된다는 점이에요. 쓰기가 많은 워크로드에서는 눈에 띄게 느려요.

## 이미지 형식: qcow2 vs raw

### raw: 번역이 없는 형식

raw는 "게스트의 N번째 바이트 = 이미지의 N번째 바이트"예요. format 층이 하는 일이 사실상 없어요. 블록 스토리지(LVM, LVM-thin, ZFS zvol, Ceph RBD)는 **raw만** 써요. 이 스토리지들은 씬 프로비저닝이나 스냅샷을 **스토리지 계층에서** 제공하니까 이미지 형식이 그 일을 할 필요가 없어요. ([17] LVM-thin vs ZFS)

파일 스토리지(디렉터리, NFS, CIFS)에서도 raw를 쓸 수 있어요. 다만 이때는 스냅샷이 안 돼요. 파일시스템이 sparse file을 지원하면 빈 공간은 실제로 할당되지 않으니 씬 프로비저닝 비슷한 효과는 있어요.

### qcow2: 2단계 주소 번역

qcow2(QEMU Copy-On-Write v2)는 이미지 파일 안에 **자기만의 작은 파일시스템**을 가진 형식이에요.

![qcow2의 주소 번역](assets/18-disk-io-path/qcow2-lookup.png)

- 이미지는 **클러스터** 단위로 관리돼요. 기본 크기는 64KiB예요.
- 게스트 주소는 **L1 표 → L2 표 → 데이터 클러스터** 순서로 번역돼요. CPU의 페이지 테이블과 같은 구조예요.
- L2 표 하나는 클러스터 하나 크기(64KiB)이고, 칸 하나가 8바이트라서 8192칸이에요. 그래서 L2 표 하나가 **512MiB**(8192 × 64KiB)를 담당해요.
- **refcount 표**는 클러스터마다 "몇 군데서 이 클러스터를 쓰고 있나"를 세요. 이게 스냅샷의 핵심 장치예요. ([19] 스냅샷의 실제 동작)

### qcow2가 느려지는 세 가지 경우

qcow2의 비용은 "항상 느리다"가 아니라 **특정 상황에서** 생겨요.

**1) 처음 쓰는 영역 (할당 쓰기)**

이미 할당된 클러스터에 덮어쓰는 건 raw와 거의 같아요. 하지만 처음 쓰는 영역이면 QEMU가 할 일이 늘어나요.

1. 새 클러스터 위치를 정하고 refcount를 올려요.
2. 데이터를 써요. 요청이 클러스터보다 작으면 나머지 부분도 채워야 해요. 처음 쓰는 영역이면 0으로, 백킹 파일이나 스냅샷이 있어 원래 데이터가 있던 영역이면 그 데이터를 복사해 와요(CoW).
3. **데이터가 디스크에 내려간 뒤에** L2 칸을 갱신해요.

3번의 순서가 중요해요. L2 칸을 먼저 쓰고 크래시가 나면, L2는 "여기 데이터 있음"이라고 가리키는데 실제로는 쓰레기가 들어 있는 상태가 돼요. 그래서 QEMU는 메타데이터 갱신 전에 순서를 보장하는 작업을 해야 하고, 이게 할당 쓰기의 지연을 늘려요. 새로 만든 VM에 OS를 설치할 때나, 데이터베이스가 파일을 키울 때 이 비용이 보여요.

이 비용을 줄이는 방법이 **사전 할당(preallocation)** 이에요. 이미지를 만들 때(`qemu-img create -o preallocation=...`) 고르고, 단계마다 미리 해 두는 일이 달라요.

| 값 | 미리 해 두는 일 | 이미지 파일의 실제 크기 | 남는 비용 |
|---|---|---|---|
| `off` (기본) | 없음 | 거의 0에서 시작 | 할당 쓰기 비용 전부 |
| `metadata` | L1/L2/refcount 표를 전부 만들어 "모든 클러스터가 여기 있음"을 미리 기록 | 메타데이터만큼 + sparse file이라 데이터 자리는 비어 있음 | L2 갱신은 사라짐. 호스트 파일시스템의 블록 할당은 첫 쓰기 때 일어남 |
| `falloc` | metadata + `fallocate()`로 파일 공간을 예약 (0은 안 씀) | 디스크 크기만큼 예약됨 | 거의 없음. 예약이 빨라서 생성도 빠름 |
| `full` | metadata + 실제로 0을 전부 써서 공간을 채움 | 디스크 크기만큼 | 없음. 대신 생성이 디스크 크기만큼 오래 걸림 |

`metadata`는 씬 프로비저닝을 지키면서 qcow2 쪽 비용만 없애는 절충이고, `falloc`·`full`은 씬 프로비저닝의 이점을 포기하는 대신 할당 쓰기를 거의 없애요.

**2) L2 캐시 미스**

번역할 때마다 L2 표를 디스크에서 읽으면 I/O 하나가 두 개가 돼요. 그래서 QEMU는 L2 표를 메모리에 캐시해요. QEMU 문서(qcow2-cache)에 따르면 리눅스에서 기본 최대 L2 캐시는 32MiB이고, 64KiB 클러스터 기준으로 **256GiB 범위**를 덮어요. 그보다 큰 디스크에서 넓은 범위를 무작위로 접근하면 캐시 미스가 늘어요. 캐시 크기를 키우는 옵션(`l2-cache-size`)이 있지만, Proxmox GUI에서 바로 노출되는 설정은 아니에요.

**3) 단편화**

qcow2는 처음 쓰는 순서대로 클러스터를 파일 뒤쪽에 붙이는 경향이 있어요. 그래서 게스트 입장에서 연속된 영역이 이미지 안에서는 흩어질 수 있어요. 순차 읽기가 많은 워크로드에서 차이가 날 수 있어요.

Proxmox 관리자 가이드는 raw가 qcow2보다 **"최대 10% 정도"** 빠를 수 있다고 적고 있어요. 이 차이는 위 세 경우가 얼마나 자주 일어나느냐에 따라 달라요.

### 선택 기준

| 상황 | 추천 | 이유 |
|---|---|---|
| LVM-thin, ZFS, Ceph RBD | raw (선택지가 raw뿐) | 스냅샷·씬 프로비저닝을 스토리지가 제공 |
| 디렉터리/NFS에서 스냅샷이 필요 | qcow2 | 파일 스토리지에서 스냅샷을 주는 유일한 방법 |
| 디렉터리/NFS에서 최대 성능, 스냅샷 불필요 | raw | 번역·메타데이터 비용 없음 |

## aio: 시스템 콜을 어떻게 낼 것인가

format 층이 "이미지의 어디에 쓸지"를 정하면, protocol 층은 그 I/O를 커널에 **어떤 방식으로 제출할지** 정해요. 이게 `aio` 옵션이에요.

| 값 | 제출 방식 | 특징 |
|---|---|---|
| `threads` | QEMU의 **작업자 스레드 풀**이 `preadv`/`pwritev` 같은 블로킹 시스템 콜을 대신 부름 | 어디서나 동작. 요청마다 스레드 전환 비용 |
| `native` | **Linux AIO** (`io_submit`/`io_getevents`) | O_DIRECT 필요. 블록 장치에서 지연이 낮음. 파일시스템 위에서는 메타데이터 작업 때 제출이 블로킹될 수 있음 |
| `io_uring` | 커널과 공유하는 **제출 큐(SQ)/완료 큐(CQ) 링** | 버퍼드 I/O(O_DIRECT 아님)에서도 비동기. 시스템 콜 횟수 감소 |

원리로 보면 세 방식은 "**블로킹 시스템 콜을 어디서 기다리느냐**"로 갈려요.

- `threads`는 기다리는 일을 **여러 스레드에 떠넘겨요**. 단순하지만 스레드 전환과 동기화 비용이 있어요.
- `native`는 커널이 비동기로 처리해 주길 바라요. 하지만 Linux AIO는 O_DIRECT 블록 I/O가 아니면 제출 자체가 동기로 끝나는 경우가 있었어요. 그래서 **raw 블록 장치 + cache=none** 조합에서 가장 깔끔하게 동작해요.
- `io_uring`은 커널과 메모리 링을 공유해서 요청을 넣고 결과를 꺼내요. 커널 쪽에서 필요하면 내부 작업자를 써서 블로킹 작업도 비동기로 처리해 줘요. 그래서 버퍼드 I/O나 파일 기반 스토리지에서도 쓸 수 있어요.

Proxmox는 PVE 7.0부터 기본값을 `io_uring`으로 두고 있어요. 범용으로 가장 넓게 동작하기 때문이에요. 다만 예외가 있어요. thick LVM, CIFS, 그리고 `cache=writeback`/`writethrough`로 쓰는 krbd(커널 RBD) 디스크는 io_uring을 기본으로 쓰지 않고, 이때 기본값은 O_DIRECT(`cache.direct`)면 `native`, 아니면 `threads`예요. 커뮤니티 벤치마크에서는 raw 블록 스토리지에서 `native`가 낮은 큐 깊이의 지연 시간에서 약간 앞선다는 결과도 있어요. 어느 쪽이 나은지는 스토리지 종류와 워크로드에 따라 달라서, 바꾸려면 직접 측정해 보는 게 맞아요.

> 💡 `aio=threads`와 `iothread`는 **전혀 다른 옵션**이에요. 앞의 것은 "시스템 콜을 누가 기다리나"이고, 뒤의 것은 "virtqueue를 누가 처리하나"예요.

## iothread: 디스크마다 전용 일꾼

### 문제: 모두가 한 스레드에 줄을 선다

QEMU에는 **메인 루프**가 있어요. 기본 설정에서는 모든 디스크와 네트워크 장치의 이벤트 처리, 모니터 명령(QMP) 처리가 이 메인 루프와 그를 감싸는 큰 잠금 아래에서 일어나요. ([08] QEMU 프로세스 속을 열어 보면)

> 📌 **AioContext**: QEMU의 이벤트 루프 한 벌. "어떤 fd(eventfd, 완료 알림 등)를 지켜보다가 신호가 오면 어떤 함수를 부를지"의 목록과 그걸 돌리는 루프예요. 메인 루프도 AioContext를 하나 가지고 있어요.
>
> 📌 **BQL(Big QEMU Lock)**: QEMU 전체 상태를 지키는 큰 잠금 하나. 장치 상태를 만지는 코드는 대부분 이 잠금을 잡고 돌아서, 잡은 동안 다른 스레드는 기다려요.

디스크 I/O가 많은 VM에서는 이게 병목이 돼요.

- 디스크 A의 요청 처리가 디스크 B의 요청 처리를 기다려요.
- vCPU 스레드가 어떤 장치 레지스터를 만지려고 BQL을 잡는 동안 디스크 처리가 멈춰요.

### 해결: 장치를 전용 스레드로 옮긴다

`iothread=1`을 켜면 QEMU는 그 디스크(정확히는 그 디스크의 컨트롤러)를 위한 **전용 스레드**를 만들고, 그 스레드에 자기만의 이벤트 루프(AioContext)를 줘요. 이제 그 디스크의 ioeventfd 알림, virtqueue 처리, I/O 완료 처리가 **메인 루프 밖에서** 일어나요.

![virtio-scsi-pci와 virtio-scsi-single의 iothread 차이](assets/18-disk-io-path/scsi-controllers.png)

여기서 Proxmox 고유의 규칙이 하나 있어요. 관리자 가이드에 따르면 IO Thread는 **VirtIO Block 디스크** 또는 **VirtIO SCSI single 컨트롤러를 쓰는 SCSI 디스크**에만 적용되고, QEMU는 **스토리지 컨트롤러마다** I/O 스레드를 하나 만들어요.

| 컨트롤러 설정 | iothread 단위 | 결과 |
|---|---|---|
| `virtio0`, `virtio1` ... (virtio-blk) | 디스크마다 컨트롤러가 따로 | 디스크마다 iothread 하나 |
| `scsihw: virtio-scsi-single` + `scsi0`, `scsi1` ... | 디스크마다 virtio-scsi 컨트롤러를 따로 만듦 | 디스크마다 iothread 하나 |
| `scsihw: virtio-scsi-pci` + 여러 `scsiN` | 컨트롤러 하나를 모든 디스크가 공유 | 디스크별 iothread를 줄 수 없음 |

그래서 `virtio-scsi-single`이라는 이상한 이름이 있는 거예요. "**컨트롤러 하나에 디스크 하나**"라는 뜻이에요. 관리자 가이드에 따르면 PVE 7.3부터 새로 만드는 Linux VM의 기본 SCSI 컨트롤러가 이것이에요.

### 대가

- 스레드가 늘어나요. 디스크 10개면 iothread 10개예요. 호스트 CPU가 빠듯하면 오히려 경쟁이 늘 수 있어요.
- 디스크 하나에 iothread 하나라서, **디스크 한 개의 처리량**은 여전히 스레드 하나가 상한이에요. 아주 빠른 NVMe 한 개를 VM에 줄 때는 이게 한계가 될 수 있어요.

## discard: 지운 공간을 돌려받는 경로

### 문제: 씬 디스크는 줄어들지 않는다

씬 프로비저닝 디스크(qcow2, LVM-thin, ZFS)는 처음 쓸 때 공간을 할당해요. 그런데 게스트가 파일을 지워도, 게스트 파일시스템은 자기 메타데이터에서 "빈 공간"이라고 표시만 할 뿐 디스크에 아무것도 알리지 않아요. 호스트 입장에서는 여전히 데이터가 있는 블록이에요. 그래서 시간이 지나면 씬 디스크가 **최대 크기까지 부풀어 오른 채** 남아요.

### 해결: TRIM을 끝까지 전달한다

SSD를 위해 만들어진 **TRIM**(ATA) / **UNMAP**(SCSI) / **DISCARD**(virtio-blk) 명령을 이 문제에 재사용해요. 경로는 이래요.

1. 게스트가 `fstrim`을 돌리거나 `discard` 옵션으로 마운트하면, 파일시스템이 빈 범위를 블록 계층에 discard로 알려요.
2. 게스트 드라이버가 virtio-scsi UNMAP 또는 virtio-blk DISCARD 요청을 virtqueue에 넣어요.
3. **Proxmox에서 `discard=on`일 때만** QEMU가 이 요청을 아래로 전달해요. 꺼져 있으면 게스트에게 discard를 지원하지 않는 디스크로 보이거나 요청을 무시해요.
4. format 층이 처리해요. qcow2는 해당 클러스터를 해제하고 refcount를 내려요.
5. protocol 층이 호스트에 공간 반환을 요청해요. 파일이면 **구멍 뚫기(hole punch)**, 블록 장치면 **BLKDISCARD**예요.
6. 스토리지가 실제로 공간을 돌려받아요. LVM-thin은 청크를 풀고, ZFS는 블록을 해제해요.

### ssd=1과 detect_zeroes

- **`ssd=1`**: 게스트에게 "회전하지 않는 디스크"로 보이게 해요. 일부 게스트 OS는 이 신호를 보고 TRIM을 주기적으로 보내거나 I/O 스케줄러를 바꿔요. 실제 스토리지가 SSD일 필요는 없어요. 관리자 가이드에 따르면 VirtIO Block에는 이 옵션이 없어요.
- **`detect_zeroes`**: QEMU가 "0으로만 채워진 쓰기"를 감지해서 실제 데이터 쓰기 대신 "이 범위는 0" 요청으로 바꿔요. discard가 켜져 있으면 이걸 공간 반환으로 바꿀 수도 있어요. Windows의 전체 포맷처럼 0을 대량으로 쓰는 작업에서 씬 디스크가 부풀지 않게 해 줘요.

### 대가

- discard 요청 자체도 I/O예요. 게스트가 `discard` 마운트 옵션으로 파일을 지울 때마다 보내면 지연이 늘 수 있어서, 보통은 주기적인 `fstrim`을 더 권해요.
- 공간을 돌려받은 뒤 다시 쓰면 다시 **할당 쓰기**가 돼요. qcow2라면 앞에서 본 할당 비용을 다시 치러요.

## 분류 기준: 네 옵션은 서로 다른 질문이다

| 옵션 | 질문 | 바뀌는 층 | 주로 영향 |
|---|---|---|---|
| 이미지 형식 (qcow2/raw) | 게스트 주소를 어떻게 번역하나? | QEMU format 층 | 기능(스냅샷), 할당 비용 |
| `cache` | 어떤 캐시를 거치고, 언제 완료를 알리나? | 게스트 계약 + 호스트 커널 | 안전성, 메모리, 지연 |
| `aio` | 시스템 콜을 어떻게 제출하나? | QEMU protocol 층 | 제출 효율 |
| `iothread` | virtqueue를 어느 스레드가 처리하나? | QEMU 스레드 모델 | 병렬성, 지연 |
| `discard` | 빈 공간 정보를 아래로 전달하나? | 전 층 관통 | 공간 효율 |

[01] 가상화란? VM의 조건과 분류 지도에서 분류 축이 서로 독립이었던 것처럼, 이 옵션들도 독립이에요. "cache=none이면 iothread를 켜야 하나요?" 같은 질문은 성립하지 않아요. 각각 다른 층을 바꾸니까요. 다만 **제약 관계**는 있어요. `aio=native`는 O_DIRECT(cache=none/directsync)가 필요하고, SCSI 디스크의 iothread는 virtio-scsi-single이 필요해요.

## Proxmox에서는

VM 설정 파일 `/etc/pve/qemu-server/<VMID>.conf`에 디스크는 이런 형태로 저장돼요.

```
scsihw: virtio-scsi-single
scsi0: local-lvm:vm-100-disk-0,cache=none,discard=on,iothread=1,ssd=1,size=32G
```

- `local-lvm:vm-100-disk-0`: 스토리지 ID와 볼륨 이름이에요. LVM-thin이라 raw예요.
- 옵션을 적지 않으면 기본값이에요. `cache`는 생략 시 none이고, `aio`는 생략 시 io_uring이에요(앞에서 본 예외 스토리지 제외).
- 디렉터리 스토리지라면 `local:100/vm-100-disk-0.qcow2`처럼 확장자로 형식이 드러나요.

GUI에서는 Hardware → Hard Disk 편집 화면의 Cache, Discard, IO thread, SSD emulation, Async IO 항목이 각각 이 키들이에요. Async IO는 Advanced를 체크해야 보여요.

Proxmox의 `qemu-server`는 이 설정을 읽어 실제 QEMU 명령줄을 만들어요([10] Proxmox란? 구조 한눈에). 어떤 옵션이 실제로 어떻게 번역됐는지는 아래 명령으로 볼 수 있어요.

## 직접 확인해 보기

```bash
# 1) Proxmox 설정이 QEMU 명령줄로 어떻게 번역되는지 보기
qm showcmd 100 --pretty | grep -E 'drive|blockdev|iothread|device'
#   → PVE 버전에 따라 -drive 또는 -blockdev 형태로 나와요.
#     cache 관련 값(cache=none 또는 cache.direct / cache.no-flush 같은 항목),
#     aio=io_uring, discard, detect-zeroes 값이 디스크마다 붙어 있는지 보세요.
#     iothread를 켠 디스크라면 -object iothread,id=... 와
#     장치 쪽의 iothread=... 연결이 함께 보여요.
```

```bash
# 2) QEMU가 이미지를 O_DIRECT로 열었는지 커널에서 확인 (cache=none 검증)
PID=$(cat /var/run/qemu-server/100.pid)
ls -l /proc/$PID/fd | grep -E 'vm-100-disk|/dev/dm-|/dev/zd'
#   → 디스크 이미지나 블록 장치를 가리키는 fd 번호를 찾아요.
cat /proc/$PID/fdinfo/<fd번호>
#   → flags: 줄은 8진수예요. x86_64에서 O_DIRECT 비트는 040000이에요.
#     cache=none이면 이 비트가 켜져 있고, writeback이면 꺼져 있어요.
```

```bash
# 3) iothread가 실제 스레드로 존재하는지 보기
ps -T -p $PID -o spid,comm
#   → vCPU 스레드("CPU 0/KVM" 형태)와 함께,
#     iothread를 켰다면 "IO"로 시작하는 이름의 스레드가 디스크(컨트롤러) 수만큼 보여요.
```

```bash
# 4) qcow2 이미지의 내부 구조 보기 (디렉터리 스토리지)
qemu-img info /var/lib/vz/images/100/vm-100-disk-0.qcow2
#   → virtual size(게스트가 보는 크기)와 disk size(실제 할당된 크기)의 차이가 씬 프로비저닝이에요.
#     cluster_size가 65536이면 기본 64KiB 클러스터예요.
#     Snapshot list가 있으면 내부 스냅샷이 들어 있는 거예요.
```

게스트 안에서는 이렇게 확인해요.

```bash
# 5) 게스트가 본 디스크의 쓰기 캐시 계약 (cache.writeback 스위치 검증)
cat /sys/block/sda/queue/write_cache     # virtio-blk라면 vda
#   → "write back"이면 게스트가 휘발성 쓰기 캐시가 있다고 믿고 FLUSH를 보내요(none/writeback/unsafe).
#     "write through"면 FLUSH 없이 쓰기마다 완료를 기다려요(writethrough/directsync).

# 6) discard와 ssd 옵션이 게스트에 전달됐는지
lsblk -D
#   → DISC-GRAN, DISC-MAX가 0이 아니면 discard를 지원하는 디스크로 보이는 거예요.
cat /sys/block/sda/queue/rotational
#   → ssd=1이면 0(비회전), 아니면 1이에요.

# 7) 실제로 공간 돌려받기
sudo fstrim -v /
#   → 잘라낸 바이트 수가 나와요. 그 뒤 호스트에서 lvs(LVM-thin의 Data%)나
#     qemu-img info의 disk size가 줄었는지 비교해 보세요.
```

**실험 추천: cache 모드 체감하기.** 테스트 VM에서 `cache=none`과 `cache=writeback`을 바꿔 가며 같은 `fio` 작업(예: 4KiB 무작위 읽기, 같은 파일을 두 번 반복)을 돌려 보세요. writeback에서는 두 번째 실행의 읽기가 호스트 페이지 캐시에 맞아 빨라지고, 호스트의 `free -h`에서 buff/cache가 늘어나는 게 보여요. 이중 캐싱이 눈에 보이는 순간이에요.

## 정리

- 게스트의 쓰기는 **게스트 커널 → virtqueue → QEMU 스레드 → format 층 → protocol 층 → 호스트 커널 → 디스크**를 지나요. 캐시는 최대 세 겹이고, 안전성은 FLUSH가 그 세 겹을 관통하느냐로 정해져요.
- cache 모드는 **writeback(게스트와의 계약), direct(호스트 캐시 우회), no-flush(FLUSH 무시)** 세 스위치의 조합이에요. 계약을 깨는 건 `unsafe`뿐이고, 기본값 `none`은 이중 캐싱을 없애는 선택이에요.
- qcow2는 L1/L2 표로 주소를 번역해요. **할당 쓰기, L2 캐시 미스, 단편화**에서 비용이 생기고, 블록 스토리지는 raw만 써요.
- `aio`는 시스템 콜 제출 방식, `iothread`는 virtqueue 처리 스레드, `discard`는 빈 공간 정보의 전달이에요. 서로 다른 층을 바꾸는 독립된 스위치예요.

## 더 읽을거리

- QEMU 문서, *Disk images* 및 `-drive` 옵션의 cache 모드 설명 (qemu.org/docs)
- QEMU 문서, *qcow2 L2/refcount cache configuration* (docs/qcow2-cache.txt)
- QEMU 소스의 qcow2 형식 명세 (docs/interop/qcow2.txt)
- Proxmox VE 관리자 가이드, *Qemu/KVM Virtual Machines → Hard Disk*
- Jens Axboe, *Efficient IO with io_uring* (kernel.dk)

## 관련 글

- 선수 지식: [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B24] SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [08] QEMU 프로세스 속을 열어 보면
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [19] 스냅샷은 복사가 아니다
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트


---

# 041. 스냅샷은 복사가 아니다

> 분류: 가상화 · 본편 19 · 원문(티스토리): https://nyam-dh.tistory.com/90

> **한 줄 요약**: 스냅샷은 디스크를 복사하는 게 아니라 **"지금 있는 블록은 앞으로 덮어쓰지 않겠다"는 약속**이에요. 찍는 순간은 거의 공짜지만, 그 약속을 지키는 비용은 **스냅샷 뒤의 첫 쓰기마다, 그리고 지우거나 되돌릴 때** 나눠서 내요. qcow2, LVM-thin, ZFS는 이 약속을 지키는 방법이 달라서 비용이 생기는 곳도 달라요.

## 이 글에서 답할 질문

- 100GB 디스크의 스냅샷이 왜 1초 만에 끝날까요? 그럼 비용은 어디로 갔을까요?
- qcow2, LVM-thin, ZFS 스냅샷은 같은 "스냅샷"인데 무엇이 다를까요?
- "RAM 포함" 스냅샷은 무엇을 더 저장하고, 왜 오래 걸릴까요?
- 스냅샷을 오래 여러 개 쌓아 두면 왜 느려지거나 공간이 부족해질까요?

## 💡 비유로 먼저 잡기

공유 문서의 **버전 기록**을 떠올려 보세요.

- "버전 저장"을 누르는 순간 문서 전체를 복사하지 않아요. 그냥 "지금 이 상태를 기억해 둬"라고 표시만 해요. 그래서 빨라요.
- 그 뒤 문단을 고치면, 시스템은 **옛 문단을 지우지 않고** 새 문단을 따로 저장해요. 옛 버전이 그 문단을 아직 가리키고 있으니까요.
- 버전을 많이 쌓을수록 "지울 수 없는 옛 문단"이 늘어나 저장 공간을 차지해요. 옛 버전을 지울 때는 "이 문단, 이제 아무도 안 쓰나?"를 하나하나 따져 봐야 해요.

비유가 깨지는 지점도 있어요. 문서 버전 기록은 보통 "어떤 글자가 바뀌었나"를 기록하지만, 디스크 스냅샷은 **블록 단위**로 움직여요. 1바이트만 바꿔도 64KiB 블록 전체가 새로 써질 수 있어요. 이게 뒤에서 볼 쓰기 증폭이에요.

## 문제: "그 순간"을 어떻게 보존할까

스냅샷이 풀어야 하는 문제는 단순해요. **어떤 순간의 디스크 내용을 나중에 되살릴 수 있게 남겨 두되, VM은 계속 쓰게 하고 싶다.**

가장 단순한 방법은 전체 복사예요. 하지만 100GB 디스크를 복사하는 동안 VM이 계속 쓰면, 복사본은 "그 순간"이 아니라 "복사하는 동안 여러 순간이 섞인 것"이 돼요. 복사하는 동안 VM을 멈추면 일관성은 지켜지지만 수 분 동안 서비스가 멈춰요.

그래서 모든 스냅샷 구현은 같은 아이디어를 써요. **CoW(Copy-on-Write, 쓸 때 복사)** 또는 그 변형인 **RoW(Redirect-on-Write, 쓸 때 다른 곳으로)** 예요.

1. 스냅샷을 찍는 순간에는 **"지금의 블록 지도"만 따로 기억**해요. 데이터는 그대로 둬요.
2. 그 뒤 VM이 어떤 블록을 고치려 하면, 그 블록이 **스냅샷과 공유 중인지** 확인해요.
3. 공유 중이면 옛 블록은 그대로 두고 **새 위치에 쓴 다음 현재 지도만 고쳐요.**

그러니 구현의 핵심 질문은 하나로 모여요. **"이 블록이 스냅샷과 공유 중인지 어떻게 알아보나?"** 이 답이 qcow2, LVM-thin, ZFS에서 서로 달라요.

> 📌 **용어 박스: 공유 단위의 이름**
> 세 구현 모두 "일정 크기의 덩어리" 단위로 공유하고 복사해요. 이름만 달라요.
>
> | 구현 | 단위 이름 | 크기 |
> |---|---|---|
> | qcow2 | 클러스터(cluster) | 기본 64KiB |
> | LVM-thin(dm-thin) | 청크(chunk) | pool 생성 때 정함, 최소 64KiB |
> | ZFS | 블록(block) | zvol의 `volblocksize`(데이터셋은 `recordsize`) |
>
> - **B-tree**: 키로 값을 빨리 찾도록 정렬해 둔 다단 트리예요. 디스크에 두기 좋아서 파일시스템·데이터베이스의 색인에 흔히 써요.
> - **ZFS clone**: 스냅샷을 출발점으로 만든 **쓰기 가능한 새 데이터셋**이에요. 스냅샷과 블록을 공유하다가 바뀐 부분만 따로 가져요.

![스냅샷을 구현하는 네 가지 방법](assets/19-snapshots-internals/cow-mechanisms.png)

## 1. qcow2 내부 스냅샷: refcount로 센다

[18] 디스크 I/O 경로에서 봤듯이 qcow2는 **L1 → L2 → 데이터 클러스터**의 2단계 표로 주소를 번역하고, 클러스터마다 **refcount**(몇 군데서 쓰고 있나)를 기록해요. 내부 스냅샷은 이 구조 위에 그대로 올라가요.

### 찍을 때

1. 현재 L1 표를 **새 위치에 복사**해요. 이게 스냅샷의 블록 지도예요.
2. 그 L1이 가리키는 **모든 L2 표와 데이터 클러스터의 refcount를 1씩 올려요.** 이제 이 클러스터들은 "현재"와 "스냅샷" 두 곳에서 쓰여요.
3. 이미지 헤더의 **스냅샷 표**에 항목을 추가해요. 이름, ID, 복사된 L1 표의 위치, 시각 같은 정보가 들어가요.

데이터 클러스터는 한 바이트도 복사하지 않아요. 하지만 2번은 **디스크에 할당된 클러스터 수에 비례**하는 작업이에요. 그래서 큰 이미지에서는 스냅샷 생성이 "즉시"는 아니고 짧게나마 시간이 걸려요.

### 그 뒤 쓸 때

VM이 어떤 클러스터에 쓰려고 하면 QEMU는 refcount를 봐요.

- **refcount가 1**: 현재만 쓰는 클러스터예요. 그냥 덮어써요.
- **refcount가 2 이상**: 스냅샷과 공유 중이에요. 새 클러스터를 할당해서 쓰고, 현재 L2의 칸만 새 위치로 바꾸고, 옛 클러스터의 refcount를 1 내려요. L2 표 자체가 공유 중이면 **L2 표도 먼저 복사**해요.

매번 refcount 표를 찾아보면 느리겠죠. 그래서 qcow2는 L2 칸 안에 **"이 클러스터는 refcount가 정확히 1"이라는 표시 비트(COPIED 플래그)** 를 둬요. 이 비트가 켜져 있으면 refcount 표를 보지 않고 바로 덮어써요. 스냅샷을 찍으면 이 비트가 모두 꺼지고, CoW가 일어난 클러스터부터 다시 켜져요.

### 지울 때와 되돌릴 때

- **삭제**: 스냅샷의 L1이 가리키던 클러스터들의 refcount를 1씩 내려요. 0이 된 클러스터는 빈 공간이 돼요. 역시 할당된 크기에 비례하는 작업이에요.
- **롤백**: 스냅샷의 L1을 현재 L1으로 복사하고 refcount를 맞춰요. 롤백 뒤에는 "현재"와 "스냅샷"이 다시 같은 클러스터를 공유해요.

> 💡 내부 스냅샷의 장점은 **파일 하나에 모든 것이 들어 있다**는 점이에요. 단점은 그 파일이 점점 커지고, 지운 공간이 파일 안의 구멍으로 남아 단편화된다는 점이에요.

## 2. LVM-thin 스냅샷: 매핑을 공유한다

LVM-thin은 블록 스토리지예요. 리눅스 커널의 **dm-thin**(device-mapper thin provisioning) 타깃이 thin pool을 관리해요. [17] LVM-thin vs ZFS에서 봤듯이 thin pool은 **데이터 영역**과 **메타데이터 영역**으로 나뉘고, 메타데이터에는 볼륨마다 "가상 블록 번호 → 데이터 영역의 청크 번호" 매핑이 B-tree로 저장돼 있어요.

### 찍을 때

스냅샷은 **새 thin 볼륨을 하나 만들고, 원본 볼륨의 매핑 트리를 공유**하게 해요. 데이터 청크는 복사하지 않아요. 대신 공유된 청크들은 "두 볼륨이 함께 쓰고 있다"는 사실이 메타데이터에 반영돼요. 그래서 원리상 qcow2처럼 "할당된 전체를 훑는 작업"이 없어서 빨라요.

### 그 뒤 쓸 때

원본 볼륨의 어떤 청크에 쓰려고 하면 dm-thin은 그 청크가 공유 중인지 확인해요.

1. 공유 중이면 thin pool에서 **새 청크를 할당**해요.
2. 쓰기가 청크보다 작으면, 옛 청크의 나머지 부분을 **새 청크로 복사**해요. ("공유 깨기")
3. 원본 볼륨의 매핑만 새 청크로 바꿔요. 스냅샷 볼륨은 옛 청크를 계속 가리켜요.

청크 크기는 thin pool을 만들 때 정해지고, 최소 64KiB예요. 청크가 클수록 메타데이터는 작아지지만, **스냅샷 뒤 작은 쓰기 하나가 큰 청크 복사로 커지는** 쓰기 증폭도 커져요.

### Proxmox에서의 특징

- 스냅샷 볼륨 이름은 `snap_vm-100-disk-0_<스냅샷이름>` 형태예요. `lvs`로 보면 원본 옆에 나란히 보여요.
- **롤백**은 "현재 볼륨을 스냅샷 내용으로 덮어쓰기"가 아니라, 현재 볼륨을 지우고 **스냅샷을 원본으로 하는 thin 스냅샷을 새로 만들어** 그 이름을 현재 볼륨으로 쓰는 방식이에요. Proxmox가 내부에서 하는 일을 명령으로 풀면 이래요.

  ```bash
  lvremove -f pve/vm-100-disk-0                                   # 현재 볼륨 삭제
  lvcreate -kn -n vm-100-disk-0 -s pve/snap_vm-100-disk-0_before-upgrade  # 스냅샷의 스냅샷을 같은 이름으로
  ```

  `-s`는 스냅샷 생성, `-kn`은 새 볼륨이 활성화를 건너뛰는 표시(skip activation)를 갖지 않게 해요. 원래 스냅샷은 그대로 남아서 다시 롤백할 수도 있어요. thin 볼륨끼리는 매핑만 공유하니까 이것도 빨라요.
- 위험 요소는 **thin pool 고갈**이에요. 스냅샷이 옛 청크를 붙잡고 있는 동안 VM이 계속 새로 쓰면 pool의 실제 사용량이 늘어요. pool의 데이터나 메타데이터가 가득 차면 그 pool의 모든 볼륨에 대한 쓰기가 실패하거나 멈출 수 있어요.

## 3. ZFS 스냅샷: 원래 CoW라서 기록만 한다

ZFS는 처음부터 **모든 쓰기가 새 위치로 가는** 파일시스템이에요. 블록을 제자리에서 덮어쓰는 일이 없어요. 그래서 스냅샷이 CoW를 "추가"할 필요가 없어요.

### 핵심 장치: 블록의 출생 시각

ZFS는 데이터를 **트랜잭션 그룹(txg)** 단위로 디스크에 커밋하고, 블록 포인터마다 그 블록이 쓰인 **txg 번호(birth time)** 를 기록해요.

- **찍을 때**: 데이터셋(VM 디스크라면 zvol)에 "이 txg 시점의 스냅샷"을 기록해요. 블록을 훑지도, 복사하지도 않아요.
- **쓸 때**: 어차피 새 위치에 써요. 문제는 **옛 블록을 해제해도 되느냐**예요. 옛 블록의 birth txg가 가장 최근 스냅샷의 txg보다 이전이면, 그 스냅샷이 이 블록을 쓰고 있다는 뜻이에요. 그러면 해제하지 않고 **deadlist**(이 스냅샷이 붙잡고 있는 블록 목록)에 올려요.
- **지울 때**: deadlist를 따라가며 다른 스냅샷도 쓰지 않는 블록만 해제해요.

공유 여부를 refcount나 매핑 트리가 아니라 **"언제 태어났나"** 로 판정하는 거예요. 그래서 스냅샷이 쓰기 경로에 거의 비용을 더하지 않아요.

### 대가: 롤백은 가장 최근으로만

ZFS는 데이터셋의 "현재 상태"를 하나의 선형 역사로 다뤄요. `zfs rollback`은 **가장 최근 스냅샷**으로만 되돌릴 수 있고, 더 옛날 스냅샷으로 가려면 그 사이의 스냅샷을 지워야 해요(`zfs rollback -r`). 그래서 Proxmox에서 ZFS 위의 VM은 최신이 아닌 스냅샷으로 롤백하려 하면 `can't rollback, '<스냅샷>' is not most recent snapshot` 같은 오류로 거부돼요. Proxmox가 `-r`을 대신 붙여 주지 않으니, 정말 필요하면 중간 스냅샷을 직접 지운 뒤 롤백해요. 가지를 치며 여러 시점을 오가고 싶다면 ZFS clone(위 용어 박스) 같은 다른 방법이 필요해요.

또 하나의 대가는 공간이에요. 쓰기 경로가 싸다고 공간이 공짜인 건 아니에요. 스냅샷 뒤에 덮어쓴 블록은 모두 deadlist에 남아 **pool 공간을 계속 차지**해요.

## 4. 외부 스냅샷: 파일 위에 파일을 얹는다

지금까지 본 셋은 모두 "한 장소 안에서" 공유를 관리했어요. 다른 방식도 있어요. **외부 스냅샷(external snapshot)** 은 현재 이미지를 읽기 전용으로 얼리고, 그 위에 **새 qcow2 파일(overlay)** 을 만들어 쓰기를 받게 해요. overlay의 헤더에는 "내 backing file은 저 파일"이라고 적혀 있어요.

- **읽기**: overlay에 그 클러스터가 있으면 거기서 읽고, 없으면 backing file로 내려가요. 체인이 길면 여러 단계를 내려가야 할 수 있어요.
- **쓰기**: 항상 overlay에 써요. backing file은 건드리지 않아요.
- **삭제**: 단순히 파일을 지울 수 없어요. 위쪽 데이터를 아래로 합치거나(commit), 아래쪽 데이터를 위로 끌어올려야(stream) 해요. 데이터를 실제로 옮기는 작업이라 시간이 걸려요.

이 구조는 [15] cloud-init 템플릿과 클론의 **linked clone**과 같은 원리예요. 템플릿 이미지를 backing file로 두고 그 위에 VM마다 overlay를 얹는 거죠.

Proxmox는 오랫동안 VM 스냅샷에 외부 스냅샷을 쓰지 않았어요. 그런데 PVE 9.0에서 **"스냅샷을 볼륨 체인으로(snapshots as volume chains)"** 라는 기능이 기술 미리보기(technology preview)로 들어왔어요. 원래 스냅샷이 안 되던 **일반(thick) LVM 공유 스토리지**(iSCSI/FC SAN 위의 LVM)에서 qcow2 형식의 볼륨을 쌓아 스냅샷을 만들 수 있게 한 거예요. 디렉터리·NFS·CIFS 스토리지도 이 방식을 쓸 수 있게 됐어요. 스토리지 단위로 켜야 하고, 켠 뒤 새로 만든 디스크에만 적용돼요. 이 방식에서 롤백이 어떻게 처리되는지(최신 스냅샷만 되는지 등) 같은 세부는 이 글에서 확인하지 못했어요. 아직 미리보기라 운영 환경에서는 최신 문서를 확인하고 쓰는 게 좋아요.

아래 그림은 롤백 방식의 차이와, 외부 체인을 줄일 때 commit과 stream이 데이터를 어느 방향으로 옮기는지 정리한 거예요.

![롤백 방식과 commit/stream 방향](assets/19-snapshots-internals/rollback-and-merge.png)

## 분류 기준: 무엇으로 갈리나

| 기준 | qcow2 내부 | LVM-thin | ZFS | 외부(체인) |
|---|---|---|---|---|
| 공유를 알아보는 방법 | 클러스터 refcount | thin 매핑 공유 | 블록 birth txg | 파일 계층(위에 없으면 아래) |
| 구현 위치 | QEMU (이미지 형식) | 커널 dm-thin | ZFS | QEMU (이미지 형식) |
| 찍는 비용 | 할당량에 비례하는 refcount 갱신 | 메타데이터 작업 | 거의 없음 | 새 파일 생성 |
| 스냅샷 뒤 쓰기 비용 | 첫 쓰기마다 클러스터 CoW | 첫 쓰기마다 청크 할당·복사 | 거의 없음(원래 CoW) | 첫 쓰기마다 overlay 할당 |
| 읽기 비용 | 변화 거의 없음 | 변화 거의 없음 | 변화 거의 없음 | 체인 깊이만큼 조회 증가 가능 |
| 롤백 | 아무 스냅샷으로나 | 아무 스냅샷으로나 | **가장 최근으로만** | 구현에 따라 다름 |
| 삭제 비용 | refcount 감소 | 매핑 정리 | deadlist 정리 | **데이터 병합 필요** |

이 표에서 두 축이 보여요.

1. **누가 공유를 관리하나**: QEMU(qcow2, 외부 체인)냐, 스토리지 계층(LVM-thin, ZFS, Ceph RBD)이냐. QEMU가 관리하면 스토리지 종류와 무관하게 쓸 수 있지만, 이미지 형식이 qcow2여야 해요. 스토리지가 관리하면 raw 이미지로도 스냅샷이 되지만, 그 스토리지의 규칙(예: ZFS의 롤백 제약)을 따라야 해요.
2. **공유를 어떻게 판정하나**: 세기(refcount), 공유된 매핑, 시각(birth time), 계층(backing chain). 이게 쓰기·삭제 비용이 어디에 생기는지를 결정해요.

## RAM 포함 스냅샷: 디스크 말고 무엇을 더 얼리나

지금까지는 **디스크**만 얘기했어요. 실행 중인 VM에는 디스크 말고도 상태가 있어요. RAM, vCPU 레지스터, 장치 상태(virtio 큐 위치, 타이머 등)예요.

![Proxmox 스냅샷의 두 가지 경로](assets/19-snapshots-internals/proxmox-snapshot-flow.png)

### RAM 없이 찍으면: crash-consistent

실행 중인 VM의 디스크만 스냅샷하면, 그 디스크는 **"그 순간 전원 코드를 뽑은 디스크"** 와 같아요. 이걸 **crash-consistent**라고 해요. 게스트 페이지 캐시에만 있던 데이터는 빠져 있고, 롤백 후 부팅하면 파일시스템이 저널을 재생해서 복구해요. 데이터베이스는 자기 로그로 복구해요.

이걸 한 단계 끌어올리는 게 **게스트 에이전트의 fs-freeze**예요. Proxmox 관리자 가이드에 따르면 QEMU Guest Agent가 켜져 있으면 "**실행 중인 VM의 RAM 미포함 스냅샷**"과 "snapshot 모드 백업" 때 `guest-fsfreeze-freeze`를 보내 게스트 파일시스템을 동기화하고 잠시 얼려요. 그러면 디스크 스냅샷은 **파일시스템 수준에서 일관된 상태**가 돼요. 원하지 않으면 에이전트의 `freeze-fs` 옵션을 끌 수 있어요. 에이전트 자체의 원리는 [14] Guest Agent, ballooning, KSM에서 다뤄요.

### RAM까지 찍으면: 그 순간 그대로

"RAM 포함"(`vmstate`)을 켜면 Proxmox는 RAM과 장치 상태를 **별도의 상태 볼륨**에 저장해요. 이름은 `vm-<VMID>-state-<스냅샷이름>` 형태이고, VM 옵션 `vmstatestorage`로 어느 스토리지에 둘지 정할 수 있어요.

흥미로운 건 저장 방법이에요. 16GB RAM을 저장하는 동안 VM을 멈춰 두면 수십 초 이상 멈출 거예요. 그래서 Proxmox는 **라이브 마이그레이션과 같은 방식**으로 저장해요.

1. VM을 돌린 채로 RAM 전체를 상태 볼륨에 써요.
2. 그동안 게스트가 바꾼 페이지(dirty page)를 추적해서 다시 써요.
3. 남은 dirty page가 충분히 적어지면 **VM을 아주 잠깐 멈추고** 마지막 페이지와 장치 상태를 써요.
4. **멈춘 상태에서 디스크 스냅샷을 찍고** VM을 재개해요.

4번이 핵심이에요. RAM과 디스크가 **정확히 같은 순간**을 가리켜야 롤백했을 때 게스트가 모순을 겪지 않아요. RAM에는 "이 블록은 디스크에 썼음"이라고 적혀 있는데 디스크에는 없다면 데이터가 깨지니까요. dirty page 추적과 수렴의 원리는 [30] 라이브 마이그레이션의 원리에서 자세히 다뤄요.

롤백하면 VM은 **부팅하지 않고 그 순간부터 이어서 실행**돼요. 관리자 가이드도 RAM이 포함된 스냅샷으로 롤백하면 VM이 자동으로 시작된다고 적고 있어요. 게스트 시계는 스냅샷 시점에 멈춰 있으니 롤백 후 시간이 어긋날 수 있어요. 그래서 게스트 에이전트를 통해 재개 직후 게스트 시계를 다시 맞추는 시간 동기화 옵션이 있어요(정확한 옵션 이름과 위치는 쓰는 PVE 버전의 `qm(1)` 매뉴얼에서 확인하세요). 타이머 가상화는 [06] 인터럽트와 타이머 가상화를 참고하세요.

### 대가

| | RAM 미포함 | RAM 포함 |
|---|---|---|
| 보존 수준 | crash-consistent (freeze 시 파일시스템 일관) | 실행 상태 그대로 |
| 소요 시간 | 짧음 | RAM 크기와 쓰기 속도에 비례. 쓰기가 많은 VM은 수렴이 느림 |
| 공간 | 디스크 CoW 공간만 | + RAM 크기만큼의 상태 볼륨 |
| 롤백 후 | 부팅부터 | 그 순간부터 이어서 실행 |

## 스냅샷 체인의 비용: 왜 오래 두면 안 되나

"스냅샷은 백업이 아니다"라는 말을 많이 들어요. 원리로 보면 이유가 셋이에요.

**1) 같은 장치 위에 있어요.** 스냅샷은 원본과 **블록을 공유**해요. 공유된 블록이 깨지면 원본과 모든 스냅샷이 함께 깨져요. 디스크가 고장 나면 함께 사라져요. 백업은 별도 장소에 독립된 사본을 만들어요. ([26] vzdump 백업의 원리)

**2) 공간이 계속 늘어나요.** 스냅샷이 붙잡은 옛 블록은 원본이 덮어쓸 때마다 하나씩 "지울 수 없는 블록"이 돼요. 쓰기가 많은 VM이라면 시간이 갈수록 원본 디스크 크기만큼까지 늘어날 수 있어요. LVM-thin이나 ZFS pool이 가득 차면 **그 pool의 다른 VM까지** 쓰기가 막혀요.

**3) 쓰기 성능이 출렁여요.** 스냅샷 직후에는 거의 모든 쓰기가 "공유 중인 블록에 대한 첫 쓰기"라서 CoW가 일어나요. 작은 무작위 쓰기는 클러스터나 청크 단위로 증폭돼요. 시간이 지나 대부분의 블록이 한 번씩 복사되면 다시 빨라지지만, 그때는 공간을 그만큼 쓴 상태예요. 스냅샷을 새로 찍으면 이 과정이 처음부터 다시 시작돼요.

여러 개를 쌓으면 비용이 이렇게 커져요.

- **qcow2 내부**: 스냅샷마다 L1 사본과 refcount 갱신이 쌓여요. 삭제할 때마다 refcount를 다시 훑어요. 이미지 파일 안의 단편화도 심해져요.
- **외부 체인**: 체인 깊이만큼 읽기 조회가 깊어질 수 있고, 중간 스냅샷을 지우려면 데이터 병합이 필요해요.
- **ZFS**: 쓰기 비용은 거의 그대로지만, 옛 스냅샷으로의 롤백이 막히고 공간이 쌓여요.

그래서 실무 원칙은 단순해요. **스냅샷은 "업그레이드 직전 되돌릴 지점" 같은 짧은 용도로 쓰고, 일이 끝나면 지워요.**

## Proxmox에서는

### 설정 파일에 남는 흔적

스냅샷을 찍으면 `/etc/pve/qemu-server/<VMID>.conf`가 이렇게 바뀌어요.

```
boot: order=scsi0
cores: 4
memory: 8192
parent: before-upgrade
scsi0: local-lvm:vm-100-disk-0,size=32G
...

[before-upgrade]
cores: 2
memory: 4096
scsi0: local-lvm:vm-100-disk-0,size=32G
snaptime: 1765584000
vmstate: local-lvm:vm-100-state-before-upgrade
...
```

- 맨 위 `parent:`는 "현재 상태가 어느 스냅샷에서 갈라져 나왔는지"를 가리켜요.
- `[이름]` 섹션은 **그 순간의 설정 전체 사본**이에요. 위 예처럼 스냅샷 뒤에 CPU와 메모리를 늘렸다면, 롤백하면 하드웨어 설정도 2코어·4GB로 돌아가요.
- `snaptime`은 유닉스 시간, `vmstate`는 RAM 상태 볼륨이에요(RAM 미포함이면 없어요).
- 스냅샷 섹션에도 `parent:`가 있어서 스냅샷들이 **트리**를 이뤄요.

### 스토리지별 스냅샷 지원

| 스토리지 | 이미지 형식 | 스냅샷 방식 |
|---|---|---|
| 디렉터리, NFS, CIFS | qcow2 | qcow2 내부 스냅샷 (또는 PVE 9의 볼륨 체인, 미리보기) |
| 디렉터리, NFS, CIFS | raw | 불가 (볼륨 체인을 켜지 않는 한) |
| LVM-thin | raw | dm-thin 스냅샷 |
| ZFS | raw (zvol) | ZFS 스냅샷 |
| Ceph RBD | raw | RBD 스냅샷 |
| LVM (thick) | raw | 불가 (PVE 9의 볼륨 체인, 미리보기) |

### 명령

```bash
qm snapshot 100 before-upgrade --vmstate 1 --description "커널 업그레이드 전"
qm listsnapshot 100          # 스냅샷 트리
qm rollback 100 before-upgrade
qm delsnapshot 100 before-upgrade
```

## 직접 확인해 보기

```bash
# 1) 스냅샷 트리와 설정 파일 속 흔적
qm listsnapshot 100
#   → 스냅샷들이 들여쓰기된 트리로 나오고, 맨 끝에 "current"(현재 상태)가 보여요.
#     어느 스냅샷에서 갈라졌는지가 트리 모양으로 드러나요.
grep -nE '^\[|^parent|^snaptime|^vmstate' /etc/pve/qemu-server/100.conf
#   → [섹션] 줄과 parent 줄을 따라가면 위 트리를 손으로 재구성할 수 있어요.
```

```bash
# 2) LVM-thin: 스냅샷 볼륨과 공간 점유
lvs -o lv_name,pool_lv,origin,data_percent,lv_size
#   → snap_vm-100-disk-0_<이름> 볼륨의 origin 칸에 원본 볼륨 이름이 보여요.
#     스냅샷 직후 VM에서 쓰기를 많이 한 뒤 다시 보면, thin pool(예: data)의
#     Data% 가 올라가는 게 보여요. 스냅샷이 옛 청크를 붙잡고 있다는 증거예요.
```

```bash
# 3) ZFS: 스냅샷이 붙잡은 공간
zfs list -t snapshot -o name,used,refer
#   → used는 "이 스냅샷만 붙잡고 있는 블록"(지우면 돌아오는 공간),
#     refer는 "이 스냅샷 시점에 데이터셋이 참조하던 전체 크기"예요.
#     스냅샷 뒤에 VM이 덮어쓴 양만큼 used가 자라요.
zfs get usedbysnapshots rpool/data/vm-100-disk-0
#   → 이 디스크의 스냅샷들이 함께 붙잡고 있는 공간이에요.
```

```bash
# 4) qcow2: 내부 스냅샷 목록 (디렉터리 스토리지, VM은 꺼져 있을 때 확인 권장)
qemu-img snapshot -l /var/lib/vz/images/100/vm-100-disk-0.qcow2
#   → ID, TAG(이름), VM SIZE, DATE 같은 칸이 나와요.
#     Proxmox는 RAM 상태를 별도 볼륨에 두기 때문에 VM SIZE는 보통 0이에요.
qemu-img info /var/lib/vz/images/100/vm-100-disk-0.qcow2
#   → disk size가 스냅샷 수와 그 뒤 쓴 양에 따라 커지는 걸 비교해 보세요.
```

**실험 추천: CoW 비용 체감하기.** 테스트 VM에서 `fio`로 4KiB 무작위 쓰기를 몇 분 돌려 IOPS를 기록하세요. 스냅샷을 하나 찍고 **바로** 같은 테스트를 다시 돌리면, 처음 몇 분은 IOPS가 떨어지고 지연이 늘어나는 게 보일 수 있어요(특히 qcow2와 LVM-thin). 같은 테스트를 ZFS에서 해 보면 차이가 훨씬 작아요. 판정 방식의 차이가 숫자로 드러나는 순간이에요.

## 정리

- 스냅샷은 복사가 아니라 **"지금의 블록은 덮어쓰지 않겠다"는 약속**이에요. 찍는 순간은 싸고, 비용은 그 뒤의 첫 쓰기, 공간, 삭제 때 나눠서 내요.
- 구현은 **공유를 어떻게 판정하나**로 갈려요. qcow2는 refcount, LVM-thin은 공유된 매핑, ZFS는 블록의 birth txg, 외부 스냅샷은 파일 계층이에요.
- ZFS는 쓰기 비용이 거의 없지만 **가장 최근 스냅샷으로만 롤백**할 수 있어요. 외부 체인은 **삭제할 때 병합**이 필요해요.
- RAM 포함 스냅샷은 라이브 마이그레이션처럼 RAM을 저장한 뒤, **VM을 잠깐 멈춘 순간에 디스크를 함께 찍어** RAM과 디스크를 같은 시점에 맞춰요. RAM 미포함이면 crash-consistent이고, 게스트 에이전트가 있으면 fs-freeze로 한 단계 올라가요.
- 스냅샷은 같은 장치 위의 공유 블록이라 **백업이 아니에요.** 짧게 쓰고 지워요.

## 더 읽을거리

- QEMU 소스의 qcow2 형식 명세: docs/interop/qcow2.txt (스냅샷 표, refcount, COPIED 플래그)
- Linux 커널 문서: *Device-mapper thin provisioning* (Documentation/admin-guide/device-mapper/thin-provisioning.rst)
- OpenZFS 문서: `zfs-snapshot(8)`, `zfs-rollback(8)` 매뉴얼
- Proxmox VE 관리자 가이드: *Qemu/KVM Virtual Machines* (QEMU Guest Agent의 freeze, 스냅샷 관련 항목), `qm(1)` 매뉴얼

## 관련 글

- 선수 지식: [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B21] LVM과 device-mapper: PV, VG, LV, thin pool
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법


---

# 042. 리눅스 패킷 필터: netfilter, iptables, nftables

> 분류: 가상화 · 기초 지식 B14 · 원문(티스토리): https://nyam-dh.tistory.com/64

> **한 줄 요약**: 리눅스 커널의 네트워크 경로에는 **netfilter**라는 갈고리(hook)가 다섯 군데 걸려 있고, 패킷은 그 지점을 지날 때마다 등록된 **규칙**의 심사를 받아요. **iptables**와 **nftables**는 그 규칙을 써 넣는 도구예요. 커널은 **conntrack**으로 연결마다 상태를 기억해서, 첫 패킷만 규칙을 꼼꼼히 보고 나머지는 빠르게 통과시키며, 같은 표로 **NAT**의 주소 바꾸기와 되돌리기도 해요.

## 이 글에서 답할 질문

- 패킷은 리눅스 커널 안에서 어떤 길로 흐르고, 방화벽 규칙은 그 길의 어디에 걸릴까요?
- iptables의 테이블, 체인, 타깃은 각각 무엇일까요? 규칙은 어떤 순서로 평가될까요?
- "상태 기반 방화벽"의 상태(NEW, ESTABLISHED, INVALID)는 누가 어떻게 기억할까요? NAT는 그 위에서 어떻게 동작할까요?
- 브리지를 지나가는 프레임은 왜 원래 iptables를 안 거치고, nftables는 iptables와 무엇이 다를까요?

## 💡 비유로 먼저 잡기

**공항의 검문 구역**을 떠올려 보세요.

- 공항에는 **검문 지점(hook)** 이 정해져 있어요. 입국장 들어오자마자, 국내선으로 갈아타기 전, 출국장 나가기 직전 같은 곳이에요.
- 각 지점에는 **업무별 창구(테이블)** 가 있어요. 신원 확인(filter), 짐표 바꿔 붙이기(nat) 같은 일이에요.
- 창구 직원은 **규정집(체인)** 을 위에서부터 읽다가 맞는 조항이 나오면 그대로 처리해요(타깃: 통과, 거부, 다른 규정집으로).
- 한 번 심사를 통과한 승객에게는 **팔찌(conntrack 항목)** 를 채워요. 같은 일행은 다음 지점에서 팔찌만 보여 주면 바로 통과예요.

비유가 깨지는 곳도 있어요. 공항은 사람이 한 방향으로 흐르지만, 네트워크는 **응답이 반대 방향**으로 돌아와요. conntrack은 반대로 돌아오는 응답도 같은 일행으로 알아봐요. 이게 상태 기반 방화벽과 NAT의 핵심이에요.

## 1. netfilter: 커널 경로 위의 갈고리 다섯 개

**netfilter**는 리눅스 커널의 패킷 처리 프레임워크예요. IP 패킷이 커널을 지나는 길 위에 **훅(hook)** 다섯 개를 두고, 각 훅에 함수(규칙 처리기)를 등록할 수 있게 해요.

![netfilter의 훅 다섯 개와 패킷이 흐르는 세 가지 길](assets/B14-linux-packet-filter/netfilter-hooks.png)

| 훅 | 위치 | 지나는 패킷 |
|---|---|---|
| **PREROUTING** | NIC로 들어온 직후, 라우팅 결정 **전** | 들어오는 모든 패킷 |
| **INPUT** | 라우팅 결과 "**나(이 호스트)에게** 온 것"일 때 | 호스트의 프로세스로 가는 패킷 |
| **FORWARD** | 라우팅 결과 "**남에게 넘겨줄** 것"일 때 | 이 호스트를 지나가는 패킷 (라우터, NAT, VM 트래픽) |
| **OUTPUT** | 호스트 프로세스가 **만든** 패킷이 나가기 시작할 때 | 호스트가 보내는 패킷 |
| **POSTROUTING** | NIC로 나가기 직전, 라우팅 결정 **후** | 나가는 모든 패킷 |

그래서 패킷이 가는 길은 세 가지예요.

```
나에게 오는 패킷:   NIC → PREROUTING → (라우팅) → INPUT → 프로세스
남에게 넘기는 패킷: NIC → PREROUTING → (라우팅) → FORWARD → POSTROUTING → NIC
내가 보내는 패킷:   프로세스 → OUTPUT → (라우팅) → POSTROUTING → NIC
```

**FORWARD를 지나려면 포워딩이 켜져 있어야 해요.** 리눅스는 기본적으로 남의 패킷을 넘겨주지 않아요. `net.ipv4.ip_forward = 1`이어야 라우터나 NAT 게이트웨이로 동작해요.

## 2. iptables: 테이블, 체인, 규칙, 타깃

**iptables**는 netfilter에 규칙을 등록하는 오래된 사용자 공간 도구예요(IPv6는 `ip6tables`). 규칙은 세 단계로 정리돼요.

### 테이블: 무슨 일을 하나

| 테이블 | 목적 | 쓸 수 있는 훅(기본 체인) |
|---|---|---|
| **filter** (기본) | 통과/차단 | INPUT, FORWARD, OUTPUT |
| **nat** | 주소·포트 바꾸기 | PREROUTING, INPUT, OUTPUT, POSTROUTING |
| **mangle** | 헤더 표시·수정(TTL, 마크 등) | 다섯 훅 모두 |
| **raw** | conntrack 전에 처리(추적 제외 등) | PREROUTING, OUTPUT |

같은 훅에 여러 테이블이 걸려 있으면 정해진 순서로 돌아요. 대략 **raw → (conntrack) → mangle → nat(DNAT) → filter → nat(SNAT)** 흐름이에요. 그래서 filter 규칙이 볼 때는 이미 DNAT으로 **목적지가 바뀐 뒤**예요.

### 체인과 규칙: 위에서부터 차례로

**체인**은 규칙의 목록이에요. 훅에 연결된 **기본 체인**(INPUT, FORWARD 등)이 있고, 사용자가 이름을 붙여 만든 **사용자 체인**도 있어요.

```
iptables -A FORWARD -p tcp --dport 22 -s 10.0.0.0/24 -j ACCEPT
         │  │        └──────── 매치(조건) ─────────┘   └ 타깃(처리)
         │  └ 체인 이름
         └ -A: 체인 끝에 추가 (-I: 앞에 끼워 넣기, -D: 지우기)
```

- 규칙은 **위에서부터 한 줄씩** 비교해요. 처음으로 맞은 규칙의 타깃이 **최종 결정**(ACCEPT, DROP, REJECT)이면 거기서 끝나요.
- 아무 규칙도 안 맞으면 기본 체인의 **정책**(policy, `-P`)을 적용해요. 예: `iptables -P FORWARD DROP`.
- 매치는 주소(`-s`, `-d`), 프로토콜(`-p`), 포트, 장치(`-i` 들어온 NIC, `-o` 나갈 NIC), 그리고 `-m` 확장 매치(`conntrack`, `set`, `physdev` 등)로 써요.

### 타깃: 무엇을 할까

| 타깃 | 뜻 |
|---|---|
| `ACCEPT` | 이 체인에서는 통과 (다음 훅·테이블은 계속 거침) |
| `DROP` | 조용히 버림. 보낸 쪽은 타임아웃까지 기다림 |
| `REJECT` | 버리고 거부 응답(ICMP 등)을 돌려줌. 보낸 쪽이 바로 앎 |
| `LOG` / `NFLOG` | 기록만 하고 다음 규칙으로 계속 |
| `-j 사용자체인` | 그 체인으로 점프. 끝까지 결정이 없으면 돌아와서 이어서 평가 |
| `RETURN` | 사용자 체인에서 호출한 곳으로 돌아감 |
| `SNAT` / `MASQUERADE` / `DNAT` | 주소 바꾸기 (nat 테이블, 아래에서) |

사용자 체인은 규칙을 **묶어서 재사용**하고 **불필요한 비교를 건너뛰는** 도구예요. "이 VM으로 가는 패킷이면 그 VM 전용 체인으로 점프"처럼 나무 모양으로 짜면, 다른 VM의 규칙은 아예 비교하지 않아요.

## 3. conntrack: 연결을 기억하는 표

**conntrack**(connection tracking)은 netfilter가 지나가는 흐름마다 **항목 하나**를 만들어 기억하는 기능이에요. 항목에는 양방향 정보가 들어 있어요.

```
tcp  ESTABLISHED  src=10.10.10.5 dst=93.184.216.34 sport=51000 dport=443
                  src=93.184.216.34 dst=203.0.113.7 sport=443 dport=51000
                  └ 원래 방향                         └ 응답이 돌아올 모습(NAT 반영)
```

패킷마다 conntrack이 붙이는 **상태**가 규칙의 매치 조건이 돼요(`-m conntrack --ctstate`).

| 상태 | 뜻 |
|---|---|
| **NEW** | 표에 없는 새 흐름의 첫 패킷 (TCP라면 보통 SYN) |
| **ESTABLISHED** | 이미 양방향으로 오간 흐름에 속한 패킷 |
| **RELATED** | 기존 연결과 관련된 새 흐름 (예: 그 연결에 대한 ICMP 오류) |
| **INVALID** | 어느 흐름에도 맞지 않거나 상태가 말이 안 되는 패킷 (예: SYN 없이 온 ACK) |
| UNTRACKED | raw 테이블에서 추적을 끈 패킷 |

이걸로 **상태 기반**(stateful) 방화벽의 정석 구조가 나와요.

```
-A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   ← 맨 위
-A FORWARD -m conntrack --ctstate INVALID -j DROP
-A FORWARD ... (새 연결에 대한 세부 규칙들)
-P FORWARD DROP
```

- 응답 패킷은 맨 위 한 줄에서 바로 통과해요. 그래서 "안으로 들어오는 건 막고 나가는 건 허용"이라고만 써도, 내가 시작한 연결의 응답은 들어와요.
- 세부 규칙은 **연결의 첫 패킷(NEW)** 에서만 평가돼요. 규칙이 많아도 대부분의 패킷은 conntrack 조회 한 번으로 끝나요.

대가도 있어요. conntrack 항목은 **커널 메모리**를 쓰고, 표 크기에 상한(`nf_conntrack_max`)이 있어요. 연결이 아주 많은 장비에서 표가 가득 차면 **새 연결이 버려져요.** 항목은 프로토콜과 상태별 타임아웃이 지나면 지워져요.

## 4. NAT: conntrack 위에서 주소 바꾸기

**NAT**(Network Address Translation)은 패킷의 주소를 바꿔 쓰는 거예요. 리눅스 NAT는 **흐름의 첫 패킷에서만 nat 테이블 규칙을 보고**, 그 결정을 conntrack 항목에 적어 둬요. 이후 패킷과 **응답 패킷**은 규칙을 다시 보지 않고 conntrack이 알아서 바꾸고 되돌려요.

| 종류 | 바꾸는 것 | 훅 | 쓰임 |
|---|---|---|---|
| **SNAT** | **출발지** 주소(와 포트) | POSTROUTING | 사설망을 고정 공인 IP 뒤에 숨기기 |
| **MASQUERADE** | 출발지를 **나가는 NIC의 현재 주소**로 | POSTROUTING | SNAT와 같지만 주소가 바뀌는 NIC(DHCP 등)에 편리 |
| **DNAT** | **목적지** 주소(와 포트) | PREROUTING (로컬 생성은 OUTPUT) | 포트 포워딩: 바깥 8080 → 안쪽 10.10.10.5:80 |

MASQUERADE의 흐름을 따라가 볼게요. 사설망 `10.10.10.0/24`가 호스트 뒤에 있고, 호스트의 바깥 주소는 `203.0.113.7`이에요.

```
1) VM 10.10.10.5:51000 → 93.184.216.34:443  (SYN)
2) 호스트 FORWARD 통과 → POSTROUTING의 MASQUERADE 규칙에 맞음
3) 출발지를 203.0.113.7:51000 으로 바꿔 내보냄 (포트가 겹치면 다른 포트로)
   conntrack: "203.0.113.7:51000 ↔ 10.10.10.5:51000" 기록
4) 응답 93.184.216.34:443 → 203.0.113.7:51000 도착
5) conntrack이 항목을 찾아 목적지를 10.10.10.5:51000 으로 되돌림 → FORWARD → VM
```

여기서 NAT의 성질이 나와요. **바깥에서 먼저 시작한 연결**은 conntrack 항목이 없어서 누구에게 보낼지 몰라요. 그래서 받으려면 DNAT(포트 포워딩)을 따로 넣어야 해요.

## 5. 브리지와 netfilter: br_netfilter

지금까지는 **IP 계층**(라우팅되는 패킷) 이야기였어요. 그런데 리눅스 **브리지**는 L2 스위치라, 프레임을 MAC만 보고 포트에서 포트로 넘겨요. 라우팅을 안 하니 원래는 **iptables의 훅을 지나지 않아요.** L2 전용 필터인 `ebtables`(브리지 훅)만 있어요.

**`br_netfilter`** 커널 모듈은 이 틈을 메워요. 켜져 있으면 브리지를 지나는 IP 프레임도 iptables의 훅(주로 **FORWARD**)을 거쳐요.

| 설정 | 뜻 |
|---|---|
| `net.bridge.bridge-nf-call-iptables = 1` | 브리지 IPv4 트래픽을 iptables에 보임 (ip6tables용 설정도 따로 있음) |
| `-m physdev --physdev-in/--physdev-out <포트>` | IP 주소가 아니라 **브리지의 어느 포트**로 들어와서 어디로 나가는지로 매치 |

대가는 브리지를 지나는 모든 프레임이 iptables와 conntrack을 거친다는 거예요. CPU를 더 쓰고, 브리지 트래픽도 conntrack 표를 채워요.

## 6. nftables: iptables의 후속

**nftables**는 netfilter 위의 새 규칙 엔진이자 도구(`nft`)예요. 같은 훅과 conntrack을 쓰지만 구조가 달라요.

| 축 | iptables | nftables |
|---|---|---|
| 도구 | `iptables`, `ip6tables`, `arptables`, `ebtables`가 따로 | `nft` 하나. 패밀리(`ip`, `ip6`, `inet`, `arp`, `bridge`, `netdev`)로 구분. `inet`은 IPv4·IPv6를 한 번에 |
| 테이블·체인 | filter/nat 등 **미리 정해진** 테이블과 체인 | **아무것도 없이 시작**. 사용자가 테이블을 만들고, 체인에 훅과 우선순위를 지정 |
| 집합 | 별도 도구 **ipset** 필요 | **set, map이 언어에 내장**. 해시·구간 집합 |
| 규칙 처리 | 커널 안의 고정된 매치 모듈 | 커널 안의 작은 가상 머신이 규칙을 바이트코드로 실행 |
| 갱신 | 규칙 하나 바꿔도 테이블 전체를 다시 올리는 경우가 많음 | 여러 변경을 **원자적으로** 한 번에 적용 |

nftables 규칙은 이렇게 생겼어요.

```
table inet myfw {
    set admins { type ipv4_addr; elements = { 10.0.0.1, 10.0.0.2 } }
    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        ip saddr @admins tcp dport 22 accept
    }
}
```

요즘 배포판의 `iptables` 명령은 **nftables 위의 호환 계층**(iptables-nft)인 경우가 많아요. 명령은 iptables 문법인데 실제 규칙은 nftables로 들어가요. `iptables -V`에 `(nf_tables)`가 붙으면 이쪽, `(legacy)`면 옛 방식이에요. 두 방식을 한 머신에서 섞으면 규칙이 서로 안 보여서 헷갈려요.

**ipset**을 왜 쓰는지도 여기서 정리돼요. 규칙 체인은 한 줄씩 비교하니 주소 100개를 100줄로 쓰면 최악의 경우 100번 비교해요. 집합(ipset, nftables set)은 해시라서 **주소가 몇 개든 조회 한 번**이고, 집합 내용만 바꾸면 규칙을 다시 만들 필요가 없어요.

## 대가: 무엇을 얻고 무엇을 잃나

| 기능 | 얻는 것 | 잃는 것 |
|---|---|---|
| 규칙 체인 | 단순하고 예측 가능한 평가 순서 | 규칙이 길면 선형 비교 비용 |
| 사용자 체인 | 묶음, 재사용, 불필요한 비교 건너뛰기 | 구조가 복잡해져 추적이 어려움 |
| conntrack | 상태 기반 규칙, 첫 패킷만 평가, NAT의 기반 | 메모리, 표 상한, 항목 관리 비용 |
| NAT | 주소 숨기기, 주소 절약 | 바깥에서 먼저 연결 불가(DNAT 필요), 상태 의존 |
| br_netfilter | L2 브리지에서 L3/L4 규칙 | 모든 브리지 프레임이 iptables·conntrack을 거침 |
| nftables | 단일 도구, 내장 집합, 원자적 갱신 | 기존 iptables 기반 도구·지식과의 전환 비용 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| FORWARD 훅, `ip_forward` | [20] 라우팅·NAT 구성에서 호스트가 VM 트래픽을 넘겨주려면 포워딩이 켜져 있어야 해요 |
| MASQUERADE, DNAT, conntrack | [20] `iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o eno1 -j MASQUERADE` 한 줄이 이 글 4절의 흐름이에요. 바깥에서 VM에 접속하려면 DNAT(포트 포워딩)이 필요한 이유도 같아요 |
| br_netfilter, physdev | [22] VM 트래픽은 L2 브리지를 지나니, Proxmox 방화벽은 `bridge-nf-call-iptables`와 `physdev` 매치로 "어느 tap 포트로 나가는지"를 조건으로 써요 |
| 사용자 체인, 점프 | [22] `PVEFW-FORWARD` → `PVEFW-FWBR-IN/OUT` → `tap100i0-IN/OUT`처럼 VM NIC마다 체인을 만들어 점프해요. 보안 그룹도 체인 점프로 바뀌어요 |
| conntrack 상태 | [22] `PVEFW-FORWARD`가 ESTABLISHED/RELATED를 먼저 통과시키고 INVALID를 버려서, VM 규칙은 새 연결의 첫 패킷에서만 평가돼요. `nf_conntrack_max`를 봐야 하는 이유도 여기 있어요 |
| ipset | [22] `[IPSET 이름]`이 커널 ipset이 되고, 규칙은 "이 집합에 속하나?"만 물어요 |
| iptables vs nftables | [22] `pve-firewall`(iptables + ipset + ebtables + fwbr 꼼수)과 `proxmox-firewall`(nftables)의 차이가 이 글 6절의 차이예요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요. 대부분 root 권한이 필요하고, **보기만 하는 명령**이에요. 규칙을 바꾸는 실험은 원격 접속이 끊길 수 있으니 콘솔이 있는 테스트 머신에서 하세요.

```bash
# 1) 지금 쓰는 iptables가 어느 쪽인가
iptables -V
#   → "iptables v1.8.x (nf_tables)"면 nftables 호환 계층, "(legacy)"면 옛 방식이에요.

# 2) filter 테이블 규칙과 카운터
iptables -L -n -v --line-numbers
#   → 체인마다 "Chain FORWARD (policy DROP ...)"처럼 정책이 보이고,
#     규칙마다 pkts/bytes 카운터가 있어요. 카운터가 느는 줄이 실제로 맞고 있는 규칙이에요.

# 3) 규칙 전체를 저장 형식으로 (nat 테이블 포함)
iptables-save | head -40
#   → "*filter", "*nat" 같은 테이블 구획과 "-A 체인 ..." 줄이 보여요.
#     Proxmox 방화벽이 켜진 노드라면 PVEFW- 로 시작하는 체인이 많이 보여요.

# 4) nftables 규칙 전체
nft list ruleset | head -60
#   → table, chain, "type filter hook forward priority ..." 같은 줄이 보여요.
#     iptables-nft를 쓰는 머신이면 iptables 규칙도 여기 nftables 형태로 보여요.

# 5) 포워딩과 br_netfilter
sysctl net.ipv4.ip_forward
lsmod | grep br_netfilter
sysctl net.bridge.bridge-nf-call-iptables
#   → br_netfilter 모듈이 없으면 마지막 설정 자체가 없다고 나와요.

# 6) conntrack 표의 크기와 내용
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
#   → 현재 항목 수와 상한이에요. count가 max에 가까우면 위험 신호예요.
conntrack -L 2>/dev/null | head      # conntrack 패키지 필요
#   → 3절에서 본 형태로, 프로토콜·상태·양방향 주소가 한 줄에 보여요.

# 7) ipset 목록 (ipset 패키지)
ipset list -n
#   → 집합 이름 목록이에요. Proxmox라면 PVEFW- 로 시작하는 이름이 보여요.
```

## 정리

- **netfilter**는 커널 경로 위의 훅 다섯 개(PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING)예요. 나에게 오는 패킷, 넘겨주는 패킷, 내가 보내는 패킷이 각각 다른 훅을 지나요.
- **iptables**는 테이블(filter, nat, mangle, raw) → 체인 → 규칙 → 타깃 구조예요. 규칙은 위에서부터, 첫 결정에서 멈추고, 안 맞으면 정책을 따라요. 사용자 체인으로 나무 모양을 짜요.
- **conntrack**은 흐름마다 상태(NEW, ESTABLISHED, RELATED, INVALID)를 기억해요. 그래서 세부 규칙은 첫 패킷에서만 평가되고, 응답은 자동으로 통과해요. 표 상한을 넘으면 새 연결이 버려져요.
- **NAT**는 첫 패킷에서 결정해 conntrack에 적고 나머지와 응답은 자동 변환해요. SNAT/MASQUERADE는 출발지(POSTROUTING), DNAT는 목적지(PREROUTING)를 바꿔요.
- 브리지 트래픽은 **br_netfilter**가 있어야 iptables를 지나요. **nftables**는 도구를 하나로 합치고 집합을 내장한 후속 엔진이에요.

## 더 읽을거리

- netfilter 프로젝트 문서 (netfilter.org): *Packet Filtering HOWTO*, *NAT HOWTO*, nftables wiki
- 리눅스 man 페이지: `iptables(8)`, `iptables-extensions(8)`, `nft(8)`, `conntrack(8)`, `ipset(8)`
- 리눅스 커널 문서: *Documentation/networking/nf_conntrack-sysctl.rst*

## 관련 글

- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [24] 컨테이너는 가벼운 VM이 아니다
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP


---

# 043. vmbr0의 정체: 커널 안의 스위치와 tap 장치

> 분류: 가상화 · 본편 20 · 원문(티스토리): https://nyam-dh.tistory.com/91

> **한 줄 요약**: Proxmox의 `vmbr0`은 **리눅스 커널 안에 있는 소프트웨어 L2 스위치**이고, VM의 NIC마다 생기는 `tap100i0` 같은 장치는 **한쪽 끝이 QEMU(또는 vhost-net) 손에 쥐어진 가상 랜선**이에요. VM이 보낸 프레임은 virtqueue → tap → bridge의 MAC 학습 표 → 물리 NIC 순서로 흘러가요. 이 구조를 알면 브리지 대신 라우팅이나 NAT를 써야 하는 상황도 원리로 보여요.

## 이 글에서 답할 질문

- VM의 가상 NIC는 호스트 커널에서 무엇으로 보이고, 프레임은 어떻게 그 경계를 넘을까요?
- `vmbr0`은 정확히 무엇을 하고, 왜 호스트 IP가 `eno1`이 아니라 `vmbr0`에 붙어 있을까요?
- 브리지는 처음 보는 MAC 주소를 어떻게 처리할까요?
- 브리지, 라우팅, NAT는 무엇을 기준으로 골라야 할까요? Wi-Fi에서는 왜 브리지가 안 될까요?

## 💡 비유로 먼저 잡기

사무실의 **스위칭 허브**를 떠올려 보세요.

- 허브에는 포트가 여러 개 있고, 컴퓨터마다 랜선으로 꽂혀 있어요. 벽으로 나가는 업링크 포트도 하나 있어요. 이게 **bridge(vmbr0)** 와 **물리 NIC(eno1)** 예요.
- VM은 컴퓨터예요. 그런데 VM은 진짜 랜선을 꽂을 수 없으니, **소프트웨어 랜선**이 필요해요. 한쪽 끝은 허브 포트에 꽂히고, 다른 쪽 끝은 VM을 돌리는 프로그램이 쥐고 있어요. 이게 **tap 장치**예요.
- 똑똑한 허브(스위치)는 "어느 포트 뒤에 어떤 MAC이 있는지"를 스스로 배워요. 처음 보는 목적지면 모든 포트로 뿌리고, 답이 오면 기억해요. 이게 **MAC 학습과 FDB**예요.

비유가 깨지는 지점도 있어요. 호스트 자신도 이 허브에 꽂힌 **한 대의 컴퓨터**로 참여해요. 진짜 사무실 허브에는 그런 포트가 없죠. 이 "호스트 자신의 포트"가 `vmbr0`에 IP를 주는 이유예요.

## 문제: VM의 NIC는 어디에 꽂혀야 하나

[05] KVM과 QEMU, I/O 가상화에서 봤듯이, 게스트가 보는 NIC(virtio-net, e1000)는 QEMU가 만든 **가짜 장치**예요. 게스트가 이 장치로 프레임을 보내면, 결국 누군가가 그 프레임을 받아서 **호스트의 진짜 네트워크**로 보내야 해요.

여기서 두 가지 질문이 생겨요.

1. **경계 넘기**: QEMU는 사용자 공간 프로그램이에요. 이더넷 프레임을 통째로 커널 네트워크 스택에 "들어온 패킷"으로 넣으려면 어떤 통로가 필요할까요? 일반 소켓은 IP 패킷이나 TCP 스트림을 다루지, **이더넷 프레임**을 다루지 않아요.
2. **연결 방식**: 커널에 들어온 VM의 프레임을 바깥 네트워크와 어떤 관계로 이을까요? VM이 바깥 LAN에 **직접 꽂힌 것처럼** 보이게 할까요(L2), 호스트가 **라우터**가 되어 줄까요(L3), 호스트 주소 뒤에 **숨길까요**(NAT)?

1번의 답이 **tap**이고, 2번의 기본 답이 **Linux bridge**예요.

## tap: 사용자 공간에 손잡이가 달린 NIC

### TUN/TAP의 원리

리눅스의 TUN/TAP 드라이버는 **한쪽은 네트워크 인터페이스, 다른 쪽은 파일 디스크립터**인 가상 장치를 만들어요.

- 프로그램이 `/dev/net/tun`을 열고 ioctl(`TUNSETIFF`)로 "TAP 모드로 이런 이름의 인터페이스를 만들어 줘"라고 요청해요.
- 그러면 커널에 `tap100i0` 같은 **진짜 네트워크 인터페이스**가 생기고, 프로그램 손에는 그 인터페이스와 연결된 **fd**가 남아요.
- 프로그램이 fd에 이더넷 프레임을 `write()`하면, 커널 입장에서는 **그 인터페이스로 프레임이 수신된 것**처럼 처리돼요.
- 커널이 그 인터페이스로 프레임을 **송신**하면, 프로그램이 fd에서 `read()`로 꺼낼 수 있어요.

TUN과 TAP의 차이는 다루는 층이에요.

| | TUN | TAP |
|---|---|---|
| 다루는 단위 | IP 패킷 (L3) | 이더넷 프레임 (L2) |
| MAC 주소 | 없음 | 있음 |
| 브리지에 꽂기 | 불가 (L2가 없으니까) | 가능 |
| 주 용도 | VPN(WireGuard 등 L3 터널) | VM NIC, L2 VPN |

VM은 게스트 OS가 직접 ARP를 하고 이더넷 프레임을 만드니까 **TAP**이어야 해요.

### Proxmox의 tap 이름과 연결

Proxmox는 VM 설정의 `net0`, `net1` ...마다 tap 장치를 하나씩 만들어요. 이름 규칙은 `tap<VMID>i<번호>`예요. VM 100의 `net0`이면 `tap100i0`이에요. VM을 시작할 때 QEMU가 tap을 열고, Proxmox의 네트워크 스크립트가 그 tap을 설정에 적힌 브리지(`bridge=vmbr0`)의 포트로 꽂아요.

### vhost-net: QEMU를 건너뛰는 지름길

tap의 fd를 QEMU가 쥐고 있다면, 프레임 하나가 이렇게 움직여요.

```
게스트 virtqueue → (kick) → QEMU 스레드가 깨어남 → 버퍼를 읽어 tap fd에 write()
                → 커널 네트워크 스택
```

프레임마다 **커널 → 사용자 공간(QEMU) → 커널**을 왕복해요. 문맥 전환과 복사가 비싸요.

그래서 **vhost-net**이 생겼어요. 커널 모듈이 `/dev/vhost-net` 장치를 제공하고, QEMU는 "이 virtqueue와 이 tap fd를 연결해 줘"라고 커널에 맡겨요. 그 뒤로는 **커널 스레드(`vhost-<QEMU PID>`)** 가 게스트 메모리의 virtqueue에서 버퍼를 직접 꺼내 tap에 넣고, 반대 방향도 직접 처리해요. 게스트 알림은 ioeventfd로, 게스트로의 인터럽트는 irqfd로 처리해서 **데이터 경로에서 QEMU가 빠져요**.

> 📌 **ioeventfd / irqfd**: 둘 다 KVM이 eventfd(커널이 주는 신호용 fd)를 통로로 쓰는 장치예요. **ioeventfd**는 "게스트가 이 주소에 쓰면(kick) VM exit를 QEMU까지 올리지 말고 이 eventfd만 울려 줘", **irqfd**는 "이 eventfd가 울리면 게스트에 이 인터럽트를 넣어 줘"예요. 자세한 건 [05] KVM과 QEMU, I/O 가상화와 [07] virtio 깊이 보기에서 다뤄요.

 QEMU는 설정과 제어만 맡아요. virtio-net을 쓰는 Proxmox VM은 호스트에 vhost-net이 있으면 기본으로 이걸 써요. 동작의 세부(virtqueue 구조, 알림 억제)는 [07] virtio 깊이 보기에서 다뤄요.

## Linux bridge: 커널 안의 L2 스위치

![VM이 보낸 프레임이 바깥 스위치까지 가는 길](assets/20-linux-bridge-and-tap/packet-path.png)

### bridge가 하는 일

Linux bridge는 커널 안에 구현된 **IEEE 802.1D 방식의 투명 브리지**, 즉 L2 스위치예요. 인터페이스를 bridge의 **포트**로 넣으면(enslave), 그 인터페이스로 들어오는 모든 프레임을 **bridge가 먼저 가로채요.** 구현으로 보면 bridge는 포트 인터페이스에 수신 처리기(rx handler)를 걸어 둬요. 그래서 프레임이 그 인터페이스의 일반 IP 스택으로 올라가기 전에 bridge의 전달 로직으로 들어가요.

프레임 하나를 받으면 bridge는 두 가지를 해요.

**① 학습 (learning)**

프레임의 **출발지 MAC**과 **들어온 포트**를 **FDB(Forwarding Database)** 에 기록해요. "MAC `bc:24:11:aa:00:01`은 `tap100i0` 뒤에 있다." 기록에는 시각도 함께 남고, 일정 시간(기본 300초) 동안 그 MAC에서 프레임이 다시 오지 않으면 지워져요(aging). VM이 다른 호스트로 마이그레이션되거나 케이블이 옮겨지면 옛 기록이 자연스럽게 사라지게 하려는 장치예요.

**② 전달 (forwarding)**

프레임의 **목적지 MAC**을 FDB에서 찾아요.

| 목적지 | 처리 |
|---|---|
| FDB에 있는 유니캐스트 MAC | 그 포트로만 내보냄. 들어온 포트와 같으면 버림 |
| FDB에 없는 유니캐스트 MAC | **들어온 포트를 뺀 모든 포트로 flood** |
| 브로드캐스트(ff:ff:ff:ff:ff:ff), 멀티캐스트 | 모든 포트로 flood (멀티캐스트는 IGMP snooping 설정에 따라 다름) |
| bridge 자신의 MAC | 호스트의 IP 스택으로 올림 (local delivery) |

처음 보는 목적지에 대한 flood가 이상해 보일 수 있지만, 이게 학습을 가능하게 해요. 목적지 장비가 답장을 보내면 그 답장의 **출발지 MAC**으로 위치를 배우니까요. 그 뒤로는 그 포트로만 보내요.

### 호스트 IP가 vmbr0에 붙는 이유

기본 Proxmox 설정을 보면 `eno1`에는 IP가 없고 `vmbr0`에 IP가 있어요.

```
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.10.2/24
        gateway 192.168.10.1
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0
```

이유는 앞의 "가로채기"예요. `eno1`이 bridge의 포트가 되는 순간, `eno1`로 들어오는 프레임은 전부 bridge가 먼저 가져가요. `eno1`에 IP를 붙여 봐야 그 IP로 오는 패킷이 `eno1`의 IP 스택까지 올라오지 않아요.

그래서 리눅스는 bridge 장치 자체(`vmbr0`)를 **호스트가 bridge에 참여하는 포트**로 써요. `vmbr0`은 자기 MAC을 가지고, 목적지가 그 MAC인 프레임은 호스트 IP 스택으로 올라가요. 호스트는 bridge에 꽂힌 **또 하나의 컴퓨터**인 셈이에요. 그래서 호스트와 VM은 같은 LAN에 나란히 있는 이웃처럼 보여요.

### 물리 NIC는 왜 promiscuous가 되나

평소 NIC는 **자기 MAC이 목적지인 프레임**(과 브로드캐스트·구독한 멀티캐스트)만 받아요. 그런데 bridge의 업링크가 된 `eno1`은 VM들의 MAC으로 오는 프레임도 받아야 해요. 그래서 bridge는 포트를 보통 **promiscuous 모드**로 바꿔요. 이건 뒤에서 볼 "업링크가 여러 MAC을 허용해야 한다"는 조건과 이어져요.

### bridge-stp off, bridge-fd 0의 의미

- **STP(Spanning Tree Protocol)** 는 스위치가 고리 모양으로 연결됐을 때 브로드캐스트가 무한히 도는 걸 막는 프로토콜이에요. 켜 두면 포트가 처음 올라올 때 **고리가 없는지 확인하는 대기 단계**를 거쳐요.
- **forward delay(`bridge-fd`)** 는 그 대기 단계의 길이예요.

VM을 켤 때마다 tap 포트가 새로 올라와요. STP 대기를 거치면 VM이 부팅 직후 한동안 네트워크를 못 쓸 수 있어요. 일반적인 Proxmox 호스트는 bridge에 업링크가 하나뿐이라 bridge 안에서 고리가 생길 일이 없으니, STP를 끄고 대기를 0으로 둬요. 고리 방지는 바깥 물리 스위치가 맡아요.

## 경로 전체: 송신과 수신

**VM → 바깥 (송신)**

1. 게스트가 이더넷 프레임을 만들고 virtio-net TX virtqueue에 넣은 뒤 kick해요.
2. ioeventfd가 vhost-net 커널 스레드를 깨워요.
3. vhost-net이 버퍼를 꺼내 `tap100i0`에 넣어요. 커널 입장에서는 `tap100i0`에서 **수신**된 프레임이에요.
4. `tap100i0`은 `vmbr0`의 포트라서 bridge가 가로채요. 출발지 MAC을 학습해요.
5. 목적지 MAC을 FDB에서 찾아요. 게이트웨이 MAC이 `eno1` 뒤에 있다고 배워 뒀다면 `eno1`로 내보내요.
6. `eno1` 드라이버가 물리 NIC로 송신해요.

**바깥 → VM (수신)**

1. `eno1`이 프레임을 받아요(promiscuous라서 VM MAC도 받아요).
2. bridge가 가로채 목적지 MAC을 찾아요. `tap100i0`이에요.
3. bridge가 `tap100i0`으로 **송신**해요.
4. tap의 다른 쪽 끝을 쥔 vhost-net이 프레임을 꺼내 게스트의 RX virtqueue에 넣어요.
5. irqfd로 게스트에 인터럽트를 넣어요. 게스트 드라이버가 프레임을 받아 올려요.

> 💡 같은 호스트의 VM 100과 VM 101이 통신하면, 프레임은 `tap100i0` → bridge → `tap101i0`로 가고 **물리 NIC를 전혀 거치지 않아요.** 그래서 같은 호스트 VM끼리는 물리 NIC 속도보다 빠를 수 있어요. CPU가 복사 속도의 한계예요.

### 방화벽을 켜면 경로가 달라진다

VM NIC에 `firewall=1`을 켜면 Proxmox(iptables 기반 방화벽 기준)는 tap을 vmbr0에 바로 꽂지 않고, 중간에 **VM 전용 작은 bridge(`fwbr100i0`)** 와 **veth 쌍(`fwln100i0` ↔ `fwpr100p0`)** 을 끼워 넣어요. 그래서 `bridge link`에 이 이름들이 보여요. 왜 이렇게 하는지는 [22] Proxmox 방화벽에서 다뤄요.

## 분류 기준: 브리지 vs 라우팅 vs NAT

![VM을 바깥 네트워크에 잇는 세 가지 방법](assets/20-linux-bridge-and-tap/bridge-route-nat.png)

세 방식은 **"바깥 네트워크가 VM을 무엇으로 보느냐"** 로 갈려요.

| | 브리지 (L2) | 라우팅 (L3) | NAT (마스커레이드) |
|---|---|---|---|
| 바깥에서 보이는 것 | VM의 **MAC과 IP** | 호스트 MAC, VM의 **IP** | 호스트의 IP만 |
| 호스트의 역할 | 스위치 | 라우터 | 주소를 바꿔 주는 공유기 |
| VM의 IP | 바깥 LAN 대역 (LAN DHCP 가능) | 호스트에 라우팅된 별도 대역 | 사설 대역 |
| 바깥에서 VM으로 접속 | 바로 가능 | 바로 가능 | 포트 포워딩(DNAT) 필요 |
| 업링크 요구 조건 | **여러 MAC을 받아 줘야 함** | MAC 하나면 됨 | MAC 하나, IP 하나면 됨 |
| 비용 | 가장 적음 (학습·조회만) | 라우팅 조회, TTL 감소 | + 연결 추적(conntrack) 상태 유지 |

### 브리지가 안 되는 상황 1: 업링크가 MAC 하나만 허용할 때

브리지는 VM의 MAC을 그대로 바깥으로 내보내요. 그런데 어떤 네트워크는 **포트당 MAC 하나만** 허용해요.

- 많은 서버 호스팅 업체는 서버 포트에서 **등록된 MAC 외의 프레임을 차단**해요. VM MAC이 나가면 막히거나 경고를 받아요.
- 스위치의 포트 보안(port security)이 MAC 수를 제한하는 경우도 같아요.

### 브리지가 안 되는 상황 2: Wi-Fi 업링크

Wi-Fi 클라이언트(station)로 AP에 붙은 NIC는 bridge 포트로 잘 동작하지 않아요. 원리는 802.11의 주소 체계예요. 일반적인 station → AP 프레임에는 주소가 세 개만 들어가고, AP는 **자기에게 연결(association)된 station의 MAC**에서 온 프레임만 받아들여요. VM의 MAC을 출발지로 단 프레임은 AP 입장에서 연결되지 않은 장치가 보낸 것이라 버려져요. (4주소 모드나 특수한 AP 설정으로 우회할 수는 있지만 일반적인 환경은 아니에요.)

이 두 상황에서는 **바깥에 호스트 MAC 하나만 보이게** 해야 해요. 그게 라우팅과 NAT예요.

### 라우팅 구성

VM에 줄 IP 대역이 따로 있을 때 써요. Proxmox 관리자 가이드의 예시는 이런 형태예요. (가이드의 인터페이스 이름은 이 글 전체에 맞춰 `eno1`로 바꿨어요.)

```
auto eno1
iface eno1 inet static
        address  198.51.100.5/29
        gateway  198.51.100.1
        post-up echo 1 > /proc/sys/net/ipv4/ip_forward
        post-up echo 1 > /proc/sys/net/ipv4/conf/eno1/proxy_arp

auto vmbr0
iface vmbr0 inet static
        address  203.0.113.17/28
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```

- `vmbr0`에 **물리 포트가 없어요(`bridge-ports none`).** VM들끼리와 호스트만 연결된 내부 스위치예요.
- `ip_forward`로 호스트가 `eno1`과 `vmbr0` 사이에서 IP 패킷을 **라우팅**해요.
- `proxy_arp`는 바깥 게이트웨이가 "203.0.113.18 누구야?"라고 ARP로 물을 때 **호스트가 자기 MAC으로 대신 답하게** 해요. 그러면 바깥에서는 VM IP로 가는 모든 패킷이 호스트 MAC으로 오고, 호스트가 `vmbr0`으로 넘겨줘요. 업링크에는 호스트 MAC 하나만 보여요.

### NAT 구성

IP가 호스트 하나뿐일 때 써요. 관리자 가이드 예시예요.

> 📌 **conntrack(연결 추적)**: 커널 netfilter가 지나가는 연결마다 "누가 누구의 몇 번 포트와 통신 중인지"를 표로 기억하는 기능이에요. **SNAT/MASQUERADE**는 나가는 패킷의 **출발지** 주소를, **DNAT**는 들어오는 패킷의 **목적지** 주소를 바꿔요. 포트 포워딩이 DNAT예요.


```
auto vmbr0
iface vmbr0 inet static
        address  10.10.10.1/24
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
        post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o eno1 -j MASQUERADE
        post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o eno1 -j MASQUERADE
```

**MASQUERADE**는 VM이 보낸 패킷이 `eno1`으로 나갈 때 **출발지 IP를 호스트 IP로 바꿔요.** 커널의 연결 추적(conntrack)이 "어느 VM의 어느 포트가 바깥 어디와 연결 중인지"를 기억해 두었다가, 답장이 오면 목적지를 원래 VM으로 되돌려요. 그래서 바깥에서 먼저 시작하는 연결은 받을 수 없고, 받으려면 DNAT(포트 포워딩) 규칙을 따로 넣어야 해요. VM은 `10.10.10.1`을 게이트웨이로 쓰고, 이 구성에서는 DHCP 서버가 없으니 IP를 직접 넣거나 cloud-init 등으로 넣어요.

> 💡 QEMU 자체에도 "user 네트워킹"(SLIRP 계열)이라는 NAT가 있어요. tap 없이 QEMU가 사용자 공간에서 TCP/IP를 흉내 내는 방식이라 느리고 기능이 제한돼요. Proxmox 관리자 가이드도 이걸 테스트용으로만 언급하고, GUI에서는 고를 수 없어요. 위의 NAT는 **호스트 커널의 netfilter**가 하는 NAT라 전혀 다른 것이에요.

### 왜 기본값이 브리지인가

- **가장 투명해요.** VM이 물리 서버와 똑같이 LAN에 참여해요. DHCP, 브로드캐스트 기반 서비스 발견, IPv6 SLAAC가 그대로 동작해요.
- **가장 싸요.** MAC 조회만 하고 상태(conntrack)를 유지하지 않아요.
- **마이그레이션이 자연스러워요.** VM이 다른 노드로 옮겨가도 같은 L2에 있으니 IP를 바꿀 필요가 없고, 바깥 스위치는 새 포트에서 VM MAC을 다시 배우면 돼요. ([30] 라이브 마이그레이션의 원리)

대가는 **바깥 L2를 VM과 공유한다**는 점이에요. VM이 브로드캐스트를 많이 보내면 LAN 전체가 영향을 받고, VM이 다른 MAC이나 IP를 사칭하는 것도 기본으로는 막지 않아요. 이걸 다루는 게 [21] VLAN과 bond(분리)와 [22] Proxmox 방화벽(필터링)이에요.

## Proxmox에서는

| 위치 | 의미 |
|---|---|
| `/etc/network/interfaces` | bridge, bond, VLAN 정의. Proxmox는 **ifupdown2**를 써서 `ifreload -a`로 재부팅 없이 적용 |
| GUI: 노드 → System → Network | 위 파일을 편집하는 화면. 변경은 `/etc/network/interfaces.new`에 먼저 쓰이고 "Apply Configuration"으로 반영 |
| `/etc/pve/qemu-server/<VMID>.conf`의 `net0:` | VM NIC 설정 |

VM NIC 설정은 이렇게 생겼어요.

```
net0: virtio=BC:24:11:AA:00:01,bridge=vmbr0,firewall=1
```

- `virtio=<MAC>`: NIC 모델과 MAC이에요. Proxmox는 NIC마다 MAC을 무작위로 만들어 줘요. 같은 L2에 같은 MAC이 두 개 있으면 FDB가 계속 뒤바뀌어 통신이 깨지니, VM을 복제할 때 MAC이 겹치지 않게 하는 게 중요해요.
- `bridge=vmbr0`: 이 NIC의 tap을 꽂을 bridge예요.
- `firewall=1`: 위에서 본 fwbr 구조를 끼울지 여부예요.
- 그 밖에 `tag=`(VLAN), `trunks=`, `queues=`(멀티큐), `rate=`(대역폭 제한) 같은 옵션이 있어요. VLAN은 [21]편에서 봐요.

## 직접 확인해 보기

```bash
# 1) bridge와 포트 구성 보기
bridge link show
#   → "tap100i0: ... master vmbr0 state forwarding" 같은 줄이 포트마다 나와요.
#     master 뒤가 그 포트가 꽂힌 bridge예요. eno1도 같은 형태로 보여요.
#     firewall=1인 NIC라면 tap100i0의 master가 vmbr0이 아니라 fwbr100i0으로 보여요.
```

```bash
# 2) tap 장치의 정체
ip -d link show tap100i0
#   → 상세 출력에 "tun type tap" 같은 표시가 있으면 TAP 장치예요.
#     "master vmbr0"(또는 fwbr...)으로 어느 bridge의 포트인지도 보여요.
#     MAC 주소는 VM 안의 NIC MAC과 다를 수 있어요. tap은 "랜선의 호스트 쪽 끝"이라
#     VM의 MAC은 tap을 지나가는 프레임의 출발지로만 등장해요.
```

```bash
# 3) MAC 학습 표(FDB) 보기
bridge fdb show br vmbr0 | grep -v permanent
#   → "<MAC> dev tap100i0 master vmbr0" 형태로, 학습된 MAC과 그 포트가 나와요.
#     VM 안의 NIC MAC(net0의 MAC)이 tap100i0 쪽에 학습돼 있는지 확인해 보세요.
#     permanent 항목은 포트 자신의 MAC처럼 고정된 것이라 걸러냈어요.
cat /sys/class/net/vmbr0/bridge/ageing_time
#   → 학습 기록의 수명이에요. 초가 아니라 1/100초 단위로 나와요. 기본 300초면 30000이에요.
```

```bash
# 4) vhost-net이 데이터 경로를 맡고 있는지
ps -ef | grep '\[vhost-'
#   → "[vhost-<QEMU PID>]" 형태의 커널 스레드가 보여요. PID가 VM의 QEMU PID
#     (cat /var/run/qemu-server/100.pid)와 같으면, 그 VM의 virtio-net 데이터 경로를
#     커널이 직접 처리하고 있다는 뜻이에요.
```

```bash
# 5) tap에서 프레임 보기 (MAC 헤더 포함)
tcpdump -i tap100i0 -e -n -c 10
#   → -e 옵션으로 각 줄 앞에 "출발지 MAC > 목적지 MAC"이 찍혀요.
#     VM에서 ping을 하면 ARP 요청(목적지 ff:ff:ff:ff:ff:ff)이 먼저 보이고,
#     답장이 온 뒤부터는 유니캐스트로 바뀌어요. 위에서 본 flood → 학습 과정이에요.
```

**실험 추천: flood 눈으로 보기.** 같은 호스트에 VM 두 개(100, 101)를 띄우고 `tcpdump -i tap101i0 -e -n arp`를 켜 두세요. VM 100에서 아직 통신한 적 없는 IP로 ping을 보내면, VM 100의 ARP 브로드캐스트가 VM 101의 tap에도 나타나요. bridge가 브로드캐스트를 모든 포트로 flood하기 때문이에요. 그다음 VM 100 → 게이트웨이 유니캐스트는 `tap101i0`에 나타나지 않아요. FDB가 게이트웨이 위치를 이미 배웠으니까요.

## 정리

- **tap**은 한쪽은 네트워크 인터페이스, 다른 쪽은 fd인 가상 장치예요. Proxmox는 NIC마다 `tap<VMID>i<N>`을 만들고, vhost-net이 그 fd를 커널 안에서 직접 다뤄 QEMU를 데이터 경로에서 빼요.
- **Linux bridge(vmbr0)** 는 커널 안의 L2 스위치예요. 출발지 MAC으로 **학습**하고, 목적지 MAC으로 **전달**하며, 모르는 목적지는 **flood**해요.
- 포트가 된 `eno1`의 프레임은 bridge가 먼저 가로채요. 그래서 호스트 IP는 bridge 자신(`vmbr0`)에 붙고, 호스트는 bridge에 꽂힌 한 대의 컴퓨터가 돼요.
- 브리지·라우팅·NAT는 **바깥이 VM을 MAC으로 보느냐, IP로 보느냐, 안 보느냐**로 갈려요. 업링크가 MAC 하나만 허용하면(호스팅 업체, Wi-Fi) 라우팅이나 NAT를 써요.

## 더 읽을거리

- Linux 커널 문서: *Universal TUN/TAP device driver* (Documentation/networking/tuntap.rst)
- Linux 커널 문서: *Ethernet Bridging* (Documentation/networking/bridge.rst)
- IEEE 802.1D (MAC 브리지, 학습과 STP)
- Proxmox VE 관리자 가이드: *Network Configuration* (기본 브리지, 라우팅, NAT 예시)
- `bridge(8)`, `ip-link(8)` 매뉴얼

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B14] 리눅스 패킷 필터: netfilter, iptables, nftables
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [23] VXLAN과 EVPN, 노드를 넘는 가상 스위치
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법


---

# 044. VLAN과 bond: 랜선 하나로 여럿, 둘로 하나

> 분류: 가상화 · 본편 21 · 원문(티스토리): https://nyam-dh.tistory.com/92

> **한 줄 요약**: VLAN은 **프레임에 4바이트 번호표를 붙여 랜선 하나를 여러 개의 독립된 L2 네트워크로 나누는 기술**이고, bond는 **랜선 여러 개를 하나의 인터페이스로 묶어 장애에 대비하거나 대역폭을 늘리는 기술**이에요. 방향은 반대지만 둘 다 "물리 배선과 논리 네트워크를 분리"한다는 같은 목적을 가져요. Proxmox에서는 보통 `bond0` 위에 VLAN-aware `vmbr0`을 올리는 형태로 함께 써요.

## 이 글에서 답할 질문

- VLAN 태그는 프레임의 어디에 붙고, 누가 붙이고 누가 뗄까요?
- Proxmox에서 VM NIC에 `tag=10`을 주면 커널 안에서 무슨 일이 일어날까요? "VLAN aware" 체크는 무엇을 바꿀까요?
- bond 모드는 7가지나 되는데 무엇을 기준으로 나뉠까요?
- LACP로 1Gbps 두 개를 묶었는데 파일 복사가 왜 1Gbps에서 멈출까요?

## 💡 비유로 먼저 잡기

**고속도로**를 떠올려 보세요.

- **VLAN**은 하나의 도로에 다니는 차마다 **색깔 스티커**를 붙이는 거예요. 빨간 스티커 차는 빨간 출구로만, 파란 스티커 차는 파란 출구로만 나갈 수 있어요. 도로는 하나인데 서로 다른 목적지로 가는 교통이 섞이지 않아요. 진입로(액세스 포트)에서 스티커를 붙이고, 출구에서 떼요.
- **bond**는 같은 목적지로 가는 **차선을 여러 개** 까는 거예요. 한 차선이 막히면 다른 차선으로 가요(장애 대비). 차가 많으면 여러 차선에 나눠 달려요(대역폭). 하지만 **차 한 대가 두 차선을 동시에 달릴 수는 없어요.**

마지막 문장이 비유가 깨지지 않는 지점이자 bond의 핵심 한계예요. 비유가 깨지는 지점도 있어요. 고속도로는 운전자가 차선을 고르지만, bond에서는 **보내는 쪽(호스트와 스위치 각각)** 이 정해진 규칙으로 차선을 골라요. 그래서 갈 때와 올 때 다른 차선을 탈 수 있어요.

## 1부. VLAN

### 문제: 스위치 하나 = 브로드캐스트 도메인 하나

[20] Linux bridge와 tap에서 봤듯이 L2 스위치(bridge 포함)는 **모르는 목적지와 브로드캐스트를 모든 포트로 뿌려요.** 그래서 한 스위치에 연결된 장비들은 모두 하나의 **브로드캐스트 도메인**에 있어요.

이게 문제가 되는 상황은 흔해요.

- **보안**: 관리망, 서비스망, 게스트 Wi-Fi가 같은 L2에 있으면 ARP 스푸핑이나 스니핑으로 서로를 들여다볼 수 있어요.
- **규모**: 장비가 많아질수록 브로드캐스트(ARP, DHCP 등)가 모든 장비의 CPU를 깨워요.
- **분리 요구**: Proxmox 클러스터에서는 관리망, 스토리지망(Ceph), 클러스터 통신(Corosync), VM 서비스망을 나누고 싶어요.

가장 단순한 해결은 **망마다 스위치와 랜선을 따로** 까는 거예요. 하지만 망이 10개면 서버마다 NIC 10개, 스위치 10대가 필요해요. 그래서 나온 게 **VLAN(Virtual LAN)** 이에요. 물리 스위치 하나와 랜선 하나를 여러 개의 **논리적으로 독립된 L2 네트워크**로 나눠요.

### 원리: 프레임에 번호표를 붙인다 (IEEE 802.1Q)

![VLAN 태그와 VLAN-aware 브리지의 포트 표](assets/21-vlan-and-bond/vlan-aware-bridge.png)

IEEE 802.1Q는 이더넷 프레임의 **출발지 MAC 바로 뒤에 4바이트 태그**를 끼워 넣어요.

| 필드 | 크기 | 의미 |
|---|---|---|
| TPID | 16비트 | 값 `0x8100`. 원래 EtherType이 오던 자리라서, 이 값을 보면 "태그가 있는 프레임"임을 알아요 |
| PCP | 3비트 | 우선순위(0~7). QoS에 써요 (IEEE 802.1p) |
| DEI | 1비트 | 혼잡할 때 먼저 버려도 되는 프레임 표시 |
| VID | 12비트 | **VLAN 번호.** 0과 4095는 예약이라 실제로는 **1~4094**를 써요 |

태그가 원래 EtherType 자리에 들어가고 원래 EtherType은 태그 뒤로 밀려나요. 그래서 VLAN을 모르는 장비는 이 프레임을 "EtherType 0x8100이라는 모르는 프로토콜"로 보고 무시해요. 이게 802.1Q가 기존 장비와 공존하는 방법이에요. 대가로 프레임이 4바이트 커져요. 그래서 802.1Q를 지원하는 장비는 최대 프레임 크기를 그만큼 늘려 처리해요. 게스트 입장의 IP MTU 1500은 그대로예요.

### 액세스 포트와 트렁크 포트

스위치 포트는 태그를 다루는 방식에 따라 두 종류예요. 표를 보기 전에 용어 하나만 잡고 가요.

> 📌 **PVID(Port VLAN ID)**: 포트로 **태그 없는 프레임**이 들어왔을 때 붙일 기본 VLAN 번호예요. "태그가 없으면 이 VLAN 소속으로 친다"는 포트별 기본값이에요.

| | 액세스(access) 포트 | 트렁크(trunk) 포트 |
|---|---|---|
| 소속 VLAN | 하나 | 여러 개 |
| 들어올 때 | 태그 없는 프레임에 **포트의 VLAN(PVID)** 을 붙임 | 태그를 보고 VLAN 판단 |
| 나갈 때 | **태그를 떼고** 내보냄 | 태그를 단 채로 내보냄 |
| 연결 대상 | VLAN을 모르는 일반 장비 (PC, VM) | 스위치끼리, 하이퍼바이저 업링크 |

트렁크에서도 VLAN 하나는 **태그 없이** 다니게 할 수 있어요. 이걸 **네이티브 VLAN**(또는 untagged VLAN)이라고 해요. 들어온 태그 없는 프레임은 이 VLAN으로 간주해요.

핵심은 **게스트는 VLAN을 몰라도 된다**는 점이에요. 액세스 포트에 꽂힌 장비는 평범한 프레임을 보내고, 태그는 포트가 붙이고 떼요.

### VLAN이 갈라놓는 것: FDB와 flood 범위

VLAN을 지원하는 스위치는 내부적으로 **VLAN마다 따로 노는 스위치**처럼 동작해요.

- **flood 범위**: VLAN 10의 브로드캐스트는 **VLAN 10에 속한 포트로만** 퍼져요.
- **FDB**: MAC 학습과 조회를 **(MAC, VLAN) 쌍**으로 해요. 같은 MAC이 서로 다른 VLAN에 있어도 따로 기록돼요.

그래서 VLAN 10과 VLAN 20 사이에는 L2 경로가 아예 없어요. 둘이 통신하려면 **라우터(L3)** 를 거쳐야 하고, 그 라우터에서 방화벽 정책을 걸 수 있어요. VLAN은 **L2 수준의 격리**이고, 그 사이의 통제는 L3의 몫이에요.

### Proxmox에서 VLAN을 구현하는 두 가지 구조

Proxmox에서 VM을 VLAN에 넣는 방법은 VM NIC 설정의 `tag=` 하나예요. 하지만 그 뒤에서 커널이 만드는 구조는 **브리지가 VLAN-aware인지**에 따라 완전히 달라요.

![Proxmox에서 VM을 VLAN에 넣는 두 가지 구조](assets/21-vlan-and-bond/vlan-two-ways.png)

#### 방법 1: VLAN-aware 브리지

리눅스 bridge에는 **VLAN 필터링** 기능이 있어요. 켜면 bridge가 **포트마다 VLAN 표**를 가지고, 위에서 본 스위치처럼 동작해요. Proxmox 관리자 가이드의 예시는 이래요.

```
auto vmbr0
iface vmbr0 inet manual
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
```

- `bridge-vlan-aware yes`: VLAN 필터링을 켜요. GUI의 "VLAN aware" 체크박스예요.
- `bridge-vids 2-4094`: 업링크 포트(`eno1`)가 **태그를 단 채로 통과시킬 VLAN 범위**예요.

왜 2부터일까요? 리눅스 bridge는 VLAN 필터링을 켜면 **모든 포트를 기본적으로 VLAN 1의 태그 없는(untagged) 멤버**로 둬요. 즉 VLAN 1은 이미 "네이티브 VLAN"으로 쓰이고 있어서, 태그 있는 VLAN 범위는 2부터 잡는 거예요.

VM NIC에 `tag=10`을 주고 VM을 켜면, Proxmox는 그 VM의 tap 포트를 **VLAN 10의 액세스 포트**로 설정해요. 즉 tap 포트의 VLAN 표에 "VLAN 10, PVID, 나갈 때 태그 뗌"이 들어가요. 그러면 프레임은 이렇게 흘러요.

1. VM은 태그 없는 프레임을 보내요.
2. tap 포트로 들어올 때 bridge가 **PVID 10**을 붙여요. 이제 bridge 안에서 이 프레임은 VLAN 10 소속이에요.
3. bridge가 (목적지 MAC, VLAN 10)으로 FDB를 조회하고, **VLAN 10 멤버 포트로만** 보내요.
4. `eno1`로 나갈 때는 VLAN 10이 태그 있는 멤버이므로 **802.1Q 태그를 단 채로** 나가요.
5. 바깥 스위치 포트는 VLAN 10을 허용하는 트렁크여야 해요.

`tag=`가 없는 VM NIC는 어떨까요? Proxmox(pve-common의 브리지 포트 설정 코드)는 이런 tap 포트를 **VLAN 1의 태그 없는 멤버(PVID 1)** 로 두는 동시에, **VID 2-4094 전체를 태그 있는 멤버**로도 넣어요. 그래서 이 VM이 평범한 프레임을 보내면 VLAN 1, 즉 업링크에서는 **바깥 스위치 포트의 네이티브 VLAN**에 붙어요.

> ⚠️ **보안 주의**: 거꾸로 말하면 `tag=` 없는 VM은 사실상 **2-4094 전체 트렁크**예요. 게스트가 직접 802.1Q 태그를 단 프레임을 보내면 업링크가 허용하는 **아무 VLAN에나** 들어갈 수 있어요. 이 2-4094는 코드에 고정된 값이라 브리지의 `bridge-vids`를 줄여도 tap 포트에는 반영되지 않아요. 믿을 수 없는 게스트에는 반드시 `tag=`를 주거나, `trunks=`로 필요한 VID만 허용하세요.

#### VM에 트렁크 주기: trunks=

VM이 직접 여러 VLAN을 다뤄야 할 때가 있어요. 방화벽 VM(OPNsense 등)이나 라우터 VM이 대표적이에요. 이때는 NIC에 `trunks=30;40` 같은 옵션을 줘서, 그 VLAN들이 **태그를 단 채로 VM까지** 가게 해요. `trunks=`를 주면 2-4094 대신 **적힌 VID들만** 태그 있는 멤버가 돼요(태그 없는 프레임은 여전히 VLAN 1). VM 안에서 VLAN 인터페이스를 만들어 태그를 처리해요. 이건 VLAN-aware 브리지에서만 가능해요.

#### 호스트 관리 IP를 VLAN에 두기

호스트 자신의 IP도 특정 VLAN에 둘 수 있어요. 관리자 가이드의 예시는 bridge 위에 VLAN 인터페이스를 만드는 방식이에요.

```
auto vmbr0.10
iface vmbr0.10 inet static
        address  10.0.10.2/24
        gateway  10.0.10.1
```

`vmbr0.10`은 "bridge 자신의 포트(호스트 쪽)에서 VLAN 10을 태그로 주고받는 인터페이스"예요. (가이드 예시의 VLAN 번호는 이 글 전체에 맞춰 10으로 바꿨어요.) 호스트는 VLAN 10의 이웃이 되고, VM들은 다른 VLAN에 있을 수 있어요.

#### 방법 2: 전통 방식 (VLAN마다 bridge)

bridge가 VLAN-aware가 아닌데 VM NIC에 `tag=10`을 주면, Proxmox는 VM을 켤 때 **두 개의 인터페이스를 자동으로 만들어요.** 이름 규칙은 `<업링크>.<VID>`와 `<브리지>v<VID>`라서, VLAN 10이라면 `eno1.10`과 `vmbr0v10`이 생겨요. (관리자 가이드는 VLAN 5를 예로 들어 `eno1.5`, `vmbr0v5`로 설명해요.)

- `eno1.10`: 커널의 **VLAN 하위 인터페이스**예요. 이 인터페이스로 보내는 프레임에는 VID 10 태그가 붙고, `eno1`로 들어온 VID 10 프레임은 태그가 떼어져 이 인터페이스로 들어와요.
- `vmbr0v10`: VLAN 10 전용 **평범한 bridge**예요. 포트는 `eno1.10`과 VLAN 10에 속한 VM들의 tap이에요.

bridge 자체는 VLAN을 전혀 모르고, 태그 처리는 VLAN 하위 인터페이스가 해요. VLAN 수만큼 bridge와 하위 인터페이스가 생겨요. 관리자 가이드에 따르면 이렇게 자동으로 생긴 인터페이스는 재부팅 전까지 남아 있어요.

#### 두 방법의 비교

| | VLAN-aware 브리지 | 전통 방식 |
|---|---|---|
| 태그 처리 위치 | bridge의 포트별 VLAN 필터 | VLAN 하위 인터페이스(`eno1.N`) |
| VLAN 하나 추가 시 | 장치 변화 없음 | bridge 하나 + 하위 인터페이스 하나 |
| VM에 트렁크 | 가능 (`trunks=`) | 불가 |
| 관찰 | `bridge vlan show`로 봐야 보임 | `ip link`만으로 구조가 보임 |
| 주의 | 일부 NIC는 하드웨어 VLAN 필터 개수에 제한이 있어 넓은 `bridge-vids`에서 문제가 될 수 있음 | 인터페이스 수가 많아짐 |

요즘 Proxmox 구성에서는 VLAN-aware 브리지가 일반적이에요. Proxmox SDN의 VLAN 존도 VLAN-aware 브리지 위에서 동작해요. ([23] SDN: VXLAN과 EVPN)

> 💡 VLAN ID는 12비트라서 4094개가 상한이에요. 대규모 멀티테넌트 환경에서는 이게 모자라서 태그를 두 겹 붙이는 **QinQ(802.1ad)** 나, L3 위에 L2를 얹는 **VXLAN**(24비트 VNI)을 써요. 이건 [23]편의 주제예요.

## 2부. bond

### 문제: 랜선 하나는 단일 장애점이고 상한이다

호스트에 업링크가 하나뿐이면 두 가지 한계가 있어요.

1. **장애**: 그 NIC, 케이블, 스위치 포트 중 하나만 고장 나도 호스트의 모든 VM이 끊겨요.
2. **대역폭**: 호스트의 모든 VM 트래픽이 그 링크 하나의 속도를 나눠 써요.

NIC를 두 개 꽂는다고 바로 해결되지 않아요. 두 NIC를 같은 bridge에 넣으면 **L2 고리**가 생겨서 브로드캐스트가 무한히 돌아요. 두 NIC에 각각 IP를 주면 장애 시 IP가 바뀌어요. 필요한 건 **NIC 여러 개를 MAC 하나, 인터페이스 하나로 보이게 하는 장치**예요. 그게 리눅스 **bonding 드라이버**예요. (같은 개념을 스위치 쪽에서는 LAG, 링크 묶음, EtherChannel, 포트 채널 등으로 불러요.)

### 원리: 가상 인터페이스 하나 아래 슬레이브 여러 개

`bond0`을 만들고 `eno1`, `eno2`를 슬레이브로 넣으면 이렇게 돼요.

- 위쪽(bridge, IP 스택)에서는 **`bond0` 하나**만 보여요. MAC도 하나예요.
- `bond0`으로 프레임을 보내면, bonding 드라이버가 **모드에 따라 슬레이브 중 하나를 골라** 내보내요.
- 슬레이브로 들어온 프레임은 `bond0`으로 들어온 것처럼 위로 올라가요.
- 드라이버는 **링크 감시**를 해서 죽은 슬레이브를 빼요. 보통 `miimon`(정해진 주기로 NIC의 링크 상태를 확인)을 쓰고, 상대 IP에 ARP를 보내 응답을 확인하는 ARP 감시도 있어요.

그러니 bond 모드의 차이는 결국 **"프레임마다 어느 슬레이브로 보낼지 누가 어떻게 고르나"** 와 **"스위치가 이걸 알고 협조하나"** 예요.

![bond 모드는 누가 링크를 고르나로 갈린다](assets/21-vlan-and-bond/bond-modes.png)

### bond 모드 7가지

리눅스 bonding 드라이버의 모드는 7가지예요. 두 축으로 정리하면 이래요.

| 모드 | 링크 선택 방식 | 스위치 설정 | 얻는 것 |
|---|---|---|---|
| `balance-rr` (0) | 패킷마다 번갈아 | 정적 LAG 필요 | 대역폭, 장애 대비. **순서 뒤섞임** |
| `active-backup` (1) | 하나만 사용 | 불필요 | 장애 대비 |
| `balance-xor` (2) | 헤더 해시로 고정 | 정적 LAG 필요 | 대역폭(흐름 단위), 장애 대비 |
| `broadcast` (3) | 모든 링크로 복제 | 구성에 따라 | 장애 대비(특수 용도) |
| `802.3ad` (4) | 헤더 해시로 고정 + **LACP 협상** | LACP 필요 | 대역폭(흐름 단위), 장애 대비, 오구성 감지 |
| `balance-tlb` (5) | 보낼 때 링크 부하를 보고 분산 | 불필요 | 송신 분산 |
| `balance-alb` (6) | tlb + ARP 조작으로 수신 분산 | 불필요 | 송수신 분산(IPv4) |

Proxmox 관리자 가이드는 스위치가 LACP를 지원하면 **802.3ad**를, 아니면 일반적으로 **active-backup**을 권해요.

### active-backup: 가장 단순한 장애 대비

한 번에 슬레이브 하나만 써요. 감시 중인 활성 슬레이브가 죽으면 대기 슬레이브를 활성으로 바꿔요.

- **스위치 설정이 필요 없어요.** 스위치 입장에서는 그냥 포트 하나에 장비가 있다가 다른 포트로 옮겨 간 것처럼 보여요. 그래서 슬레이브를 **서로 다른 스위치 두 대**에 꽂아 스위치 장애까지 대비할 수 있어요.
- 전환 직후, 바깥 스위치는 MAC 표에서 bond(와 그 뒤 VM들)의 MAC을 아직 **옛 포트**로 기억하고 있을 수 있어요. 옛 포트가 링크 다운이면 스위치는 그 포트에서 배운 MAC을 지우고, 목적지를 모르는 프레임은 flood하니까 새 포트로도 전달돼요. 새 포트에서 프레임이 나가면 다시 배워요. bonding 드라이버는 전환 때 **gratuitous ARP**를 보내 이 재학습을 앞당겨요.
- 대가는 **대역폭이 링크 하나**라는 점이에요. 대기 링크는 평소에 놀아요.

> 💡 miimon은 "내 NIC의 링크가 살아 있나"만 봐요. 스위치 너머 업스트림이 끊긴 경우처럼 **링크는 살아 있는데 통신이 안 되는** 장애는 못 잡아요. 그런 장애까지 잡으려면 ARP 감시를 쓰는 방법이 있어요.

### 802.3ad (LACP): 스위치와 합의한 묶음

**LACP(Link Aggregation Control Protocol)** 는 IEEE 802.3ad로 처음 표준화되고 지금은 IEEE 802.1AX로 옮겨진 프로토콜이에요. 호스트와 스위치가 **LACPDU**라는 제어 프레임을 주기적으로 주고받으며 이런 걸 확인해요.

- 양쪽이 **같은 묶음**에 속하는 링크들인지 (반대편 장비 ID와 키가 맞는지)
- 각 링크가 **실제로 상대와 통신 중인지** (LACPDU가 끊기면 그 링크를 묶음에서 뺌)

정적 LAG(balance-xor 등)는 한쪽만 설정이 틀려도 프레임이 엉뚱한 곳으로 가거나 고리가 생길 수 있어요. LACP는 **협상이 맞지 않는 링크를 묶음에 넣지 않아서** 이런 오구성을 막아요. LACPDU 주기는 `lacp_rate`로 정해요. slow는 30초, fast는 1초이고, 정해진 횟수만큼 못 받으면 링크를 빼요. fast가 장애 감지는 빠르지만 제어 프레임이 많아요.

### 왜 흐름 하나는 링크 하나를 못 넘나

LACP로 1Gbps 두 개를 묶어도, 호스트 두 대 사이의 파일 복사 하나는 1Gbps에서 멈춰요. 원리는 **링크 선택 방식**에 있어요.

802.3ad와 balance-xor는 프레임마다 **헤더 필드의 해시**로 슬레이브를 골라요. 그 필드를 정하는 게 `xmit_hash_policy`예요.

| 정책 | 해시에 쓰는 필드 | 특징 |
|---|---|---|
| `layer2` (기본) | 출발지·목적지 MAC | 같은 게이트웨이로 가는 트래픽은 모두 같은 링크로 몰림 |
| `layer2+3` | MAC + IP | 목적지 IP가 다양하면 분산이 잘 됨. Proxmox 문서 예시의 값 |
| `layer3+4` | IP + TCP/UDP 포트 | 같은 두 호스트 사이도 연결마다 분산. 커널 문서는 이 정책이 802.3ad 규격을 완전히 따르지는 않는다고 적고 있음 |

해시를 쓰는 이유는 **순서 보장**이에요. TCP 연결 하나의 패킷이 두 링크로 나뉘어 가면, 링크마다 지연이 달라 순서가 뒤바뀌어 도착해요. TCP는 순서가 바뀐 패킷을 손실로 오해해 속도를 줄여요. 같은 흐름은 항상 같은 해시값 → 같은 링크로 보내면 이 문제가 없어요. 대가로 **흐름 하나는 링크 하나의 속도를 넘지 못해요.** 묶음의 합산 대역폭은 흐름이 많고 해시가 고르게 퍼질 때만 나와요.

그리고 이건 **보내는 쪽의 선택**이에요. 호스트에서 스위치로 가는 방향은 bond의 해시가, 스위치에서 호스트로 오는 방향은 **스위치의 해시 설정**이 정해요. 양쪽 해시 정책이 달라도 동작하지만, 분산 정도는 각자 따로예요.

> 💡 balance-rr은 패킷마다 번갈아 보내서 흐름 하나도 두 링크를 쓸 수 있어요. 그 대가가 바로 순서 뒤섞임이에요. 그래서 범용으로는 잘 쓰지 않아요.

### 스위치 두 대에 LACP: MLAG

LACP는 원래 **장비 두 대 사이**의 프로토콜이에요. 슬레이브를 서로 다른 스위치 두 대에 꽂으면 상대가 둘이라 묶음이 성립하지 않아요. 그래서 스위치 업체들은 두 스위치가 **LACP 상대로서 하나인 척**하는 기능(MLAG, vPC, 스택 등 업체마다 이름이 다름)을 제공해요. 이게 있으면 스위치 장애 대비와 대역폭을 함께 얻어요. 없으면 스위치 두 대에 나눠 꽂을 때는 active-backup이 맞아요.

### balance-alb/tlb가 bridge 아래에서 위험한 이유

balance-tlb/alb는 스위치 설정 없이 분산해 준다는 장점이 있어요. 하지만 Proxmox 관리자 가이드는 이 모드들이 **호스트가 로컬 주소를 모르는 경우에 맞지 않고**, **게스트가 붙은 Linux bridge와 함께 쓰면 안 된다**고 적고 있어요. 원리는 이래요.

- tlb/alb는 송신 프레임을 목적지 등에 따라 **서로 다른 슬레이브로** 보내요. bridge 아래에서는 VM의 MAC을 출발지로 단 프레임이 어떤 때는 eno1, 어떤 때는 eno2로 나가요. 바깥 스위치는 같은 MAC이 두 포트를 오가는 걸 보고 MAC 표를 계속 고쳐 써요. 돌아오는 프레임이 엉뚱한 포트로 가기도 해요.
- alb의 수신 분산은 호스트가 **자기 IP에 대한 ARP 응답**을 조작해서 상대마다 다른 슬레이브 MAC을 알려 주는 방식이에요. VM의 IP는 호스트의 것이 아니니까 이 장치가 VM 트래픽에는 제대로 작동하지 않아요.

### Corosync에는 bond가 꼭 필요할까

Proxmox 클러스터 통신(Corosync)은 **자체적으로 여러 링크를 쓸 수 있어서** 네트워크 이중화를 위해 bond가 필요 없다고 관리자 가이드가 적고 있어요. 오히려 일부 bond 모드는 Corosync와 문제가 있는 것으로 알려져 있어요. 링크 장애를 bond가 숨기는 동안의 지연이 Corosync의 짧은 타임아웃과 충돌할 수 있거든요. 그래서 Corosync용으로는 bond보다 **별도의 NIC를 Corosync 링크로 여러 개 지정**하는 구성을 권해요. ([28] Corosync와 quorum)

## 함께 쓰기: bond + VLAN-aware bridge

실제 Proxmox 노드에서 흔한 구성은 NIC 두 개를 bond로 묶고, 그 위에 VLAN-aware bridge를 올리고, 관리 IP를 VLAN 인터페이스에 두는 형태예요.

```
auto bond0
iface bond0 inet manual
        bond-slaves eno1 eno2
        bond-miimon 100
        bond-mode 802.3ad
        bond-xmit-hash-policy layer2+3

auto vmbr0
iface vmbr0 inet manual
        bridge-ports bond0
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094

auto vmbr0.10
iface vmbr0.10 inet static
        address  10.0.10.2/24
        gateway  10.0.10.1
```

층별로 보면 이래요.

| 층 | 장치 | 하는 일 |
|---|---|---|
| 물리 | `eno1`, `eno2` | 실제 링크 |
| 링크 묶음 | `bond0` | 두 링크를 하나로. LACP 협상, 해시로 링크 선택 |
| L2 스위칭 + VLAN | `vmbr0` | 포트별 VLAN 필터, (MAC, VLAN) 학습 |
| 호스트 참여 | `vmbr0.10` | 호스트가 VLAN 10의 이웃으로 참여 |
| VM | `tap<ID>i<N>` + `tag=` | VM이 원하는 VLAN의 액세스 포트로 참여 |

물리 배선은 랜선 두 가닥이지만, 그 위에 장애에 강한 링크 하나와 독립된 네트워크 여러 개가 만들어졌어요. 이게 "물리와 논리의 분리"예요. 바깥 스위치 쪽은 두 포트를 **LACP 포트 채널**로 묶고, 그 포트 채널을 필요한 VLAN을 허용하는 **트렁크**로 설정해야 해요.

## Proxmox에서는

| 위치 | 의미 |
|---|---|
| 노드 → System → Network → Create → Linux Bond | bond 만들기. Mode, Slaves, Hash policy 선택 |
| Linux Bridge 편집 → VLAN aware 체크 | `bridge-vlan-aware yes` |
| Create → Linux VLAN | `vmbr0.10` 같은 VLAN 인터페이스 |
| VM → Hardware → Network Device → VLAN Tag | `net0`의 `tag=` |
| `/etc/pve/qemu-server/<VMID>.conf` | `net0: virtio=...,bridge=vmbr0,tag=10` 또는 `trunks=30;40` |

## 직접 확인해 보기

```bash
# 1) VLAN-aware 브리지의 포트별 VLAN 표
bridge vlan show
#   → 포트마다 허용 VLAN 목록이 나와요. 지켜볼 표시는 두 가지예요.
#     "PVID": 태그 없는 프레임이 들어오면 붙일 VLAN
#     "Egress Untagged": 나갈 때 태그를 떼는 VLAN
#     tag=10인 VM의 tap100i0에는 "10 PVID Egress Untagged"가,
#     업링크(eno1 또는 bond0)에는 "1 PVID Egress Untagged"와 2~4094가 보여야 해요.
#     tag= 없는 VM의 tap에도 "1 PVID Egress Untagged"와 2~4094가 함께 보여요(위의 보안 주의).
```

```bash
# 2) 업링크에서 실제 태그 보기
tcpdump -i eno1 -e -n -c 20 vlan
#   → 각 줄에 "vlan 10, p 0, ethertype IPv4" 같은 표시가 붙어요.
#     vlan 뒤가 VID, p 뒤가 PCP예요. tap100i0에서 같은 트래픽을 보면 태그가 없어요.
#     "태그는 bridge 포트가 붙이고 뗀다"는 걸 양쪽을 비교해 확인할 수 있어요.
```

```bash
# 3) 전통 방식으로 생긴 VLAN 하위 인터페이스 (VLAN-aware가 아닌 경우)
ip -d link show eno1.10
#   → 상세 출력에 "vlan protocol 802.1Q id 10"이 보여요.
bridge link show | grep vmbr0v10
#   → vmbr0v10에 eno1.10과 VM의 tap이 포트로 꽂혀 있는지 확인해요.
```

```bash
# 4) bond 상태 (가장 중요한 진단 파일)
cat /proc/net/bonding/bond0
#   → 위쪽에 "Bonding Mode"(모드), "Transmit Hash Policy", "MII Status"가 있어요.
#     active-backup이면 "Currently Active Slave"로 지금 쓰는 링크를 볼 수 있어요.
#     802.3ad라면 슬레이브마다 "Aggregator ID"가 나오는데, 모든 슬레이브가 같은 값이어야
#     한 묶음으로 동작하는 거예요. 값이 다르면 스위치 쪽 설정이 맞지 않는 경우가 많아요.
#     "Partner Mac Address"가 00:00:00:00:00:00이면 스위치로부터 LACPDU를 못 받고 있다는 뜻이에요.
```

```bash
# 5) 해시 분산 확인
ip -s link show eno1
ip -s link show eno2
#   → 두 슬레이브의 TX 바이트를 비교해요. 목적지가 하나뿐인 트래픽이면 한쪽만 늘고,
#     목적지가 다양하면 양쪽이 고르게 늘어요. 해시 정책의 효과가 숫자로 보여요.
```

**실험 추천: 장애 전환 체감하기.** active-backup bond를 만든 테스트 노드에서 VM에 `ping`을 계속 보내 두고, 활성 슬레이브의 케이블을 뽑아 보세요. `/proc/net/bonding/bond0`의 "Currently Active Slave"가 바뀌고, ping이 몇 개 빠졌다가 다시 이어져요. 빠진 개수는 miimon 주기와 바깥 스위치의 재학습 속도에 따라 달라요.

## 정리

- **VLAN**은 프레임에 4바이트 802.1Q 태그(12비트 VID)를 붙여 랜선 하나를 독립된 L2 네트워크 여러 개로 나눠요. 액세스 포트가 태그를 붙이고 떼서 **게스트는 VLAN을 몰라도 돼요.** FDB와 flood가 VLAN별로 갈라져요.
- Proxmox의 `tag=`는 브리지가 **VLAN-aware**면 tap 포트의 PVID 설정으로, 아니면 `eno1.N` + `vmbr0vN` **자동 생성**으로 구현돼요. VM 트렁크(`trunks=`)는 VLAN-aware에서만 돼요.
- **bond**는 NIC 여러 개를 MAC 하나로 묶어요. 모드는 **링크를 고르는 방식**과 **스위치의 협조 여부**로 갈려요. 권장은 802.3ad(LACP), 아니면 active-backup이에요.
- 802.3ad는 **흐름마다 해시로 링크를 고정**해 순서를 지켜요. 그래서 흐름 하나는 링크 하나를 못 넘고, 합산 대역폭은 흐름이 많을 때만 나와요.
- balance-alb/tlb는 게스트가 붙은 bridge 아래에서 쓰지 않고, Corosync는 bond 대신 자체 다중 링크를 쓰는 게 좋아요.

## 더 읽을거리

- IEEE 802.1Q (VLAN 태깅), IEEE 802.1AX (링크 묶음, LACP. 옛 802.3ad)
- Linux 커널 문서: *Linux Ethernet Bonding Driver HOWTO* (Documentation/networking/bonding.rst) — 모드, miimon, xmit_hash_policy, lacp_rate
- Linux 커널 문서: *Ethernet Bridging* (VLAN 필터링)
- Proxmox VE 관리자 가이드: *Network Configuration* (Linux Bond, VLAN 802.1Q 항목)
- `bridge(8)` 매뉴얼의 `bridge vlan` 부분

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [23] VXLAN과 EVPN, 노드를 넘는 가상 스위치
- [28] 과반수가 아니면 아무것도 못 한다: Corosync와 quorum
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지


---

# 045. Proxmox 방화벽은 어디서 패킷을 거를까

> 분류: 가상화 · 본편 22 · 원문(티스토리): https://nyam-dh.tistory.com/93

> **한 줄 요약**: Proxmox 방화벽은 별도의 장비가 아니라 **각 노드의 리눅스 커널 netfilter에 규칙을 심어 주는 컴파일러**예요. `/etc/pve`에 적힌 데이터센터·노드·VM 규칙을 노드마다 iptables(또는 nftables) 규칙으로 바꿔 넣고, VM 트래픽은 **VM의 tap 포트 바로 앞**에서 걸러요. 그래서 같은 브리지에 붙은 VM끼리도 서로 막을 수 있어요.

## 이 글에서 답할 질문

- 데이터센터, 노드, VM 세 곳에 규칙을 쓸 수 있는데, 각각 **어떤 트래픽**에 적용될까요?
- VM 트래픽은 브리지를 지나는 L2 프레임인데, 어떻게 L3/L4 규칙(iptables)으로 거를 수 있을까요?
- 방화벽을 켜면 생기는 `fwbr`, `fwpr`, `fwln` 장치는 왜 필요할까요?
- iptables 기반 `pve-firewall`과 nftables 기반 `proxmox-firewall`은 무엇이 다를까요?

## 💡 비유로 먼저 잡기

아파트 단지의 보안을 떠올려 보세요.

- **데이터센터 규칙**은 관리사무소가 정한 **단지 공통 규정**이에요. 보안 그룹(security group)은 "택배 기사 출입 규정"처럼 이름 붙은 규정 묶음이고, 각 세대가 가져다 쓸 수 있어요.
- **노드 규칙**은 **관리동 건물 출입구**예요. 관리동(호스트) 자체로 들어오는 사람만 검사해요.
- **VM 규칙**은 **각 세대 현관문의 도어락**이에요. 복도(브리지)까지는 누구나 다녀도, 현관문을 통과하려면 그 세대 규칙을 지나야 해요.

비유가 깨지는 지점도 있어요. 실제 아파트는 경비원이 한 명씩 서 있지만, Proxmox에는 **중앙 방화벽 장비가 없어요.** 규정집(`/etc/pve/firewall`)은 하나인데, 모든 노드가 그걸 읽어서 **자기 커널에 직접** 규칙을 깔아요.

## 문제: 가상 환경의 방화벽은 어디에 있어야 하나

물리 서버 시절에는 방화벽 위치가 명확했어요. 서버 앞에 방화벽 장비를 두거나, 서버 OS 안에서 `iptables`를 돌리면 됐어요.

가상화에서는 두 가지가 꼬여요.

1. **같은 호스트 안의 VM끼리는 물리 네트워크를 거치지 않아요.** `[20] Linux bridge와 tap`에서 봤듯이, VM A에서 나온 프레임은 vmbr0 안에서 바로 VM B의 tap으로 전달돼요. 상단 스위치의 방화벽은 이 트래픽을 **볼 수조차 없어요.**
2. **게스트 안의 방화벽은 게스트를 믿어야 해요.** 게스트 OS의 방화벽은 게스트 관리자가 꺼 버릴 수 있어요. 게스트가 뚫리면 공격자가 제일 먼저 끄는 것도 이거예요. 호스트 관리자가 강제하는 경계가 되지 못해요.

그래서 필요한 건 **"게스트 밖, 그러나 VM 바로 앞"** 에서 거르는 방화벽이에요. 하이퍼바이저가 VM의 가상 NIC가 브리지에 꽂히는 지점을 쥐고 있으니, 그 지점이 가장 좋은 검문소예요. Proxmox 방화벽은 정확히 그 자리에 규칙을 넣어요.

## 원리 1: 방화벽 = 분산된 규칙 컴파일러

### 구성 요소

| 구성 요소 | 역할 |
|---|---|
| `/etc/pve/firewall/cluster.fw` | 데이터센터 수준 설정. 전체 on/off, 보안 그룹, ipset, 별칭(alias), 호스트 공통 규칙 |
| `/etc/pve/nodes/<노드>/host.fw` | 노드(호스트) 수준 설정과 규칙 |
| `/etc/pve/firewall/<VMID>.fw` | VM·CT 수준 설정과 규칙 |
| `pve-firewall` 데몬 | 위 파일을 읽어 **iptables/ip6tables/ipset/ebtables 규칙으로 컴파일**하고 커널에 반영 |
| `proxmox-firewall` (선택) | 같은 파일을 읽어 **nftables 규칙**으로 반영하는 새 구현. 아직 tech preview |
| `pvefw-logger` | 커널이 NFLOG로 넘긴 로그를 받아 GUI 로그로 남김 |

> 📌 **NFLOG**: netfilter 규칙의 동작(target) 중 하나로, 걸린 패킷 정보를 커널 로그(dmesg)가 아니라 **사용자 공간 프로그램에 넘겨 주는** 통로예요. Proxmox는 이걸 `pvefw-logger`가 받아요.

`/etc/pve`는 클러스터 파일시스템이라 모든 노드에 똑같이 보여요. (`[29] pmxcfs: /etc/pve의 비밀`) 그래서 규칙을 한 번 쓰면 **각 노드의 `pve-firewall`이 그 파일을 읽어 자기 커널에 적용**해요. 패킷을 거르는 일 자체는 언제나 **그 VM이 돌고 있는 노드의 커널**이 해요. 방화벽 트래픽이 어딘가 중앙으로 모이지 않아요.

이 구조에는 좋은 결과가 하나 있어요. VM을 다른 노드로 마이그레이션해도 규칙 파일은 VMID에 묶여 있으니 **규칙이 VM을 따라가요.** 새 노드의 `pve-firewall`이 같은 `<VMID>.fw`를 읽어서 그 노드에 규칙을 깔기 때문이에요.

### 파일 형식

`.fw` 파일은 대괄호 섹션으로 나뉘어요.

```ini
# /etc/pve/firewall/cluster.fw
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: ACCEPT

[ALIASES]
office 203.0.113.0/24

[IPSET admins]
office
198.51.100.7

[group webserver]
IN HTTP(ACCEPT)
IN HTTPS(ACCEPT)

[RULES]
IN SSH(ACCEPT) -source +admins
```

```ini
# /etc/pve/firewall/100.fw
[OPTIONS]
enable: 1
policy_in: DROP
macfilter: 1

[IPSET ipfilter-net0]
192.168.10.50

[RULES]
GROUP webserver
IN SSH(ACCEPT) -i net0 -source +admins
|IN ACCEPT -p tcp -dport 8080   # 맨 앞의 | 는 비활성화된 규칙
```

규칙 한 줄의 문법은 `방향 동작 [옵션]` 또는 `방향 매크로(동작) [옵션]`이에요.

- 방향: `IN`, `OUT` (그리고 nftables 구현에서만 쓰이는 `FORWARD`)
- 동작: `ACCEPT`, `DROP`, `REJECT`
- 매크로: `SSH`, `HTTP`, `HTTPS`, `Ping` 같은 미리 정의된 포트 묶음
- 옵션: `-source`, `-dest`, `-p`(프로토콜), `-dport`, `-sport`, `-i`(인터페이스), `-log` 등. `+이름`은 ipset, 그냥 이름은 alias를 가리켜요.

규칙은 **위에서부터 순서대로 평가하고, 처음 맞는 규칙에서 끝나요(first match).** 아무 규칙에도 안 맞으면 `policy_in`/`policy_out`이 적용돼요.

## 원리 2: 세 계층은 "덮어쓰기"가 아니라 "적용 대상"이 다르다

가장 흔한 오해가 "데이터센터 규칙 → 노드 규칙 → VM 규칙 순서로 상속된다"는 거예요. 실제로는 **각 계층이 거르는 트래픽 자체가 달라요.**

![방화벽 세 계층과 적용 대상](assets/22-proxmox-firewall/firewall-layers.png)

공식 문서는 트래픽을 **영역(zone)** 으로 나눠요.

| 영역 | 어떤 트래픽인가 | 규칙을 쓰는 곳 |
|---|---|---|
| **Host** | 노드 자체로 들어오고 나가는 트래픽 (웹 GUI 8006, SSH, corosync, 마이그레이션 등) | `cluster.fw`의 `[RULES]` + `host.fw`의 `[RULES]` |
| **VM** | VM·CT의 가상 NIC로 들어가고 나오는 트래픽 | `<VMID>.fw`의 `[RULES]` |
| **VNet** | SDN VNet을 지나 **라우팅되는** 트래픽 (nftables 구현 전용) | `/etc/pve/sdn/firewall/<vnet>.fw` |

그래서 이렇게 정리돼요.

- `cluster.fw`의 `[RULES]`는 **모든 노드의 Host 영역**에 깔려요. VM에는 적용되지 않아요. "데이터센터에서 SSH를 막았는데 VM SSH가 열려 있다"는 질문이 자주 나오는 이유가 이거예요.
- `host.fw`의 규칙은 그 노드에만 적용되고, 같은 Host 영역에서 데이터센터 규칙보다 **먼저** 평가돼요.
- 데이터센터에서 정의한 **보안 그룹(security group)**, 즉 `[group 이름]` 섹션에 적은 이름 붙은 규칙 목록은 규칙 묶음일 뿐이고, VM 규칙에서 `GROUP 이름`으로 **불러와야** 효과가 생겨요. 함수 정의와 함수 호출의 관계예요.

### on/off 스위치도 계층마다 있다

| 스위치 | 위치 | 기본값 |
|---|---|---|
| 데이터센터 `enable` | `cluster.fw` `[OPTIONS]` | **0 (꺼짐)**. 이게 꺼져 있으면 아래가 다 무의미해요 |
| 노드 `enable` | `host.fw` `[OPTIONS]` | 데이터센터가 켜지면 함께 동작 (노드별로 끌 수 있음) |
| VM `enable` | `<VMID>.fw` `[OPTIONS]` | 0 |
| NIC별 `firewall=1` | `/etc/pve/qemu-server/<VMID>.conf`의 `netN:` 줄 | GUI에서 NIC를 만들면 기본 체크 |

VM 트래픽이 실제로 걸러지려면 **데이터센터 + VM + NIC 플래그** 세 개가 모두 켜져 있어야 해요. NIC 플래그는 VM 설정 파일에서 이렇게 보여요.

```
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0,firewall=1
```

NIC 플래그가 따로 있는 이유는 다음 섹션의 패킷 경로 때문이에요. 이 플래그는 **규칙을 적용할지**가 아니라, **VM의 tap을 방화벽이 끼어들 수 있는 구조로 연결할지**를 정해요.

### 잠금 사고를 막는 기본 허용

데이터센터를 켜고 `policy_in: DROP`으로 두면, 노드 웹 GUI까지 막혀 버릴 것 같죠. 그래서 Host 영역에는 정책과 상관없이 허용되는 트래픽이 있어요.

- 루프백, 이미 맺어진 연결(established), IGMP
- **management** 호스트에서 오는 TCP 8006(웹 GUI), 5900–5999(VNC), 3128(SPICE 프록시), 22(SSH), 60000–60050(마이그레이션)
- 클러스터 네트워크 안의 UDP 5405–5412(corosync)

여기서 management 호스트는 `management`라는 이름의 ipset이에요. 비워 두면 클러스터 네트워크(`local_network` 별칭)가 자동으로 들어가요. `pve-firewall localnet`으로 이 값이 무엇으로 잡혔는지 볼 수 있어요. 관리 PC가 다른 대역에 있다면 `[IPSET management]`에 넣어 줘야 해요.

## 원리 3: L2 브리지 위에서 L3 규칙을 거는 방법

이제 핵심 질문이에요. VM 트래픽은 vmbr0라는 **L2 브리지**를 지나가요. 그런데 규칙은 IP와 포트를 보는 **L3/L4 규칙**이에요. 리눅스에서 iptables는 원래 **라우팅되는** 패킷(IP 계층)을 보는 도구예요. 브리지가 MAC 주소만 보고 넘기는 프레임은 원래 iptables를 지나가지 않아요.

### br_netfilter: 브리지 프레임을 iptables에 보여 주기

리눅스에는 이 틈을 메우는 `br_netfilter` 모듈이 있어요. 켜져 있으면 브리지를 지나는 IP 프레임도 iptables의 `FORWARD` 체인을 통과하고, `physdev` 매치로 **"어느 브리지 포트로 들어와서 어느 포트로 나가는지"** 를 조건으로 쓸 수 있어요. 관련 sysctl은 `net.bridge.bridge-nf-call-iptables`예요. physdev 매치는 이렇게 생겼어요.

```
# 브리지 포트 tap100i0 쪽으로 나가는(=VM으로 들어가는) TCP 22번만 허용
iptables -A FORWARD -m physdev --physdev-out tap100i0 --physdev-is-bridged \
         -p tcp --dport 22 -j ACCEPT
```

`--physdev-in`/`--physdev-out`은 IP 주소가 아니라 **브리지의 어느 포트로 들어왔는지/나가는지**를 조건으로 써요.

그럼 vmbr0에 tap을 그대로 꽂고, `physdev --physdev-out tap100i0` 같은 규칙을 걸면 될 것 같아요. 실제로 단순한 경우는 그렇게도 돼요. 문제는 vmbr0가 늘 단순하지 않다는 거예요.

- **VLAN aware 브리지** (`[21] VLAN과 bond`): vmbr0 안에서 프레임에 802.1Q 태그가 붙어 다니면, iptables는 기본적으로 태그 달린 프레임 속 IP 헤더를 들여다보지 않아요.
- **Open vSwitch 브리지**: OVS는 리눅스 브리지가 아니라서 `br_netfilter` 경로를 아예 타지 않아요.

### fwbr: VM마다 작은 리눅스 브리지를 하나 끼워 넣기

그래서 iptables 기반 `pve-firewall`은 NIC에 `firewall=1`이 있으면 연결 구조를 바꿔요.

![방화벽이 켜진 VM NIC의 패킷 경로](assets/22-proxmox-firewall/fwbr-path.png)

```
VM(eth0) ─ tap100i0 ─ [fwbr100i0] ─ fwln100i0 ═veth═ fwpr100p0 ─ [vmbr0] ─ 물리 NIC
                       ↑ VM 전용 리눅스 브리지              ↑ vmbr0에 꽂히는 쪽
```

| 장치 | 정체 | 역할 |
|---|---|---|
| `tap100i0` | VM 100의 NIC 0을 위한 tap | QEMU가 프레임을 주고받는 창구 (`[20] Linux bridge와 tap`) |
| `fwbr100i0` | VM NIC마다 하나씩 생기는 **리눅스 브리지** | 여기서 `br_netfilter`가 iptables를 부름 |
| `fwln100i0` / `fwpr100p0` | **veth 쌍**의 양 끝 | fwbr와 vmbr0를 잇는 가상 케이블 |

이 구조가 문제를 푸는 방식은 이래요.

> 📌 **veth**: 항상 쌍으로 생기는 가상 NIC예요. 한쪽에 넣은 프레임이 그대로 다른 쪽에서 나와요. 양 끝을 서로 다른 브리지(또는 네임스페이스)에 꽂는 **가상 랜선**이에요. [24] 컨테이너의 원리에서도 다시 나와요.

1. fwbr는 **언제나 단순한 리눅스 브리지**예요. vmbr0가 OVS든 VLAN aware든 상관없이요.
2. VLAN 태그는 veth가 vmbr0에 꽂히는 `fwpr` 포트에서 붙어요. 즉 **fwbr 안에서는 프레임이 아직 태그 없는 상태**라 iptables가 IP 헤더를 그대로 봐요.
3. fwbr에는 포트가 딱 두 개(tap, fwln)뿐이에요. 그래서 "fwln에서 tap 쪽으로 가는 프레임 = VM으로 들어가는 트래픽(IN)", "tap에서 fwln 쪽으로 가는 프레임 = VM에서 나가는 트래픽(OUT)"으로 **방향이 명확하게** 갈려요.

대가도 있어요. VM NIC마다 브리지 1개와 veth 2개가 더 생겨서 `ip link` 목록이 길어지고, 프레임이 브리지를 두 번 지나는 만큼 약간의 CPU를 더 써요. `firewall=1`을 NIC마다 끌 수 있게 한 이유 중 하나예요. 규칙이 필요 없는 NIC(예: 스토리지 전용 NIC)는 끄면 tap이 vmbr0에 바로 꽂혀요.

### 체인 구조: 패킷 하나가 겪는 일

컴파일된 iptables 규칙은 Proxmox 전용 체인으로 정리돼요.

- `PVEFW-INPUT`, `PVEFW-OUTPUT`: 호스트 자체 트래픽 (Host 영역)
- `PVEFW-FORWARD`: 브리지를 지나는 트래픽의 입구. 여기서 **conntrack 상태**를 먼저 봐요
- `PVEFW-FWBR-IN`, `PVEFW-FWBR-OUT`: fwbr를 지나는 프레임을 방향별로 나눔
- `tap100i0-IN`, `tap100i0-OUT`: **VM NIC별 체인**. VM 규칙, 보안 그룹, ipfilter, MAC 필터가 여기 들어가요

VM으로 들어가는 TCP SYN 하나를 따라가 보면 이래요.

1. 물리 NIC → vmbr0 → `fwpr100p0` → veth → `fwln100i0` → fwbr100i0에 도착해요.
2. fwbr가 목적지 포트로 tap100i0를 고르고, `br_netfilter`가 iptables `FORWARD`를 불러요.
3. `PVEFW-FORWARD`에서 conntrack을 봐요. **이미 맺어진 연결(ESTABLISHED/RELATED)이면 여기서 바로 통과**예요. 상태가 깨진 패킷(INVALID)은 버려요.
4. 새 연결(NEW)이면 physdev 매치로 방향을 판단해 `tap100i0-IN`으로 점프해요.
5. `tap100i0-IN` 안에서 VM 규칙을 위에서부터 평가해요. `GROUP webserver` 줄은 보안 그룹 체인으로 점프하는 규칙으로 바뀌어 있어요.
6. 맞는 규칙이 없으면 `policy_in`(예: DROP)을 적용하고, 로그 설정이 있으면 NFLOG로 남겨요.

여기서 3번이 성능에 중요해요. **규칙 평가는 연결의 첫 패킷에서만** 일어나고, 그 뒤 패킷은 conntrack 테이블 조회 한 번으로 끝나요. 그래서 규칙이 수십 줄이어도 처리량 손실이 생각보다 작아요. 반대로 conntrack 테이블이 가득 차면(`nf_conntrack_max`) 새 연결이 버려지니, 연결이 아주 많은 노드는 이 값을 봐야 해요.

> 💡 **상태 기반(stateful)의 의미**: `policy_in: DROP` + `policy_out: ACCEPT`인 VM이 외부에 HTTP 요청을 보내면, 돌아오는 응답은 IN 방향인데도 막히지 않아요. 응답 패킷은 3번 단계에서 ESTABLISHED로 인식돼 규칙 평가 없이 통과하기 때문이에요.

### 스푸핑 방지: macfilter와 ipfilter

게스트 관리자가 VM 안에서 MAC이나 IP를 바꿔 다른 VM인 척하는 걸 막는 옵션이에요. 둘 다 **OUT 방향**(VM에서 나가는 쪽)에 걸려요.

| 옵션 | 기본값 | 동작 |
|---|---|---|
| `macfilter` | 1 | VM 설정에 적힌 MAC이 아닌 출발지 MAC으로 나가는 프레임을 버림 |
| `ipfilter` | 0 | 켜면 NIC마다 `ipfilter-netN` ipset에 있는 IP로만 보낼 수 있음 |
| `[IPSET ipfilter-net0]` | 없음 | 이 ipset이 존재하면 `ipfilter` 옵션 없이도 출발지 IP 필터가 적용됨 |

멀티테넌트 환경에서는 ipfilter가 중요해요. VM 규칙이 아무리 엄격해도, 게스트가 **다른 VM의 IP를 출발지로 위조**해 보내면 그 IP를 신뢰하는 규칙(`-source`)이 무력해지기 때문이에요.

## 원리 4: ipset, 왜 규칙 대신 집합인가

`-source 10.0.0.1`, `-source 10.0.0.2`, … 를 100줄 쓰는 것과 `-source +admins` 한 줄은 의미가 같아요. 차이는 커널 안의 자료구조예요.

- iptables 규칙은 **체인을 위에서부터 한 줄씩** 비교해요. 주소 100개면 최악의 경우 100번 비교해요.
- **ipset**은 커널의 해시 기반 집합이에요. 주소가 몇 개든 **해시 조회 한 번**이에요.

그래서 Proxmox는 `[IPSET 이름]`을 실제 커널 ipset으로 만들고, 규칙에서는 "이 집합에 속하나?" 한 번만 물어요. 집합 내용이 바뀌어도 **규칙 체인을 다시 만들 필요 없이 집합만 갱신**하면 돼요.

특별한 이름을 가진 ipset도 있어요.

| 이름 | 위치 | 의미 |
|---|---|---|
| `management` | 데이터센터 | 노드 관리(GUI, SSH, VNC, SPICE) 접근을 허용할 주소. **Host 영역에만** 적용 |
| `blacklist` | 데이터센터 | 모든 호스트와 VM의 방화벽에서 이 주소의 트래픽을 버림 |
| `ipfilter-netN` | VM | 그 NIC가 출발지로 쓸 수 있는 IP |

## 분류 기준: pve-firewall vs proxmox-firewall

같은 `.fw` 파일을 두 구현이 읽을 수 있어요. 무엇이 갈리는지 축을 나눠 보면 이래요.

![iptables 구현과 nftables 구현 비교](assets/22-proxmox-firewall/iptables-vs-nftables.png)

| 축 | `pve-firewall` (기본) | `proxmox-firewall` (선택) |
|---|---|---|
| 커널 인터페이스 | iptables / ip6tables / ipset / ebtables | nftables |
| 켜는 법 | 기본 | 노드 옵션 `nftables: 1` (`host.fw` `[OPTIONS]` 또는 GUI) |
| VM 트래픽 연결 | NIC마다 fwbr + veth 쌍 | 리눅스 브리지는 **fwbr 없이** 처리 (OVS는 여전히 fwbr 사용) |
| FORWARD 규칙, VNet 방화벽 | 무시됨 | 지원 |
| 게스트 REJECT | 가능 | 게스트 트래픽은 REJECT 대신 DROP |
| 성숙도 | 오래 쓰인 구현 | 8.x에서 도입된 새 구현. PVE 9.x 기준으로도 **tech preview**라 운영 환경에는 권장되지 않음 |

nftables는 iptables의 후속으로 만들어진 netfilter 프런트엔드예요. 테이블·체인·집합을 한 문법으로 다루고, 집합(set)과 맵(map)이 언어에 내장돼 있어서 ipset 같은 별도 도구가 필요 없어요. Proxmox가 nftables 구현을 따로 만든 이유도 결국 **iptables + ipset + ebtables + 브리지 꼼수**라는 여러 겹을 하나로 줄이려는 거예요.

> ⚠️ 공식 문서의 경고: `nftables: 1`을 켰는데 `proxmox-firewall` 패키지가 설치돼 있지 않으면 **방화벽 규칙이 전혀 생성되지 않아요.** iptables 구현은 비활성화되고, 대신 깔아 줄 구현이 없기 때문이에요. 켜기 전에 패키지와 서비스 상태(`systemctl status proxmox-firewall`)를 먼저 확인하세요.

> 💡 구현을 바꾸면 실행 중인 VM·CT는 재시작해야 새 연결 구조(fwbr 유무)가 적용돼요. tap을 브리지에 꽂는 방식은 VM이 시작될 때 정해지기 때문이에요.

## 대가: 방화벽을 켜면 무엇을 잃나

| 얻는 것 | 잃는 것 |
|---|---|
| 같은 브리지 위 VM 사이도 격리 | NIC마다 장치가 늘고 브리지 경로가 길어짐 (iptables 구현) |
| 게스트가 끌 수 없는 강제 경계 | 규칙 실수 한 줄로 서비스가 끊김. 원인이 게스트 밖이라 찾기 어려움 |
| 규칙이 VM을 따라 마이그레이션 | conntrack 테이블 관리 필요. 비대칭 라우팅이면 INVALID로 버려질 수 있음 |
| 중앙 관리 (`/etc/pve`) | 패킷을 거르는 건 각 노드. 노드 간 상태(conntrack)는 공유되지 않음 |

> 💡 **비대칭 라우팅이면 왜 INVALID인가**: conntrack은 한 연결의 **양방향 패킷을 모두 봐야** 상태를 따라갈 수 있어요. 가는 패킷은 이 노드를, 돌아오는 패킷은 다른 경로(다른 노드나 다른 NIC)를 지나면, 이 노드는 연결의 한쪽 방향만 보게 돼요. 그러면 conntrack이 TCP 상태(시퀀스 번호, 핸드셰이크 단계)를 제대로 따라가지 못해 패킷을 INVALID로 분류하는 경우가 생기고, `PVEFW-FORWARD`가 이를 버려요. (커널 설정에 따라 중간부터 연결을 주워 담기도 해서, 항상 그런 건 아니에요.)

데이터센터 방화벽이 **기본으로 꺼져 있는 이유**도 여기 있어요. 켜는 순간 노드 접근 경로까지 규칙의 영향을 받아요. 설치 직후 바로 켜져 있으면 관리망 구성이 다른 환경에서 노드에 접속을 못 하는 사고가 날 수 있어요. 그래서 관리자가 management ipset을 확인한 뒤 명시적으로 켜도록 해 둔 거예요.

## Proxmox에서는

| 하고 싶은 것 | 어디서 |
|---|---|
| 방화벽 전체 켜기 | Datacenter → Firewall → Options → Firewall: Yes (`cluster.fw` `enable: 1`) |
| 관리망 지정 | Datacenter → Firewall → IPSet → `management` |
| 재사용 규칙 묶음 | Datacenter → Firewall → Security Group → VM에서 Insert: Security Group |
| VM 규칙 | VM → Firewall → Rules / Options (`<VMID>.fw`) |
| NIC별 적용 여부 | VM → Hardware → Network Device → Firewall 체크 (`netN:`의 `firewall=1`) |
| 스푸핑 방지 | VM → Firewall → Options → MAC filter / IP filter |
| nftables 구현으로 전환 | Node → Firewall → Options → nftables |

## 직접 확인해 보기

```bash
# 1) 방화벽 데몬 상태와 컴파일 결과
pve-firewall status
#   → "Status: enabled/running" 형태로 나와요. 규칙 파일에 문법 오류가 있으면 여기서 경고가 보여요.

# 2) management/local_network가 무엇으로 잡혔는지
pve-firewall localnet
#   → 로컬 호스트 이름, IP, 그리고 "using detected local_network: x.x.x.x/yy" 같은 줄을 보세요.
#     관리 PC가 이 대역 밖이라면 management ipset에 직접 넣어야 해요.

# 3) VM 100의 NIC가 fwbr 구조로 연결됐는지 (iptables 구현)
ip -br link | grep 100
#   → tap100i0, fwbr100i0, fwln100i0, fwpr100p0 네 개가 보이면 firewall=1 구조예요.
bridge link | grep -E 'tap100i0|fwln100i0|fwpr100p0'
#   → 각 장치의 "master" 필드를 보세요. tap과 fwln은 fwbr100i0에, fwpr은 vmbr0에 붙어 있어야 해요.

# 4) VM 규칙이 어떤 체인으로 컴파일됐는지
iptables-save | grep -E '^-A tap100i0-(IN|OUT)'
#   → VM 규칙 한 줄 한 줄이 -A tap100i0-IN ... 형태로 보여요.
#     GROUP을 쓴 경우 보안 그룹 체인으로 점프(-j)하는 줄을 찾아보세요.

# 5) ipset 내용
ipset list -n
#   → PVEFW- 로 시작하는 집합 이름들이 보여요. ipset list <이름> 으로 원소를 볼 수 있어요.

# 6) br_netfilter가 켜져 있는지
sysctl net.bridge.bridge-nf-call-iptables
#   → 1이면 브리지 프레임이 iptables를 지나요.

# 7) nftables 구현을 쓰는 경우
systemctl status proxmox-firewall
nft list ruleset | less
#   → proxmox-firewall, proxmox-firewall-guests 테이블을 찾아보세요.
```

**실험 추천: stateful 동작 확인.** VM 100에 `policy_in: DROP`만 걸고 IN 규칙은 하나도 두지 마세요. 그 상태에서 VM 안에서 `curl`로 외부 사이트에 접속하면 잘 돼요. 반대로 밖에서 VM으로 `ping`하면 안 돼요. 돌아오는 응답이 conntrack에서 ESTABLISHED로 처리된다는 걸 직접 볼 수 있어요. `conntrack -L` 명령(conntrack 패키지)으로 테이블 항목도 확인할 수 있어요.

## 정리

- Proxmox 방화벽은 `/etc/pve`의 규칙을 **각 노드가 자기 커널(netfilter)에 컴파일해 넣는** 분산 구조예요. 중앙 장비가 없고, 규칙은 VM을 따라 마이그레이션돼요.
- 데이터센터·노드 규칙은 **Host 영역**, VM 규칙은 **VM 영역**이에요. 상속 관계가 아니라 적용 대상이 달라요. 보안 그룹은 VM에서 `GROUP`으로 불러야 효과가 있어요.
- VM 트래픽이 걸러지려면 **데이터센터 enable + VM enable + NIC `firewall=1`** 이 모두 필요해요.
- iptables 구현은 VM NIC마다 **fwbr 브리지 + veth 쌍**을 끼워, 어떤 vmbr0 위에서도 태그 없는 프레임을 방향이 명확한 상태로 iptables에 보여 줘요.
- 규칙 평가는 연결의 첫 패킷에서만 일어나고(conntrack), 많은 주소는 **ipset**으로 해시 조회 한 번에 처리해요.

## 더 읽을거리

- Proxmox VE Administration Guide, *Proxmox VE Firewall* 장 (pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
- netfilter 프로젝트 문서: iptables, ipset, nftables (netfilter.org)
- Linux 커널 문서, bridge netfilter(`br_netfilter`) 관련 sysctl 설명 (kernel.org, networking)

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B14] 리눅스 패킷 필터: netfilter, iptables, nftables
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [23] VXLAN과 EVPN, 노드를 넘는 가상 스위치
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체


---

# 046. BGP 기초: ASN, 피어, 경로 광고

> 분류: 가상화 · 기초 지식 B18 · 원문(티스토리): https://nyam-dh.tistory.com/68

> **한 줄 요약**: BGP는 **"이 목적지는 나를 거쳐서 가면 돼요"라는 도달 정보를, 미리 정해 둔 이웃(피어)과 TCP 연결로 주고받는** 프로토콜이에요. 네트워크 묶음마다 **ASN**이라는 번호가 있고, 같은 ASN 안이면 **iBGP**, 다른 ASN 사이면 **eBGP**예요. 처음엔 IP 경로용이었지만 **address family** 확장으로 MAC 주소 같은 다른 정보도 실을 수 있게 됐어요. EVPN은 바로 이 확장을 써서 "어떤 MAC이 어느 노드에 있나"를 BGP로 광고해요.

## 이 글에서 답할 질문

- AS와 ASN은 무엇이고, BGP는 OSPF 같은 다른 라우팅 프로토콜과 무엇이 다를까요?
- BGP 피어는 어떻게 연결되고, "경로를 광고한다"는 건 정확히 무엇을 보내는 걸까요?
- iBGP와 eBGP는 왜 동작이 다르고, route reflector는 무엇을 해결할까요?
- EVPN은 왜 새 프로토콜을 만들지 않고 BGP를 썼을까요?

## 💡 비유로 먼저 잡기

**택배 회사들의 연합**을 떠올려 보세요.

- 택배 회사 하나하나가 **AS**(Autonomous System, 자율 시스템)예요. 회사마다 사업자 번호(**ASN**)가 있어요. 회사 안에서 어떤 길로 배송할지는 각자 알아서 정해요.
- 회사끼리는 **제휴 계약**(피어 세션)을 맺어요. 계약한 상대하고만 정보를 주고받아요. 모르는 회사가 갑자기 와서 정보를 주는 일은 없어요.
- 제휴사에게 "**서울 강남구 배송은 우리한테 맡기세요. 우리 → A사 경유예요**"라고 알려요. 이게 **경로 광고**예요. 경유한 회사 목록(AS_PATH)이 함께 가서, 같은 회사가 두 번 나오면 뺑뺑이라는 걸 알 수 있어요.
- 처음에는 주소(IP)만 다뤘는데, 나중에 계약서에 "**물품 종류(address family)**" 칸을 만들어서 냉장 택배, 서류 같은 다른 종류도 같은 계약으로 주고받게 됐어요. EVPN은 그 칸에 "MAC 주소"를 적는 거예요.

비유가 깨지는 지점도 있어요. BGP는 짐(패킷)을 직접 나르지 않아요. **"어디로 보내면 되는지"라는 정보만** 주고받고, 실제 패킷 전달은 그 정보로 만든 라우팅 표를 보고 커널이나 라우터 하드웨어가 해요.

## 1. 문제: 인터넷 규모의 경로 정보를 어떻게 나누나

라우터는 "목적지 대역 → 다음에 보낼 곳"이 적힌 **라우팅 표**를 보고 패킷을 보내요([B13] 네트워크 기초). 작은 망에서는 사람이 직접 적거나(정적 경로), **OSPF·IS-IS** 같은 프로토콜로 라우터끼리 자동으로 망 전체 지도를 공유해요. 이런 걸 **IGP**(Interior Gateway Protocol)라고 불러요.

IGP는 "모든 라우터가 같은 지도를 갖는다"가 전제예요. 인터넷 전체에는 맞지 않아요.

- 경로가 수십만~백만 개 규모예요. 모두에게 전체 지도를 뿌릴 수 없어요.
- 망마다 주인이 달라요. 통신사 A는 자기 내부 구조를 통신사 B에 보여 주고 싶지 않아요.
- "이 경로는 비싸니 저쪽으로 보내", "이 고객 경로만 알려 줘" 같은 **정책**이 필요해요.

그래서 망을 **AS 단위로 나누고, AS 사이에서는 "누구를 거쳐 어디에 갈 수 있다"는 요약 정보만** 주고받기로 했어요. 그게 **BGP**(Border Gateway Protocol)예요. 지금 쓰는 BGP-4는 1990년대 중반에 나왔고, 표준 문서는 RFC 4271이에요.

## 2. AS와 ASN

**AS**는 "하나의 정책으로 운영되는 네트워크 묶음"이에요. 통신사, 클라우드 업체, 큰 기업, 대학이 각각 AS 하나 이상을 운영해요. 각 AS에는 **ASN**(AS Number)이 붙어요.

| 구분 | 범위 | 용도 |
|---|---|---|
| 원래 16비트 ASN | 0 ~ 65535 | 인터넷 등록 기관에서 할당 |
| 16비트 **사설** ASN | 64512 ~ 65534 | 인터넷에 내보내지 않는 내부용. 사설 IP 대역과 같은 개념 |
| 32비트 ASN | 최대 약 42억 | 16비트가 모자라서 확장 |
| 32비트 **사설** ASN | 4200000000 ~ 4294967294 | 내부용 |

Proxmox EVPN처럼 **클러스터 내부에서만 BGP를 쓸 때는 사설 ASN**을 골라요. [23]에서 "사설 ASN 범위(64512–65534 등)를 쓰라고 권장"한다는 게 이 표의 내용이에요.

## 3. 피어 세션: 미리 정한 이웃과 TCP로

BGP의 첫 번째 특징은 **이웃을 자동으로 찾지 않는다**는 점이에요. OSPF는 같은 링크의 라우터를 멀티캐스트로 알아서 찾지만, BGP는 **관리자가 "이 주소, 이 ASN과 이야기해"라고 적어 둔 상대**하고만 연결해요. 이 상대를 **피어**(peer) 또는 **neighbor**라고 해요.

연결은 **TCP 179번 포트**예요. 신뢰성(재전송, 순서)은 TCP에 맡기니까, BGP는 같은 정보를 주기적으로 다시 보낼 필요가 없어요. **처음에 전체를 한 번 주고, 그다음엔 바뀐 것만** 보내요.

![BGP 피어 세션과 경로 광고, iBGP와 eBGP](assets/B18-bgp-basics/bgp-sessions.png)

### 메시지 네 가지

| 메시지 | 언제 | 내용 |
|---|---|---|
| **OPEN** | TCP 연결 직후 한 번 | 내 ASN, 라우터 ID, hold time, **지원 기능(capability)**. 여기서 어떤 address family를 쓸지도 협상해요 |
| **UPDATE** | 경로가 생기거나 사라질 때 | 새로 알리는 경로(목적지 + 속성)와 철회하는 경로 |
| **KEEPALIVE** | 주기적으로 | "나 살아 있어요". hold time 동안 아무것도 못 받으면 세션을 끊음 |
| **NOTIFICATION** | 오류가 났을 때 | 이유를 알리고 세션을 닫음 |

### 세션 상태

피어 하나의 연결은 이런 상태를 거쳐요. 운영 중에 가장 자주 보는 정보예요.

| 상태 | 뜻 |
|---|---|
| Idle | 아무것도 안 함. 시작 전이거나 오류 후 대기 |
| Connect | TCP 연결을 시도하는 중 |
| Active | TCP 연결이 안 돼서 다시 시도하며 기다리는 중. **이름과 달리 문제가 있다는 신호**예요 |
| OpenSent / OpenConfirm | TCP는 붙었고 OPEN을 주고받으며 조건을 맞추는 중 |
| **Established** | 정상. 이제 UPDATE로 경로를 주고받음 |

[23]의 "숫자 대신 Active/Connect가 보이면 세션이 안 붙은 거예요"가 이 표예요. 흔한 원인은 방화벽이 TCP 179를 막았거나, 상대 주소나 **ASN을 서로 다르게 적었거나**, 상대가 나를 피어로 등록하지 않은 경우예요.

hold time은 OPEN에서 둘 중 작은 값으로 정해지고, KEEPALIVE는 보통 그 1/3 간격으로 보내요. 기본값은 구현과 설정에 따라 수 초에서 수 분까지 달라요. 링크 장애를 더 빨리 알아채야 하면 **BFD** 같은 별도 프로토콜을 함께 쓰기도 해요.

## 4. 경로 광고: 무엇을 보내나

UPDATE에 담기는 경로 하나는 **목적지**와 **속성**(path attributes)으로 이뤄져요.

```
목적지(NLRI): 203.0.113.0/24
속성:
  NEXT_HOP   = 198.51.100.1     ← 이 목적지로 가려면 이 주소로 보내요
  AS_PATH    = 65010 65020      ← 지나온 AS 목록 (가장 왼쪽이 가장 최근)
  ORIGIN, LOCAL_PREF, MED, COMMUNITY …   ← 선택과 정책에 쓰는 값들
```

받은 쪽은 이렇게 처리해요.

1. **입력 정책**을 적용해요. 받기 싫은 경로를 버리거나 속성을 고쳐요.
2. 같은 목적지에 여러 경로가 있으면 **가장 좋은 하나**(best path)를 골라요. 대략 "LOCAL_PREF가 높은 것 → AS_PATH가 짧은 것 → … → eBGP로 받은 것 → 다음 홉까지 가까운 것" 같은 순서로 비교해요. 세부 순서와 단계는 구현마다 조금 달라요.
3. 고른 경로를 **라우팅 표**(리눅스라면 커널 라우팅 표)에 넣어요.
4. **출력 정책**을 거쳐 다른 피어들에게 다시 광고해요.

**AS_PATH**는 루프를 막는 장치이기도 해요. 받은 경로의 AS_PATH에 **내 ASN이 이미 있으면** 내가 보낸 정보가 돌아온 것이니 버려요. 그래서 BGP를 "경로 벡터(path vector) 프로토콜"이라고 불러요.

## 5. eBGP와 iBGP

같은 BGP지만 피어가 **다른 AS**인지 **같은 AS**인지에 따라 규칙이 달라요.

| | **eBGP** (external) | **iBGP** (internal) |
|---|---|---|
| 피어 관계 | 서로 다른 ASN | **같은 ASN** |
| 광고할 때 AS_PATH | 내 ASN을 **앞에 붙여요** | 붙이지 않아요 (같은 AS니까) |
| NEXT_HOP | 보통 나로 바꿔요 | 기본으로 그대로 둬요 |
| 받은 경로를 다시 광고 | 다른 피어들에게 전달 | **iBGP로 받은 경로는 다른 iBGP 피어에게 다시 보내지 않아요** |

마지막 줄이 중요해요. iBGP에서는 AS_PATH가 늘지 않으니 루프를 알아챌 방법이 없어요. 그래서 "iBGP로 받은 건 iBGP로 넘기지 않는다"는 규칙으로 루프를 막아요. 그 대가로 **같은 AS 안의 모든 BGP 라우터가 서로 직접 세션을 맺어야**(full mesh) 모두가 모든 경로를 받아요.

### route reflector: 풀 메시를 줄이기

풀 메시는 라우터 n대에 세션이 n(n−1)/2개 필요해요. 4대면 6개, 20대면 190개예요. 라우터가 하나 늘 때마다 모든 라우터의 설정을 고쳐야 해요.

**route reflector**(RR, RFC 4456)가 이걸 풀어요. 특정 라우터를 RR로 정하고 나머지(클라이언트)는 **RR하고만** 세션을 맺어요. RR은 "iBGP 경로를 다시 보내지 않는다" 규칙의 예외로, 클라이언트에게 받은 경로를 다른 클라이언트에게 **반사**해 줘요. 루프 방지는 경로에 붙이는 별도 속성(ORIGINATOR_ID, CLUSTER_LIST)으로 해요. 세션 수는 n개 수준으로 줄어요. RR이 하나면 그게 장애 지점이 되니 보통 두 대 이상 둬요.

| 구성 | 세션 수 | 장점 | 단점 |
|---|---|---|---|
| iBGP 풀 메시 | n(n−1)/2 | 단순. 중간 장치 없음 | 노드가 늘면 설정과 세션이 급증 |
| route reflector | 약 n (RR 수만큼 배) | 노드 추가가 쉬움 | RR 설계·이중화 필요 |

## 6. MP-BGP와 address family: IP 말고 다른 것도 싣기

원래 BGP-4의 UPDATE는 **IPv4 경로만** 담을 수 있었어요. IPv6, VPN 같은 새 요구가 생기자, 프로토콜을 새로 만드는 대신 **"이 경로가 무슨 종류인지"를 표시하는 칸**을 넣었어요. 이게 **MP-BGP**(Multiprotocol BGP, RFC 4760)예요.

- 경로 종류를 **AFI/SAFI** 두 숫자로 나타내요. 이 조합을 **address family**라고 불러요.
- 세션을 열 때 OPEN의 capability로 "나는 이 address family들을 말할 수 있어요"를 협상해요. 양쪽이 모두 켠 family만 주고받아요.

| address family (FRR 표기) | 싣는 정보 |
|---|---|
| `ipv4 unicast` | 일반 IPv4 경로 (기본) |
| `ipv6 unicast` | IPv6 경로 |
| `ipv4 vpn` 등 | 통신사 MPLS VPN 경로 |
| **`l2vpn evpn`** | **EVPN 경로: MAC/IP 위치, VNI 참여, IP 대역** |

그래서 같은 피어 세션 하나로 여러 종류의 정보를 함께 주고받을 수 있어요. Proxmox EVPN의 FRR 설정에 `address-family l2vpn evpn` 블록이 생기는 이유예요.

### EVPN에서 쓰는 두 가지 꼬리표

EVPN 경로에는 BGP의 일반 기능 두 가지가 붙어요. [23] 본문에는 직접 나오지 않지만 FRR 출력을 읽을 때 보여요.

- **RD**(Route Distinguisher): 테넌트가 다르면 같은 주소가 겹칠 수 있어요. 경로 앞에 RD를 붙여 **서로 다른 경로로 구별**해요. 출력에서 `Route Distinguisher: 10.0.0.2:3` 같은 줄로 보여요.
- **RT**(Route Target): 경로에 붙는 꼬리표(확장 커뮤니티)예요. 받는 쪽은 "이 RT가 붙은 경로는 이 VNI(또는 VRF)로 가져간다"는 규칙으로 **어느 가상 망의 정보인지** 골라 넣어요.

## 7. 대가: BGP를 쓰면 얻는 것과 잃는 것

| 얻는 것 | 잃는 것 |
|---|---|
| 수십만 경로도 다루는 검증된 규모 | 설정 항목과 개념(ASN, 피어, family, RD/RT, 정책)이 많음 |
| 바뀐 것만 보내는 증분 갱신. TCP가 신뢰성 담당 | 장애 감지가 hold time에 묶여 느릴 수 있음(BFD로 보완) |
| 정책으로 세밀한 제어 | 잘못된 정책 하나가 경로를 통째로 지우거나 퍼뜨림 |
| address family로 새 정보를 같은 틀에 실음 | 문제가 생기면 세션, 경로, 커널 표를 차례로 따라가야 해서 추적이 어려움 |
| 여러 제조사·소프트웨어(FRR 등)가 함께 쓰는 표준 | 운영자가 BGP를 알아야 함 |

## 가상화와의 연결

[23] VXLAN과 EVPN, 노드를 넘는 가상 스위치 에서 EVPN은 **"학습을 광고로 바꾸는"** 제어 평면이에요. 그 광고 수단이 BGP예요.

| 이 글의 개념 | [23]에서 |
|---|---|
| 경로 광고, 증분 갱신 | "왜 하필 BGP인가": 도달 정보를 대량으로, 안정적으로 퍼뜨리는 데 최적화된 배포 수단을 재사용했어요. VM이 생기거나 옮겨 가면 바뀐 MAC/IP 경로만 UPDATE로 퍼져요 |
| MP-BGP, address family | EVPN은 `l2vpn evpn` family로 MAC/IP 정보를 실어요. IP 경로와 같은 세션에서 공존할 수 있어요 |
| 경로 = 목적지 + NEXT_HOP | 타입 2 경로는 "목적지 MAC/IP, 다음 홉 = 그 VM이 있는 노드의 VTEP 주소, VNI"예요. 받은 노드의 FRR이 이걸 커널 VXLAN FDB와 ARP 표에 넣어요 |
| ASN, 사설 ASN | EVPN 컨트롤러에 넣는 ASN이에요. 보통 사설 범위 하나를 클러스터 전체가 함께 써요 |
| iBGP와 풀 메시 | 모든 노드가 같은 ASN이니 서로 **iBGP**예요. 컨트롤러의 피어 목록에 클러스터 노드 IP를 모두 넣는 게 곧 풀 메시 구성이에요. 노드가 아주 많아지면 route reflector를 두는 설계를 검토해요 |
| 노드당 BGP 인스턴스 하나 | FRR의 BGP 인스턴스는 노드마다 ASN 하나로 돌아서, 같은 노드에 걸리는 EVPN 컨트롤러끼리는 ASN이 같아야 해요 |
| eBGP | 출구 노드가 EVPN 망 밖의 물리 라우터와 경로를 주고받을 때는 서로 다른 ASN, 즉 eBGP가 될 수 있어요 |
| 세션 상태 | `show bgp l2vpn evpn summary`에서 Established가 아니면 피어 설정, ASN, 방화벽(TCP 179)을 확인해요 |

## 직접 확인해 보기

BGP는 FRR이 설치된 노드에서 볼 수 있어요. Proxmox에서 EVPN zone을 쓰고 있다면 이미 FRR이 돌고 있어요. 없다면 테스트용 리눅스 VM 두 대에 `frr`를 설치하고 서로 피어로 설정해 볼 수 있어요.

```bash
# 1) FRR의 BGP 데몬이 켜져 있나, TCP 179에서 듣고 있나
systemctl status frr
ss -tnp | grep ':179'
#   → 피어마다 ESTAB 연결이 하나씩 보이면 TCP 세션이 붙은 거예요.

# 2) 피어 요약 (IP 경로)
vtysh -c "show bgp summary"
#   → 피어 주소, 상대 ASN, 붙은 시간, 받은 경로 수가 나와요.
#     마지막 열에 숫자 대신 Active/Connect/Idle이 보이면 세션이 안 붙은 거예요.

# 3) EVPN family의 피어 요약 (23편과 같은 명령)
vtysh -c "show bgp l2vpn evpn summary"

# 4) 받은 EVPN 경로 보기
vtysh -c "show bgp l2vpn evpn route"
#   → "Route Distinguisher:" 줄 아래에 [2]:...(MAC/IP), [3]:...(VNI 참여), [5]:...(IP 대역)
#     같은 형태의 경로가 나와요. 대괄호 안 첫 숫자가 경로 타입이에요.

# 5) 피어 하나의 상세: 협상된 capability와 address family
vtysh -c "show bgp neighbors <피어 IP>"
#   → "BGP state = Established", hold time, 그리고 협상된 address family 목록을 찾아보세요.

# 6) 지금 적용된 설정 (Proxmox SDN이 생성한 부분 포함)
vtysh -c "show running-config"
#   → "router bgp <ASN>", "neighbor ... remote-as ...", "address-family l2vpn evpn" 블록을 보세요.
#     remote-as가 내 ASN과 같으면 iBGP, 다르면 eBGP예요.
```

## 정리

- BGP는 **미리 정한 피어와 TCP 179로** 세션을 맺고, **"이 목적지는 이 다음 홉으로"** 라는 경로를 UPDATE로 광고해요. 처음엔 전체, 그다음엔 바뀐 것만 보내요.
- 네트워크 묶음마다 **ASN**이 있고, 내부용으로는 **사설 ASN**을 써요. **AS_PATH**로 루프를 막아요.
- 같은 ASN끼리는 **iBGP**, 다른 ASN끼리는 **eBGP**예요. iBGP는 받은 경로를 다른 iBGP 피어에 넘기지 않아서 **풀 메시**가 필요하고, 규모가 크면 **route reflector**로 줄여요.
- **MP-BGP의 address family** 덕분에 IP 말고도 여러 정보를 같은 세션에 실을 수 있어요. EVPN은 `l2vpn evpn` family로 MAC/IP 위치를 광고해요.

## 더 읽을거리

- RFC 4271, *A Border Gateway Protocol 4 (BGP-4)*
- RFC 4760, *Multiprotocol Extensions for BGP-4*
- RFC 4456, *BGP Route Reflection*
- RFC 6996, *Autonomous System (AS) Reservation for Private Use*
- RFC 7432, *BGP MPLS-Based Ethernet VPN* / RFC 8365 (EVPN을 VXLAN 같은 오버레이에 쓰는 방법)
- FRRouting 문서, BGP 항목 (docs.frrouting.org)

## 관련 글

- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [23] VXLAN과 EVPN, 노드를 넘는 가상 스위치
- [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [B14] 리눅스 패킷 필터: netfilter, iptables, nftables


---

# 047. VXLAN과 EVPN, 노드를 넘는 가상 스위치

> 분류: 가상화 · 본편 23 · 원문(티스토리): https://nyam-dh.tistory.com/94

> **한 줄 요약**: VXLAN은 VM의 이더넷 프레임을 **UDP 패킷 안에 통째로 싸서** IP 망 위로 실어 나르는 기술이에요. 그러면 물리망은 노드 사이에 IP만 통하면 되고, 가상 L2 네트워크는 24비트 VNI로 1,600만 개까지 만들 수 있어요. EVPN은 여기에 **"어떤 MAC이 어느 노드에 있는지"를 BGP로 미리 알려 주는 제어 평면**을 얹어서, 모르는 목적지를 찾느라 온 사방에 뿌리는(flood) 일을 줄여요.

## 이 글에서 답할 질문

- VLAN으로도 VM 네트워크를 나눌 수 있는데, 왜 오버레이(overlay)가 필요할까요?
- VXLAN 패킷은 정확히 어떻게 생겼고, MTU는 왜 1450이 될까요?
- 상대 노드에 어떤 VM이 있는지 VXLAN은 어떻게 알까요? EVPN은 그걸 어떻게 바꿀까요?
- Proxmox의 zone, VNet, subnet은 이 원리의 어디에 대응할까요?

## 💡 비유로 먼저 잡기

회사 건물이 여러 도시에 흩어져 있다고 해 볼게요.

- 각 건물 안에서는 **사내 우편**(L2 프레임)이 오가요. 봉투에는 부서 이름(MAC)만 적혀 있어요.
- 다른 도시 건물로 사내 우편을 보내려면, 사내 봉투를 **택배 상자**(UDP/IP)에 넣고 겉에 상대 건물 주소(VTEP IP)를 적어서 일반 택배(물리 IP 망)로 보내요. 받는 쪽 건물에서 상자를 뜯으면 사내 봉투가 그대로 나와요. 이게 **VXLAN 캡슐화**예요.
- 문제는 "영업팀이 어느 건물에 있지?"를 모를 때예요. 처음엔 **모든 건물에 복사본을 보내고**(flood), 답장 오는 곳을 기억해요. 이게 VXLAN의 기본 방식이에요.
- **EVPN**은 각 건물이 "우리 건물에는 영업팀, 인사팀이 있어요"라고 **본사 게시판(BGP)에 미리 공지**하는 방식이에요. 보내기 전에 게시판만 보면 돼요.

비유가 깨지는 곳도 있어요. 택배는 느리지만, VXLAN 캡슐화는 커널이 패킷마다 헤더 몇십 바이트를 붙였다 떼는 일이라 지연이 아주 작아요. 대신 **상자 크기(MTU)가 고정**이라 내용물을 그만큼 줄여야 해요.

## 문제: VLAN만으로는 왜 부족한가

`[21] VLAN과 bond`에서 본 802.1Q VLAN은 프레임에 4바이트 태그를 붙여 L2 망을 나눠요. 작은 클러스터에선 충분해요. 규모가 커지면 세 가지 벽에 부딪혀요.

| 한계 | 이유 | 결과 |
|---|---|---|
| **개수** | VLAN ID는 12비트. 0과 4095는 예약이라 쓸 수 있는 건 4094개 | 테넌트마다 망을 몇 개씩 주면 금방 바닥나요 |
| **물리망 결합** | VLAN은 L2예요. VM이 있는 모든 노드 사이의 **모든 스위치 포트**에 그 VLAN이 허용돼 있어야 해요 | VNet 하나 만들 때마다 네트워크 팀에 스위치 설정을 요청해야 해요 |
| **L2 확장의 위험** | 큰 L2 도메인은 브로드캐스트가 전체로 퍼지고, 루프 방지(STP) 때문에 링크 일부가 놀아요 | 데이터센터 간, 랙 간을 L2로 길게 늘이기 어려워요 |

현대 데이터센터 물리망은 대부분 **L3 라우팅 망**(leaf-spine)으로 짜요. 랙과 랙 사이에는 IP 라우팅만 있고 L2는 랙 안에서 끝나요.

> 📌 **leaf-spine**: 랙마다 있는 스위치(leaf)가 모든 상위 스위치(spine)에 하나씩 연결되는 2단 구조예요. 어떤 두 랙 사이도 "leaf → spine → leaf" 두 홉이고, spine이 여러 대라 경로도 여러 개예요. 이 여러 경로에 트래픽을 나눠 싣는 게 **ECMP(Equal-Cost Multi-Path, 같은 비용 경로 여러 개에 분산)** 예요. 그런데 VM은 라이브 마이그레이션(`[30] 라이브 마이그레이션의 원리`)을 해도 **같은 IP, 같은 L2 망**에 있어야 해요. 이 모순을 푸는 게 오버레이예요.

> **오버레이(overlay)**: 물리망(언더레이, underlay) 위에 소프트웨어로 만든 논리 망. 언더레이는 **노드끼리 IP로 통하기만** 하면 되고, 가상 망의 개수·구조는 언더레이 설정과 무관해져요.

## 원리 1: VXLAN 캡슐화

VXLAN(Virtual eXtensible LAN)은 2014년 RFC 7348로 정리됐어요. 아이디어는 단순해요. **이더넷 프레임 전체를 UDP 페이로드로 넣는다.**

![VXLAN 캡슐화와 MTU](assets/23-sdn-vxlan-evpn/vxlan-encap.png)

### 패킷 구조

바깥에서 안쪽 순서로 보면 이래요.

| 계층 | 크기 | 내용 |
|---|---|---|
| 바깥 이더넷 헤더 | 14바이트 | 노드 물리 NIC의 MAC → 다음 홉의 MAC |
| 바깥 IP 헤더 | 20바이트 (IPv4) | **출발 VTEP IP → 도착 VTEP IP** |
| 바깥 UDP 헤더 | 8바이트 | 목적지 포트 **4789** (IANA 지정, Proxmox 기본값) |
| VXLAN 헤더 | 8바이트 | 플래그 + **VNI 24비트** + 예약 비트 |
| 안쪽 이더넷 프레임 | 원래 크기 | VM이 보낸 프레임 그대로 (VM MAC, VM IP, …) |

**VTEP**(VXLAN Tunnel End Point)은 캡슐화하고 푸는 지점이에요. Proxmox에서는 **각 노드의 커널**이 VTEP이에요. 리눅스 커널에는 `vxlan` 타입 네트워크 장치가 있어서, 이 장치로 보낸 프레임은 커널이 VXLAN 헤더를 붙여 UDP로 내보내요.

**VNI**(VXLAN Network Identifier)는 VLAN ID의 역할이에요. 24비트라서 약 1,677만 개를 구분할 수 있어요. 받는 VTEP은 VNI를 보고 "이 프레임은 어느 가상 망 소속인지" 판단해 해당 브리지로 넘겨요.

### 바깥 UDP 출발지 포트의 비밀

목적지 포트는 4789로 고정인데, **출발지 포트는 안쪽 프레임의 헤더(주소, 포트)를 해시한 값**을 써요. 왜일까요?

언더레이 라우터는 여러 경로에 트래픽을 나눌 때(ECMP, 위 용어 박스) 보통 바깥 헤더의 5-튜플(출발지/목적지 IP, 프로토콜, 출발지/목적지 포트)을 해시해요. 두 노드 사이 VXLAN 트래픽은 바깥 IP가 늘 같으니, 출발지 포트까지 고정이면 **모든 VM 트래픽이 한 경로로만** 몰려요. 안쪽 흐름마다 출발지 포트를 다르게 해 주면 언더레이가 자연스럽게 경로를 분산해요. UDP를 고른 이유 중 하나가 이거예요. 새 프로토콜 번호를 만들면 기존 라우터의 해시·방화벽이 이해하지 못하니까요.

### MTU: 50바이트는 어디서 오나

MTU는 **IP 패킷의 최대 크기**예요. 이더넷 헤더는 MTU에 포함되지 않아요. 언더레이 MTU가 1500이면 바깥 IP 패킷이 1500바이트를 넘을 수 없어요.

```
바깥 IP 패킷 1500 = 바깥 IP 20 + UDP 8 + VXLAN 8 + 안쪽 이더넷 14 + 안쪽 IP 패킷
                → 안쪽 IP 패킷 ≤ 1500 − 50 = 1450
```

바깥 이더넷 헤더 14바이트는 MTU 계산에 안 들어가고, 대신 **안쪽 이더넷 헤더 14바이트가 들어가요.** 그래서 합이 50이에요. VM의 NIC MTU를 1450으로 낮추거나, 언더레이 MTU를 키워야(예: 점보 프레임 9000) 해요.

이걸 안 맞추면 증상이 묘해요. `ping`(작은 패킷)이나 SSH 로그인은 되는데, 큰 파일 전송이나 HTTPS 페이지 로딩이 멈춰요. 큰 패킷만 언더레이에서 버려지기 때문이에요. 경로 MTU 탐색(PMTUD)이 ICMP 차단 등으로 제대로 안 되면 더 그래요.

> 📌 **PMTUD(Path MTU Discovery)**: 보내는 쪽이 "쪼개지 마시오(DF)" 표시를 단 패킷을 보내고, 중간 라우터가 "너무 커서 못 보내요"라는 ICMP 메시지를 돌려주면 그걸 보고 패킷 크기를 줄이는 방식이에요. 방화벽이 이 ICMP를 막으면 보내는 쪽은 이유도 모른 채 큰 패킷만 계속 잃어요.

## 원리 2: "그 MAC은 어느 노드에 있나?" 데이터 평면 학습

캡슐화 방법은 정해졌어요. 그런데 VM A(노드 1)가 VM B에게 프레임을 보낼 때, 노드 1의 VTEP은 **바깥 목적지 IP를 무엇으로 적어야 할까요?** VM B가 노드 2에 있는지 노드 3에 있는지 알아야 해요.

일반 스위치가 MAC 학습(`[20] Linux bridge와 tap`)으로 푸는 문제와 같아요. VXLAN의 기본 답도 같아요. **flood and learn**이에요.

1. VM A가 VM B의 IP에 대한 **ARP 요청**(브로드캐스트)을 보내요.
2. 노드 1의 VTEP은 목적지를 모르니, 이 프레임을 **같은 VNI에 속한 모든 VTEP**에 복사해서 보내요. 이런 트래픽을 BUM(Broadcast, Unknown unicast, Multicast)이라고 해요.
3. 노드 2가 받아 풀어서 VM B에게 전달하고, 동시에 **"VM A의 MAC은 노드 1 IP 뒤에 있다"** 를 자기 포워딩 테이블(FDB)에 적어요.
4. VM B의 ARP 응답은 유니캐스트로 노드 1에 바로 가고, 노드 1도 "VM B의 MAC은 노드 2 뒤"를 배워요.

2번에서 "모든 VTEP에 복사"하는 방법은 두 가지예요.

| 방법 | 동작 | 장단점 |
|---|---|---|
| **멀티캐스트** | VNI마다 멀티캐스트 그룹을 정하고, 언더레이가 복제 | 언더레이가 멀티캐스트 라우팅을 지원해야 해요. 실제 환경에선 부담이 커요 |
| **헤드엔드 복제** (head-end/ingress replication) | 보내는 VTEP이 **피어 목록의 노드마다 유니캐스트로 하나씩** 복사해서 보냄 | 언더레이는 평범한 유니캐스트만 있으면 돼요. 대신 노드 수에 비례해 복사본이 늘어요 |

Proxmox의 **VXLAN zone**은 피어 주소 목록(Peers Address List)을 받아요. 공식 문서도 "클러스터의 모든 노드를 여기 적어야 한다"고 해요. 멀티캐스트 대신 이 목록의 노드들에 BUM 트래픽을 복제해 보내는 구조예요. 소규모 클러스터에선 이 방식이 간단하고 충분해요.

### flood and learn의 대가

- **BUM 트래픽이 노드 수만큼 증폭돼요.** ARP, DHCP 요청 하나가 피어 수만큼 복사돼요.
- **학습은 시간이 걸리고 잊혀요.** FDB 항목은 일정 시간이 지나면 지워지고, 그러면 다시 flood해요.
- **L3 정보가 없어요.** VTEP은 MAC 위치만 알지, 그 MAC이 어떤 IP를 쓰는지는 몰라요. 그래서 ARP를 대신 답해 주거나(ARP 억제), 노드에서 바로 라우팅해 주는 일을 할 수 없어요.

이 문제를 **제어 평면**으로 푸는 게 EVPN이에요.

## 원리 3: EVPN, BGP로 MAC과 IP를 광고하기

EVPN(Ethernet VPN)은 원래 통신사 MPLS 망을 위해 RFC 7432(2015)로 만들어졌고, 나중에 VXLAN 같은 오버레이에 쓰는 방법이 RFC 8365로 정리됐어요. 핵심은 **"학습"을 "광고"로 바꾸는 것**이에요.

![flood and learn과 EVPN 제어 평면](assets/23-sdn-vxlan-evpn/evpn-control-plane.png)

### 왜 하필 BGP인가

BGP는 인터넷에서 수십만 개 경로를 교환하는 프로토콜이에요. 처음부터 **"이 목적지는 저쪽으로"라는 도달 정보를 대량으로, 안정적으로 퍼뜨리는** 데 최적화돼 있어요. 멀티프로토콜 확장(MP-BGP) 덕분에 IP 경로 말고 다른 종류의 정보도 실을 수 있어서, EVPN은 `l2vpn evpn`이라는 주소 계열(address family)로 MAC/IP 정보를 실어요. 새 프로토콜을 만드는 대신 이미 검증된 배포 수단을 재사용한 거예요.

### 주요 경로 타입

EVPN 메시지는 "경로 타입(route type)"으로 나뉘어요. VXLAN 환경에서 중요한 건 세 가지예요.

| 타입 | 이름 | 담는 정보 | 쓰임 |
|---|---|---|---|
| **2** | MAC/IP Advertisement | "MAC m(그리고 IP i)은 VTEP v 뒤, VNI n에 있다" | 유니캐스트 목적지를 flood 없이 바로 찾음. ARP 억제에 사용 |
| **3** | Inclusive Multicast Ethernet Tag | "VTEP v는 VNI n에 참여한다" | BUM을 복제해 보낼 **피어 목록을 자동으로** 만듦 |
| **5** | IP Prefix | "서브넷 p는 VTEP v(또는 VRF)로" | 서브넷 경로, 외부로 나가는 기본 경로 광고 |

### 흐름

1. VM B가 노드 2에서 시작해 첫 패킷을 보내요. 노드 2의 리눅스 브리지가 VM B의 MAC을 로컬에서 학습해요.
2. 노드 2의 라우팅 데몬(FRR)이 커널 테이블 변화를 보고, **타입 2 경로**로 "MAC_B / IP_B는 VTEP 노드2, VNI 10000"을 BGP 피어에게 광고해요.
3. 노드 1의 FRR이 이 경로를 받아 **커널의 VXLAN FDB와 이웃(ARP) 테이블에 미리 넣어요.**
4. 이제 VM A가 IP_B로 ARP 요청을 보내면, 노드 1은 이미 답을 알아요. **ARP 억제(ARP suppression)** 가 켜져 있으면 노드 1이 로컬에서 대신 답하고, 요청을 flood하지 않아요.
5. 실제 데이터 프레임은 처음부터 노드 2로 유니캐스트 캡슐화돼서 가요.

중요한 구분이 있어요. **EVPN은 데이터 평면을 바꾸지 않아요.** 패킷은 여전히 VXLAN으로 캡슐화돼서 UDP 4789로 가요. 바뀌는 건 **"어디로 보낼지"를 아는 방법**뿐이에요. 데이터 평면(VXLAN)과 제어 평면(BGP EVPN)이 분리돼 있다는 게 이 구조의 핵심이에요.

### 분산 게이트웨이와 VRF

EVPN zone이 단순 L2 확장을 넘어서는 지점은 **라우팅**이에요.

- **애니캐스트 게이트웨이(anycast gateway)**: 서브넷의 게이트웨이 IP(예: 10.0.1.1)를 **모든 노드의 VNet 브리지에 똑같이** 설정해요. MAC도 같은 값(VNet MAC Address)을 써요. 공식 문서 표현대로, 브리지 IP가 모든 노드에서 같아서 게스트가 그 주소를 게이트웨이로 쓸 수 있어요. 그래서 VM은 **자기가 돌고 있는 노드에서 바로 라우팅**돼요. 중앙 라우터까지 갔다 오는 헤어핀 트래픽이 없고, 마이그레이션 후에도 게이트웨이 MAC이 같아서 VM의 ARP 캐시가 그대로 유효해요.
- **VRF(Virtual Routing and Forwarding)**: 한 노드 안에 **라우팅 테이블을 여러 벌** 두는 기능이에요. Proxmox EVPN에서는 **zone 하나 = VRF 하나 = 테넌트 하나의 라우터**라고 보면 돼요. 서로 다른 zone은 라우팅 테이블이 아예 따로라서 기본적으로 서로 보이지 않아요. 멀티테넌트 격리의 단위예요.
- **VRF VXLAN ID (L3 VNI)**: 같은 zone 안에서 **서로 다른 VNet(서브넷) 사이**를 오가는 패킷은 어느 VNet의 VNI로 보내야 할까요? 어느 쪽도 아니에요. 그래서 zone마다 **라우팅 전용 VNI를 하나 더** 정해요. 이게 VRF VXLAN ID예요. 정리하면 VNet의 VNI(L2 VNI)는 "같은 서브넷 안 프레임", zone의 VRF VXLAN ID(L3 VNI)는 "라우팅된 패킷"을 실어요.
- **출구 노드(exit node)**: EVPN 망 밖(인터넷, 사내망)으로 나가는 문이에요. 지정한 노드가 EVPN 안쪽에 "밖으로 가려면 나한테 와"라는 기본 경로를 광고하고, 안과 밖 사이를 라우팅해요. 출구 노드가 여러 대면 안쪽 노드들은 트래픽을 그들에게 나눠 보내요.
- **SNAT와 Primary Exit Node**: 서브넷에 SNAT를 켜면 VM의 사설 IP가 출구 노드의 IP로 바뀌어 나가요(20편의 MASQUERADE와 같은 원리). 그런데 conntrack(연결 추적) 표는 노드마다 따로라서, 가는 패킷은 출구 노드 A로, 돌아오는 패킷은 출구 노드 B로 오면 B는 그 연결을 몰라 주소를 되돌리지 못해요. 상위 라우터가 ECMP를 지원하지 않아 들어오는 길을 하나로 정해야 할 때도 마찬가지예요. 그래서 이런 경우에는 **Primary Exit Node**로 한 노드를 정해 **나가고 들어오는 길을 그 노드 하나로** 모아요.

## 분류 기준: Proxmox의 zone 타입

Proxmox SDN은 세 층으로 추상화해요.

- **zone**: 격리 방식과 범위를 정하는 틀. "이 가상 망들을 어떤 기술로 나눌까?"
- **VNet**: zone 안의 가상 L2 망 하나. 각 노드에 같은 이름의 브리지 장치로 생기고, VM NIC는 vmbr0 대신 이 VNet에 붙어요.
- **subnet**: VNet에 붙는 IP 대역과 게이트웨이. IPAM·DHCP·SNAT 같은 L3 기능의 기준이에요.

이 세 층이 각 노드에서 실제로 어떤 장치가 되는지 VXLAN zone을 예로 보면 이래요.

![zone·VNet·subnet이 노드마다 만드는 장치](assets/23-sdn-vxlan-evpn/sdn-objects-to-devices.png)

zone 타입을 가르는 축은 두 개예요. **① 프레임을 무엇으로 구분하나(데이터 평면)**, **② 위치 정보를 어떻게 얻나(제어 평면)**.

| zone | ① 구분 방식 | ② 제어 평면 | 언더레이 요구 | VNet의 Tag 의미 |
|---|---|---|---|---|
| **Simple** | 노드 로컬 브리지 (노드 밖으로 안 나감) | 없음 | 없음 | 없음 |
| **VLAN** | 802.1Q 태그 | 없음 (스위치 MAC 학습) | 모든 스위치에 VLAN 허용 | VLAN ID |
| **QinQ** | 802.1Q 태그 2겹 (zone=바깥, VNet=안쪽) | 없음 | 스위치가 이중 태그 지원 | 안쪽 VLAN ID |
| **VXLAN** | VXLAN 캡슐화 (UDP) | 없음 (flood and learn, 피어 목록) | 노드 간 IP 통신, MTU 여유 | VNI |
| **EVPN** | VXLAN 캡슐화 (UDP) | **BGP EVPN** (FRR) | 노드 간 IP 통신, MTU 여유 | VNI |

> 💡 **QinQ의 MTU**: 태그가 하나 더 붙어 4바이트가 늘어요. 공식 문서는 1500 업링크라면 1496처럼 4바이트 줄이라고 안내해요.

## 대가

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| VLAN zone | 단순함, 캡슐화 비용 없음, 기존 스위치와 바로 연동 | VLAN 개수 한계, 스위치 설정에 종속 |
| VXLAN zone | 언더레이와 분리, VNI 1,600만 개, L3 언더레이 위에서 동작 | MTU 50바이트 손해, BUM이 피어 수만큼 복제, 캡슐화 CPU 비용(NIC 오프로드로 완화) |
| EVPN zone | flood 감소, ARP 억제, 분산 라우팅, VRF 격리 | FRR·BGP 운영 지식 필요, 장애 시 원인 추적이 어려움, 일부 기능은 기술 미리보기 |

공식 문서 기준으로 **SDN 코어는 정식 지원**이지만, IPAM(DHCP 포함)과 FRRouting 기반 컨트롤러 연동은 **기술 미리보기(tech preview)** 로 표시돼 있어요. 운영에 들이기 전에 현재 버전 문서를 꼭 확인하세요.

## Proxmox에서는

### 설정 파일과 적용 흐름

```
GUI / API 편집
   └→ /etc/pve/sdn/*.cfg      (zones.cfg, vnets.cfg, subnets.cfg, controllers.cfg, ipams.cfg, dns.cfg)  ← "pending" 상태
        └→ Apply (Datacenter → SDN)
             ├→ 각 노드: /etc/network/interfaces.d/sdn 생성 → ifupdown2로 리로드
             └→ EVPN이면: /etc/frr/frr.conf 생성 → FRR 리로드
```

- PVE 8.1부터 SDN 코어 패키지가 기본 설치돼요.
- 생성된 설정이 읽히려면 각 노드의 `/etc/network/interfaces` 끝에 `source /etc/network/interfaces.d/*` 줄이 있어야 해요.
- 변경은 바로 반영되지 않고 **pending**으로 쌓였다가, Apply할 때 클러스터 전체에 한 번에 반영돼요. GUI의 Apply는 API의 `PUT /cluster/sdn`에 해당하고, CLI로는 `pvesh set /cluster/sdn`이에요.
- EVPN을 쓰려면 각 노드에 FRR이 켜져 있어야 해요. 공식 문서는 `frr-pythontools` 설치와 `frr.service` 활성화를 안내해요.
- EVPN 컨트롤러에는 **ASN**(BGP에서 쓰는 "자율 시스템 번호")과 **피어 목록**(클러스터 노드 IP들)을 넣어요. 보통 EVPN 컨트롤러는 클러스터에 **하나** 만들고, 모든 노드가 그 ASN 하나를 함께 써서 서로 iBGP(같은 ASN끼리의 BGP)로 경로를 주고받아요. 노드마다 FRR의 BGP 인스턴스는 ASN 하나로 돌기 때문에, EVPN 컨트롤러를 여러 개 만들더라도 **같은 노드에 걸리는 것끼리는 ASN이 같아야** 해요. 사설 ASN 범위(64512–65534 등)를 쓰라고 권장해요.

### VM 쪽에서 보이는 것

VNet을 만들고 Apply하면, VM의 네트워크 장치 브리지 목록에 vmbr0 옆으로 VNet 이름이 생겨요. VM 설정 파일에서는 이렇게 보여요.

```
net0: virtio=BC:24:11:xx:xx:xx,bridge=myvnet1
```

VM 입장에서는 그냥 브리지에 붙은 것과 같아요. 캡슐화는 전부 노드 커널이 VNet 브리지 뒤의 vxlan 장치에서 처리해요. VM은 자기가 오버레이 위에 있는지 몰라요. 다만 **MTU만은 VM이 알아야** 해요. 게스트 NIC MTU를 1450으로 맞추거나, NIC 설정의 MTU 옵션으로 넘겨 줘야 해요.

## 직접 확인해 보기

```bash
# 1) 노드에 만들어진 vxlan 장치와 VNI, 포트 확인
ip -d link show type vxlan
#   → 각 장치 줄에서 "vxlan id <VNI>", "dstport 4789", "local <이 노드 VTEP IP>"를 보세요.
#     VNI가 VNet의 Tag와 같아야 해요.

# 2) SDN이 생성한 네트워크 설정
cat /etc/network/interfaces.d/sdn
#   → VNet 브리지와 vxlan 장치 정의가 보여요. VXLAN zone이면 피어 IP 목록이 들어가 있어요.

# 3) VXLAN 포워딩 테이블: 어느 MAC이 어느 VTEP 뒤에 있나
bridge fdb show dev <vxlan장치이름>
#   → "<MAC> dst <원격 노드 IP>" 형태의 줄을 보세요.
#     00:00:00:00:00:00 dst <IP> 줄들은 BUM을 복제해 보낼 피어 목록이에요(헤드엔드 복제).

# 4) 언더레이에서 실제 캡슐화된 패킷 보기
tcpdump -ni <물리 NIC> udp port 4789
#   → 바깥은 노드 IP ↔ 노드 IP, 안쪽(tcpdump가 "VXLAN, ... vni N"으로 해석)에 VM의 MAC/IP가 보여요.

# 5) EVPN: BGP 세션과 학습한 경로 (FRR)
vtysh -c "show bgp l2vpn evpn summary"
#   → 피어마다 상태와 받은 경로 수가 보여요. 숫자 대신 Active/Connect가 보이면 세션이 안 붙은 거예요.
vtysh -c "show evpn vni"
#   → 로컬 VNI 목록과 각 VNI의 원격 VTEP 수를 보세요.
vtysh -c "show evpn mac vni all"
#   → MAC마다 local인지, remote면 어느 VTEP인지 나와요. 이게 타입 2 경로로 받은 정보예요.

# 6) MTU가 맞는지: VM 안에서 단편화 금지 ping
ping -M do -s 1422 <다른 노드의 VM IP>
#   → 1422 + ICMP 8 + IP 20 = 1450. 이게 되고 더 큰 크기에서 실패하면 MTU가 1450으로 맞춰진 거예요.
```

## 정리

- 오버레이는 **언더레이(물리망)와 가상 망을 분리**해요. 언더레이는 노드 간 IP 통신만 제공하고, 가상 L2 망의 개수와 구조는 소프트웨어가 정해요.
- VXLAN은 이더넷 프레임을 **UDP(4789) 안에** 넣고 24비트 **VNI**로 망을 구분해요. 오버헤드 50바이트 때문에 1500 언더레이에선 VM MTU가 1450이 돼요.
- 기본 VXLAN은 **flood and learn**으로 MAC 위치를 배워요. Proxmox VXLAN zone은 피어 목록에 BUM을 복제해 보내요.
- EVPN은 **BGP로 MAC/IP 위치를 미리 광고**해 flood를 줄이고, 애니캐스트 게이트웨이와 VRF로 분산 라우팅·테넌트 격리를 제공해요. 데이터 평면은 여전히 VXLAN이에요.
- Proxmox SDN은 **zone(기술) → VNet(L2 망) → subnet(L3)** 으로 이 원리를 감싸고, `/etc/pve/sdn`의 설정을 Apply 때 각 노드의 ifupdown2·FRR 설정으로 바꿔 넣어요.

## 더 읽을거리

- RFC 7348, *Virtual eXtensible Local Area Network (VXLAN)*
- RFC 7432, *BGP MPLS-Based Ethernet VPN*
- RFC 8365, *A Network Virtualization Overlay Solution Using Ethernet VPN (EVPN)*
- Proxmox VE Administration Guide, *Software-Defined Network* 장 (pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- FRRouting 문서, EVPN 항목 (docs.frrouting.org)

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B18] BGP 기초: ASN, 피어, 경로 광고
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법


---

# 048. 리눅스 권한 모델: UID, capability, LSM, seccomp

> 분류: 가상화 · 기초 지식 B19 · 원문(티스토리): https://nyam-dh.tistory.com/69

> **한 줄 요약**: 리눅스 커널은 시스템 콜이 들어올 때마다 "이 프로세스가 이 일을 해도 되나"를 여러 겹으로 물어요. **seccomp**가 입구에서 시스템 콜 자체를 거르고, 안에서는 **UID/GID와 파일 권한 비트**(재량 접근 제어), root의 힘을 조각낸 **capability**, 관리자 정책을 강제하는 **LSM**(AppArmor, SELinux)이 차례로 검사해요. 컨테이너 보안은 이 겹들을 어떻게 조합하느냐의 문제예요.

## 이 글에서 답할 질문

- 커널은 "누가" 요청했는지를 무엇으로 알고, root는 왜 특별할까요?
- root의 힘을 왜 capability라는 조각으로 나눴을까요? setuid는 무엇이 문제였을까요?
- 파일 권한이 있는데 AppArmor나 SELinux 같은 LSM은 왜 또 필요할까요?
- seccomp는 다른 겹과 무엇이 다르고, eBPF는 여기에 어떻게 엮일까요?

## 💡 비유로 먼저 잡기

**호텔**을 떠올려 보세요.

- 손님마다 **객실 번호가 적힌 카드키(UID)** 를 받아요. 객실 문은 카드 번호가 맞아야 열려요. 객실 주인은 친구에게 문을 열어 줄지 스스로 정할 수 있어요. 이게 **재량 접근 제어**(DAC)예요.
- 지배인은 **마스터키(root)** 를 가져요. 어느 문이든 열려요. 너무 강해서, 요즘은 마스터키 대신 "청소용 키", "보일러실 키"처럼 **용도별 키(capability)** 로 나눠 줘요.
- 객실 주인이 허락해도 **소방 규정상 못 들어가는 곳**이 있어요. 손님도 지배인도 이 규정은 못 바꿔요. 이게 **강제 접근 제어**(MAC), 리눅스에서는 **LSM**이에요.
- 아예 로비 입구에서 **"이 손님은 엘리베이터, 식당만 이용 가능"** 이라고 이용 목록을 정해 둘 수도 있어요. 방에 가 보기도 전에 걸러요. 이게 **seccomp**예요.

비유가 깨지는 곳도 있어요. 호텔 키는 사람에게 주지만, 리눅스에서 권한은 **프로세스**가 들고 다녀요. 같은 사람이 띄운 프로세스라도 각자 다른 권한을 가질 수 있고, 자식 프로세스는 부모의 권한을 물려받아요.

## 1. 신분: UID와 GID

커널은 사람 이름을 몰라요. 프로세스마다 붙은 **숫자**만 봐요.

| 개념 | 뜻 |
|---|---|
| **UID** (User ID) | 사용자 번호. `/etc/passwd`가 이름 ↔ 번호를 대응시키지만, 커널은 번호만 써요 |
| **GID** (Group ID) | 그룹 번호. 프로세스는 주 그룹 하나와 보조 그룹 여러 개를 가져요 |
| **UID 0** | **root**. 이름이 아니라 번호 0이 특별해요. 이름을 바꿔도 0이면 root예요 |

프로세스는 사실 UID를 여러 개 들고 있어요.

| 이름 | 쓰임 |
|---|---|
| real UID | "원래 누가 띄웠나". 신호 보내기 권한 등에 써요 |
| **effective UID** | **권한 검사에 쓰는 UID**. 보통 real과 같아요 |
| saved UID | 권한을 잠깐 내렸다가 다시 올릴 때 쓰는 보관용 |

(파일 접근에는 정확히는 effective UID를 따라가는 filesystem UID를 쓰지만, 보통은 같은 값이라 effective UID로 생각해도 돼요.)

### 파일 권한 비트: 재량 접근 제어(DAC)

파일마다 **소유자 UID, 소유 그룹 GID, 권한 비트 9개**가 디스크에 기록돼 있어요.

```
-rw-r----- 1 root shadow 1234 /etc/shadow
 └┬┘└┬┘└┬┘
 소유자 그룹 나머지   (r=읽기 w=쓰기 x=실행)
```

커널이 파일을 열 때 하는 검사는 단순해요. 내 effective UID가 소유자면 첫 세 비트를, 아니고 내 그룹 중에 소유 그룹이 있으면 가운데 세 비트를, 둘 다 아니면 마지막 세 비트를 봐요. 소유자가 권한 비트를 마음대로 바꿀 수 있어서 **재량**(Discretionary) 접근 제어라고 불러요.

그리고 **UID 0은 이 검사를 대부분 건너뛰어요.** 이게 전통적인 root의 의미예요.

### setuid: 일반 사용자가 root 일을 잠깐 하는 방법

일반 사용자가 자기 비밀번호를 바꾸려면 root만 쓸 수 있는 `/etc/shadow`를 고쳐야 해요. 그래서 실행 파일에 **setuid 비트**가 있어요.

```
-rwsr-xr-x 1 root root ... /usr/bin/passwd
    ^ s = setuid
```

setuid 파일을 실행하면 프로세스의 **effective UID가 파일 소유자(root)로** 바뀌어요. `passwd`는 root 권한으로 돌면서 "자기 비밀번호만 바꾼다"는 규칙을 스스로 지켜요.

문제는 **전부 아니면 전무**라는 점이에요. 비밀번호 파일 하나 고치자고 root 전체를 줘요. setuid 프로그램에 버그가 하나만 있어도 공격자는 root를 얻어요. 실제로 setuid 프로그램은 오랫동안 권한 상승 공격의 단골 표적이었어요.

## 2. capability: root의 힘을 조각내기

그래서 리눅스는 2.2 커널(1999년 무렵)부터 root의 특권을 **용도별 조각**으로 나눴어요. 이게 **capability**예요. 지금은 40여 개가 있어요.

| capability | 허용하는 일 |
|---|---|
| `CAP_NET_BIND_SERVICE` | 1024 미만 포트에 bind |
| `CAP_NET_ADMIN` | 네트워크 설정 (IP, 라우팅, 방화벽 규칙) |
| `CAP_NET_RAW` | raw 소켓 (ping, 패킷 캡처) |
| `CAP_DAC_OVERRIDE` | 파일 권한 비트 검사 무시 |
| `CAP_CHOWN` | 파일 소유자 바꾸기 |
| `CAP_SYS_MODULE` | 커널 모듈 로드/제거 |
| `CAP_SYS_TIME` | 시스템 시계 변경 |
| `CAP_SYS_RAWIO` | I/O 포트, `/dev/mem` 같은 날것 접근 |
| `CAP_MKNOD` | 장치 노드 만들기 |
| `CAP_SYS_ADMIN` | mount, 이름 공간 조작 등 **잡다한 관리 작업 모음** |

> 💡 `CAP_SYS_ADMIN`은 너무 많은 일을 묶어 둬서 "새로운 root"라고 불릴 정도예요. 이걸 주면 사실상 많은 걸 준 셈이라, 컨테이너에서 가장 조심하는 조각이에요.

이제 커널의 검사는 "UID가 0인가?"가 아니라 **"이 프로세스가 이 capability를 가졌나?"** 로 바뀌었어요. root 프로세스는 기본으로 모든 조각을 갖고, 일반 프로세스는 하나도 없어요. 그 사이를 자유롭게 고를 수 있게 된 거예요.

### 프로세스가 가진 capability 집합

프로세스마다 capability를 여러 **집합**(set)으로 들고 있어요. `/proc/<PID>/status`에 16진수 비트마스크로 보여요.

| 집합 | `/proc` 표시 | 뜻 |
|---|---|---|
| effective | `CapEff` | **지금 실제로 검사에 쓰이는** 것 |
| permitted | `CapPrm` | effective로 켤 수 있는 최대치 |
| inheritable | `CapInh` | exec 후에 넘겨줄 수 있는 것 |
| **bounding** | `CapBnd` | **이 프로세스와 자손이 영영 얻을 수 없는 것을 빼 둔 상한**. 한 번 빼면 되돌릴 수 없어요 |
| ambient | `CapAmb` | root가 아닌 프로그램을 exec해도 유지되는 것 |

컨테이너에서 중요한 건 **bounding 집합**이에요. LXC가 컨테이너 init을 띄우기 전에 `CAP_SYS_MODULE` 같은 조각을 bounding에서 빼면, 그 안의 어떤 프로세스도(setuid root 프로그램을 실행해도) 그 조각을 다시 얻지 못해요. [25]의 "capability 제거"가 이거예요.

실행 파일에 capability를 붙일 수도 있어요(**file capability**). setuid root 대신 "이 프로그램엔 `CAP_NET_BIND_SERVICE`만"처럼 필요한 조각만 줘서 setuid의 위험을 줄여요.

## 3. user namespace: 신분 번역표 (개요)

[24]의 namespace는 프로세스가 **무엇을 보는지**를 나눠요. 그중 **user namespace**는 특별히 **신분 자체**를 나눠요.

- user namespace는 **UID/GID 번역표**를 가져요. 예: "안쪽 0~65535 = 바깥 100000~165535".
- 커널 내부에는 바깥쪽 UID(kuid)만 있고, 번역은 **경계를 넘을 때만** 일어나요. 그래서 안에서 root로 보이는 프로세스가 커널 눈에는 일반 사용자 100000이에요.
- capability도 **user namespace에 상대적**이에요. 안쪽 root는 **자기 namespace가 소유한 자원**(자기 network namespace의 인터페이스 등)에 대해서만 capability를 가져요. 시계, 커널 모듈처럼 호스트 전체의 자원은 **최초(호스트) user namespace**의 capability를 요구하니 손댈 수 없어요.

이 번역표가 바인드 마운트, rootfs 소유자에 어떻게 드러나는지는 [25]에서 자세히 다뤄요. 여기서 기억할 건 하나예요. **"root인가?"라는 질문은 이제 "어느 user namespace에서 root인가?"로 바뀌었다**는 거예요.

## 4. LSM: 주인도 못 푸는 강제 규칙

DAC와 capability는 결국 **신분**으로 판단해요. root(또는 해당 capability를 가진 프로세스)라면 통과해요. 하지만 이런 요구가 있어요.

- "웹 서버 프로세스는 root로 돌더라도 `/var/www` 밖에는 쓰지 못해야 한다"
- "컨테이너 안의 root는 `/proc/sysrq-trigger`에 쓰지 못해야 한다"

신분과 무관하게 **관리자가 정한 정책을 강제**하는 방식을 **강제 접근 제어**(Mandatory Access Control, **MAC**)라고 해요. 네트워크의 MAC 주소와는 관계없는 말이에요. 프로세스가 스스로 정책을 풀 수 없다는 점이 "강제"예요.

리눅스는 MAC 구현을 하나로 정하지 않고, 커널 곳곳에 **훅**(hook)을 뚫어 두고 보안 모듈이 거기에 붙게 했어요. 이 틀이 **LSM**(Linux Security Modules)이에요.

- 커널은 파일 열기, 실행, 마운트, 소켓 생성 같은 지점에서 먼저 DAC·capability 검사를 하고, 이어서 **LSM 훅을 불러 "이것도 괜찮나?"** 물어요.
- LSM은 **거부만** 할 수 있어요. DAC가 거부한 걸 LSM이 허용해 주지는 못해요. 겹이 늘수록 제한이 더해질 뿐이에요.

| | AppArmor | SELinux |
|---|---|---|
| 정책 단위 | **경로** 기반 프로필. "이 프로그램은 `/etc/foo/**` 읽기만" | **라벨** 기반. 모든 파일·프로세스에 보안 문맥(라벨)을 붙이고 라벨끼리의 규칙으로 판단 |
| 장점 | 읽고 쓰기 쉬움. 프로필을 프로그램별로 점진 적용 | 표현력이 큼. 파일이 이동·하드링크돼도 라벨이 따라감 |
| 주로 쓰는 곳 | Debian, Ubuntu, SUSE, **Proxmox** | RHEL, Fedora 계열, Android |
| 모드 | enforce(막음) / complain(기록만) | enforcing / permissive |

Proxmox는 Debian 기반이라 AppArmor를 써요. LXC 컨테이너마다 프로필을 걸어 `/proc`, `/sys`의 민감한 곳에 쓰기나 위험한 마운트를 막아요. 프로세스에 걸린 프로필은 `/proc/<PID>/attr/current`에서 보여요. (최근 커널은 여러 LSM을 동시에 쌓을 수 있어서, 이 파일 경로는 LSM 구성에 따라 다를 수 있어요.)

## 5. seccomp: 입구에서 시스템 콜 자체를 거르기

지금까지의 겹은 전부 **시스템 콜 안쪽**에서 일어나요. 커널 코드가 이미 돌기 시작한 뒤에 "이 파일 열어도 돼?"를 물어요. 그런데 커널 코드 자체에 버그가 있다면, 검사에 닿기도 전에 뚫릴 수 있어요.

**seccomp**(secure computing)는 **시스템 콜 입구**에서 걸러요([B06] 시스템 콜과 사용자/커널 공간). 커널은 시스템 콜 번호와 인자를 보고, 미리 붙여 둔 필터의 판정에 따라 처리해요.

| 모드 | `/proc/<PID>/status`의 `Seccomp:` | 동작 |
|---|---|---|
| 꺼짐 | 0 | 제한 없음 |
| strict | 1 | `read`, `write`, `exit`, `sigreturn`만 허용. 초기 방식 |
| **filter** | 2 | 프로세스가 붙인 **BPF 필터 프로그램**이 호출마다 판정 |

필터의 판정은 "허용", "에러 코드 돌려주기", "프로세스 죽이기", "기록만 하기" 등이에요. 성질 몇 가지가 중요해요.

- 필터는 **자식에게 상속**되고, **떼어 낼 수 없어요.** 더 엄격한 필터를 추가할 수만 있어요.
- 권한 없는 프로세스가 필터를 걸려면 먼저 `no_new_privs` 플래그를 켜야 해요. 이 플래그가 켜지면 이후 setuid 실행으로도 권한이 올라가지 않아요. setuid 프로그램을 이상한 필터 아래서 실행시켜 속이는 공격을 막기 위해서예요.
- 필터는 시스템 콜 **번호와 인자 값**만 봐요. 포인터가 가리키는 내용(예: 파일 경로 문자열)은 못 봐요. 경로 단위 제어는 LSM 몫이에요.

seccomp의 힘은 **공격 표면 축소**예요. 컨테이너에 필요 없는 `kexec_load`나 모듈 관련 호출을 막아 두면, 그 시스템 콜 뒤에 버그가 있어도 컨테이너에서는 닿을 수 없어요. QEMU에도 `-sandbox` 옵션으로 자기 자신에게 seccomp 필터를 거는 기능이 있어요.

### eBPF: 커널 안에서 도는 검증된 작은 프로그램

seccomp 필터는 고전 **BPF**(cBPF)로 써요. BPF는 원래 패킷 필터(`tcpdump`)용으로 만든 작은 가상 기계 명령어 집합이에요. 이걸 크게 확장한 게 **eBPF**예요.

- 사용자 공간에서 작은 프로그램을 커널에 올리면, 커널의 **검증기**(verifier)가 "무한 루프 없음, 허용된 메모리만 접근" 등을 검사한 뒤에만 실행을 허락해요.
- 정해진 **훅 지점**(네트워크 패킷 경로, 추적 지점, cgroup, LSM 훅 등)에 붙여 실행돼요.
- 보안 쪽에서는 **cgroup v2의 장치 접근 제어**가 eBPF로 구현돼요. "이 cgroup이 이 장치(major/minor)를 열어도 되나"를 eBPF 프로그램이 판정해요. [25]의 "cgroup의 장치 제어"가 이거예요.

seccomp는 cBPF, cgroup 장치 제어는 eBPF처럼 **같은 BPF 계열이지만 다른 것**이라는 점만 구분해 두면 돼요.

## 6. 겹을 한 장으로: 시스템 콜 하나가 지나는 검사

![시스템 콜 하나가 통과하는 권한 검사의 겹](assets/B19-linux-permission-model/permission-layers.png)

컨테이너 안 프로세스가 `open("/proc/sys/kernel/foo", O_WRONLY)`를 부르면 대략 이 순서예요.

1. **seccomp**: `openat` 호출 자체가 허용 목록에 있나? (보통 허용)
2. **DAC**: kuid가 파일 소유자와 맞나, 권한 비트가 허용하나? root라면 `CAP_DAC_OVERRIDE`로 넘을 수 있나?
3. **capability와 user namespace**: 그 capability가 **이 자원을 소유한 user namespace**에서 유효한가?
4. **LSM(AppArmor)**: 프로필이 이 경로에 쓰기를 허용하나?

하나라도 거부하면 `EPERM`이나 `EACCES`가 돌아와요.

## 대가: 겹마다 막는 것과 비용이 달라요

| 겹 | 판단 기준 | 잘 막는 것 | 한계 / 비용 |
|---|---|---|---|
| UID/DAC | 신분과 권한 비트 | 사용자끼리의 파일 접근 | root에겐 거의 무력. 주인이 실수로 열어 둘 수 있음 |
| capability | 프로세스가 가진 조각 | root의 일부 능력만 필요할 때 과잉 권한 | `CAP_SYS_ADMIN`처럼 뭉친 조각. 어느 조각이 필요한지 알기 어려움 |
| user namespace | 번역된 신분 | 탈출 후에도 호스트 root가 아님 | 파일 소유자 숫자가 달라짐. 그 자체가 새 공격 표면 |
| LSM | 관리자 정책 (경로/라벨) | root라도 넘으면 안 되는 선 | 정책 작성·유지 부담. 너무 빡빡하면 앱이 깨짐 |
| seccomp | 시스템 콜 번호·인자 | 쓰지 않는 커널 코드에 아예 못 닿게 | 포인터 내용은 못 봄. 필요한 호출을 막으면 앱이 이상하게 실패 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| capability, seccomp, LSM 세 겹 | [24] 원리 4: 컨테이너는 호스트 커널에 직접 시스템 콜을 하니, 공격 표면을 좁히는 세 번째 겹이 꼭 필요해요. VM은 이 대신 VM exit와 가상 장치라는 좁은 창구를 가져요 |
| UID 0, kuid, user namespace | [25] 원리 1: privileged 컨테이너의 root는 호스트 UID 0 그대로, unprivileged는 번역표로 100000이에요. 커널은 항상 바깥 UID로 판단해요 |
| capability가 user namespace에 상대적 | [25] "capability는 자기 namespace 안에서만"의 표: `CAP_NET_ADMIN`은 허용, `CAP_SYS_TIME`·`CAP_SYS_MODULE`은 거부 |
| bounding 집합, `CapBnd` | [25] LXC가 `sys_module`, `sys_time`, `mac_admin` 등을 빼는 것, 직접 확인의 `capsh --decode` |
| MAC = Mandatory Access Control | [25] `mac_admin`·`mac_override`, AppArmor `unconfined` 경고 |
| seccomp filter 모드 | [25] `Seccomp: 2`, `kexec_load`·`open_by_handle_at` 차단 |
| eBPF | [25] cgroup v2 장치 제어. 호스트 `/dev/sda`를 컨테이너가 열 수 없는 이유 |

## 직접 확인해 보기

평범한 리눅스 머신에서 해 볼 수 있어요. `capsh`는 `libcap2-bin`, `getcap`도 같은 패키지예요.

```bash
# 1) 내 신분
id
#   → uid=1000(...) gid=1000(...) groups=... 처럼 번호와 이름, 보조 그룹이 보여요.

# 2) setuid 비트
ls -l /usr/bin/passwd
#   → 소유자 권한 자리에 x 대신 s 가 보여요 (-rwsr-xr-x).

# 3) 내 셸의 capability 집합
grep Cap /proc/$$/status
#   → 일반 사용자 셸은 CapEff가 0000000000000000 이에요.
sudo grep Cap /proc/self/status
#   → root로 실행한 grep은 CapEff에 비트가 가득 차 있어요.
capsh --decode=$(grep CapBnd /proc/$$/status | awk '{print $2}')
#   → 16진수를 cap_chown,cap_dac_override,... 같은 이름 목록으로 풀어 줘요.

# 4) file capability가 붙은 실행 파일 찾기
getcap -r /usr/bin /usr/sbin 2>/dev/null
#   → 배포판에 따라 비어 있거나, 몇몇 프로그램에 cap_net_raw 같은 게 붙어 있어요.

# 5) user namespace 맛보기: 일반 사용자로 "안쪽 root" 되기
unshare --user --map-root-user id
#   → uid=0(root) 로 나와요. 하지만
unshare --user --map-root-user cat /proc/self/uid_map
#   → "0 1000 1" 형태. 안쪽 0이 바깥 내 UID 하나에만 대응돼요.
#     (배포판 설정에 따라 일반 사용자의 user namespace 생성이 막혀 있을 수 있어요)

# 6) seccomp 상태
grep Seccomp /proc/$$/status
#   → 보통 셸은 0. systemd 서비스 중 일부는 2가 보여요:
grep -l 'Seccomp:.*2' /proc/[0-9]*/status 2>/dev/null | head

# 7) AppArmor (Debian/Ubuntu/Proxmox)
sudo aa-status
#   → 로드된 프로필 수, enforce/complain 모드별 목록, 프로필이 걸린 프로세스가 보여요.
cat /proc/$$/attr/current
#   → 셸은 보통 "unconfined"예요.
```

Proxmox 노드라면 실행 중인 LXC 컨테이너의 init 프로세스로 같은 걸 보면, 셸과 비교해 겹이 씌워진 게 보여요. `101`은 컨테이너 ID예요.

```bash
P=$(lxc-info -n 101 -p -H)
grep -E 'Cap(Eff|Bnd)|Seccomp|NoNewPrivs' /proc/$P/status
cat /proc/$P/attr/current      # → lxc- 로 시작하는 프로필 이름과 (enforce)
cat /proc/$P/uid_map           # → unprivileged면 "0 100000 65536" 형태
```

## 정리

- 커널은 이름이 아니라 **UID/GID 숫자**로 판단하고, **UID 0**이 전통적인 root예요. 파일 권한 비트는 주인이 정하는 **재량 접근 제어**(DAC)예요.
- setuid의 "전부 아니면 전무"를 고치려고 root의 힘을 **capability** 40여 조각으로 나눴어요. **bounding 집합**에서 뺀 조각은 자손도 영영 못 얻어요.
- **user namespace**는 신분을 번역해서, 안쪽 root를 바깥 일반 사용자로 만들어요. capability도 namespace에 상대적이에요.
- **LSM**(AppArmor/SELinux)은 신분과 무관한 **강제 접근 제어**이고, 거부만 더할 수 있어요. **seccomp**는 시스템 콜 입구에서 호출 자체를 걸러 공격 표면을 줄여요. cgroup v2 장치 제어는 **eBPF**로 돌아요.

## 더 읽을거리

- Linux man-pages: `credentials(7)`, `capabilities(7)`, `user_namespaces(7)`, `seccomp(2)`, `prctl(2)`(PR_SET_NO_NEW_PRIVS)
- 리눅스 커널 문서 *Documentation/admin-guide/LSM/*, *Documentation/userspace-api/seccomp_filter.rst*, *Documentation/bpf/*
- AppArmor 프로젝트 문서 (apparmor.net), SELinux 프로젝트 (selinuxproject.org)
- M. Kerrisk, *The Linux Programming Interface*, No Starch Press, 2010 (9장, 38~39장)

## 관련 글

- [24] 컨테이너는 가벼운 VM이 아니다
- [25] 컨테이너 안의 root는 진짜 root일까
- [B01] CPU 권한 수준: 링, 커널 모드, trap
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B17] systemd, cgroup, 스케줄러 기초


---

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


---

# 050. 컨테이너 안의 root는 진짜 root일까

> 분류: 가상화 · 본편 25 · 원문(티스토리): https://nyam-dh.tistory.com/96

> **한 줄 요약**: privileged 컨테이너의 root는 **호스트의 UID 0 그 자체**예요. namespace가 시야를 가려 줄 뿐, 신분은 그대로예요. unprivileged 컨테이너는 **user namespace**로 안의 UID 0을 호스트의 UID 100000에 대응시켜요. 그래서 컨테이너를 탈출해도 손에 쥐는 건 아무 권한 없는 일반 사용자예요. 대신 파일 소유권, 마운트, 장치 접근에서 치르는 비용이 있어요.

## 이 글에서 답할 질문

- privileged와 unprivileged는 **정확히 무엇이** 다를까요? 단순히 권한이 많고 적은 차이일까요?
- user namespace는 UID를 어떻게 "번역"하고, 커널은 권한을 어느 쪽 UID로 판단할까요?
- 바인드 마운트한 폴더가 컨테이너 안에서 `nobody`로 보이는 이유는 무엇이고, idmap으로 어떻게 고칠까요?
- AppArmor, seccomp, capability는 각각 어떤 공격을 막을까요? 보안 경계는 결국 어디에 있을까요?

## 💡 비유로 먼저 잡기

회사 건물의 출입증을 떠올려 보세요.

- **privileged 컨테이너**는 **진짜 사장님 출입증**을 가진 사람을 회의실 하나에 들여보내고 문을 닫아 둔 거예요. 회의실 안에서는 다른 층이 안 보여요(namespace). 하지만 회의실 벽에 틈이 있어 밖으로 나오면, 그 사람은 **어디든 열 수 있는 사장님 출입증**을 그대로 들고 있어요.
- **unprivileged 컨테이너**는 회의실 안에서만 통하는 **"회의실 사장" 출입증**을 준 거예요. 회의실 안에서는 무엇이든 할 수 있어요. 하지만 그 출입증의 실제 번호는 **방문객 100000번**이에요. 벽 틈으로 나와도 로비 문 하나 못 열어요.

비유가 깨지는 지점도 있어요. 실제 출입증은 문마다 검사하지만, 커널은 **번호 번역표(UID 매핑)** 를 보고 "안에서 0번 = 밖에서 100000번"을 매번 계산해요. 그리고 벽의 틈(커널 버그)이 어디 있는지에 따라 방문객 출입증으로도 위험한 곳이 있을 수 있어요. 이 얘기는 뒤에서 다뤄요.

## 문제: namespace는 신분을 바꾸지 않는다

`[24] 컨테이너의 원리`에서 컨테이너를 **프로세스 + namespace + cgroup + 보안 장치**로 정리했어요. 여기서 user namespace를 **빼면** 무슨 일이 생길까요?

컨테이너 안에서 `id`를 치면 `uid=0(root)`가 나와요. 호스트에서 그 프로세스를 보면 역시 **UID 0**이에요. 커널이 권한을 판단할 때 쓰는 신분이 호스트 root와 똑같아요. namespace는 **"무엇이 보이나"** 만 바꿔요. 파일을 열 때, 커널 인터페이스에 쓸 때, 커널은 "이 프로세스는 UID 0이고 capability를 다 가졌네"라고 판단해요.

그러면 컨테이너를 지키는 건 **"보이지 않게 하기"와 "위험한 동작을 금지 목록으로 막기"** 뿐이에요.

- 호스트 파일이 컨테이너 mount namespace에 **어떤 경로로든 보이면**, root니까 읽고 쓸 수 있어요.
- `/proc`나 `/sys` 중 namespace로 나뉘지 않은 곳(커널 전역 설정)에 쓸 수 있으면, **호스트 커널 설정**이 바뀌어요.
- 장치 파일에 접근할 수 있으면 호스트 디스크를 날것으로 읽을 수 있어요.
- 커널 버그로 namespace 밖으로 나가면, 그 순간 **진짜 호스트 root**예요.

이 모든 걸 AppArmor와 seccomp, capability 제거로 하나하나 막아야 해요. 금지 목록 방식은 **하나라도 빠뜨리면 끝**이에요. 그래서 LXC 프로젝트는 privileged 컨테이너를 **root-safe하지 않다**고 봐요. Proxmox 공식 문서도 "LXC 팀은 이런 종류의 컨테이너를 안전하지 않다고 본다"며, 신뢰할 수 있는 환경에서만 쓰라고 해요.

필요한 건 **신분 자체를 바꾸는 것**이에요. 컨테이너 안에서는 root처럼 동작하되, 호스트가 보기엔 아무 권한 없는 사용자여야 해요. 이게 user namespace예요.

## 원리 1: user namespace와 UID 매핑

### 매핑 표

user namespace는 **UID/GID 번역표**를 가진 namespace예요. 표는 세 숫자로 된 줄들이에요.

```
안쪽_시작   바깥쪽_시작   개수
    0        100000      65536
```

뜻은 "안쪽 0~65535번을 바깥쪽 100000~165535번에 대응시킨다"예요. 이 표는 `/proc/<PID>/uid_map`, `/proc/<PID>/gid_map` 파일로 보여요.

![user namespace의 UID 매핑](assets/25-privileged-vs-unprivileged-lxc/uid-mapping.png)

| 컨테이너 안 UID | 호스트 UID (커널 내부 kuid) | 의미 |
|---|---|---|
| 0 (root) | 100000 | 컨테이너 root |
| 33 (www-data) | 100033 | 안쪽 서비스 계정 |
| 1000 (첫 사용자) | 101000 | 안쪽 일반 사용자 |
| 매핑 안 된 번호 | 안에서 65534 (`nobody`/`nogroup`)로 보임 | 표에 없는 바깥 UID |

### 커널은 어느 UID로 판단하나

커널 내부에는 UID가 하나뿐이에요. **바깥쪽 값(kuid)** 이에요. 번역은 **경계를 넘을 때만** 일어나요.

1. 컨테이너 안 프로세스가 `open("/etc/shadow")`를 호출해요. 이 프로세스의 kuid는 100000이에요.
2. 파일의 디스크상 소유자도 kuid로 저장돼 있어요. 컨테이너 rootfs의 `/etc/shadow`는 디스크에 **소유자 100000**으로 기록돼 있어요.
3. 커널은 100000 대 100000을 비교해요. 소유자가 같으니 허용해요.
4. 컨테이너 안에서 `ls -l`을 하면, 커널이 100000을 표에 따라 **0으로 번역**해서 `root`로 보여 줘요.

같은 프로세스가 어떤 경로로 호스트의 `/etc/shadow`(소유자 0)에 닿는다면, 100000 ≠ 0이라 **일반 사용자처럼 거부**돼요. 호스트의 UID 0은 컨테이너 표에 없으니 안에서는 `nobody`로 보여요.

### capability는 "자기 namespace 안에서만"

여기서 의문이 생겨요. 컨테이너 root가 일반 사용자라면, 어떻게 안에서 네트워크 설정을 바꾸고 `mount`를 하고 서비스를 띄울까요?

비밀은 **capability가 user namespace에 상대적**이라는 점이에요. user namespace를 만든 프로세스는 **그 namespace 안에서** 모든 capability를 가져요. 그리고 다른 namespace(network, mount, UTS 등)는 각각 **어느 user namespace 소속인지**가 기록돼요. 커널은 capability를 검사할 때 이렇게 물어요.

> "이 프로세스가 **이 자원을 소유한 user namespace**에서 그 capability를 가졌는가?"

| 하려는 일 | 대상 자원의 소유 user ns | 결과 |
|---|---|---|
| 컨테이너 `eth0`에 IP 설정 (`CAP_NET_ADMIN`) | 컨테이너 net ns → 컨테이너 user ns 소유 | **허용** |
| 컨테이너 호스트 이름 변경 (`CAP_SYS_ADMIN`) | 컨테이너 UTS ns → 컨테이너 user ns 소유 | **허용** |
| 호스트 시계 변경 (`CAP_SYS_TIME`) | 시계는 초기(호스트) user ns 소유 | **거부** |
| 커널 모듈 로드 (`CAP_SYS_MODULE`) | 커널 전체 → 초기 user ns | **거부** |
| 장치 노드 생성 (`mknod`, `CAP_MKNOD`) | 커널이 user ns 안에서는 허용하지 않음 | **거부** |

그래서 컨테이너 root는 **자기 방 안에서는 왕이지만 방 밖 물건엔 손을 못 대요.** 금지 목록이 아니라 **소유권 모델**로 막는 거예요. 새로 추가되는 커널 기능도 기본적으로 초기 user namespace의 capability를 요구하니, 목록을 갱신하지 않아도 막혀요. privileged 방식과의 근본적인 차이예요.

### 번호 대역은 누가 정하나: /etc/subuid

아무 프로세스나 마음대로 UID 0을 바깥 0에 대응시키면 안 되겠죠. 권한 없는 사용자가 자기 UID가 아닌 대역을 매핑하려면 허가가 필요해요. 그 허가 목록이 `/etc/subuid`, `/etc/subgid`예요.

```
# /etc/subuid
root:100000:65536
```

"root 사용자는 100000부터 65536개를 하위 UID로 쓸 수 있다"는 뜻이에요. Proxmox가 unprivileged 컨테이너를 만들 때 이 대역을 써서 `0 100000 65536` 매핑을 걸어요. 그래서 모든 unprivileged 컨테이너가 기본으로 **같은 100000 대역**을 공유해요.

> 💡 같은 대역을 공유한다는 건, 컨테이너 A의 root(100000)와 컨테이너 B의 root(100000)가 **호스트 관점에선 같은 사용자**라는 뜻이에요. 두 컨테이너 모두 탈출하는 시나리오에서는 서로의 파일에 접근할 수 있어요. 컨테이너마다 다른 대역을 주면 더 강하게 분리할 수 있지만, 그만큼 idmap 관리가 늘어요.

## 원리 2: 대가, 파일 소유권과 바인드 마운트

신분을 바꾼 대가는 **디스크 위의 숫자**에서 드러나요.

### rootfs의 소유자

unprivileged 컨테이너의 rootfs 파일은 디스크에 **100000 이상의 UID**로 저장돼 있어요. 호스트에서 rootfs를 열어 보면 `root` 대신 `100000`이 보여요. 이게 `unprivileged` 플래그를 **나중에 손으로 바꾸면 안 되는** 이유예요. 공식 문서도 이 키를 직접 수정하지 말라고 해요. 플래그만 바꾸면 디스크의 숫자는 그대로라, privileged → unprivileged로 바꾼 컨테이너에서는 모든 파일이 `nobody` 소유로 보여 부팅조차 안 돼요.

전환은 **백업 후 복원**으로 해요. 복원할 때 vzdump 아카이브를 풀면서 새 매핑에 맞게 소유자를 다시 써요. 이때 `--unprivileged` 옵션을 생략하면 **백업에 기록된 원래 값**을 따르므로, privileged 백업을 unprivileged로 바꾸려면 반드시 `--unprivileged 1`을 명시해야 해요.

```bash
pct restore 1234 /var/lib/vz/dump/vzdump-lxc-1234-....tar.zst --unprivileged 1
```

### 바인드 마운트가 nobody로 보이는 이유

호스트의 `/srv/share`(소유자 UID 1000)를 컨테이너에 마운트했다고 해 볼게요.

```
mp0: /srv/share,mp=/share
```

컨테이너 안에서 보면 `/share`의 소유자가 **`nobody`** 예요. 바깥 UID 1000은 매핑 표(100000~165535)에 없기 때문이에요. 안쪽의 UID 1000 사용자는 kuid 101000이라 이 파일의 주인이 아니에요.

해결 방법은 두 가지예요.

| 방법 | 하는 일 | 대가 |
|---|---|---|
| **호스트 쪽 소유자를 매핑 대역으로 바꾸기** | `chown -R 101000:101000 /srv/share` | 이제 호스트의 UID 1000은 이 폴더 주인이 아님. 호스트와 컨테이너가 같은 파일을 같은 사용자로 함께 쓰기 어려움 |
| **커스텀 idmap으로 구멍 뚫기** | 안쪽 UID 1000만 바깥 1000에 직접 대응 | 매핑 설정이 복잡해짐. 그 UID는 컨테이너와 호스트가 같은 신분이 됨 |

### 커스텀 idmap

두 번째 방법은 매핑 표를 **세 구간**으로 쪼개는 거예요. 아래는 공식 위키 예시 구조를 이 글의 숫자(UID 1000)로 바꾼 거예요.

![커스텀 idmap: 한 UID만 그대로 통과시키기](assets/25-privileged-vs-unprivileged-lxc/custom-idmap.png)

```
# /etc/pve/lxc/<CTID>.conf
lxc.idmap: u 0 100000 1000      # 안 0..999      → 밖 100000..100999
lxc.idmap: g 0 100000 1000
lxc.idmap: u 1000 1000 1        # 안 1000        → 밖 1000 (그대로)
lxc.idmap: g 1000 1000 1
lxc.idmap: u 1001 101001 64535  # 안 1001..65535 → 밖 101001..165535
lxc.idmap: g 1001 101001 64535
```

그리고 root가 바깥 UID 1000을 하위 UID로 쓸 수 있게 허가를 추가해요.

```
# /etc/subuid 와 /etc/subgid 에 각각
root:1000:1
```

세 구간의 개수 합이 1000 + 1 + 64535 = 65536으로, 안쪽 0~65535 전체를 빈틈없이 덮어야 해요. 구간이 겹치거나 비면 컨테이너가 시작되지 않아요. 문제가 생기면 `lxc-start -F -n <CTID>`로 포그라운드 시작해서 오류 메시지를 보는 게 공식 위키가 안내하는 방법이에요.

이 설정의 보안 의미도 짚어야 해요. 안쪽 UID 1000은 이제 **호스트의 UID 1000과 같은 신분**이에요. 컨테이너를 탈출한 공격자가 UID 1000 권한을 얻으면 호스트의 그 사용자 파일을 모두 만질 수 있어요. 구멍은 꼭 필요한 UID에만, 되도록 서비스 전용 계정에만 뚫어요.

## 원리 3: user namespace가 막지 못하는 것들과 나머지 겹

unprivileged에서도 **나머지 보안 장치는 그대로** 씌워져요. 겹마다 막는 대상이 달라요.

![privileged와 unprivileged의 방어 겹](assets/25-privileged-vs-unprivileged-lxc/defense-layers.png)

### capability 제거

LXC 기본 설정은 컨테이너 root에게서 `sys_module`(모듈 로드), `sys_time`(시계 변경), `sys_rawio`(I/O 포트 직접 접근), `mac_admin`·`mac_override`(AppArmor 같은 강제 접근 제어 정책의 변경·우회. 여기서 MAC은 MAC 주소가 아니라 Mandatory Access Control이에요) 같은 capability를 빼요. privileged 컨테이너에서는 이게 **주요 방어선**이에요. unprivileged에서는 이 capability들이 어차피 초기 user namespace에서만 의미가 있어 **이중 잠금**이 돼요.

### seccomp

seccomp는 프로세스가 호출할 수 있는 시스템 콜을 커널 진입 지점에서 걸러요. LXC 기본 정책은 예를 들어 `kexec_load`(새 커널로 갈아타기), `init_module`·`finit_module`·`delete_module`(모듈 조작), `open_by_handle_at` 같은 호출을 막아요. 마지막 것은 파일 핸들로 마운트 경계 밖 파일을 여는 데 악용된 적이 있는 호출이에요. **아예 커널 코드에 닿지 못하게** 하니, 해당 시스템 콜 뒤에 버그가 있어도 안전해요.

### AppArmor

AppArmor는 경로와 동작 단위로 접근을 막는 강제 접근 제어(Mandatory Access Control, MAC. 네트워크의 MAC 주소와는 무관해요)예요. 파일 주인이나 root라도 관리자가 정한 정책을 스스로 풀 수 없다는 점에서 "강제"예요. Proxmox는 컨테이너마다 AppArmor 프로필을 걸어서, 예를 들어 이런 것을 막아요.

- `/proc/sysrq-trigger`, `/proc/sys`의 민감한 항목, `/sys`의 커널 설정 쓰기
- 위험한 파일시스템 마운트나 마운트 옵션

privileged 컨테이너에서는 AppArmor가 "root인데도 못 하는 일"을 만드는 핵심 장치예요. 그래서 공식 문서는 `lxc.apparmor.profile: unconfined`(AppArmor 끄기)를 운영 환경에서 쓰지 말라고 해요. **privileged + unconfined**는 사실상 namespace만 남은 상태예요.

### cgroup의 장치 제어

컨테이너가 열 수 있는 장치 노드는 cgroup의 장치 정책으로 제한돼요. cgroup v2에서는 이게 장치 파일 대신 eBPF 프로그램으로 구현돼요(eBPF는 커널 안의 정해진 지점에 붙여 실행하는, 커널이 안전성을 검사한 작은 프로그램이에요. 여기서는 "이 장치를 열어도 되나"를 판정해요). `/dev/null`, `/dev/zero`, `/dev/tty` 같은 무해한 장치만 기본 허용이에요. 호스트 디스크(`/dev/sda`)는 열 수 없어요.

### 그래서 보안 경계는 어디인가

| 탈출 시나리오 | privileged | unprivileged |
|---|---|---|
| 설정 실수로 호스트 경로가 보임 | root라서 읽고 씀 | kuid 100000이라 일반 사용자 권한만 |
| `/proc`, `/sys`의 전역 설정 쓰기 | AppArmor가 막아야 함 | 소유권 모델로 기본 거부 + AppArmor |
| 커널 버그로 namespace 탈출 | **호스트 root** | 호스트의 **권한 없는 UID 100000** (거기서 다시 권한 상승 필요) |
| 새 커널 기능을 통한 우회 | 금지 목록이 갱신될 때까지 노출 | 대부분 초기 user ns capability 요구로 막힘 |

여기서 균형 잡힌 관점이 필요해요. **user namespace 자체도 공격 표면**이에요. user namespace 안에서는 일반 사용자가 "자기 namespace의 root"로서 평소엔 못 쓰던 커널 코드(네트워크 설정, 일부 파일시스템 마운트 등)를 건드릴 수 있어요. 실제로 이 경로로 닿는 커널 취약점이 여러 번 나왔고, 그래서 일부 배포판은 권한 없는 사용자의 user namespace 생성을 제한하기도 해요. 결론은 이래요.

- unprivileged는 privileged보다 **확실히 안전해요.** 탈출 후 결과가 root냐 일반 사용자냐는 큰 차이예요.
- 하지만 **커널을 공유한다는 사실은 그대로**예요. 서로 모르는 사람에게 셸을 주는 수준의 격리가 필요하면 VM이 맞아요. 공식 문서도 최대 격리가 필요하면 VM 안에서 컨테이너를 돌리라고 권해요.

## 분류 기준: 무엇이 갈리나

| 축 | privileged | unprivileged |
|---|---|---|
| user namespace | 없음 (호스트 user ns 공유) | 있음, 기본 `0 100000 65536` |
| 안의 root = 밖의 | UID 0 | UID 100000 |
| 방어 방식 | 금지 목록 (capability 제거, seccomp, AppArmor) | 소유권 모델 + 같은 금지 목록 |
| rootfs 파일 소유자 | 0, 1, … 그대로 | 100000 이상 |
| 바인드 마운트 | 호스트 UID 그대로 보임 | 매핑 밖 UID는 `nobody`, idmap이나 chown 필요 |
| NFS/CIFS 마운트 (컨테이너 안에서) | `features: mount=nfs` 등으로 가능 | 커널이 user ns 안에서 허용하지 않음 → 호스트에서 마운트 후 바인드 |
| 장치 노드 | 장치 정책만 열면 접근 | 장치 정책 + 노드 소유자 매핑까지 맞춰야 함 |
| Proxmox 생성 기본값 | 아님 | **기본값** (`unprivileged: 1`) |

## Proxmox에서는

### 관련 설정 키

| 키 | 의미 |
|---|---|
| `unprivileged: 1` | user namespace 사용. 생성 시 기본 1. 직접 수정 금지 |
| `features: nesting=1` | 컨테이너 안에서 다시 컨테이너(또는 systemd의 격리 기능)를 쓰도록 `/proc`, `/sys`를 더 노출. 공식 문서는 호스트의 procfs·sysfs 내용이 노출된다고 경고해요 |
| `features: keyctl=1` | unprivileged 전용. `keyctl()` 시스템 콜 허용. 컨테이너 안에서 Docker를 돌릴 때 필요할 수 있어요 |
| `features: mount=nfs;cifs` | 컨테이너 안에서 해당 파일시스템 마운트 허용. 보안에 부정적 영향이 있다고 문서가 경고해요 |
| `mp0: <호스트경로>,mp=<안쪽경로>` | 바인드 마운트. 소스 경로에 심볼릭 링크가 있으면 안 돼요 |
| `lxc.idmap: u/g ...` | 커스텀 UID/GID 매핑 (위 예시) |

### 왜 unprivileged가 기본값인가

웹 서버, DNS, 모니터링 같은 일반 서비스는 **호스트의 실제 root 권한이 필요 없어요.** 컨테이너 안에서 root처럼 동작하기만 하면 돼요. 그러면 비용(바인드 마운트 권한 조정, NFS 직접 마운트 불가)은 가끔 생기는 불편이고, 이득(탈출 시 결과가 root가 아님)은 항상 유효해요. 그래서 기본값은 unprivileged이고, privileged는 "꼭 필요한 이유가 있고, 컨테이너 안을 완전히 믿을 때"만 고르는 선택지예요.

## 직접 확인해 보기

CT 101(unprivileged)과 CT 102(privileged)가 실행 중이라고 할게요.

```bash
# 1) 매핑 표 비교
cat /proc/$(lxc-info -n 101 -p -H)/uid_map
#   → "0 100000 65536" 형태. 안 0번부터 65536개가 밖 100000번부터에 대응돼요.
cat /proc/$(lxc-info -n 102 -p -H)/uid_map
#   → "0 0 4294967295" 형태. 매핑이 없는(전체를 그대로 통과시키는) 초기 user namespace예요.

# 2) 호스트에서 본 프로세스 소유자
ps -eo user:10,pid,cmd | grep -E '^ *100000 ' | head
#   → CT 101 안의 root 프로세스가 호스트에선 사용자 100000으로 보여요.

# 3) 하위 UID 허가 목록
cat /etc/subuid /etc/subgid
#   → "root:100000:65536" 같은 줄을 보세요. 커스텀 idmap을 썼다면 "root:1000:1"도 있어야 해요.

# 4) 디스크에 저장된 소유자 (CT를 멈춘 상태에서)
#    pct mount는 공식 문서가 "긴급 유지보수용"으로 소개하는 명령이에요. 마운트해 둔 동안 CT에 lock이 걸려
#    시작 등 다른 작업이 막히니, 확인이 끝나면 바로 unmount 하세요.
pct mount 101
#   → rootfs가 호스트의 /var/lib/lxc/101/rootfs 에 마운트돼요.
ls -ln /var/lib/lxc/101/rootfs/etc/ | head -5
#   → 소유자 열에 0 대신 100000이 보여요. -n 옵션은 이름 대신 숫자를 보여 줘요.
pct unmount 101

# 5) 보안 장치가 걸려 있는지
CTPID=$(lxc-info -n 101 -p -H)
cat /proc/$CTPID/attr/current
#   → AppArmor 프로필 이름과 "(enforce)"가 보여요. "unconfined"면 AppArmor가 꺼진 거예요.
grep -E 'Seccomp|CapEff|CapBnd' /proc/$CTPID/status
#   → Seccomp: 2 는 필터 모드라는 뜻이에요.
#     CapBnd(경계 집합)는 16진수 비트마스크예요. capsh --decode=<값> 으로 풀면 빠진 capability가 보여요.
grep cap.drop /usr/share/lxc/config/common.conf
#   → LXC 기본 설정이 빼는 capability 목록이 보여요.

# 6) unprivileged 안에서 막히는 일 체험
pct exec 101 -- mknod /tmp/sda b 8 0
#   → "Operation not permitted". 안에선 root인데도 장치 노드를 못 만들어요.
pct exec 101 -- cat /proc/self/uid_map
#   → 컨테이너 안에서 봐도 같은 매핑 표가 보여요.
```

**실험 추천: 바인드 마운트 소유권.** 호스트에 `mkdir /srv/t && touch /srv/t/a && chown 1000:1000 /srv/t/a`를 만들고 CT 101에 `mp0: /srv/t,mp=/t`로 붙여 보세요. 안에서 `ls -ln /t`를 하면 소유자가 65534(`nobody`)로 보여요. 이어서 호스트에서 `chown 101000:101000 /srv/t/a`로 바꾸면 안에서 1000으로 보이는 걸 확인할 수 있어요. 매핑 표의 덧셈이 그대로 눈에 보여요.

## 정리

- privileged 컨테이너의 root는 **호스트 UID 0**이에요. namespace는 시야만 가리고, 방어는 capability 제거·seccomp·AppArmor라는 **금지 목록**에 기대요.
- unprivileged 컨테이너는 **user namespace**로 안 0번을 밖 100000번에 대응시켜요. 커널은 언제나 바깥 UID로 권한을 판단하고, capability는 **자기 user namespace가 소유한 자원**에만 통해요.
- 대가는 디스크 위 숫자예요. rootfs는 100000대 소유자로 저장되고, 바인드 마운트는 매핑 밖이면 `nobody`로 보여요. chown이나 **커스텀 idmap**(세 구간 + `/etc/subuid`)으로 풀어요.
- unprivileged가 훨씬 안전하지만 **커널 공유는 그대로**예요. user namespace 자체도 공격 표면이에요. 서로 믿지 않는 워크로드는 VM으로 나눠요.

## 더 읽을거리

- Linux man-pages: `user_namespaces(7)`, `capabilities(7)`, `subuid(5)`, `seccomp(2)`
- LXC 프로젝트 문서, *Security* (linuxcontainers.org)
- Proxmox VE Administration Guide, *Proxmox Container Toolkit* 장 (pve.proxmox.com/pve-docs/chapter-pct.html)
- Proxmox VE 위키, *Unprivileged LXC containers* (pve.proxmox.com/wiki/Unprivileged_LXC_containers)

## 관련 글

- 선수 지식: [B19] 리눅스 권한 모델: UID, capability, LSM, seccomp / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [24] 컨테이너는 가벼운 VM이 아니다
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법


---

# 051. VM을 끄지 않고 백업하는 원리: vzdump 해부

> 분류: 가상화 · 본편 26 · 원문(티스토리): https://nyam-dh.tistory.com/97

> **한 줄 요약**: 돌아가는 VM을 백업하는 일의 본질은 **"디스크는 계속 바뀌는데, 어느 한 시점의 모습을 통째로 떠야 한다"** 는 모순을 푸는 거예요. vzdump는 VM이면 **QEMU 안에서 copy-before-write로**, 컨테이너면 **스토리지 스냅샷이나 rsync로** 이 모순을 풀어요. 모드(stop/suspend/snapshot)는 **다운타임과 일관성을 어떻게 맞바꿀지**를 고르는 선택이에요.

## 이 글에서 답할 질문

- 돌아가는 VM의 디스크를 그냥 `cp` 하면 왜 안 될까요?
- snapshot 모드는 스토리지 스냅샷 기능이 없는 디스크에서도 어떻게 "한 시점"을 뜰 수 있을까요?
- stop, suspend, snapshot 모드는 무엇을 기준으로 나뉘고, 왜 기본값이 snapshot일까요?
- PBS로 백업하면 두 번째 백업부터 빨라지는 이유, dirty bitmap은 무엇일까요?

## 💡 비유로 먼저 잡기

손님이 계속 드나드는 **도서관의 장서 목록을 사진으로 남기는 일**을 생각해 보세요.

- **stop 모드**: 도서관 문을 닫고, 아무도 책을 못 빌리게 한 다음 천천히 찍어요. 완벽하지만 그동안 손님은 못 들어와요.
- **snapshot 모드**: 문은 열어 두고 서가를 왼쪽부터 차례로 찍어요. 대신 규칙을 하나 둬요. **"아직 안 찍은 서가의 책을 빌려 가려면, 사서가 먼저 그 서가를 찍고 나서 빌려준다."** 이러면 촬영이 끝날 때까지 시간이 걸려도 결과물은 **촬영을 시작한 순간**의 도서관 모습이에요.

이 규칙이 이 글의 핵심인 **copy-before-write**예요. 비유가 깨지는 지점도 있어요. 사진은 서가 단위지만 실제 백업은 디스크 **블록** 단위이고, "손님이 빌려 간 책"이 아니라 "게스트가 덮어쓰려는 블록"이 기준이에요.

## 문제: 움직이는 디스크를 한 시점으로 뜨기

### 그냥 복사하면 생기는 일

VM 디스크가 100GB이고, 처음부터 끝까지 읽는 데 10분 걸린다고 해 볼게요. VM이 돌고 있으면 그 10분 동안 게스트는 계속 디스크에 써요.

```
t=0분   백업 시작. 블록 0부터 읽기 시작
t=3분   게스트가 DB 트랜잭션을 커밋: 블록 10(데이터)과 블록 90000(로그)에 씀
        → 블록 10은 이미 읽었으니 "옛 내용"이 백업됨
        → 블록 90000은 아직 안 읽었으니 "새 내용"이 백업됨
t=10분  백업 끝
```

결과물은 **어느 시점에도 존재한 적 없는 디스크**예요. 데이터는 커밋 전이고 로그는 커밋 후예요. 파일시스템 메타데이터와 데이터 블록 사이에서도 같은 일이 생겨요. 이런 백업은 복원해도 fsck가 망가진 곳을 찾거나, DB가 기동을 거부할 수 있어요. 이런 상태를 **찢어진(torn) 이미지**라고 불러요.

그래서 백업에는 **"한 시점(point-in-time)"** 이 필요해요. 방법은 크게 셋이에요.

| 방법 | 아이디어 | 대가 |
|---|---|---|
| 멈춘다 | 쓰기 자체를 없앤다 (VM 종료/일시정지) | 다운타임 |
| 스토리지 스냅샷 | 스토리지가 시점을 고정해 준다 (LVM-thin, ZFS, Ceph 등) | 스토리지가 지원해야 함 |
| 하이퍼바이저가 가로챈다 | 쓰기를 백업 프로세스가 먼저 보고, 옛 블록을 먼저 챙긴다 | 백업 중 쓰기가 느려질 수 있음 |

VM 백업에서 Proxmox가 고른 길은 셋째예요. **게스트의 모든 디스크 I/O가 어차피 QEMU를 지나가기 때문**이에요. ([05] KVM과 QEMU, I/O 가상화에서 본 것처럼, virtio-blk/virtio-scsi 요청은 QEMU 블록 계층이 받아서 실제 스토리지에 써요.) 지나가는 길목에 서 있으니, 쓰기를 잠깐 붙잡을 수 있어요.

### 일관성의 두 단계

"한 시점"을 떠도 끝이 아니에요. 일관성에는 단계가 있어요.

| 단계 | 의미 | 복원하면 |
|---|---|---|
| **크래시 일관성** (crash-consistent) | 디스크가 정확히 한 시점의 모습 | 전원을 갑자기 뽑았다 켠 것과 같아요. 저널링 파일시스템과 DB가 복구 절차를 밟아요 |
| **파일시스템 일관성** | 게스트가 메모리에 들고 있던 dirty 데이터를 디스크로 내리고 잠시 쓰기를 멈춘 시점 | fsck가 할 일이 없어요 |
| **애플리케이션 일관성** | 앱(DB 등)까지 자기 상태를 디스크에 정리한 시점 | DB 복구 없이 바로 기동 |

하이퍼바이저는 디스크 블록만 볼 수 있어서, 혼자서는 **크래시 일관성**까지만 보장해요. 그 위로 올라가려면 **게스트 안쪽의 협조**가 필요해요. 이게 뒤에서 볼 guest agent의 fs-freeze예요.

## 원리 1: VM의 live backup (copy-before-write)

### 흐름 따라가기

snapshot 모드로 VM을 백업하면 vzdump는 QEMU 프로세스에 QMP(QEMU Machine Protocol, 소켓으로 JSON 명령을 주고받는 QEMU의 관리 창구)로 **"지금부터 백업 작업을 시작해"** 라고 지시해요. (QMP는 [08] QEMU 프로세스 속을 열어 보면에서 다뤄요.) 그 순간부터 QEMU 안에서 두 가지가 동시에 돌아요.

![copy-before-write로 동작하는 VM live backup](assets/26-vzdump-backup/copy-before-write.png)

1. **백업 작업(순차 복사)**: QEMU가 디스크를 앞에서부터 블록 단위로 읽어서 백업 대상(VMA 파일 또는 PBS)으로 보내요. 이미 보낸 블록은 **복사 완료 비트맵**에 "완료"로 표시해요. (이 비트맵은 이번 백업 한 번 동안만 쓰는 진행 기록이에요. 뒤의 원리 4에서 볼 dirty bitmap과는 다른 물건이에요.)
2. **쓰기 가로채기(copy-before-write)**: 게스트가 어떤 블록에 쓰려고 하면 QEMU 블록 계층이 먼저 확인해요.
   - 그 블록이 **이미 백업됐다면**: 그냥 써요. 백업에는 옛 내용이 이미 들어갔어요.
   - **아직 백업되지 않았다면**: 쓰기를 잠깐 멈추고, **옛 내용을 먼저 읽어서 백업 대상으로 보낸** 다음 "완료"로 표시하고, 그 뒤에 게스트의 쓰기를 진행해요.

이렇게 하면 백업에 들어가는 모든 블록은 **백업을 시작한 순간 t0의 내용**이에요. 순차 복사로 들어갔든, 쓰기에 밀려 먼저 들어갔든요. 백업이 몇 시간 걸려도 결과는 t0의 크래시 일관성 이미지예요.

> 💡 스토리지 스냅샷의 copy-on-write와 방향이 반대예요. CoW 스냅샷은 **새 데이터를 다른 곳에** 쓰고 옛 데이터를 제자리에 두지만, copy-before-write는 **옛 데이터를 백업 쪽으로 빼낸 뒤** 새 데이터를 제자리에 써요. 그래서 디스크 형식(raw, qcow2)이나 스토리지 종류와 상관없이 동작해요. Proxmox 문서가 VM의 snapshot 모드를 "스토리지 스냅샷이 필요 없다"고 하는 이유예요. ([19] 스냅샷의 실제 동작과 헷갈리지 마세요. 이름은 snapshot 모드지만 스토리지 스냅샷을 만들지 않아요.)

### 대가: 쓰기 지연과 백업 대상 속도

copy-before-write의 비용은 **"아직 백업되지 않은 블록에 처음 쓰는 순간"** 에 몰려요. 그 쓰기는 옛 블록을 읽고, 백업 대상으로 보낸 뒤에야 끝나요. 즉 **게스트의 쓰기 지연에 백업 대상의 속도가 섞여 들어와요.**

- 백업 대상이 느린 NFS나 원격 PBS라면, 백업 중 게스트의 쓰기가 눈에 띄게 느려질 수 있어요.
- 쓰기가 많은 VM일수록 영향이 커요. 같은 블록에 두 번째 쓰는 건 영향이 없어요(이미 "완료"니까요).

### fleecing: 느린 백업 대상을 쓰기 경로에서 빼기

이 문제를 줄이려고 Proxmox VE 8.2부터 **백업 fleecing**이 생겼어요. (도입 당시 매뉴얼에는 기술 미리보기(tech preview)로 표시돼 있었어요.) 옛 블록을 바로 백업 대상으로 보내지 않고, **빠른 로컬 스토리지의 임시 이미지(fleecing image)** 에 먼저 적어 둬요. 게스트의 쓰기는 로컬 디스크 속도만 기다리면 되고, 백업 작업은 나중에 fleecing 이미지에서 그 블록을 읽어 보내요.

```bash
vzdump 123 --fleecing enabled=1,storage=local-lvm
```

![fleecing으로 옛 블록을 로컬 임시 이미지에 먼저 맡기는 경로](assets/26-vzdump-backup/fleecing.png)

공식 문서는 fleecing 이미지를 둘 스토리지로 **빠르고, thin provisioning과 discard를 지원하는 로컬 스토리지**를 권해요.

> 📌 **thin provisioning**: 디스크 크기를 미리 다 잡아 두지 않고, 실제로 쓴 만큼만 공간을 차지하는 방식이에요. **discard**: "이 블록은 더 안 써요"라고 스토리지에 알려 공간을 돌려받는 명령이에요(SSD의 TRIM과 같은 발상). fleecing 이미지는 백업 동안만 잠깐 쓰고, 백업 대상으로 보낸 블록은 필요 없어지니 이 두 기능이 있어야 공간을 아껴요.

대가는 백업 중 로컬 디스크 공간을 일시적으로 쓴다는 점이에요. 최악의 경우 백업 동안 덮어쓴 블록만큼 커질 수 있어요.

### guest agent의 fs-freeze: 크래시 일관성 너머로

VM 옵션에서 QEMU Guest Agent가 켜져 있고 게스트 안에서 agent가 돌고 있으면, vzdump는 백업 작업을 시작하기 **직전에** agent에게 `guest-fsfreeze-freeze`를 보내고, 시작한 **직후에** `guest-fsfreeze-thaw`를 보내요.

```
vzdump ──QMP──▶ QEMU ──virtio-serial──▶ qemu-guest-agent (게스트 안)
                                         └─ 파일시스템마다 freeze: dirty 데이터 flush + 새 쓰기 차단
        백업 작업 시작 (이 순간이 t0)
vzdump ──▶ thaw: 쓰기 재개
```

freeze 구간은 **백업 작업을 "시작"하는 순간만** 덮으면 돼요. 백업 전체 시간 동안 얼려 둘 필요가 없어요. t0만 정해지면 나머지는 copy-before-write가 지켜 주니까요. 이 조합 덕분에 다운타임 없이 파일시스템 일관성까지 올라가요. Windows에서는 agent가 VSS(Volume Shadow Copy Service)와 연동해서 VSS를 지원하는 앱이 자기 상태를 정리할 기회를 얻어요. (guest agent 채널 자체는 [14] Guest Agent, ballooning, KSM에서 다뤄요.)

> 💡 fs-freeze는 "게스트 파일시스템이 디스크에 일관된 상태"까지예요. MySQL처럼 자체 버퍼를 가진 앱은 freeze만으로 애플리케이션 일관성이 보장되지 않을 수 있어요. 이럴 땐 게스트 쪽 fsfreeze hook 스크립트나 앱 수준 덤프를 함께 써요.

## 원리 2: 모드는 무엇을 맞바꾸나

![vzdump 세 모드의 다운타임과 일관성 비교](assets/26-vzdump-backup/backup-modes.png)

### VM의 세 모드

| 모드 | 동작 (VM) | 다운타임 | 일관성 |
|---|---|---|---|
| **stop** | 게스트를 정상 종료(shutdown)한 뒤, 백그라운드 QEMU 프로세스로 백업을 시작하고, 원래 돌고 있었으면 VM을 다시 돌려요 | 종료 + 재부팅 시간 | 가장 높음. 게스트가 스스로 모든 걸 정리하고 꺼진 상태 |
| **suspend** | VM을 일시정지한 뒤 snapshot 모드를 불러요 | 일시정지 동안 | snapshot과 사실상 같음 |
| **snapshot** (권장) | 위에서 본 live backup. agent가 있으면 fs-freeze/thaw | 거의 없음 | 크래시 일관성, agent가 있으면 파일시스템 일관성 |

여기서 재미있는 점이 두 가지 있어요.

**stop 모드도 결국 live backup을 써요.** 게스트가 꺼진 뒤 QEMU를 다시 띄워 백업 작업을 걸고, 백업이 **시작되자마자** VM을 다시 돌려요. 백업이 끝날 때까지 기다리지 않아요. 백업 도중 게스트가 쓰는 블록은 copy-before-write가 지켜 줘요. 그래서 다운타임은 "백업 시간"이 아니라 "종료하고 다시 켜는 시간"이에요.

**suspend 모드는 VM에서는 의미가 거의 없어요.** 공식 문서도 이 모드를 "호환성 때문에" 남겨 두었고, 일시정지가 다운타임만 늘리고 일관성을 반드시 높이지는 않으니 snapshot 모드를 쓰라고 해요. 일시정지해도 게스트의 페이지 캐시에 있는 dirty 데이터는 디스크에 내려가지 않아요. 디스크는 여전히 크래시 일관성이에요. 그래서 **기본값이 snapshot**이에요.

### 컨테이너는 사정이 다르다

컨테이너는 QEMU가 없어요. [24] 컨테이너의 원리에서 본 것처럼, 컨테이너의 파일은 호스트 커널이 직접 다뤄요. 쓰기를 가로챌 "길목"이 없으니 다른 방법을 써요.

| 모드 | 동작 (LXC) | 대가 |
|---|---|---|
| **stop** | 컨테이너를 멈추고 백업 | 백업 내내 다운타임. 문서 표현으로 "매우 긴 다운타임" 가능 |
| **suspend** | ① 실행 중에 rsync로 임시 디렉터리(`--tmpdir`)에 복사 → ② 컨테이너를 정지(freeze)하고 rsync를 한 번 더 돌려 바뀐 것만 맞춤 → ③ 재개 | 다운타임은 ②의 짧은 시간. 대신 임시 공간이 컨테이너 크기만큼 필요 |
| **snapshot** | 컨테이너를 잠깐 정지 → **스토리지 스냅샷** 생성 → 재개 → 스냅샷을 tar로 묶음 → 스냅샷 삭제 | 루트 디스크와 백업 대상 마운트포인트가 스냅샷을 지원하는 스토리지(ZFS, LVM-thin, Ceph RBD 등)에 있어야 함 |

suspend 모드의 2단계 rsync가 흥미로워요. 첫 rsync는 오래 걸려도 서비스가 계속 돌아요. 두 번째 rsync는 그 사이 **바뀐 파일만** 맞추니까 짧아요. 이 "먼저 대부분 복사하고, 잠깐 멈춰서 차이만 맞추기"는 [30] 라이브 마이그레이션의 원리에서 볼 pre-copy와 같은 발상이에요.

또 하나, 컨테이너 백업은 기본적으로 **루트 디스크만** 들어가요. 다른 마운트포인트는 설정에서 backup 옵션을 켜야 들어가고, 장치 마운트와 bind mount는 절대 백업되지 않아요.

## 원리 3: 결과물은 어떻게 생겼나

### VMA: 순서가 뒤섞인 블록을 담는 형식

copy-before-write 때문에 블록이 **순서대로 도착하지 않아요.** 블록 0, 1, 2를 보내다가 게스트가 블록 80000에 쓰면 80000이 먼저 끼어들어요. 그래서 일반 디스크 이미지처럼 앞에서부터 쓰는 형식으로는 스트리밍할 수 없어요.

Proxmox는 이를 위해 **VMA(Virtual Machine Archive)** 라는 자체 형식을 써요. 블록 묶음마다 "이건 어느 디스크의 어느 위치인지"를 함께 적어서, 도착 순서와 상관없이 기록해요. 맨 앞에는 VM 설정 파일(`qemu-server.conf`)도 들어가요. 그래서 복원할 때 설정까지 함께 돌아와요.

### 파일 이름과 압축

로컬이나 NFS 같은 파일 스토리지에 백업하면 파일 이름에 종류와 시각이 들어가요.

```
vzdump-qemu-100-2026_12_13-02_00_05.vma.zst    ← VM 100, zstd 압축
vzdump-lxc-105-2026_12_13-02_10_41.tar.zst     ← 컨테이너 105, tar + zstd
```

압축은 `--compress`로 고르고 lzo, gzip, zstd를 쓸 수 있어요. 문서는 zstd가 셋 중 가장 빠르고 멀티스레드를 지원한다고 해요. 스레드 수는 `zstd` 옵션으로 정하고, 0이면 코어의 절반을 써요.

### 전체 vs 증분: 파일 백업의 한계

VMA로 백업하면 **매번 전체 백업**이에요. 디스크 전체를 읽고, 전체를 써요. 어제와 99%가 같아도요. 증분 백업과 중복 제거를 하려면 백업 대상이 이전 백업을 "알고" 있어야 하는데, 파일 하나짜리 형식으로는 어렵거든요. 이 문제를 푸는 게 Proxmox Backup Server(PBS)예요.

## 원리 4: dirty bitmap, "어제 이후 바뀐 블록"을 아는 법

PBS로 백업하면 QEMU가 각 디스크에 **dirty bitmap**을 하나 붙여 둬요. 디스크를 일정 크기 블록으로 나누고, 블록마다 1비트씩 둬서 **게스트가 그 블록에 쓰면 비트를 1로** 바꿔요.

![dirty bitmap으로 바뀐 블록만 읽는 증분 백업](assets/26-vzdump-backup/dirty-bitmap.png)

1. **첫 백업**: 쓸 수 있는 비트맵이 없으니 디스크 전체를 읽어요. 대신 백업을 **시작하는 순간(t0)** 새 비트맵을 만들어 모두 0으로 두고, 그 뒤의 쓰기를 기록하기 시작해요.
2. **그 사이**: 게스트가 쓴 블록의 비트가 1이 돼요. 이 기록은 KVM이 아니라 **QEMU 블록 계층**이 해요. 쓰기가 어차피 거기를 지나가니까요.
3. **다음 백업**: QEMU는 비트가 1인 블록**만** 읽어서 보내요. 나머지 블록은 "지난번 백업의 그 조각을 그대로 써"라고 PBS에 알려 줘요.
4. **새 기록은 다음 백업을 시작하는 순간(t0)부터**: 백업이 끝난 뒤가 아니라 **시작하는 순간** 새 기록을 시작해요. 백업이 도는 동안 들어온 쓰기는 이번 백업에는 t0의 옛 내용으로 담기니, 그 블록은 다음 증분에서 다시 읽어야 하거든요. 끝난 뒤에 0으로 돌리면 이 쓰기를 놓쳐요.

로그에는 이런 형태로 나와요.

```
INFO: scsi0: dirty-bitmap status: OK (12.3 GiB of 100.0 GiB dirty)
INFO: using fast incremental mode (dirty-bitmap), 12.3 GiB dirty of 100.0 GiB total
```

`dirty-bitmap status`가 `OK`면 증분으로 돌았고, `created new`나 `existing bitmap was invalid and has been cleared`면 이번엔 디스크 전체를 읽었다는 뜻이에요.

### 왜 비트맵이 자주 사라질까

dirty bitmap은 **QEMU 프로세스의 메모리에** 있어요. 그래서 **QEMU 프로세스가 끝나면 사라져요.** 게스트 안에서 재부팅하는 건 QEMU가 그대로라 괜찮아요. 하지만 Proxmox에서 Stop/Shutdown 후 Start를 하거나, `qm reboot`나 GUI의 Reboot 버튼을 눌러도 QEMU를 새로 띄우기 때문에 다음 백업은 전체 읽기예요. 라이브 마이그레이션은 예외일 수 있어요. 최근 PVE는 마이그레이션할 때 비트맵을 함께 옮기는 것으로 알려져 있어요.

"디스크에 저장해 두면 되지 않나?"라는 의문이 들죠. 어려운 건 저장이 아니라 **다시 켤 때 비트맵을 믿어도 되는지 확인하는 것**이에요. VM이 꺼져 있는 동안 누군가 디스크를 고치거나(다른 도구로 마운트, 크기 조정, 스냅샷 롤백), 다른 노드로 옮겨 갔다면 비트맵은 거짓말을 해요. **거짓말하는 비트맵은 조용히 망가진 백업**을 만들어요. 바뀐 블록을 "안 바뀜"으로 보고 옛 조각을 재사용하니까요. 그래서 확실하지 않으면 버리고 전체를 읽는 쪽을 택한 거예요. 느린 건 참을 수 있지만 틀린 백업은 참을 수 없으니까요.

> 💡 비트맵이 없어도 PBS 백업은 여전히 **중복 제거**가 돼요. 전체를 읽긴 하지만, 읽은 조각이 이미 PBS에 있으면 네트워크로 보내지 않아요. 비트맵은 "읽기"를 줄이고, 중복 제거는 "전송과 저장"을 줄여요. 이 구분은 [27] Proxmox Backup Server에서 자세히 봐요.

## 대가 정리: 무엇을 고를까

| 상황 | 추천 | 이유 |
|---|---|---|
| 일반 VM | snapshot + guest agent | 다운타임 없이 파일시스템 일관성 |
| 쓰기가 많고 백업 대상이 느림 | snapshot + fleecing | 게스트 쓰기 지연에서 백업 대상 속도를 뺌 |
| 매일 백업, 디스크가 큼 | PBS 대상 | dirty bitmap 증분 + 중복 제거 |
| 컨테이너, ZFS/LVM-thin 위 | snapshot | 다운타임 거의 없음 |
| 컨테이너, 스냅샷 불가 스토리지 | suspend | 임시 공간을 쓰는 대신 다운타임 짧음 |
| 다운타임이 허용되고 최고 일관성이 필요 | stop | 게스트가 스스로 깨끗이 꺼진 상태 |

## Proxmox에서는

### 백업 작업은 어디에 저장되나

| 위치 | 내용 |
|---|---|
| `/etc/pve/jobs.cfg` | 예약된 백업 작업. pvescheduler 데몬이 읽고 실행해요. 클러스터 전체가 공유해요([29] pmxcfs) |
| `/etc/vzdump.conf` | 노드별 vzdump 기본값. `OPTION: value` 형식 |
| 스토리지의 `dump/` 디렉터리 | 파일 스토리지에 저장된 백업 파일 |

`/etc/vzdump.conf`에 쓸 수 있는 옵션 중 이 글과 직접 관련된 것들이에요.

| 옵션 | 의미 |
|---|---|
| `mode` | stop / suspend / snapshot |
| `compress` | 0, lzo, gzip, zstd |
| `zstd` | zstd 스레드 수 (0이면 코어 절반) |
| `bwlimit` | 백업 대역폭 제한 (KiB/s) |
| `ionice` | 백업 프로세스의 I/O 우선순위 |
| `fleecing` | fleecing 사용 여부와 스토리지 |
| `tmpdir` | 컨테이너 suspend 모드의 임시 디렉터리 |
| `script` | hook 스크립트 경로 |

### 보존 정책 (prune)

`--prune-backups`로 몇 개를 남길지 정해요.

```bash
vzdump 777 --prune-backups keep-last=3,keep-daily=13,keep-yearly=9
```

옵션은 `keep-last`, `keep-hourly`, `keep-daily`, `keep-weekly`, `keep-monthly`, `keep-yearly` 순서로 처리돼요. 각 옵션은 **앞의 옵션이 이미 남기기로 한 백업은 건너뛰고** 그보다 오래된 것만 봐요. 예를 들어 위 설정은 "최근 3개 + 그 이전 13일은 하루에 하나 + 그 이전 9년은 해마다 하나"예요. 보호(protected) 표시된 백업은 prune 대상에서 빠져요.

### hook 스크립트

`--script`로 지정한 스크립트는 백업의 각 단계에서 단계 이름을 인자로 받아 호출돼요. 예제(`vzdump-hook-script.pl`)가 처리하는 단계는 이래요.

| 단계 | 시점 |
|---|---|
| `job-init`, `job-start`, `job-end`, `job-abort` | 작업 전체의 시작과 끝 |
| `backup-start`, `backup-end`, `backup-abort` | 게스트 하나의 백업 시작과 끝 |
| `pre-stop`, `pre-restart`, `post-restart` | stop/suspend 모드에서 멈추기 직전, 다시 켜기 전후 |
| `log-end` | 로그 파일이 닫힌 뒤 (로그를 다른 곳으로 보낼 때) |

### 복원

```bash
qmrestore /mnt/backup/vzdump-qemu-888.vma 601     # VM 복원
pct restore 600 /mnt/backup/vzdump-lxc-777.tar    # 컨테이너 복원
```

PBS에 있는 VM 백업은 **live restore**도 돼요. 복원이 시작되자마자 VM을 켜고, 데이터는 뒤에서 복사하되 **VM이 읽으려는 조각을 먼저** 가져와요. copy-before-write를 뒤집어 놓은 copy-on-read 같은 발상이에요. 대신 복원 중 읽기가 느리고, 복원이 실패하면 VM이 정의되지 않은 상태로 남는다는 경고가 문서에 있어요.

## 직접 확인해 보기

```bash
# 1) snapshot 모드로 VM 하나를 백업하고 로그를 본다
vzdump 100 --mode snapshot --storage local --compress zstd
```

로그에서 봐야 할 줄이에요. (형태만 보여 드려요.)

- `backup mode: snapshot` : 모드 확인
- `issuing guest-agent 'fs-freeze' command` / `'fs-thaw'` : agent가 켜져 있으면 나와요. 두 줄 사이가 짧은지 보세요. **백업 시작 순간만** 얼린다는 걸 확인할 수 있어요.
- `started backup task` : 이 순간이 t0예요.
- 진행률 줄: 퍼센트와 함께 읽은 양, 속도가 나와요.

```bash
# 2) 백업 중에 게스트 안에서 쓰기를 일으켜 copy-before-write 비용을 체감한다 (게스트에서)
fio --name=w --rw=randwrite --bs=4k --size=2G --direct=1 --runtime=60 --time_based
#   → 백업이 없을 때와 백업 중의 IOPS/지연을 비교해 보세요.
#     백업 중 "처음 쓰는 블록"이 많을수록 지연이 커져요. fleecing을 켜면 차이가 줄어드는지도 볼 수 있어요.

# 3) PBS 대상으로 두 번 연속 백업하고 dirty bitmap을 확인한다
vzdump 100 --storage pbs-store
vzdump 100 --storage pbs-store
#   → 두 번째 로그에 "dirty-bitmap status: OK"와 "using fast incremental mode"가 보이면 증분이에요.
#     VM을 Stop → Start 한 뒤 다시 백업하면 "created new"로 바뀌고 전체를 읽는 걸 볼 수 있어요.

# 4) VMA 파일 안을 들여다본다 (압축을 풀어야 해요)
zstd -d vzdump-qemu-100-....vma.zst
vma list vzdump-qemu-100-....vma
#   → 안에 든 설정 파일과 디스크 목록이 나와요.
```

## 정리

- 돌아가는 디스크를 그냥 복사하면 **찢어진 이미지**가 돼요. 백업에는 "한 시점"이 필요해요.
- VM의 snapshot 모드는 스토리지 스냅샷이 아니라 **QEMU 안의 copy-before-write**로 한 시점을 만들어요. 쓰기가 QEMU를 지나가니까 가능한 일이에요. 대가는 백업 중 첫 쓰기의 지연이고, fleecing이 이를 줄여요.
- guest agent의 **fs-freeze는 백업 시작 순간만** 덮어서 크래시 일관성을 파일시스템 일관성으로 끌어올려요.
- 모드는 다운타임과 일관성의 교환이에요. VM에선 snapshot이 기본이고, 컨테이너는 쓰기를 가로챌 길목이 없어서 스토리지 스냅샷이나 2단계 rsync를 써요.
- dirty bitmap은 QEMU 메모리에 있어서 VM이 꺼지면 사라져요. **확신할 수 없는 비트맵보다 전체 읽기가 낫다**는 선택이에요.

## 더 읽을거리

- Proxmox VE 관리자 가이드, *Backup and Restore* 장: https://pve.proxmox.com/pve-docs/chapter-vzdump.html
- QEMU 문서, *Dirty Bitmaps and Incremental Backup*: https://qemu.readthedocs.io/en/latest/interop/bitmaps.html
- Proxmox Backup Server 문서, *Technical Overview*: https://pbs.proxmox.com/docs/technical-overview.html

## 관련 글

- 선수 지식: [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [08] QEMU 프로세스 속을 열어 보면
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [19] 스냅샷은 복사가 아니다
- [27] 매일 풀백업인데 용량은 그대로? PBS의 비밀
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법


---

# 052. 매일 풀백업인데 용량은 그대로? PBS의 비밀

> 분류: 가상화 · 본편 27 · 원문(티스토리): https://nyam-dh.tistory.com/98

> **한 줄 요약**: PBS는 백업을 **파일이 아니라 "조각(chunk)의 목록"** 으로 저장해요. 조각의 이름은 내용의 SHA-256 해시라서, 같은 내용은 어느 VM의 어느 날 백업이든 **한 번만** 저장돼요. 그래서 매번 "전체 백업"이면서 저장 공간은 증분처럼 쓰고, 지우기는 **prune(목록 삭제)과 GC(조각 회수)** 두 단계로 나뉘어요.

## 이 글에서 답할 질문

- 매일 전체 백업을 하는데 왜 저장 공간은 하루치 변경분만큼만 늘까요?
- VM 디스크는 고정 크기로, 컨테이너 파일은 가변 크기로 자르는 이유는 무엇일까요?
- 백업을 지웠는데 왜 디스크 공간이 바로 안 돌아올까요? GC는 왜 하루를 기다릴까요?
- 클라이언트 쪽 암호화를 하면 중복 제거는 어떻게 될까요?

## 💡 비유로 먼저 잡기

**레고 설명서와 부품 창고**를 떠올려 보세요.

- 창고에는 부품이 종류별로 **딱 한 개씩만** 있어요. 부품마다 모양으로 정해진 고유 번호가 붙어 있어요.
- 작품(백업)은 부품을 따로 보관하지 않고, **"3번 부품, 17번 부품, 3번 부품…" 하는 설명서(인덱스)** 만 남겨요.
- 어제 작품과 오늘 작품이 거의 같으면, 오늘 새로 창고에 들어오는 건 **바뀐 부품 몇 개**뿐이에요. 설명서는 매번 완전한 전체 목록이에요.
- 설명서를 버린다고 부품이 바로 없어지진 않아요. 가끔 창고 정리를 하면서 **"어떤 설명서에도 안 나오는 부품"** 만 내다 버려요.

비유가 깨지는 지점도 있어요. 레고 부품은 모양이 미리 정해져 있지만, PBS의 조각은 **데이터를 어디서 자르느냐에 따라** 모양이 달라져요. 그래서 "어디서 자를까"가 이 글의 큰 주제예요.

## 문제: 전체 백업과 증분 백업의 오래된 딜레마

[26] vzdump 백업의 원리에서 본 VMA 파일은 매번 **전체 백업**이에요. 100GB VM을 30일 보관하면 압축 전 기준으로 최대 3TB가 필요해요. 어제와 99%가 같아도요.

전통적인 해법은 **증분 백업**이에요. 첫날 전체, 다음 날부터는 바뀐 것만 저장해요. 그런데 이 방식에는 고질적인 문제가 있어요.

| | 전체 백업 | 전통적 증분 백업 |
|---|---|---|
| 저장 공간 | 많이 씀 | 적게 씀 |
| 복원 | 파일 하나만 있으면 됨 | **전체 + 증분 1 + 증분 2 + … 를 순서대로 적용** |
| 삭제 | 아무거나 지워도 됨 | **중간 하나를 지우면 그 뒤가 전부 무용지물** |
| 한 조각이 깨지면 | 그 백업 하나만 손상 | 그 뒤 체인 전체 손상 |

증분 백업은 **"체인"** 이라서 공간을 아끼는 대신 복원과 삭제가 복잡해요. 주기적으로 다시 전체 백업을 떠서 체인을 끊어야 하고요.

PBS가 고른 길은 **"모든 백업이 독립된 전체 백업이되, 저장소 수준에서 내용이 같은 조각을 공유한다"** 예요. 체인이 없으니 아무 백업이나 지울 수 있고, 아무 백업이나 혼자 복원돼요. 공간은 공유된 조각 덕분에 증분처럼 써요. 이게 **내용 주소 지정 저장소(content-addressable storage)** 의 발상이에요. Git이 객체를 저장하는 방식과 같아요.

## 원리 1: 내용이 곧 이름 (content addressing)

PBS의 데이터스토어(datastore)는 크게 두 부분이에요.

```
/datastore/store1/
├── .chunks/                    ← 조각 창고 (모든 백업이 공유)
│   ├── 0000/
│   ├── 0001/
│   ├── ...
│   ├── a342/
│   │   └── a342e8f1...(64자리 16진수)   ← 파일 이름 = 조각 내용의 SHA-256
│   └── ffff/
├── vm/100/2026-12-13T02:00:05Z/   ← 스냅샷 하나 = 설명서 묶음
│   ├── index.json.blob             ← 매니페스트: 이 스냅샷에 든 파일 목록과 체크섬
│   ├── qemu-server.conf.blob       ← VM 설정
│   ├── drive-scsi0.img.fidx        ← 디스크의 조각 목록 (고정 크기 인덱스)
│   └── client.log.blob
└── ct/101/2026-12-13T02:10:41Z/
    ├── root.pxar.didx              ← 파일 아카이브의 조각 목록 (가변 크기 인덱스)
    └── catalog.pcat1.didx          ← 파일 목록 (단일 파일 복원용)
```

> 📌 **PBS의 "스냅샷"은 백업 한 번**이에요. `vm/100/2026-12-13T02:00:05Z`처럼 "어느 대상을 언제 백업했나"를 가리키는 디렉터리예요. [19] 스냅샷은 복사가 아니다에서 본 스토리지 스냅샷(ZFS, LVM-thin, qcow2의 시점 고정)과는 다른 말이에요. 이 글에서 "스냅샷"은 모두 PBS의 백업 한 번을 뜻해요.

조각은 **SHA-256 해시 앞 네 자리**로 나뉜 하위 디렉터리에 들어가요. `0000`부터 `ffff`까지 65,536개 디렉터리는 데이터스토어를 만들 때 미리 만들어져요. 한 디렉터리에 수백만 개 파일이 몰리지 않게 하려는 거예요.

![PBS 데이터스토어: 인덱스는 스냅샷마다, 조각은 모두가 공유](assets/27-proxmox-backup-server/datastore-dedup.png)

### 파일 종류

| 확장자 | 이름 | 내용 |
|---|---|---|
| `.fidx` | fixed index | 고정 크기 조각의 **순서 있는 목록**. VM 디스크 이미지용 |
| `.didx` | dynamic index | 가변 크기 조각의 순서 있는 목록 + 각 조각의 끝 위치. 파일 아카이브(pxar)용 |
| `.blob` | blob | 조각으로 나누지 않는 작은 파일 하나 (설정, 로그, 매니페스트) |

복원은 인덱스를 처음부터 읽으면서 해시에 해당하는 조각을 `.chunks/`에서 꺼내 이어 붙이는 일이에요. **어느 스냅샷이든 혼자 완전한 목록**이라서 다른 스냅샷이 필요 없어요.

### 해시 충돌은 괜찮을까

서로 다른 두 조각이 같은 SHA-256을 가지면, 나중 조각이 앞 조각으로 "중복 제거"되어 버려요. PBS 기술 문서는 생일 문제 근사로 이 확률을 계산해서, 4 MiB 조각으로 1 PiB를 채운 데이터스토어에서도 약 3×10⁻⁶¹ 수준이라고 해요. 하드웨어 비트 오류 확률보다 한참 낮아서 무시해도 된다는 결론이에요.

## 원리 2: 어디서 자를까 (고정 vs 가변 청킹)

중복 제거의 성패는 **"같은 내용이 같은 조각으로 잘리느냐"** 에 달려 있어요. 여기서 VM 디스크와 파일 아카이브의 사정이 갈려요.

![고정 크기 청킹과 내용 기반 가변 청킹](assets/27-proxmox-backup-server/chunking.png)

### 고정 크기: 블록 장치는 "위치"가 안 변한다

VM 디스크는 **블록 장치**예요. 게스트가 파일 하나를 고쳐도, 그 파일이 차지한 블록 몇 개만 **제자리에서** 바뀌어요. 디스크 앞쪽에 1바이트를 "끼워 넣는" 일은 일어나지 않아요. 디스크 크기는 고정이니까요.

그래서 PBS는 VM 디스크를 **4 MiB 고정 크기**로 잘라요. 위치 0~4MiB가 조각 0, 4~8MiB가 조각 1이에요. 어제와 오늘 사이 블록 몇 개가 바뀌었다면 그 블록이 속한 조각만 해시가 달라져요. 나머지는 해시가 같으니 이미 창고에 있어요.

고정 크기의 진짜 장점은 **dirty bitmap과 딱 맞는다**는 거예요. [26] vzdump 백업의 원리에서 본 dirty bitmap이 "디스크의 이 위치가 바뀌었다"고 알려 주면, 그 위치가 **몇 번 조각인지 바로** 계산돼요. 바뀌지 않은 조각은 읽지도 해시하지도 않고, 이전 인덱스의 해시를 그대로 복사해요. 그래서 100GB 디스크에서 1GB만 바뀌었다면 1GB만 읽어요.

### 가변 크기: 파일 스트림은 "밀린다"

컨테이너와 호스트 백업은 파일 단위예요. PBS 클라이언트는 파일들을 **pxar**라는 아카이브 형식으로 이어 붙인 **하나의 긴 스트림**을 만들어요. 여기에 고정 크기 청킹을 쓰면 문제가 생겨요.

```
어제:  [ A A A A | B B B B | C C C C | D D D D ]     ← 4칸씩 고정 자르기
오늘: 맨 앞 파일에 1바이트 추가
       [ x A A A | A B B B | B C C C | C D D D | D ]  ← 경계가 전부 한 칸씩 밀림
       → 모든 조각의 내용이 달라져서 중복 제거 0%
```

앞쪽에 무언가 끼어들면 **뒤의 모든 경계가 밀려요.** 이걸 **경계 이동 문제(boundary shift problem)** 라고 해요.

해법은 **"위치"가 아니라 "내용"을 보고 자르는 것**이에요. 이걸 **내용 기반 청킹(content-defined chunking, CDC)** 이라고 해요.

1. 스트림 위로 작은 창(window)을 한 바이트씩 밀면서 **롤링 해시(rolling hash)** 를 계산해요. 롤링 해시는 창이 한 칸 움직일 때 빠지는 바이트와 들어오는 바이트만으로 새 값을 계산할 수 있어서 빨라요. PBS는 **Buzhash** 계열 알고리즘을 써요.
2. 해시 값이 **특정 조건**(예: 하위 몇 비트가 모두 0)을 만족하는 위치를 조각의 경계로 삼아요. 조건이 만족될 확률로 평균 조각 크기가 정해져요.
3. 경계는 **그 근처 몇십 바이트의 내용**만으로 정해져요. 그래서 앞에 1바이트가 끼어들어도, 끼어든 곳 근처의 조각 하나만 달라지고 **그 뒤의 경계는 내용을 따라 똑같은 자리에** 다시 생겨요.

```
어제:  [ A A A A | B B B | C C C C C | D D ]     ← 내용이 조건을 만족하는 곳에서 자름
오늘:  [ x A A A A | B B B | C C C C C | D D ]   ← 첫 조각만 바뀌고 나머지 경계는 그대로
```

### 고정과 가변, 무엇으로 갈리나

기준은 **"데이터가 제자리에서 바뀌나, 밀리나"** 예요.

| | 고정 크기 (`.fidx`) | 가변 크기 (`.didx`) |
|---|---|---|
| 대상 | VM 디스크 이미지 (블록 장치) | pxar 파일 아카이브 (컨테이너, 호스트) |
| 데이터 변화의 성질 | 제자리 덮어쓰기. 위치가 안 밀림 | 파일 추가/삭제로 스트림이 밀림 |
| 경계 계산 비용 | 없음 (나눗셈) | 모든 바이트에 롤링 해시 |
| 바뀐 곳 찾기 | dirty bitmap으로 **읽기 자체를 생략** | 매번 **전부 읽고** 자른 뒤, 이미 있는 조각은 전송만 생략 |

마지막 줄이 중요해요. 파일 백업은 dirty bitmap 같은 게 없어서, 기본 방식에서는 매번 **모든 파일을 다시 읽어서** pxar 스트림을 만들고 잘라 봐야 해요. 전송량은 줄지만 읽기량은 안 줄어요. 파일이 수백만 개면 "안 바뀐 걸 확인하려고 전부 읽는" 시간이 백업 시간의 대부분이 돼요.

이를 보완하려고 최근 버전에는 **변경 감지 모드(change detection mode)** 가 생겼어요. 발상은 이래요.

1. **기본 모드(legacy)**: 지금까지 설명한 대로 모든 파일 내용을 읽어요.
2. **`metadata` 모드**: 파일마다 크기, 수정 시각(mtime) 같은 **메타데이터만 먼저 비교**해요. 이전 백업과 메타데이터가 같으면 "내용도 안 바뀌었다"고 보고, 파일을 **읽지 않고** 이전 백업이 쓰던 조각을 그대로 가리켜요.

그런데 옛 pxar 형식은 메타데이터와 파일 내용이 **한 스트림에 섞여** 있어서, "내용 부분만 옛 조각을 재사용"하기가 어려웠어요. 그래서 **pxar 형식 2**는 아카이브를 **메타데이터 스트림(`.mpxar`)과 내용 스트림(`.ppxar`) 두 개로** 나눠요. 메타데이터는 매번 새로 쓰고(작으니까요), 내용 스트림은 안 바뀐 파일의 옛 조각을 재사용해요. 대가는 "메타데이터가 같으면 내용도 같다"는 가정에 기댄다는 점이에요. 메타데이터는 그대로인데 내용만 바뀌는 드문 경우는 놓칠 수 있어요.

## 원리 3: 백업 한 번의 흐름

VM 백업을 따라가 볼게요. 클라이언트는 PVE 노드의 QEMU 프로세스예요. QEMU 안에 PBS 클라이언트 라이브러리가 들어 있어서, 백업 데이터가 별도 프로세스를 거치지 않고 QEMU에서 바로 나가요.

![PBS 증분 백업 한 번의 흐름](assets/27-proxmox-backup-server/incremental-flow.png)

1. **이전 인덱스 받기**: 같은 그룹(예: `vm/100`)의 마지막 스냅샷 인덱스를 서버에서 받아요. 여기에 "지난번 조각 해시 목록"이 있어요.
2. **바뀐 조각만 읽기**: dirty bitmap이 유효하면 바뀐 4 MiB 구간만 읽어요. 아니면 전체를 읽어요.
3. **해시 계산 후 비교**: 읽은 조각의 SHA-256을 계산해요. 이미 서버에 있는 해시면 **해시만** 보내고, 없으면 조각을 압축(zstd)해서 보내요.
4. **서버 쪽 저장**: 서버는 새 조각을 `.chunks/xxxx/해시` 파일로 써요. 같은 이름의 파일이 이미 있으면 쓸 필요가 없어요.
5. **인덱스와 매니페스트 기록**: 모든 조각이 끝나면 새 `.fidx`와 `index.json.blob`을 써서 스냅샷을 완성해요. 이 순간 전까지는 스냅샷이 "완료되지 않은" 상태예요.

결과는 **완전한 전체 백업 인덱스**인데, 전송과 저장은 바뀐 조각만큼이에요. 증분의 효율과 전체 백업의 독립성을 둘 다 얻은 거예요.

> 💡 조각의 중복 제거는 **데이터스토어 전체**에서 일어나요. 같은 템플릿에서 만든 VM 20대, 같은 OS를 쓰는 컨테이너들은 OS 파일 조각을 서로 공유해요. 반대로 그룹이 달라도 "같은 데이터스토어"여야 공유돼요.

## 원리 4: 지우기는 두 단계 (prune과 GC)

조각이 공유되니까, 스냅샷 하나를 지울 때 **그 스냅샷의 조각을 바로 지울 수 없어요.** 다른 스냅샷이 같은 조각을 쓰고 있을 수 있으니까요. 그래서 지우기가 둘로 나뉘어요.

![prune과 garbage collection: 목록을 지우고, 아무도 안 쓰는 조각을 나중에 회수](assets/27-proxmox-backup-server/prune-gc.png)

### prune: 설명서만 버린다

prune은 보존 정책에 따라 **스냅샷 디렉터리(인덱스와 매니페스트)만** 지워요. 조각은 건드리지 않아요. 그래서 prune 직후에는 디스크 공간이 거의 안 돌아와요.

보존 옵션은 [26] vzdump 백업의 원리에서 본 것과 같은 `keep-last`, `keep-hourly`, `keep-daily`, `keep-weekly`, `keep-monthly`, `keep-yearly`이고, 같은 순서와 규칙으로 처리돼요. 완료되지 않은 백업도 지워지는데, 마지막 성공보다 새로운 마지막 실패 백업 하나는 남겨요.

### GC: 아무도 안 쓰는 조각을 회수한다

GC(garbage collection)는 **mark-and-sweep** 두 단계로 동작해요.

1. **mark 단계**: 데이터스토어의 **모든 인덱스 파일**을 읽고, 거기 나오는 조각 파일마다 **접근 시각(atime)을 지금으로** 갱신해요. "이 조각은 아직 누군가 쓴다"는 표시를 파일시스템의 atime에 하는 거예요.
2. **sweep 단계**: `.chunks/` 아래 모든 조각을 훑으면서 **atime이 기준 시각(cutoff)보다 오래된 조각을 지워요.**

별도의 참조 카운트 데이터베이스 없이 **파일시스템의 atime을 표시 비트로** 쓴다는 게 PBS GC의 특징이에요. 데이터베이스가 없으니 데이터베이스가 깨질 일도 없고, 데이터스토어는 그냥 디렉터리와 파일이에요.

### 왜 기준 시각이 "24시간 5분 전"일까

공식 문서에 따르면 기준 시각은 아래 둘 중 **더 이른 쪽**이에요. 더 이른 시각을 고르면 더 많은 조각을 살려 두니, 안전한 쪽을 고르는 셈이에요.

- **GC 시작 24시간 5분 전**
- **실행 중인 백업 가운데 가장 오래된 작업의 시작 시각** (실행 중인 백업이 없으면 이 항목은 없어요)

두 항목은 각각 다른 위험을 막아요.

**첫째, 진행 중인 백업.** 백업 중인 클라이언트는 "이 조각은 이미 있으니 해시만 보낼게"라고 했지만, 그 스냅샷의 인덱스는 **아직 완성되지 않아서** mark 단계가 못 봐요. 이때 그 조각을 지우면 막 끝난 백업이 없는 조각을 가리키게 돼요. 그래서 실행 중인 백업이 시작된 시각보다 새로 건드려진 조각은 지우지 않아요.

**둘째, `relatime`.** 리눅스 파일시스템은 성능 때문에 보통 `relatime`으로 마운트돼요. 이 모드에서는 파일에 접근해도 atime을 매번 쓰지 않고, atime이 mtime보다 오래됐거나 **마지막 갱신에서 24시간이 지났을 때만** 갱신해요. 즉 **24시간 안에 접근된 조각은 atime이 그 접근을 반영하지 않았을 수 있어요.** 그러니 atime이 24시간 안쪽인 조각은 "정말 아무도 안 쓰는지" atime만으로 판단할 수 없어요. 그래서 24시간 안쪽은 판단을 미루고, 여기에 5분 여유를 더한 값이 24시간 5분이에요.

> 💡 최신 PBS에는 이 기준을 조정하는 데이터스토어 옵션(`gc-atime-cutoff`)과, 데이터스토어 파일시스템이 atime을 제대로 갱신하는지 GC 전에 확인하는 옵션(`gc-atime-safety-check`)이 있어요. 쓰는 버전의 문서에서 확인해 보세요.

그 결과 **prune 직후 GC를 돌려도, 하루 안에 쓰인 조각은 "보류 중 삭제(pending removal)"로 남고** 다음 날 GC에서 회수돼요. "지웠는데 공간이 안 돌아와요"의 가장 흔한 이유예요.

### 대가: 데이터스토어 파일시스템의 조건

이 설계는 파일시스템이 **atime을 제대로 다룬다**는 가정 위에 있어요. 또 조각 하나가 파일 하나라서, 큰 데이터스토어는 **수천만 개의 작은 파일**을 가져요. 그래서 GC의 mark/sweep은 메타데이터 I/O가 많고, 느린 HDD나 원격 파일시스템에서 오래 걸려요. PBS 문서가 데이터스토어로 빠른 로컬 스토리지(SSD, 또는 ZFS의 special device로 메타데이터를 SSD에 두기)를 권하는 이유예요. (ZFS special device는 [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학을 참고하세요.)

## 원리 5: 검증과 암호화

### verify: 조각이 아직 멀쩡한가

중복 제거에는 무서운 면이 있어요. **조각 하나가 깨지면, 그 조각을 쓰는 모든 스냅샷이 함께 깨져요.** 조각이 30개 스냅샷에서 공유되면, 디스크 섹터 하나의 비트 오류가 30개 백업을 망가뜨려요.

그래서 PBS에는 **verify**가 있어요. 스냅샷의 인덱스를 따라 모든 조각을 읽고, **해시를 다시 계산해서 파일 이름과 맞는지** 확인해요. 내용이 곧 이름이니까 별도의 체크섬 저장소 없이 자기 검증이 돼요. 결과(통과/실패)는 스냅샷의 매니페스트에 기록돼요. 깨진 조각은 `.bad`가 붙은 이름으로 격리되고, 마지막 스냅샷이 검증에 실패했다면 다음 백업은 이전 조각을 믿지 않고 데이터를 다시 올려요.

문서는 verify 작업을 예약해 두고, 비트 부식(bit rot)을 잡으려면 적어도 한 달에 한 번은 모든 백업을 다시 검증하라고 권해요.

### 클라이언트 쪽 암호화

PBS의 암호화는 **클라이언트(PVE 노드)에서** 일어나요. 조각은 AES-256-GCM으로 암호화된 뒤에 서버로 가요. 서버는 키를 모르고, 평문을 볼 수 없어요. 백업 서버를 남이 관리하는 곳에 둬도 되는 이유예요.

여기서 질문이 생겨요. **암호화하면 같은 평문도 다른 암호문이 될 텐데, 중복 제거는 어떻게 하죠?**

PBS는 조각 이름을 **암호문의 해시가 아니라, 평문과 비밀 키를 함께 넣어 계산한 해시**로 정해요.

> 📌 **키를 섞은 해시(keyed hash)**: 데이터에 비밀 키를 섞어 해시를 계산하면, 키를 아는 사람만 같은 값을 만들 수 있어요. 대표적인 표준 방식이 HMAC(Hash-based Message Authentication Code)이에요. 여기서 중요한 성질은 "같은 키 + 같은 평문 → 항상 같은 이름", "키가 없으면 평문으로부터 이름을 미리 계산할 수 없음" 두 가지예요.

| | 조각 이름(digest) | 결과 |
|---|---|---|
| 암호화 안 함 | SHA-256(평문) | 같은 평문이면 누구의 백업이든 같은 이름 |
| 암호화 | 평문 + 키로 계산한 해시 | **같은 키** 안에서는 같은 평문 → 같은 이름 → 중복 제거 됨. **키가 다르면** 같은 평문이어도 다른 이름 |

그래서 이름을 먼저 계산해 보고, 서버에 이미 있으면 **암호화 자체를 생략**할 수 있어요. 키를 모르는 사람은 이름만 보고 "이 조각이 특정 공개 파일과 같은지" 알아낼 수 없어요.

대가도 있어요.

- **키가 다르면 중복 제거가 안 돼요.** 노드마다 다른 키를 쓰면 같은 OS 이미지라도 따로 저장돼요.
- 서버는 평문 해시를 계산할 수 없으니, 암호화된 조각의 verify는 **CRC-32 체크섬만** 확인해요. CRC-32는 비트가 뒤집히는 우연한 손상을 빠르게 잡는 32비트 오류 검출 코드예요. 저장 중 손상은 잡지만, 일부러 조작한 데이터를 막는 암호학적 해시 수준의 검증은 아니에요.
- **키를 잃으면 백업은 영원히 못 열어요.** 키 파일을 PVE 노드 밖에도 보관해야 해요. (PVE 노드가 죽어서 복원하려는데 키가 그 노드에만 있으면 소용없으니까요.)

## Proxmox에서는

### PVE와 PBS의 연결

PVE에서 PBS는 스토리지의 한 종류(`pbs`)예요. `/etc/pve/storage.cfg`에 이런 형태로 들어가요.

```
pbs: pbs-store
        datastore store1
        server 192.168.1.50
        username backup@pbs
        fingerprint aa:bb:...:ff
        content backup
```

`fingerprint`는 PBS의 TLS 인증서 지문이에요. 자체 서명 인증서를 쓰는 PBS에 중간자 없이 붙으려고 지문을 고정해 둬요. 암호화를 켜면 키는 노드의 `/etc/pve/priv/storage/` 아래에 저장돼요.

### PBS를 쓸 때만 되는 것들

| 기능 | 왜 PBS에서만? |
|---|---|
| dirty bitmap 증분 | 이전 백업의 조각 목록이 서버에 있어야 "안 바뀐 곳은 그대로"라고 할 수 있음 |
| live restore | 서버가 조각 단위로 임의 위치 읽기를 제공 ([26]) |
| 단일 파일 복원 | 인덱스와 카탈로그로 아카이브 일부만 꺼냄 |
| 원격 동기화(sync job) | 다른 PBS로 **없는 조각만** 복제 |

### 데이터스토어를 나누는 단위

| 단위 | 예 | 의미 |
|---|---|---|
| 데이터스토어 | `store1` | 조각 창고 하나. 중복 제거의 범위 |
| 네임스페이스 | `cluster-a/prod` | 같은 창고 안에서 백업 그룹을 폴더처럼 나눔. 중복 제거는 공유 |
| 백업 그룹 | `vm/100`, `ct/101`, `host/web1` | 같은 대상의 스냅샷 묶음. prune은 그룹 단위 |
| 스냅샷 | `vm/100/2026-12-13T02:00:05Z` | 백업 한 번 |

## 직접 확인해 보기

PBS 서버에서 실행해요.

```bash
# 1) 데이터스토어 목록과 경로
proxmox-backup-manager datastore list
#   → 이름과 경로가 나와요. 그 경로로 가서 아래를 봐요.

# 2) 조각 창고 구조 확인
ls /datastore/store1/.chunks | head        # 0000, 0001, ... 하위 디렉터리
ls /datastore/store1/.chunks | wc -l       # 65536
ls /datastore/store1/vm/100/               # 스냅샷 디렉터리들 (ISO 8601 시각)
ls /datastore/store1/vm/100/<스냅샷>/       # .fidx, .blob 파일들

# 3) 중복 제거 효과 보기: GC를 돌리고 결과를 본다
proxmox-backup-manager garbage-collection start store1
proxmox-backup-manager garbage-collection status store1
```

GC 작업 로그에서 봐야 할 값들이에요. (형태만 보여 드려요.)

- **Original data usage**: 모든 스냅샷이 참조하는 데이터를 중복 없이 더했을 때의 크기
- **On-Disk usage**: 실제로 `.chunks/`가 차지한 크기
- **Deduplication factor**: 둘의 비율. 매일 백업을 오래 쌓을수록 커져요
- **Removed garbage / Pending removals**: 이번에 지운 양과, 24시간 5분 규칙 때문에 다음으로 미룬 양

```bash
# 4) 검증 작업을 직접 돌려 본다
proxmox-backup-manager verify store1
#   → 스냅샷마다 조각을 읽고 해시를 확인해요. 깨진 조각이 있으면 로그에 그 해시가 나와요.

# 5) PVE 노드에서 VM을 PBS로 두 번 백업하고 업로드 양을 비교한다
vzdump 100 --storage pbs-store
#   → 두 번째 로그에서 "dirty-bitmap status"와 함께 전송량(업로드 크기)이 첫 번째보다 훨씬 작은지 보세요.
#     로그 끝의 "backup was done incrementally, reused ..." 줄에서 재사용 비율이 높을수록 이미 있던 조각을 많이 재사용한 거예요.
```

**실험 추천: 경계 이동 체감하기.** 호스트 백업으로 큰 텍스트 파일이 든 디렉터리를 `proxmox-backup-client backup data.pxar:/디렉터리 --repository ...`로 두 번 백업하되, 두 번째 전에 파일 맨 앞에 한 줄을 추가해 보세요. 업로드 양이 파일 전체가 아니라 **조각 몇 개 분량**이면 내용 기반 청킹이 일하고 있는 거예요.

## 정리

- PBS는 백업을 **조각 목록(인덱스)** 으로 저장하고, 조각은 **내용의 해시로 이름 붙여** 데이터스토어 전체에서 한 번만 저장해요. 모든 스냅샷이 독립된 전체 백업이면서 공간은 증분처럼 써요.
- VM 디스크는 위치가 안 밀려서 **4 MiB 고정 청킹 + dirty bitmap**, 파일 아카이브는 밀려서 **Buzhash 롤링 해시로 내용 기반 청킹**을 써요.
- 지우기는 **prune(인덱스 삭제)** 과 **GC(atime 기반 mark-and-sweep)** 두 단계예요. 진행 중인 백업과 `relatime` 때문에 24시간 5분 여유를 두고 회수해요.
- 공유된 조각은 깨지면 여러 백업이 함께 깨져서 **verify**가 필수예요. 내용이 곧 이름이라 자기 검증이 돼요.
- 클라이언트 암호화는 **평문 + 키로 이름을 정해서** 같은 키 안에서는 중복 제거를 지켜요. 키를 잃으면 끝이에요.

## 더 읽을거리

- Proxmox Backup Server 문서, *Technical Overview*: https://pbs.proxmox.com/docs/technical-overview.html
- Proxmox Backup Server 문서, *Maintenance Tasks* (prune, GC, verify): https://pbs.proxmox.com/docs/maintenance.html
- A. Muthitacharoen, B. Chen, D. Mazières, *A Low-bandwidth Network File System*, SOSP 2001 (내용 기반 청킹을 대중화한 LBFS 논문)

## 관련 글

- 선수 지식: [B20] 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [19] 스냅샷은 복사가 아니다
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체


---

# 053. 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft

> 분류: 가상화 · 기초 지식 B09 · 원문(티스토리): https://nyam-dh.tistory.com/59

> **한 줄 요약**: 여러 컴퓨터가 네트워크로만 연락하면, **"상대가 죽었다"와 "연락이 늦다"를 구분할 수 없어요.** 그래서 분산 시스템은 확실히 알기를 포기하고, **모르는 채로도 안전한 규칙**을 써요. **과반수**는 두 쪽이 동시에 결정하지 못하게 하고, **리스**는 권한에 유효기간을 붙여 죽은 쪽의 권한이 저절로 풀리게 하고, **펜싱**은 옛 주인이 확실히 멈췄음을 보장해요. **Paxos와 Raft**는 이 재료들로 "모두가 같은 순서의 기록에 합의"하는 방법이에요.

## 이 글에서 답할 질문

- 왜 네트워크 너머의 컴퓨터가 죽었는지 확실히 알 수 없을까요?
- 과반수(quorum)는 어떻게 split-brain을 막을까요? 왜 "전체"의 과반수여야 할까요?
- 리스와 펜싱은 무엇이고, 왜 둘이 함께 필요할까요?
- Paxos와 Raft는 대략 어떻게 동작하고, 전체 순서 방송과는 어떤 관계일까요?

## 💡 비유로 먼저 잡기

**무전기만 가진 산악 구조대**를 떠올려 보세요.

- 대원 B가 30분째 무전에 답이 없어요. 쓰러졌을 수도, 계곡이라 전파가 안 닿을 수도, 무전기 배터리만 나갔을 수도 있어요. 본부는 **구분할 수 없어요.** (장애 감지의 한계)
- 그래서 "중요한 결정은 **대원 과반수가 무전으로 동의**해야 한다"는 규칙을 둬요. 대원이 두 무리로 갈려도 과반수를 가진 쪽은 하나뿐이에요. (quorum)
- 구조 헬기 사용권은 **1시간짜리 허가증**으로 줘요. 1시간 안에 갱신하지 않으면 허가가 저절로 끝나요. (리스)
- 연락이 끊긴 대원은 "허가증이 끝나기 전에 **스스로 헬기에서 내린다**"는 규칙도 있어요. 그래야 다른 대원에게 헬기를 맡겨도 둘이 동시에 몰지 않아요. (자기 펜싱)

비유가 깨지는 곳도 있어요. 사람은 "내 시계가 틀렸나?"를 의심하지 않지만, 컴퓨터는 **멈춰 있다가(일시 정지) 깨어나서 자기가 아직 허가증을 가졌다고 착각**할 수 있어요. 이 틈을 막는 게 펜싱의 진짜 역할이에요(5장).

## 1. 장애 감지의 한계: 느림과 죽음은 똑같이 보인다

### 비동기 네트워크라는 가정

분산 시스템 이론에서 **비동기 시스템**(asynchronous system)은 이런 세상이에요.

- 메시지는 **언젠가는** 도착하지만, **얼마나 걸릴지 상한이 없어요.**
- 각 컴퓨터의 처리 속도도 상한이 없어요. 잠깐 멈출 수도 있어요(스왑, GC, 가상화 환경의 vCPU 대기).

현실의 데이터센터도 대부분 시간에는 빠르지만, **가끔** 이런 일이 생겨요. 스위치 버퍼가 가득 차거나, 디스크 I/O에 막혀 프로세스가 수 초 멈추거나, 링크가 순간 끊겨요.

이런 세상에서 노드 A가 B에게 "살아 있니?"를 보내고 답을 기다린다고 해 볼게요. 답이 안 오면 가능한 원인은 여럿이에요(본편 [28]의 네 가지). 그런데 A가 아는 건 **"아직 답이 안 왔다"** 뿐이에요. 1초를 더 기다리면 올지도 모르고, 영원히 안 올지도 몰라요.

### 그래서 타임아웃은 "추측"이다

현실의 **장애 감지기**(failure detector)는 **하트비트**(heartbeat, 주기적인 생존 신호)와 **타임아웃**으로 만들어요. "N초 동안 소식이 없으면 죽은 걸로 친다." 이건 판정이 아니라 **추측**이고, 두 방향으로 틀릴 수 있어요.

| 오류 | 의미 | 타임아웃이 |
|---|---|---|
| **오탐**(false positive) | 살아 있는데 죽었다고 판단 | 짧을수록 늘어요 |
| **늦은 감지** | 죽었는데 한참 뒤에야 앎 | 길수록 늘어요 |

둘을 동시에 없앨 수는 없어요. 본편 [28]의 Corosync token timeout이 바로 이 줄다리기예요.

> 💡 1985년 Fischer, Lynch, Paterson의 이른바 **FLP 불가능성** 결과는 "비동기 시스템에서 노드 하나만 멈출 수 있어도, 항상 유한한 시간 안에 끝나는 결정적 합의 알고리즘은 없다"는 내용이에요. 그래서 실제 합의 알고리즘은 **안전성(틀린 결정을 절대 안 함)은 항상 지키고, 진행(언젠가 결정함)은 네트워크가 충분히 안정적일 때만** 보장하는 쪽을 택해요.

이 장의 결론이 이 글 전체의 출발점이에요. **"상대가 정말 죽었는지 확인한 뒤에 행동한다"는 설계는 불가능해요.** 대신 **"확인할 수 없어도 틀린 일이 일어나지 않는 규칙"** 을 만들어야 해요.

## 2. 과반수(quorum): 결정하는 쪽은 최대 하나

### split-brain

네트워크가 둘로 갈라지면(partition) 양쪽은 서로를 "죽었다"고 판단할 수 있어요. 둘 다 "내가 클러스터를 이끈다"고 믿고 각자 결정을 내리면, 같은 VM이 두 곳에서 켜지거나 같은 설정이 서로 다르게 바뀌어요. 이게 **split-brain**이에요.

### 과반수의 성질

해법은 **전체 표의 과반수를 가진 쪽만 결정한다**예요. 핵심 성질은 하나예요.

> **두 과반수 집합은 반드시 겹친다.**

5명 중 3명짜리 집합 두 개는 최소 한 명을 공유해요(3 + 3 = 6 > 5). 그러니 네트워크가 어떻게 갈라져도 **과반수를 가진 쪽은 최대 하나**예요. 갈라진 쪽들이 서로 연락할 필요 없이 **자기 쪽 표만 세면** 안전해요.

겹친다는 성질은 결정을 "기억"하는 데도 쓰여요. 이전 결정이 과반수에게 기록됐다면, 다음 결정을 위해 모인 과반수 중 **적어도 한 명은 그 기록을 알고 있어요.** 그래서 새 리더가 옛 결정을 놓치지 않아요. Paxos와 Raft의 안전성이 이 성질에서 나와요(6장).

### 왜 "전체"의 과반수인가

"지금 보이는 노드 중 과반수"로 세면 안 돼요. 5노드가 3:2로 갈리면 2노드 쪽도 "보이는 2개 중 2개"라 과반수라고 착각해요. 그래서 기준은 항상 **원래 있어야 할 전체 수**(expected votes)예요. 노드가 영구히 빠졌다면 사람이 명시적으로 전체 수를 줄여야 해요.

| 전체 | 과반수 | 버티는 고장 수 |
|---|---|---|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

**짝수는 손해**예요. 4는 3과 같은 고장만 버티고, 2:2로 갈리면 양쪽 다 멈춰요. 그래서 합의 그룹은 보통 3, 5처럼 홀수로 꾸려요.

대가도 분명해요. **과반수를 못 모은 쪽은 아무것도 결정하지 못해요.** 안전을 위해 가용성을 일부 포기하는 거예요. 네트워크 분할 상황에서 "일관성"과 "가용성"을 동시에 가질 수 없다는 **CAP** 이야기의 구체적인 모습이기도 해요.

## 3. 같은 순서로 듣기: 전체 순서 방송과 가상 동기

여러 노드가 같은 데이터(설정 파일 같은)의 사본을 가지고 있다고 해 볼게요. 모든 노드가 같은 상태를 유지하려면 어떻게 해야 할까요?

> **같은 상태에서 출발해, 같은 명령을, 같은 순서로 적용하면, 결과도 같다.**

이게 **상태 기계 복제**(state machine replication)의 아이디어예요. 문제는 "같은 순서"예요. A가 "메모리=4GB", B가 동시에 "메모리=8GB"를 보내면, 노드마다 받는 순서가 달라질 수 있어요. 그러면 어떤 노드는 4GB, 어떤 노드는 8GB로 끝나요.

**전체 순서 방송**(total order broadcast, atomic broadcast)은 이걸 보장하는 통신이에요. **모든 노드가 모든 메시지를 같은 순서로** 받아요. 만드는 방법은 여러 가지예요.

- **순번 발급자**: 한 노드(리더)가 모든 메시지에 번호를 매겨요. Raft가 이 방식이에요.
- **도는 토큰**: 토큰을 가진 노드만 다음 번호로 보낼 수 있어요. Corosync의 Totem이 이 방식이에요([28]).

**가상 동기**(virtual synchrony)는 여기에 **멤버십 변경**까지 묶은 성질이에요. "구성원 목록이 바뀌는 순간을 기준으로, 함께 남은 노드들은 그 전까지 **같은 메시지 집합**을 받았다"를 보장해요. 그래서 "A는 마지막 변경을 받았는데 B는 못 받은 채로 갈라졌다" 같은 애매한 상태가 생기지 않아요. 1980년대 Cornell의 Isis 시스템에서 나온 개념이에요.

전체 순서는 **상호 배제**도 만들어 줘요. 두 노드가 동시에 "이 이름의 잠금을 내가 가질게"를 보내도, 모두가 같은 순서로 보니 **먼저 온 하나만 성공**해요. 본편 [29]에서 pmxcfs가 `mkdir`로 잠금을 만드는 원리예요.

## 4. 리스: 유효기간이 있는 락

### 죽은 주인의 락

락(lock)은 "지금 이 일은 내가 한다"는 표시예요. 그런데 락을 쥔 노드가 **죽으면** 어떻게 될까요? 1장에서 봤듯 다른 노드는 "죽었다"를 확신할 수 없어요. 그렇다고 영원히 기다리면 아무도 그 일을 못 해요.

**리스**(lease)는 락에 **유효기간**을 붙인 거예요. 1989년 Gray와 Cheriton이 분산 캐시 일관성을 위해 제안했어요.

- 주인은 유효기간이 끝나기 전에 **계속 갱신**해야 해요.
- 갱신이 끊기면 기간이 끝난 뒤 **저절로 풀려요.** 다른 노드가 가져갈 수 있어요.
- 주인이 죽었든, 네트워크만 끊겼든 상관없이 **시간만 지나면** 풀려요. "죽었는지 확인"이 필요 없어요.

### 리스의 가정: 시계가 비슷한 속도로 간다

리스는 시간에 기대요. 정확히는 **두 노드의 시계가 비슷한 속도로 흐른다**는 가정이에요. 절대 시각이 일치할 필요는 없지만, 한쪽의 "60초"가 다른 쪽의 "120초"만큼 늘어지면 안 돼요. 그래서 리스는 보통 **넉넉한 여유**를 두고 설계해요. 주인은 "내 리스는 기간보다 일찍 끝난 셈 치고" 행동을 멈추고, 상대는 "기간보다 늦게 끝난 셈 치고" 가져가요.

### 리스만으로는 부족한 이유: 멈췄다 깨어나는 주인

리스에는 고약한 구멍이 있어요.

```
1. 노드 A가 리스를 얻음 (유효 120초)
2. A가 "리스가 아직 유효하군" 확인
3. A가 갑자기 멈춤 (스왑, 커널 문제, VM 일시 정지 …) — 150초 동안
4. 리스 만료 → 노드 B가 리스를 얻고 일을 시작
5. A가 깨어남. A는 2번에서 확인했으니 아직 자기가 주인이라 믿고 공유 디스크에 씀
   → A와 B가 동시에 씀
```

A는 자기가 멈췄었다는 걸 몰라요. 그래서 리스 하나로는 "옛 주인이 **확실히** 아무것도 안 한다"를 보장할 수 없어요. 이 마지막 구멍을 막는 게 펜싱이에요.

![리스와 펜싱: 옛 주인이 확실히 멈춘 뒤에 새 주인이 시작한다](assets/B09-distributed-systems-basics/lease-fencing.png)

## 5. 펜싱: 옛 주인을 확실히 멈추게

**펜싱**(fencing)은 새 주인이 일을 시작하기 전에 **옛 주인이 더는 자원에 손댈 수 없게** 만드는 거예요. 울타리(fence)를 친다는 뜻이에요. 방법은 크게 세 가지예요.

| 방식 | 원리 | 대가 |
|---|---|---|
| **전원 펜싱** (STONITH) | 살아 있는 쪽이 IPMI·관리형 PDU로 **옛 주인의 전원을 끔.** 끈 걸 확인한 뒤 시작 | 전원 제어 장치와 별도 경로 필요. 그 경로도 끊기면 진행 불가 |
| **자원 펜싱** | 공유 스토리지나 스위치가 옛 주인의 접근을 **차단** (예: SCSI 예약, 포트 차단) | 자원이 이 기능을 지원해야 함 |
| **자기 펜싱** (self-fencing) | 고립된 노드가 **스스로 리셋**. 보통 하드웨어/소프트웨어 **watchdog** 타이머로 강제 | "제때 스스로 멈췄을 것"이라는 **시간 가정**에 의존 |

자기 펜싱이 4장의 구멍을 어떻게 막는지 보면 원리가 분명해져요. 핵심은 **두 시간의 차이**예요.

- 노드는 리스를 갱신할 때마다 **watchdog도 되감아요.** 갱신을 못 하면 watchdog이 **T₁초 뒤 노드를 리셋**해요. 노드가 멈춰 있어도 watchdog은 따로 동작하는 타이머라 상관없어요(하드웨어 watchdog이면 커널이 멈춰도 동작해요).
- 리스는 마지막 갱신 뒤 **T₂초가 지나야** 다른 노드가 가져갈 수 있어요.
- **T₁ < T₂** 로 정해 두면, 다른 노드가 리스를 얻는 시점에는 옛 주인이 **이미 리셋된 뒤**예요. "리스를 얻었다"는 사실이 곧 "옛 주인은 멈췄다"는 증명이 돼요.

이게 본편 [31]의 "watchdog 60초 < 락 만료 약 120초" 설계예요.

> 💡 또 다른 방법으로 **펜싱 토큰**(fencing token)도 있어요. 리스를 줄 때마다 **계속 커지는 번호**를 함께 주고, 스토리지는 "지금까지 본 가장 큰 번호보다 작은 번호의 요청은 거부"해요. 깨어난 옛 주인은 옛 번호를 들고 오니 거부당해요. 대신 스토리지가 이 검사를 지원해야 해요.

## 6. 합의: Paxos와 Raft 개요

지금까지의 재료(과반수, 순서, 리더, 만료)를 묶어 **"여러 노드가 같은 값(또는 같은 순서의 기록)에 합의"** 하는 알고리즘이 합의(consensus) 알고리즘이에요.

### Paxos

Leslie Lamport가 1989년경 만들고 1998년 논문 *The Part-Time Parliament*로 발표했어요. 단일 값 하나에 합의하는 기본 형태는 두 단계예요.

1. **준비**(prepare): 제안자가 **번호 n**을 정해 과반수에게 "n번 제안을 할게요, 더 작은 번호는 받지 마세요"를 보내요. 받은 쪽은 약속하면서, **이미 받아들인 값이 있으면 알려 줘요.**
2. **수락**(accept): 과반수의 약속을 받으면 값을 정해요. 누군가 이미 받아들인 값이 있었다면 **그 값(가장 큰 번호의 것)을 그대로** 써야 해요. 그 값을 과반수에게 보내 수락받으면 결정이에요.

2장의 "두 과반수는 겹친다"가 여기서 일해요. 한 번 과반수가 받아들인 값은, 다음 제안자가 모은 과반수 중 누군가가 반드시 알고 있어서 **뒤집히지 않아요.** 실제 시스템은 이걸 연속된 기록에 반복 적용하는 Multi-Paxos 형태로 써요. Ceph MON이 클러스터 맵을 갱신할 때 쓰는 게 Paxos 계열이에요([32]).

### Raft

Paxos는 정확하지만 이해하고 구현하기 어렵기로 유명해요. 2014년 Ongaro와 Ousterhout가 **이해하기 쉬운 합의**를 목표로 Raft를 발표했어요. etcd, Consul 등이 써요.

![Raft: 리더가 기록을 복제하고, 과반수가 받으면 확정한다](assets/B09-distributed-systems-basics/raft-commit.png)

- **리더 선출**: 노드는 팔로워(follower)로 시작해요. 리더의 하트비트가 일정 시간(무작위로 조금씩 다르게) 안 오면 **후보**(candidate)가 되어 **임기**(term) 번호를 올리고 투표를 요청해요. **과반수 표**를 얻으면 그 임기의 리더예요. 한 임기에 한 표만 줄 수 있어서 리더는 임기당 최대 하나예요.
- **기록 복제**: 클라이언트 요청은 리더에게 가요. 리더가 자기 **로그**(log) 끝에 붙이고 팔로워들에게 복제해요.
- **확정**(commit): 그 항목이 **과반수 노드의 로그에 기록되면** 확정이에요. 확정된 항목은 순서대로 상태 기계에 적용해요.
- **안전 장치**: 투표할 때 "내 로그보다 뒤처진 후보에겐 표를 안 준다"는 규칙이 있어서, 확정된 항목을 모르는 노드는 리더가 될 수 없어요.

Raft의 리더는 3장의 "순번 발급자"이고, 과반수 확정은 2장의 성질이고, 임기 번호는 5장의 펜싱 토큰과 같은 역할(옛 리더의 요청을 거부)을 해요. 이 글의 재료가 다 들어 있어요.

### 정리: 비슷한 것들의 기준

| 개념 | 풀려는 문제 | 기준 |
|---|---|---|
| 장애 감지 (하트비트·타임아웃) | 누가 살아 있나 | 추측일 뿐, 오탐과 늦은 감지의 줄다리기 |
| 과반수 | 누가 결정할 자격이 있나 | 두 과반수는 겹친다 |
| 전체 순서 방송 / 가상 동기 | 모두가 같은 순서로 듣기 | 리더나 토큰으로 번호 매기기 |
| 리스 | 죽은 주인의 권한 회수 | 시간이 지나면 저절로 풀림 |
| 펜싱 | 옛 주인이 확실히 멈춤 | 전원 차단, 자원 차단, 자기 리셋(시간 차이), 토큰 |
| 합의 (Paxos/Raft) | 같은 값·같은 기록에 합의 | 위의 재료를 모두 조합 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 쓰이는 곳 |
|---|---|
| 장애 감지의 한계, 타임아웃의 줄다리기 | [28] "죽음과 단절은 똑같이 보인다", token timeout |
| 과반수, expected votes, 홀수 노드 | [28] quorum 공식과 표, 2노드 문제와 QDevice |
| 전체 순서 방송, 가상 동기 | [28] Totem·CPG, [29] 원리 2 "방송하고 같은 순서로 적용" |
| 전체 순서 위의 상호 배제 | [29] `/etc/pve/priv/lock/`의 mkdir 잠금 |
| 리스 | [29] 잠금 디렉터리의 약 120초 만료와 갱신, [31] manager·agent 락 |
| quorum 없는 쪽은 쓰기 금지 | [29] 원리 3 읽기 전용, [31] quorum을 잃으면 락 갱신 불가 |
| 자기 펜싱 (watchdog, T₁ < T₂) | [31] watchdog-mux, 60초 리셋 < 약 120초 락 만료 |
| 전원 펜싱 (STONITH) | [31] 외부 펜싱과의 비교 |
| Paxos, 과반수 MON | [32] MON이 Paxos로 클러스터 맵을 갱신, 홀수 개 MON |

## 직접 확인해 보기

클러스터가 있는 Proxmox 노드라면 이 글의 개념을 눈으로 볼 수 있어요. 단일 노드에서도 일부는 보여요.

```bash
# 1) 과반수 계산과 현재 표
pvecm status
#   → "Expected votes", "Total votes", "Quorum" 줄과 "Quorate: Yes/No"가 보여요.
#     Quorum 값이 floor(Expected/2)+1 인지 계산해 보세요.

# 2) 장애 감지 타임아웃 (Corosync의 token 관련 설정이 있으면)
corosync-cmapctl | grep -E 'totem\.(token|consensus)'
#   → runtime.config.totem.token 같은 키에 실제로 쓰이는 값(ms)이 보여요.

# 3) 리스처럼 동작하는 pmxcfs 잠금 디렉터리
ls -la --time-style=full-iso /etc/pve/priv/lock/ 2>/dev/null
#   → HA를 쓰면 ha_manager_lock, ha_agent_<노드>_lock 같은 디렉터리가 보이고,
#     시각이 주기적으로 갱신돼요(몇 초 간격으로 다시 실행해 비교해 보세요).

# 4) 자기 펜싱 장치 (HA를 쓰는 노드)
systemctl status watchdog-mux --no-pager
ls -l /dev/watchdog*
#   → watchdog-mux가 active이고 /dev/watchdog이 존재해요.

# 5) Ceph가 있다면 MON의 과반수 상태
ceph quorum_status -f json-pretty | grep -E 'quorum_names|quorum_leader_name' -A3
#   → 과반수에 든 MON 목록과 현재 리더 MON이 보여요.
```

**실험 추천 (테스트 클러스터에서만)**: 3노드 클러스터에서 한 노드의 클러스터 네트워크만 끊고 `pvecm status`를 양쪽에서 비교해 보세요. 2노드 쪽은 `Quorate: Yes`, 1노드 쪽은 `No`이고, 1노드 쪽에서 `touch /etc/pve/x`가 실패해요. 과반수 규칙이 그대로 보여요.

## 정리

- 비동기 네트워크에서는 **느림과 죽음을 구분할 수 없어요.** 하트비트와 타임아웃은 판정이 아니라 추측이고, 오탐과 늦은 감지를 맞바꿔요.
- **과반수**를 가진 쪽만 결정하면, 두 과반수가 반드시 겹치니 갈라져도 결정하는 쪽은 최대 하나예요. 기준은 항상 **전체** 표예요.
- **전체 순서 방송**은 모든 노드가 같은 순서로 듣게 해서 복제와 상호 배제를 가능하게 해요. **가상 동기**는 멤버십 변경까지 일관되게 묶어요.
- **리스**는 락에 유효기간을 붙여 죽은 주인의 권한이 저절로 풀리게 해요. 멈췄다 깨어나는 옛 주인 문제는 **펜싱**(전원·자원 차단, watchdog 자기 리셋, 펜싱 토큰)으로 막아요.
- **Paxos와 Raft**는 이 재료들을 조합해 같은 순서의 기록에 합의해요. Raft는 리더·임기·과반수 확정으로 이해하기 쉽게 정리한 버전이에요.

## 더 읽을거리

- M. J. Fischer, N. A. Lynch, M. S. Paterson, *Impossibility of Distributed Consensus with One Faulty Process*, JACM 1985
- C. Gray, D. Cheriton, *Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency*, SOSP 1989
- L. Lamport, *The Part-Time Parliament*, ACM TOCS 1998 / *Paxos Made Simple*, 2001
- D. Ongaro, J. Ousterhout, *In Search of an Understandable Consensus Algorithm (Raft)*, USENIX ATC 2014
- K. Birman, *The Process Group Approach to Reliable Distributed Computing* (가상 동기, Isis)
- Y. Amir 외, *The Totem Single-Ring Ordering and Membership Protocol*, ACM TOCS 1995
- M. Kleppmann, *Designing Data-Intensive Applications*, 8~9장 (리스, 펜싱 토큰, 합의)

## 관련 글

- [28] 과반수가 아니면 아무것도 못 한다: Corosync와 quorum
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
- [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [B07] RAID와 이레이저 코딩
- [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [B15] 시간과 타이머 기초: TSC, clocksource, NTP


---

# 054. 과반수가 아니면 아무것도 못 한다: Corosync와 quorum

> 분류: 가상화 · 본편 28 · 원문(티스토리): https://nyam-dh.tistory.com/99

> **한 줄 요약**: 클러스터 노드들은 서로의 생사를 **네트워크로만** 알 수 있어서, "상대가 죽었나, 선이 끊겼나"를 구분할 수 없어요. 그래서 Proxmox는 **과반수(quorum)를 가진 쪽만 결정을 내리게** 해요. 과반수는 동시에 두 그룹이 가질 수 없으니, 갈라져도 두 쪽이 서로 다른 결정을 내리는 **split-brain**이 원천적으로 막혀요. Corosync는 이 투표를 하기 위한 **멤버십과 순서 보장 메시지**를 제공하는 층이에요.

## 이 글에서 답할 질문

- 노드가 죽은 것과 네트워크가 끊긴 것은 왜 구분할 수 없을까요?
- 왜 "살아 있는 노드 수의 과반수"가 아니라 "전체 노드 수의 과반수"일까요?
- 2노드 클러스터는 왜 문제이고, QDevice는 어떻게 세 번째 표를 만들까요?
- Corosync 네트워크는 왜 대역폭이 아니라 **지연(latency)** 에 민감할까요?

## 💡 비유로 먼저 잡기

**5명의 이사가 있는 회사**를 떠올려 보세요. 이사회 규칙은 "**재적 이사의 과반수(3명)가 모여야** 의결할 수 있다"예요.

- 어느 날 폭설로 이사들이 두 건물에 갇혔어요. A동에 3명, B동에 2명이고 전화도 끊겼어요.
- A동 3명은 과반수라서 회의를 열고 결정을 내려요.
- B동 2명은 "A동 사람들이 다 무사한지, 회의를 하고 있는지" 알 길이 없어요. 하지만 **2명은 과반수가 아니니 아무것도 결정하지 않아요.**
- 덕분에 회사가 같은 건물을 두 사람에게 동시에 파는 일은 일어나지 않아요.

핵심은 B동이 **A동 상황을 몰라도 안전하다**는 점이에요. 규칙만 지키면 되니까요. 비유가 깨지는 지점도 있어요. 실제 클러스터에서 "회의에 못 낀 쪽"은 그냥 기다리는 게 아니라, HA를 쓰면 **스스로 재부팅(펜싱)** 해서 확실히 물러나요. 이건 [31] HA Manager에서 다뤄요.

## 문제: 네트워크 너머의 생사는 알 수 없다

### 죽음과 단절은 똑같이 보인다

노드 A가 노드 B에게 "살아 있니?"를 보냈는데 답이 없어요. 가능한 원인은 이래요.

1. B가 죽었다 (전원, 커널 패닉)
2. B는 살아 있는데 A–B 사이 네트워크가 끊겼다
3. B가 너무 바빠서(스왑, I/O 대기) 제때 답을 못 했다
4. 답은 했는데 오는 길에 사라졌다

A가 볼 수 있는 건 **"정해진 시간 안에 답이 안 왔다"** 하나뿐이에요. 네 경우가 A 입장에서는 똑같아요. 분산 시스템 이론에서 비동기 네트워크로는 실패를 완벽하게 감지할 수 없다고 하는 게 바로 이거예요([B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft 참고). 그래서 클러스터는 "**확실히 알 수 없다는 전제 아래서도 안전한 규칙**"이 필요해요.

### split-brain: 둘 다 자기가 주인이라고 믿을 때

2번 경우를 생각해 볼게요. 노드 A, B가 공유 스토리지(Ceph, iSCSI 등)에 있는 VM 100을 함께 관리해요. VM 100은 B에서 돌고 있어요.

```
A의 생각: "B가 죽었다. VM 100을 내가 살려야지."  → A에서 VM 100 시작
B의 생각: "A가 죽었다. 난 계속 VM 100을 돌리면 돼." → B에서도 VM 100 계속 실행
```

이제 **같은 디스크에 두 VM이 동시에 써요.** 서로의 쓰기를 모르는 두 파일시스템이 같은 블록을 덮어쓰니, 디스크는 금방 복구할 수 없게 망가져요. 설정도 마찬가지예요. A에서 VM 100의 메모리를 바꾸고, B에서 같은 VM의 디스크를 지우면, 다시 연결됐을 때 **어느 쪽이 맞는지** 정할 수 없어요.

이처럼 갈라진 두 그룹이 각자 "내가 클러스터"라고 믿고 결정을 내리는 상황을 **split-brain**이라고 해요. 클러스터가 막아야 하는 최악의 사고예요.

## 원리 1: quorum, 과반수만 결정한다

### 왜 과반수인가

해법은 단순해요. **전체 표의 과반수를 가진 그룹만 결정을 내릴 수 있다.** 이걸 **quorum(정족수)** 이라고 해요.

과반수의 핵심 성질은 **두 그룹이 동시에 과반수를 가질 수 없다**는 거예요. 5표 중 3표를 가진 그룹이 있으면, 나머지는 많아야 2표예요. 그래서 네트워크가 어떻게 갈라지든 **결정을 내리는 그룹은 최대 하나**예요. 갈라진 쪽들이 서로 연락할 필요 없이, 각자 자기가 가진 표만 세면 돼요.

```
quorum = floor(expected_votes / 2) + 1
```

| 전체 노드(표) | quorum | 버틸 수 있는 고장 노드 수 |
|---|---|---|
| 2 | 2 | **0** |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |
| 7 | 4 | 3 |

표를 보면 **짝수는 손해**예요. 4노드는 3노드와 똑같이 1대 고장만 버텨요. 노드를 하나 더 샀는데 내결함성은 그대로예요. 게다가 4노드는 2:2로 갈라지면 **양쪽 다 quorum이 없어서** 클러스터 전체가 멈춰요. 홀수 노드를 권하는 이유예요.

![네트워크 분할과 quorum: 과반수를 가진 쪽만 결정한다](assets/28-corosync-quorum/partition-quorum.png)

### 왜 "살아 있는 노드의 과반수"가 아닌가

"지금 보이는 노드 중 과반수"로 정하면 안 될까요? 안 돼요. 5노드가 3:2로 갈라졌을 때, 2노드 쪽은 **자기 눈에 보이는 노드가 2개**예요. "보이는 노드 2개 중 2개가 있으니 과반수"라고 판단하면 양쪽 다 quorum을 가져요. split-brain이에요.

그래서 기준은 항상 **"원래 있어야 할 표의 수(expected votes)"** 예요. 노드가 정말 영구히 빠졌다면, 관리자가 클러스터에서 그 노드를 **명시적으로 제거**해서 expected votes를 줄여야 해요. 클러스터가 스스로 "저 노드는 영원히 죽었다"고 판단하게 두지 않는 게 안전의 핵심이에요.

### quorum을 잃으면 무엇이 멈추나

Proxmox에서 quorum을 잃은 노드는 **"공유 상태를 바꾸는 일"** 을 못 해요.

| 동작 | quorum 없을 때 |
|---|---|
| 이미 돌고 있는 VM | **계속 돌아요.** QEMU 프로세스는 quorum과 상관없어요 |
| `/etc/pve` 쓰기 (VM 설정 변경, VM 생성) | 막혀요. 읽기 전용이 돼요 ([29] pmxcfs) |
| VM 시작, 마이그레이션 | 막혀요 (설정 잠금과 상태 기록이 필요하니까요) |
| HA로 관리되는 VM | 노드가 펜싱될 수 있어요 ([31] HA Manager) |

"quorum이 없으면 VM이 다 꺼진다"는 오해가 많은데, HA를 쓰지 않으면 **돌던 VM은 그대로 돌아요.** 막히는 건 새로운 결정이에요.

## 원리 2: Corosync, 투표를 위한 통신 층

과반수를 세려면 먼저 **"지금 누가 우리 편인가(멤버십)"** 에 모든 노드가 합의해야 해요. A는 "우리는 A, B, C"라고 보는데 C는 "우리는 B, C"라고 보면 표 계산이 어긋나요. 이 합의를 제공하는 게 **Corosync Cluster Engine**이에요.

![Corosync 스택: knet 링크 위의 Totem, 그 위의 CPG와 votequorum](assets/28-corosync-quorum/corosync-stack.png)

### 층 구조

| 층 | 역할 |
|---|---|
| **kronosnet (knet)** | 실제 패킷 전송. 노드 쌍마다 UDP 유니캐스트, 여러 링크(link0, link1 …) 관리, 링크 장애 감지와 전환, 암호화 |
| **Totem 프로토콜** | 멤버십 결정과 **전체 순서(total order)** 가 보장된 메시지 전달 |
| **CPG** (Closed Process Group) | 프로세스 그룹 API. "이 그룹에 보낸 메시지는 모든 멤버가 같은 순서로 받는다" |
| **votequorum** | 멤버십을 보고 표를 세서 quorum 여부를 판단 |
| **사용자** | pmxcfs(`/etc/pve`)는 CPG로 설정 변경을 복제하고, votequorum으로 quorum을 확인해요. HA Manager는 pmxcfs 위에서 동작해요 |

### Totem: 토큰이 도는 고리

Totem 단일 링 순서 프로토콜(Totem single-ring ordering protocol)은 1990년대 학계에서 나온 프로토콜이에요. 핵심 아이디어는 **토큰(token)** 이에요.

1. 노드들이 논리적인 **고리(ring)** 를 이뤄요. 토큰이라는 특별한 메시지가 고리를 따라 돌아요.
2. **토큰을 가진 노드만** 새 메시지를 보낼 수 있어요. 보낼 때 토큰에 적힌 **다음 순번(sequence number)** 을 메시지에 붙이고, 토큰의 순번을 올려서 다음 노드에 넘겨요.
3. 모든 메시지가 하나의 순번 체계를 공유하니, 모든 노드는 **같은 순서로** 메시지를 처리해요. 이게 **전체 순서 보장**이에요.
4. 토큰에는 "아직 못 받은 메시지 번호"도 실려서, 빠진 메시지를 다시 보내 달라고 할 수 있어요.

이 전체 순서가 pmxcfs에 결정적이에요. 노드 A가 "VM 100 메모리를 4GB로", 노드 B가 동시에 "8GB로"를 보내도, **모든 노드가 같은 순서로 적용**하니 결과가 같아요. 순서가 노드마다 다르면 A는 8GB, B는 4GB로 끝날 수 있어요.

### 멤버십 변경: 토큰이 사라지면

토큰이 정해진 시간(**token timeout**) 안에 돌아오지 않으면, 노드들은 "누군가 빠졌다"고 판단하고 **새 멤버십을 협상**해요. 서로 연락되는 노드끼리 새 고리를 만들고, 이전 고리에서 받다 만 메시지를 정리한 뒤, "새 구성은 이 노드들"이라고 모두에게 알려요. 이때 CPG 사용자(pmxcfs)는 **구성 변경 알림**을 받고, votequorum은 표를 다시 세요.

새 멤버십 안에서 모든 노드가 **같은 메시지 집합을 같은 순서로** 받았다는 걸 보장하는 성질을 **가상 동기(virtual synchrony)** 라고 해요. 덕분에 "A는 이 변경을 받았는데 B는 못 받은 채로 갈라졌다" 같은 애매한 상태가 생기지 않아요.

### token timeout의 대가: 빠른 감지 vs 오탐

token timeout은 **고장 감지 속도**와 **오탐(false positive)** 사이의 줄다리기예요.

- 짧으면: 노드가 죽은 걸 빨리 알아채요. 하지만 네트워크가 잠깐 출렁이거나 노드가 잠깐 바쁘면 **멀쩡한 노드를 쫓아내요.**
- 길면: 오탐은 줄지만, 진짜 고장을 늦게 알아채요. 그 동안 클러스터는 멈춰서 기다려요.

Proxmox 문서에 따르면 token 값은 노드 수에 따라 늘어나요.

```
token     = 3000 ms + (노드 수 − 2) × token_coefficient
consensus = 1.2 × token
```

두 값은 기다리는 대상이 달라요.

- **token**: 토큰이 돌아오기를 기다리는 시간이에요. 이 시간이 지나면 "누군가 빠졌다"고 판단해요.
- **consensus**: 그다음 새 멤버십 협상에서, 살아 있는 노드들이 **"새 구성원은 누구누구"에 합의하기를 기다리는 시간**이에요. 이 안에 합의가 안 되면 협상을 처음부터 다시 시작해요. 그래서 token보다 조금 길게(1.2배) 잡아요.

token과 consensus의 합이 **노드가 빠진 뒤 새 멤버십을 세우는 데 필요한 최소 시간**이에요. token_coefficient의 기본값은 650ms인데, 노드가 많으면 이 합이 수십 초가 될 수 있어요. 그래서 문서에는 Proxmox VE 9.2부터 새 클러스터는 125ms로 명시해서 만든다는 설명과, 합이 30~45초를 넘으면 값을 낮추라는 권고가 있어요.

### 왜 지연에 민감하고 대역폭은 안 중요한가

Corosync가 보내는 데이터는 많지 않아요. 토큰과 설정 변경 메시지 정도예요. 문서도 "일정하게 낮은 지연이 필요하지만 대역폭은 많이 필요 없다"고 하고, 대부분의 경우 전용 1Gbit NIC면 충분하다고 해요. 대신 **노드 사이 지연이 5ms 미만**이어야 한다고 해요.

토큰이 고리를 한 바퀴 도는 시간은 **노드 수 × 구간 지연**이에요. 그리고 토큰이 늦게 오는 걸 "고장"으로 판단하니, **지연의 흔들림(jitter)** 이 곧 오탐이에요. 이게 Corosync를 스토리지나 마이그레이션 트래픽과 같은 네트워크에 두면 안 되는 이유예요.

```
평소: 토큰 왕복 수 ms → 정상
백업/마이그레이션이 링크를 꽉 채움 → 스위치 큐가 차서 패킷 지연·유실
→ 토큰 지연 → 멤버십 재협상 → (HA 사용 시) 노드 펜싱 → VM들이 다른 노드에서 재시작
```

대역폭을 많이 쓰는 작업이 **엉뚱하게 노드 재부팅으로** 이어질 수 있어요. 그래서 Proxmox는 클러스터 네트워크를 고대역폭 용도와 분리하라고 강하게 권해요.

### knet 링크 이중화

Proxmox VE 6.0부터 Corosync 3과 **kronosnet(knet)** 전송을 써요. knet은 최대 **8개 링크**를 지원해요. 링크마다 다른 물리 네트워크를 쓰면, 한 스위치가 죽어도 클러스터 통신이 이어져요.

기본 동작에서는 **모든 링크가 살아 있어도 우선순위가 가장 높은 링크 하나로만** Corosync 트래픽이 흘러요. 그 링크가 죽으면 다음 링크로 넘어가요. knet이 노드 쌍마다 링크 상태를 계속 확인하니까 전환이 자동이에요. 이 "한 번에 하나만 쓰고 나머지는 대기" 동작이 뒤의 설정 파일에 보이는 `link_mode: passive`예요. (반대로 여러 링크에 트래픽을 나눠 싣는 방식도 knet에 있지만, Proxmox 기본값은 passive예요.)

> 💡 문서는 bond 하나 위에 링크 하나만 두는 구성이 특정 고장 상황에서 문제가 될 수 있다고 경고해요. bond는 링크 하나가 "반쯤" 죽는 상황(패킷 일부 유실)을 잘 못 잡는 경우가 있거든요. 가능하면 **물리적으로 분리된 두 개의 knet 링크**를 두는 게 정석이에요.

## 원리 3: 2노드 클러스터의 딜레마

2노드에서는 quorum이 2예요. **한 대만 죽어도 남은 한 대는 quorum이 없어요.** 클러스터가 고장 노드 1대도 못 버티는 거예요. 노드 2대로 HA를 하려던 의도와 정반대예요.

그렇다고 quorum을 1로 낮추면, 둘 사이 선이 끊겼을 때 **양쪽 다 quorum을 가져요.** 정확히 split-brain이에요. 둘 중 하나는 포기해야 해요. 이게 2노드의 근본 문제예요. **두 표로는 "누가 다수인가"를 정할 수 없어요.** 1:1은 무승부니까요.

### votequorum의 우회책: two_node

votequorum에는 `two_node`라는 옵션이 있어요. 켜면 2노드에서 한 대만으로도 quorum을 가져요. 대신 `wait_for_all`이 함께 켜져서, **처음 부팅할 때는 두 노드가 모두 보여야** quorum을 줘요. 둘이 따로 켜져서 각자 quorum을 갖는 걸 막으려는 거예요.

하지만 운영 중에 선만 끊기면 여전히 양쪽 다 quorum을 가질 수 있어요. 그래서 이 방식은 **확실한 펜싱(상대 노드의 전원을 끊는 장치)** 이 있을 때만 안전해요. 먼저 상대를 끈 쪽이 이기는 구조죠. Proxmox는 이 대신 아래의 QDevice를 권해요.

### QDevice: 세 번째 표를 외부에서 빌린다

**QDevice**는 클러스터 밖의 작은 서버(라즈베리 파이, 다른 곳의 VM도 가능)가 **표만 하나 더** 주는 장치예요. 노드처럼 VM을 돌리거나 Corosync 고리에 들어가지 않아요.

![2노드 클러스터와 QDevice: 외부 중재자가 한 쪽에만 표를 준다](assets/28-corosync-quorum/qdevice.png)

| 구성 요소 | 위치 | 역할 |
|---|---|---|
| `corosync-qnetd` | 외부 서버 | 중재자. 각 노드의 연결 상태를 보고 **어느 파티션에 표를 줄지** 결정 |
| `corosync-qdevice` | 각 클러스터 노드 | qnetd에 TCP로 연결해서 자기 파티션 정보를 알리고, 받은 표를 votequorum에 반영 |

동작을 따라가 볼게요. 노드 A, B와 qnetd Q가 있어요. 전체 표는 3, quorum은 2예요.

1. **정상**: A, B, Q 모두 연결. 3표.
2. **A–B 사이만 끊김**: 둘 다 Q에는 연결돼 있어요. Q는 **한쪽에만** 표를 줘요. 기본 규칙은 노드 ID가 가장 낮은 쪽이 있는 파티션이에요(`tie_breaker`로 조정 가능). A가 2표로 quorum, B는 1표로 quorum 없음.
3. **B가 죽음**: A와 Q만 남아요. A가 2표로 quorum.
4. **Q가 죽음**: A와 B가 서로 보이니 2표로 quorum. QDevice가 죽어도 클러스터는 멀쩡해요.

핵심은 Q가 **"제3의 관찰자"** 라는 점이에요. 두 노드가 서로를 볼 수 없을 때, 둘 다 볼 수 있는 Q가 한쪽 손을 들어 줘요. 1:1 무승부를 깨는 캐스팅 보트예요.

### 왜 홀수 노드에는 QDevice를 권하지 않나

Proxmox 문서는 **짝수 노드에서 QDevice를 지원하고 2노드에서는 권장**하지만, **홀수 노드에서는 현재 권하지 않는다**고 해요. 홀수 클러스터는 이미 무승부가 없으니 QDevice가 풀어 줄 문제가 없어요. 오히려 홀수 구성에서 QDevice에 표를 여러 개 몰아 주는 방식으로 쓰면, 문서 표현대로 "QNet 데몬 자체가 고장 나면 다른 노드는 하나도 고장 나면 안 되는", **거의 단일 장애점**이 돼요.

## 대가 정리

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| 과반수 quorum | split-brain 원천 차단 | 과반수를 잃으면 살아 있는 노드도 결정을 못 함 |
| 짝수 노드 | (없음) | 홀수와 내결함성이 같고, 반반 분할 시 전체 정지 |
| 짧은 token timeout | 빠른 고장 감지 | 지연 흔들림에 의한 오탐, 불필요한 펜싱 |
| 전용 Corosync 네트워크 | 낮고 일정한 지연 | NIC/스위치 추가 비용 |
| QDevice (2노드) | 1대 고장을 버팀, split-brain 방지 | 외부 서버 하나를 관리해야 함 |

## Proxmox에서는

### 설정 파일

클러스터 설정은 `/etc/pve/corosync.conf`에 있어요. pmxcfs가 이 파일을 각 노드의 `/etc/corosync/corosync.conf`로 복사해서 Corosync가 읽게 해요. 구조는 이런 형태예요.

```
totem {
  cluster_name: mycluster
  config_version: 3
  interface {
    linknumber: 0
  }
  ip_version: ipv4-6
  link_mode: passive
  secauth: on
  version: 2
}

nodelist {
  node {
    name: pve1
    nodeid: 1
    quorum_votes: 1
    ring0_addr: 10.10.10.1
  }
  ...
}

quorum {
  provider: corosync_votequorum
}
```

| 키 | 의미 |
|---|---|
| `config_version` | 설정 버전. **고칠 때마다 올려야** 해요 |
| `quorum_votes` | 노드의 표 수. 기본 1 |
| `ring0_addr`, `ring1_addr` | link0, link1에서 이 노드의 주소 |
| `provider: corosync_votequorum` | quorum 계산을 votequorum에 맡김 |

이 파일을 고칠 때는 **직접 고치지 말고** 복사본(`/etc/pve/corosync.conf.new`)을 고친 뒤 옮기라고 문서가 안내해요. `/etc/pve`의 파일은 저장하는 순간 모든 노드로 복제되니까, 편집기가 중간 상태를 저장하면 그 반쯤 고친 설정이 클러스터 전체에 퍼질 수 있어요. 그리고 `config_version`을 올리지 않으면 문제가 생길 수 있다고 경고해요.

### 자주 쓰는 명령

| 명령 | 용도 |
|---|---|
| `pvecm create <이름>` | 첫 노드에서 클러스터 생성 |
| `pvecm add <기존 노드 IP>` | 새 노드를 클러스터에 합류. 이때 새 노드의 `/etc/pve`는 **클러스터 것으로 덮어써져요** |
| `pvecm status` | 멤버십과 quorum 상태 |
| `pvecm qdevice setup <QDEVICE-IP>` | QDevice 설정 (외부 서버에 `corosync-qnetd`, 노드에 `corosync-qdevice` 설치 필요) |
| `pvecm expected 1` | expected votes를 1로 낮춰서 **강제로** quorum을 얻음. 위험성을 이해할 때만 |

`pvecm expected 1`은 2노드 클러스터에서 한 대가 완전히 죽었고, **그 노드가 다시 살아나지 않는다고 확신할 때** 남은 노드에서 설정을 고치려고 써요. 죽은 줄 알았던 노드가 사실은 살아 있었다면, 직접 split-brain을 만드는 셈이에요.

## 직접 확인해 보기

```bash
# 1) quorum 상태 보기
pvecm status
```

이런 형태로 나와요. 봐야 할 필드예요.

- `Quorum provider: corosync_votequorum` : 표 계산 주체
- `Quorate: Yes` : 지금 이 노드가 속한 파티션이 quorum을 가졌는지
- `Expected votes` : 원래 있어야 할 표 수 (노드를 제거하지 않는 한 줄지 않아요)
- `Total votes` : 지금 보이는 표의 합
- `Quorum` : 필요한 표 수. `floor(Expected/2)+1`과 맞는지 계산해 보세요
- `Flags` : `Quorate`, QDevice가 있으면 `Qdevice` 등이 붙어요
- 아래 `Membership information` : 지금 멤버로 인정된 노드 목록과 각자의 표

```bash
# 2) knet 링크 상태 보기
corosync-cfgtool -s
#   → 링크 번호별로, 상대 노드마다 연결 상태가 나와요.
#     링크가 둘 이상이면 한쪽 케이블을 뽑았을 때 그 링크만 끊기고 클러스터는 유지되는지 확인할 수 있어요.

# 3) votequorum의 시각으로 보기
corosync-quorumtool -s
#   → pvecm status와 비슷한 정보를 Corosync 도구로 직접 봐요.

# 4) 멤버십 변경 기록 보기
journalctl -u corosync --since "1 hour ago"
#   → 노드가 빠지거나 들어올 때 새 멤버십(members) 줄과 quorum 상태 변화가 기록돼요.
#     이유 없이 이런 줄이 반복되면 네트워크 지연이나 유실을 의심하세요.
```

**실험 추천 (테스트 클러스터에서만): quorum 잃기.** 3노드 테스트 클러스터에서 한 노드의 Corosync 링크를 끊어 보세요(방화벽으로 UDP 5405–5412를 막거나 케이블을 뽑기). 고립된 노드에서 `pvecm status`가 `Quorate: No`로 바뀌고, 그 노드에서 `touch /etc/pve/test`가 실패하는 걸 볼 수 있어요. 나머지 두 노드는 여전히 quorum을 갖고 정상 동작해요. 돌고 있던 VM이 고립된 노드에서도 계속 도는지도 확인해 보세요(HA를 쓰지 않을 때).

## 정리

- 노드는 네트워크로만 서로를 알 수 있어서 **죽음과 단절을 구분할 수 없어요.** 그래서 "확실히 몰라도 안전한 규칙"이 필요해요.
- 그 규칙이 **전체 표의 과반수(quorum)** 예요. 과반수는 두 그룹이 동시에 가질 수 없어서 split-brain이 원천 차단돼요. 기준은 "보이는 노드"가 아니라 **expected votes**예요.
- **Corosync**는 Totem 토큰 고리로 멤버십 합의와 **전체 순서 메시지**를 제공하고, votequorum이 그 위에서 표를 세요. pmxcfs가 이 순서 보장 위에서 설정을 복제해요.
- token timeout은 감지 속도와 오탐의 교환이고, Corosync는 **대역폭이 아니라 지연과 흔들림에 민감**해서 전용 네트워크가 필요해요.
- 2노드는 1:1 무승부를 깰 수 없어요. **QDevice**가 외부에서 캐스팅 보트를 하나 줘서 해결해요. 홀수 노드에는 권하지 않아요.

## 더 읽을거리

- Proxmox VE 관리자 가이드, *Cluster Manager* 장: https://pve.proxmox.com/pve-docs/chapter-pvecm.html
- Y. Amir, L. E. Moser, P. M. Melliar-Smith, D. A. Agarwal, P. Ciarfella, *The Totem Single-Ring Ordering and Membership Protocol*, ACM Transactions on Computer Systems, 1995
- `votequorum(5)`, `corosync-qdevice(8)`, `corosync.conf(5)` 매뉴얼 페이지

## 관련 글

- 선수 지식: [B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft / [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지


---

# 055. /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체

> 분류: 가상화 · 본편 29 · 원문(티스토리): https://nyam-dh.tistory.com/100

> **한 줄 요약**: `/etc/pve`는 디스크 위의 디렉터리가 아니라 **pmxcfs라는 프로세스가 FUSE로 보여 주는 가상 파일시스템**이에요. 내용은 각 노드의 **메모리와 SQLite 데이터베이스**에 있고, 파일을 하나 쓰면 그 변경이 **Corosync의 순서 보장 메시지**로 모든 노드에 같은 순서로 적용돼요. quorum이 없으면 쓰기를 막아서, 갈라진 클러스터가 서로 다른 설정을 만드는 일을 원천 차단해요.

## 이 글에서 답할 질문

- `/etc/pve`에 파일을 저장하면 어떻게 다른 노드에 "즉시" 나타날까요?
- 왜 `/etc/pve`에서는 `chmod`가 안 되고, 심볼릭 링크를 만들 수 없을까요?
- quorum을 잃으면 왜 `/etc/pve`가 읽기 전용이 될까요? 읽기는 왜 계속 될까요?
- VM 설정 파일을 다른 노드 디렉터리로 `mv`하는 것만으로 왜 VM의 소속이 바뀔까요?

## 💡 비유로 먼저 잡기

**여러 지점이 함께 쓰는 공용 장부**를 떠올려 보세요.

- 지점마다 장부 사본을 한 권씩 갖고 있어요. 누구든 자기 사본을 **바로 읽을** 수 있어요.
- 장부를 고치고 싶으면 자기 사본에 직접 적지 않아요. **본사 방송**으로 "3쪽 5줄을 이렇게 고침"이라고 알려요. 방송은 모든 지점이 **같은 순서로** 들어요. 그리고 모든 지점이 들은 순서대로 자기 사본을 고쳐요. 고친 사람도 방송을 듣고 나서야 자기 사본을 고쳐요.
- 지점의 과반수와 연락이 끊기면 **장부를 고치지 못해요.** 읽기만 돼요.
- 연락이 다시 되면, 그동안 누가 무엇을 고쳤는지 맞춰 보고 **가장 최신 장부**에 모두 맞춰요.

비유가 깨지는 지점도 있어요. 실제로는 "본사"가 따로 없어요. 방송의 순서는 [28] Corosync와 quorum에서 본 Totem 토큰 고리가 정해 줘요.

## 문제: 클러스터 설정은 어디에 둘까

클러스터에는 **모든 노드가 똑같이 알아야 하는 정보**가 있어요.

- 스토리지 정의 (`storage.cfg`): 어느 노드에서든 같은 스토리지 ID가 같은 뜻이어야 해요.
- 사용자와 권한 (`user.cfg`): 어느 노드의 웹 UI로 로그인하든 같은 권한이어야 해요.
- VM 설정 (`qemu-server/100.conf`): 노드 A가 죽으면 노드 B가 VM 100의 설정을 읽어서 대신 켤 수 있어야 해요 ([31] HA Manager).
- 백업 작업, 방화벽 규칙, HA 리소스, 인증서 …

이걸 어떻게 공유할까요? 흔한 후보들을 따져 볼게요.

| 방법 | 문제 |
|---|---|
| NFS 같은 공유 파일시스템 | NFS 서버가 **단일 장애점**. 서버가 죽으면 클러스터 전체가 설정을 못 읽음 |
| 각자 파일을 두고 rsync/scp로 복사 | **동시 수정 충돌**. A와 B가 같은 파일을 동시에 고치면 누가 이기나? 복사 도중 끊기면? |
| 별도 분산 DB (etcd 등) | 쓸 만하지만, 모든 관리 도구를 DB API에 맞춰 다시 써야 함. 별도 클러스터를 하나 더 운영해야 함 |

Proxmox가 원한 건 이런 조건이었어요.

1. **단일 장애점이 없을 것**: 모든 노드가 전체 사본을 가짐
2. **모든 노드가 같은 순서로 변경을 적용할 것**: 동시 수정에도 결과가 같음
3. **갈라지면 소수 쪽은 쓰지 못할 것**: split-brain 방지
4. **그냥 파일처럼 보일 것**: `cat`, `vi`, Perl의 파일 함수 등 기존 도구가 그대로 동작

1~3은 [28] Corosync와 quorum이 이미 제공해요. 4를 위해 **FUSE**를 써요. 이 조합이 pmxcfs(Proxmox Cluster File System)예요.

## 원리 1: 겉은 파일시스템, 속은 데이터베이스

### FUSE: 파일시스템 호출을 사용자 공간 프로세스로

**FUSE(Filesystem in Userspace)** 는 커널이 파일시스템 요청을 **사용자 공간 프로세스에게 넘겨주는** 장치예요.

```
cat /etc/pve/storage.cfg
  → open()/read() 시스템 콜
  → 커널 VFS: "/etc/pve는 FUSE 마운트네"
  → /dev/fuse를 통해 pmxcfs 프로세스에 "storage.cfg 읽어 줘" 요청
  → pmxcfs가 자기 메모리에서 내용을 찾아 돌려줌
  → cat이 출력
```

`cat` 입장에서는 평범한 파일이에요. 하지만 실제 데이터는 디스크의 `/etc/pve` 디렉터리에 있지 않아요. `/etc/pve`는 **pmxcfs가 살아 있을 때만** 내용이 보여요. pve-cluster 서비스(pmxcfs)를 멈추면 `/etc/pve`는 빈 디렉터리예요.

### 내용은 메모리와 SQLite에

pmxcfs는 전체 파일 트리를 **메모리에** 들고 있어요. 그래서 읽기가 빨라요. 디스크를 건드리지 않고 메모리에서 바로 돌려주니까요. 영속성을 위해 같은 내용을 **SQLite 데이터베이스** `/var/lib/pve-cluster/config.db`에도 써요. 노드가 재부팅되면 이 DB를 읽어서 메모리 트리를 다시 만들어요.

모든 데이터를 메모리에 올리니까 크기 제한이 있어요. 공식 문서 기준 **현재 128 MiB**이고, 수천 대의 VM 설정을 담기에 충분하다고 해요. 그래서 pmxcfs는 **작은 설정 파일 전용**이에요. ISO나 디스크 이미지, 백업 같은 큰 파일을 두는 곳이 아니에요.

> 💡 왜 DB일까요? 파일 수백 개를 각각 디스크에 쓰면, 쓰다가 전원이 나갔을 때 일부만 반영된 상태가 남을 수 있어요. SQLite는 트랜잭션으로 **변경을 통째로 반영하거나 통째로 버려요.** 노드마다 "DB가 어디까지 반영됐는지"를 하나의 버전 번호로 관리할 수 있어서, 뒤에서 볼 동기화도 쉬워져요.

![pmxcfs 구조: FUSE 뒤의 메모리 트리와 SQLite, Corosync CPG로 연결된 노드들](assets/29-pmxcfs/architecture.png)

## 원리 2: 쓰기는 "방송하고, 같은 순서로 적용"

pmxcfs의 핵심은 쓰기 경로예요. 노드 A에서 `vi /etc/pve/storage.cfg`로 저장한다고 해 볼게요.

1. **FUSE 요청**: 커널이 pmxcfs에 "storage.cfg에 이 내용을 써 줘"를 넘겨요.
2. **quorum 확인**: pmxcfs는 먼저 이 노드가 quorum을 가진 파티션에 있는지 확인해요. 없으면 바로 거부해요(쓰기 실패).
3. **방송**: 자기 메모리를 바로 고치지 **않고**, "storage.cfg를 이렇게 바꿔"라는 메시지를 **Corosync CPG(Closed Process Group)** 로 클러스터 전체에 보내요.
4. **전체 순서로 전달**: Totem이 이 메시지에 전체 순번을 매겨, **보낸 A 자신을 포함한 모든 노드**에 같은 순서로 전달해요.
5. **각자 적용**: 메시지를 받은 노드마다 메모리 트리를 고치고 SQLite에 기록해요. 버전 번호도 하나 올려요.
6. **응답**: A의 pmxcfs는 **자기 메시지가 돌아와 적용된 뒤에야** FUSE 요청에 "성공"으로 답해요. 그제서야 `vi`의 저장이 끝나요.

6번이 중요해요. 쓰기가 성공으로 돌아왔다면, 그 변경은 이미 **전체 순서 안에 자리를 잡았다**는 뜻이에요. 그리고 같은 메시지를 받은 다른 노드들도 같은 자리에서 적용해요. 그래서 A에서 저장하고 바로 B에서 `cat`하면 (네트워크 왕복 정도의 짧은 차이를 빼면) 같은 내용이 보여요.

### 동시 수정은 어떻게 되나

A와 B가 **같은 순간에** 같은 파일을 고친다면요?

```
A: "storage.cfg = 내용 X"  ─┐
                            ├→ Totem이 순번 부여: #101 = A의 X, #102 = B의 Y
B: "storage.cfg = 내용 Y"  ─┘
모든 노드: #101 적용(X) → #102 적용(Y) → 최종 Y
```

**모든 노드가 같은 최종 결과**에 도달해요. A에서도 B에서도 C에서도 Y예요. 이게 순서 보장의 힘이에요. 순서가 노드마다 달랐다면 A는 X, B는 Y로 끝나서 클러스터 설정이 갈라졌을 거예요.

물론 "A의 변경 X가 사라졌다"는 문제는 남아요. 파일 수준에서는 나중 쓰기가 이겨요. 그래서 여러 노드가 함께 고칠 수 있는 파일(스토리지 설정 같은 클러스터 공용 파일)이나 HA 상태처럼 클러스터 전체에서 하나만 움직여야 하는 일에는 **클러스터 잠금(lock)** 을 먼저 잡고, 읽고-고치고-쓰기를 그 안에서 해요.

이 잠금도 pmxcfs 위에 만들어져요. `/etc/pve/priv/lock/` 아래에 **디렉터리를 만드는 것(mkdir)** 이 잠금이에요. 디렉터리 생성도 순서 보장 메시지로 처리되니, 두 노드가 동시에 같은 이름으로 mkdir하면 **정확히 한 쪽만 성공**해요. 순서 보장 위에 상호 배제를 얹은 거예요.

![pmxcfs 위의 mkdir 잠금과 약 120초 만료](assets/29-pmxcfs/mkdir-lock.png)

잠금을 쥔 노드가 죽으면 어떻게 될까요? 디렉터리가 영원히 남으면 아무도 그 일을 못 하게 돼요. 그래서 pmxcfs는 잠금 디렉터리를 **약 120초가 지나면 만료**시켜요. 잠금을 계속 쥐고 싶은 쪽은 그 전에 디렉터리의 시각을 갱신(utime)해야 해요. "살아 있으면 갱신하고, 죽으면 저절로 풀린다"는 이 성질을 [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법에서 펜싱 시간 계산에 다시 써요. HA manager와 각 노드 agent의 잠금도 이 디렉터리 아래에 있어요.

> 💡 모든 설정 변경이 이 클러스터 잠금을 거치는 건 아니에요. VM 설정 파일 하나를 고칠 때(`qm set` 등) 쓰는 잠금은 노드 로컬 파일 잠금(`/var/lock/qemu-server/lock-<vmid>.conf`에 flock)으로 알려져 있어요. VM 설정 파일은 그 VM의 소속 노드에서만 고치니, 노드 안의 잠금으로 충분하다는 판단이에요.

> 💡 VM 설정 파일 안의 `lock: backup` 같은 줄은 또 다른 층의 잠금이에요. [26] vzdump 백업의 원리에서 본 백업이 진행 중인 VM에 표시되는 "이 VM은 지금 백업 중"이라는 상태예요. 이 줄도 설정 파일의 일부라서 pmxcfs를 타고 모든 노드에 보여요. 그래서 다른 노드에서 그 VM을 마이그레이션하려 해도 막혀요.

## 원리 3: quorum과 읽기 전용

### 왜 쓰기만 막나

quorum을 잃은 노드에서 `/etc/pve`는 **읽기 전용**이 돼요. 읽기는 되는데 쓰기는 안 돼요. 이 비대칭의 이유를 따져 볼게요.

- **쓰기를 막는 이유**: 소수 파티션이 쓰기를 하면, 과반수 파티션도 동시에 쓰기를 할 수 있으니 두 쪽의 설정이 **서로 다른 역사**를 갖게 돼요. 나중에 합칠 때 어느 쪽이 맞는지 정할 수 없어요. 이게 설정의 split-brain이에요. 과반수 쪽만 쓰게 하면 **역사는 하나**예요.
- **읽기를 허용하는 이유**: 읽기는 클러스터 상태를 바꾸지 않아요. 내용이 조금 낡았을 수는 있지만, 돌고 있는 VM과 서비스가 자기 설정을 읽는 데는 문제가 없어요. 읽기까지 막으면 웹 UI 로그인(인증 정보가 `/etc/pve`에 있어요)조차 안 돼서 상황을 살펴볼 수도 없어요.

그래서 quorum이 없는 노드에서는 이런 일이 생겨요.

| 동작 | 결과 | 이유 |
|---|---|---|
| `cat /etc/pve/qemu-server/100.conf` | 됨 | 읽기 |
| VM 설정 변경, VM 생성/삭제 | 실패 | 설정 파일 쓰기 |
| VM 시작 | 실패 | 잠금을 잡고 상태를 기록해야 함 |
| 이미 돌고 있는 VM | 계속 돌아감 | QEMU는 이미 설정을 읽어 실행 중 |
| `touch /etc/pve/test` | Permission denied 같은 오류 | 쓰기 |

### 다시 합쳐질 때: 동기화

quorum을 잃었던 노드가 돌아오면, 그 노드의 데이터는 낡았어요. 그 사이 과반수 쪽에서 설정이 바뀌었을 테니까요. pmxcfs는 Corosync에서 **구성 변경 알림**을 받으면 동기화 절차를 밟아요.

![quorum과 pmxcfs: 갈라지면 소수 쪽은 읽기 전용, 다시 합쳐지면 최신 쪽에 맞춘다](assets/29-pmxcfs/quorum-sync.png)

1. 새 멤버십의 노드들이 서로 **자기 DB의 상태** 를 교환해요. 핵심은 **버전 번호**예요. pmxcfs는 변경을 하나 적용할 때마다 버전을 1씩 올리니, 버전이 크면 더 많은 변경을 본 쪽이에요.
2. **버전이 가장 큰 노드**, 즉 가장 최신 데이터를 가진 노드가 기준이 돼요. 과반수 쪽만 쓸 수 있었으니, 최신 데이터는 반드시 과반수 쪽에 있어요.
3. 기준 노드가 다른 노드에 **차이 나는 부분**을 보내고, 낡은 노드는 이를 받아 메모리와 DB를 맞춰요.
4. 동기화가 끝나면 다시 일반 쓰기를 받아요.

여기서 quorum 규칙이 동기화를 단순하게 만든다는 점이 보여요. 소수 쪽은 쓰기를 못 했으니 **합칠 충돌 자체가 없어요.** 낡은 쪽이 최신 쪽을 그대로 받아들이면 끝이에요. 양쪽 다 쓸 수 있었다면 파일마다 충돌을 해결하는 복잡한 병합이 필요했을 거예요.

> 💡 그래서 `pvecm expected 1`로 고립된 노드에서 강제로 quorum을 만들고 설정을 바꾸는 건 위험해요. 그 노드는 과반수 쪽과 **다른 역사**를 만들 수 있고, 다시 합쳐질 때 그 변경이 덮어써지거나 혼란이 생길 수 있어요.

## 원리 4: 파일시스템이지만 POSIX는 아니다

pmxcfs는 파일처럼 보이지만 **일반 파일시스템의 모든 기능을 흉내 내지는 않아요.** 공식 문서에 적힌 제약과 그 이유예요.

| 제약 | 이유 |
|---|---|
| **권한(chmod/chown)을 바꿀 수 없음** | 권한이 **경로에 따라 고정**돼요. 모든 파일은 `root:www-data` 소유, root만 쓰고 www-data 그룹은 대부분 읽을 수 있어요. `priv/` 아래는 root만 읽어요. 모든 노드에서 권한이 같아야 하니, 노드별로 바꿀 여지를 없앤 거예요 |
| **심볼릭 링크를 만들 수 없음** | `local`, `qemu-server`, `lxc` 같은 링크는 pmxcfs가 노드마다 **스스로 만들어 보여 주는** 것이에요. 사용자가 만든 링크는 노드마다 뜻이 달라질 수 있어요 |
| **비어 있지 않은 디렉터리는 이름을 바꿀 수 없음** | 문서는 이 제약이 VMID를 유일하게 유지하는 데 도움이 된다고 설명해요 |
| **O_EXCL, O_TRUNC 생성이 원자적이지 않음** | `open()` 플래그예요. O_EXCL은 "파일이 없을 때만 만들기", O_TRUNC는 "열면서 내용을 0바이트로 비우기"예요. 일반 파일시스템에서는 확인과 생성이 한 번에 일어나지만, pmxcfs에서는 별도 메시지로 처리될 수 있어서 그 사이에 다른 노드의 변경이 끼어들 수 있어요 |
| **전체 크기 128 MiB** | 모든 데이터를 메모리에 올리니까요 |

### 권한이 고정된 덕분에 생기는 일

`www-data` 그룹이 읽을 수 있다는 게 중요해요. Proxmox의 API 서버(pveproxy)는 **www-data 권한으로** 돌아서, `/etc/pve`의 설정을 직접 읽을 수 있어요. 반면 비밀(인증 키, 토큰, 저장소 암호)은 `priv/`에 있어서 root로 도는 pvedaemon만 읽어요. 경로가 곧 보안 경계예요. ([10] Proxmox란? 구조 한눈에에서 pveproxy와 pvedaemon의 역할 분담을 다뤄요.)

## 원리 5: 노드 디렉터리와 "소속"

`/etc/pve`의 구조를 볼게요.

```
/etc/pve/
├── corosync.conf          ← 클러스터 통신 설정 ([28])
├── storage.cfg            ← 스토리지 정의 ([16])
├── datacenter.cfg         ← 데이터센터 전역 옵션
├── user.cfg               ← 사용자, 그룹, 권한
├── jobs.cfg               ← 백업 등 예약 작업 ([26])
├── firewall/cluster.fw    ← 데이터센터 방화벽 ([22])
├── ha/resources.cfg       ← HA 리소스 ([31])
├── priv/                  ← root 전용: 인증 키, 토큰, 잠금 디렉터리
├── nodes/
│   ├── pve1/
│   │   ├── qemu-server/100.conf    ← pve1 소속 VM 100
│   │   ├── lxc/101.conf            ← pve1 소속 CT 101
│   │   └── priv/
│   └── pve2/
│       └── qemu-server/102.conf
├── local -> nodes/<이 노드 이름>          ← pmxcfs가 노드마다 다르게 보여 주는 링크
├── qemu-server -> nodes/<이 노드 이름>/qemu-server
├── lxc -> nodes/<이 노드 이름>/lxc
└── .members, .vmlist, .version, .clusterlog, .rrd   ← 상태 파일 (JSON)
```

### 설정 파일의 위치가 곧 소속

VM 설정 파일이 **어느 노드 디렉터리에 있느냐**가 그 VM이 어느 노드 소속인지를 정해요. VM 100의 설정이 `nodes/pve1/qemu-server/100.conf`에 있으면 VM 100은 pve1의 VM이에요. pve2의 웹 UI에서 VM 100을 시작하라고 해도, 요청은 pve1로 전달돼요.

그래서 **마이그레이션의 마지막 단계는 사실 파일 이동**이에요. ([30] 라이브 마이그레이션의 원리에서 메모리와 디스크를 옮긴 뒤) 설정 파일을 `nodes/pve1/qemu-server/`에서 `nodes/pve2/qemu-server/`로 옮기는 순간, VM의 소속이 바뀌어요. 이 이동도 순서 보장 메시지 하나라서, 모든 노드가 같은 순간에 "이제 VM 100은 pve2 것"으로 알게 돼요.

같은 원리가 장애 복구에 쓰여요. 공식 문서는 노드가 죽었을 때, **공유 스토리지만 쓰는** HA가 아닌 게스트를 설정 파일을 옮기는 것만으로 다른 노드에서 살릴 수 있다고 설명해요.

```bash
# pve1이 죽었고, 확실히 꺼졌거나 펜싱된 상태에서 (quorum이 있는 노드에서 실행)
mv /etc/pve/nodes/pve1/qemu-server/100.conf /etc/pve/nodes/pve2/qemu-server/
```

조건이 두 가지예요. 첫째, **pve1이 확실히 꺼져 있어야** 해요. 살아 있으면 같은 디스크를 두 노드가 동시에 쓰는 split-brain이 돼요. 둘째, 디스크가 **공유 스토리지**에 있어야 해요. 로컬 디스크는 pve1과 함께 죽었으니까요.

### VMID는 클러스터 전체에서 유일

VM 설정이 노드별 디렉터리에 흩어져 있지만, VMID는 **클러스터 전체에서 유일**해야 해요. pve1의 VM 100과 pve2의 CT 100이 동시에 있으면 안 돼요. pmxcfs는 전체 VM 목록을 `.vmlist`로 관리해서 이 유일성을 지켜요. 비어 있지 않은 디렉터리의 이름 변경을 막는 제약도 같은 목적이에요.

### 상태 파일: DB에 없는 정보

점(`.`)으로 시작하는 파일들은 SQLite에 저장되지 않는 **실시간 상태**를 JSON으로 보여 줘요.

| 파일 | 내용 |
|---|---|
| `.members` | 클러스터 멤버와 온라인 여부 |
| `.vmlist` | 모든 게스트의 VMID, 종류, 소속 노드 |
| `.version` | 파일 버전 정보 (변경 감지용) |
| `.clusterlog` | 최근 클러스터 로그 50개 |
| `.rrd` | 최근 RRD 데이터 (웹 UI 그래프) |
| `.debug` | `1`을 쓰면 상세 syslog, `0`이면 끔 |

## 대가 정리

| 설계 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| 모든 노드가 전체 사본 (메모리 + SQLite) | 단일 장애점 없음, 빠른 읽기 | 전체 크기 제한(128 MiB), 큰 파일 불가 |
| Corosync CPG로 순서 보장 복제 | 동시 수정에도 모든 노드가 같은 결과 | 쓰기마다 클러스터 왕복. 쓰기가 많은 용도엔 부적합 |
| quorum 없으면 읽기 전용 | 설정 split-brain 차단, 동기화가 단순 | 소수 파티션에서는 관리 작업 불가 |
| FUSE로 파일처럼 보이기 | 기존 도구(cat, vi, Perl) 그대로 사용 | POSIX 일부 기능 없음 (chmod, symlink, 원자적 O_EXCL) |
| 경로로 권한 고정 | 노드 간 권한 일관성, 경로가 곧 보안 경계 | 권한을 세밀하게 바꿀 수 없음 |

## Proxmox에서는

### 서비스와 파일

| 대상 | 역할 |
|---|---|
| `pve-cluster.service` | pmxcfs 프로세스를 띄우는 systemd 서비스 |
| `/var/lib/pve-cluster/config.db` | 이 노드의 SQLite 사본 |
| `/etc/pve` | pmxcfs의 FUSE 마운트 지점 |
| `/etc/corosync/corosync.conf` | pmxcfs가 `/etc/pve/corosync.conf`에서 복사해 두는 파일. Corosync는 이걸 읽어요 |

### 로컬 모드: `pmxcfs -l`

`pmxcfs -l`은 **로컬 모드**예요. `corosync.conf`를 무시하고 quorum을 강제로 가진 것처럼 동작해요. 클러스터 통신 없이 혼자 `/etc/pve`를 쓸 수 있게 해 줘요. 공식 문서의 "재설치 없이 노드를 클러스터에서 분리하기" 절차가 이걸 써요. pve-cluster와 corosync를 멈추고, 로컬 모드로 띄워서 corosync 설정을 지운 뒤, 다시 정상 모드로 띄우는 순서예요. quorum 규칙을 우회하는 만큼, **클러스터에서 떨어져 나온 노드를 정리할 때만** 써야 해요.

### 백업과 복구

`config.db` 하나에 그 노드가 본 클러스터 설정 전체가 들어 있어요. 문서는 노드를 새로 설치한 뒤 설정을 옮기는 방법으로, pve-cluster를 멈추고 `config.db`를 교체(권한 0600)한 뒤 호스트 이름과 `/etc/hosts`를 맞추고 재부팅하는 절차를 안내해요. 그래서 `/var/lib/pve-cluster/config.db`는 주기적으로 노드 밖에 백업해 둘 가치가 있어요. 다만 실행 중에 그냥 복사하면 쓰기 도중의 상태가 잡힐 수 있으니, `sqlite3`의 `.backup` 같은 방법이 더 안전해요.

## 직접 확인해 보기

```bash
# 1) /etc/pve가 FUSE 마운트인지 확인
mount | grep /etc/pve
#   → "/dev/fuse on /etc/pve type fuse (...)" 같은 형태로 나와요. 디스크 파티션이 아니라 FUSE예요.

# 2) 실제 데이터가 있는 곳
ls -l /var/lib/pve-cluster/
#   → config.db (그리고 SQLite 작업 파일)가 보여요.
sqlite3 /var/lib/pve-cluster/config.db '.tables'
#   → 테이블 이름을 볼 수 있어요. 읽기 전용 확인만 하고, 실행 중에 이 DB를 직접 고치지 마세요.

# 3) 권한이 경로로 고정돼 있는지 확인
ls -l /etc/pve/storage.cfg          # root www-data 소유
ls -ld /etc/pve/priv                # root만 접근
chmod 777 /etc/pve/storage.cfg      # → 거부돼요

# 4) 같은 /etc/pve/local이 노드마다 다른 곳을 가리키는지 확인
ls -l /etc/pve/local
#   → 각 노드에서 실행하면 자기 노드 이름의 디렉터리를 가리켜요.

# 5) 상태 파일 읽기
cat /etc/pve/.members
cat /etc/pve/.vmlist
#   → JSON으로 멤버의 온라인 여부, 각 VMID의 소속 노드가 나와요.

# 6) 복제 속도 체감: 노드 A에서 쓰고 노드 B에서 바로 읽기
#   노드 A:
echo "hello $(date +%s.%N)" > /etc/pve/test.txt
#   노드 B:
cat /etc/pve/test.txt
#   → 거의 즉시 같은 내용이 보여요. 확인 후 rm /etc/pve/test.txt
```

**실험 추천 (테스트 클러스터에서만): 읽기 전용 체감.** [28] Corosync와 quorum의 실험처럼 한 노드를 고립시킨 뒤, 그 노드에서 `cat /etc/pve/storage.cfg`(성공)와 `touch /etc/pve/x`(실패)를 비교해 보세요. 그동안 과반수 쪽에서 `/etc/pve/test.txt`를 만들고, 고립을 풀면 고립됐던 노드에도 그 파일이 나타나는 걸 볼 수 있어요. 낡은 쪽이 최신 쪽에 맞춰지는 동기화예요.

## 정리

- `/etc/pve`는 **pmxcfs가 FUSE로 보여 주는 가상 파일시스템**이에요. 내용은 각 노드의 메모리와 SQLite(`config.db`)에 있고, 모든 노드가 전체 사본을 가져요.
- 쓰기는 **Corosync CPG로 방송되고, 모든 노드가 같은 순서로 적용**해요. 자기 메시지가 적용된 뒤에야 쓰기가 끝나요. 동시 수정에도 모든 노드가 같은 결과에 도달하고, 그 위에 mkdir 기반 클러스터 잠금(약 120초 만료, 갱신해야 유지)이 얹혀요.
- quorum이 없으면 **쓰기만 막고 읽기는 허용**해요. 소수 쪽이 쓸 수 없으니 다시 합칠 때 충돌이 없고, 낡은 쪽이 최신 쪽을 받아들이면 끝이에요.
- 권한은 경로로 고정되고, 심볼릭 링크와 일부 POSIX 동작은 지원하지 않아요. 클러스터 전체의 일관성을 위한 대가예요.
- VM 설정 파일의 **위치가 곧 소속**이에요. 마이그레이션의 마지막 단계와 장애 복구가 결국 이 파일의 이동이에요.

## 더 읽을거리

- Proxmox VE 관리자 가이드, *Proxmox Cluster File System (pmxcfs)* 장: https://pve.proxmox.com/pve-docs/chapter-pmxcfs.html
- Proxmox VE 관리자 가이드, *Cluster Manager* 장 (노드 분리, 로컬 모드): https://pve.proxmox.com/pve-docs/chapter-pvecm.html
- 리눅스 커널 문서, *FUSE*: https://www.kernel.org/doc/html/latest/filesystems/fuse.html
- `pmxcfs(8)` 매뉴얼 페이지

## 관련 글

- 선수 지식: [B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft / [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지
- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [28] 과반수가 아니면 아무것도 못 한다: Corosync와 quorum
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법


---

# 056. 라이브 마이그레이션: 달리는 VM을 옮기는 법

> 분류: 가상화 · 본편 30 · 원문(티스토리): https://nyam-dh.tistory.com/101

> **한 줄 요약**: 라이브 마이그레이션은 **VM을 멈추지 않은 채 메모리를 여러 번 나눠 복사하고, 그사이 바뀐 페이지(dirty page)만 다시 보내다가, 남은 양이 충분히 작아지는 순간 아주 짧게 멈춰 마지막 조각을 옮기는** 기술이에요. 성패는 "게스트가 메모리를 더럽히는 속도"와 "네트워크로 보내는 속도"의 경주에서 갈려요.

## 이 글에서 답할 질문

- VM 하나를 옮기려면 정확히 무엇을 옮겨야 할까요? 왜 디스크보다 메모리가 문제일까요?
- 게스트가 계속 메모리를 쓰고 있는데, 어떤 페이지가 바뀌었는지 하이퍼바이저는 어떻게 알까요?
- 마이그레이션이 "끝나지 않는" 경우는 왜 생기고, 그때 무엇을 할 수 있을까요?
- pre-copy와 post-copy는 무엇을 맞바꾸는 선택일까요?

## 💡 비유로 먼저 잡기

**살면서 이사하기**를 떠올려 보세요. 집을 비우지 않고 이사해야 해요.

1. 먼저 짐을 **전부** 새 집으로 옮겨요. 그동안에도 가족은 옛집에서 계속 생활해요.
2. 생활하면서 어질러진 물건(새로 꺼낸 그릇, 빨래)만 **다시** 옮겨요. 이번엔 양이 훨씬 적어요.
3. 몇 번 반복해서 남은 게 가방 하나 정도가 되면, **잠깐 문을 잠그고** 마지막 가방과 가족을 함께 옮겨요.

이게 pre-copy 라이브 마이그레이션이에요. 비유가 깨지는 지점도 있어요. 사람은 이사 중에 일부러 덜 어지르지만, 게스트 OS는 자기가 옮겨지고 있다는 사실을 **모른 채** 평소처럼 메모리를 써요. 그래서 "어지르는 속도가 옮기는 속도보다 빠르면" 이사가 영원히 끝나지 않을 수 있어요.

## 무엇을 옮겨야 하나: VM 상태의 해부

VM은 결국 호스트에서 도는 QEMU 프로세스 하나예요([05] KVM과 QEMU, I/O 가상화). 이 프로세스를 다른 호스트에서 **이어서** 실행하려면 아래 상태가 전부 그대로 넘어가야 해요.

| 상태 | 크기 | 바뀌는 속도 | 옮기는 방법 |
|---|---|---|---|
| vCPU 레지스터 (일반 레지스터, MSR([B02] 참고), 제어 레지스터 등) | KB 수준 | 매 순간 | 마지막 정지 순간에 한 번 |
| 장치 상태 (virtio 큐 위치, 디스크 컨트롤러, 인터럽트 컨트롤러, 타이머) | KB~MB 수준 | 자주 | 마지막 정지 순간에 한 번 |
| **게스트 RAM** | **GB 단위** | 게스트가 쓸 때마다 | **반복 복사 (이 글의 주제)** |
| 디스크 | GB~TB 단위 | 쓰기마다 | 공유 스토리지면 옮기지 않음. 로컬이면 별도 미러링 |
| 네트워크 위치 | - | - | 도착 후 "나 여기 있어요" 알림 |

핵심은 **RAM이 크고, 계속 바뀐다**는 점이에요. vCPU와 장치 상태는 작아서 정지한 순간에 한 번에 보내면 돼요. 디스크는 크지만 공유 스토리지(Ceph, NFS, iSCSI)를 쓰면 **아예 옮길 필요가 없어요.** 두 호스트가 같은 디스크를 보고 있으니까요. 그래서 라이브 마이그레이션의 기본 형태는 "디스크는 공유, RAM은 복사"예요.

### 가장 단순한 방법: 멈추고 복사하기 (stop-and-copy)

VM을 멈추고, RAM 전체를 보내고, 대상에서 다시 켜면 돼요. 동작은 확실하지만 다운타임이 RAM 크기에 비례해요.

```
다운타임 ≈ RAM 크기 / 네트워크 대역폭

예) RAM 16 GiB, 10 Gbit/s 링크 (실효 약 1 GiB/s 가정)
    16 GiB ÷ 1 GiB/s ≈ 16초 동안 VM이 멈춤
```

16초면 TCP 연결은 버틸 수도 있지만, 데이터베이스 클러스터의 하트비트나 실시간 서비스는 장애로 판단해요. RAM이 128 GiB라면 2분이 넘어요. 그래서 "멈추는 시간"과 "RAM 크기"의 연결을 끊는 방법이 필요했어요.

## pre-copy: 멈추지 않고 대부분을 미리 보내기

2005년 Clark 등이 Xen에서 발표한 논문 *Live Migration of Virtual Machines*(NSDI '05)가 지금 KVM/QEMU, VMware vMotion, Hyper-V가 쓰는 방식의 원형이에요. 아이디어는 간단해요. **VM이 도는 동안 RAM을 미리 보내고, 그사이 바뀐 것만 다시 보내자.**

![pre-copy 라이브 마이그레이션의 단계](assets/30-live-migration/precopy-rounds.png)

단계별로 보면 이래요.

1. **대상 준비**: 대상 호스트에서 같은 구성의 QEMU를 **incoming 모드**로 띄워요. 장치는 다 만들어 두지만 vCPU는 돌리지 않고 데이터를 기다려요.
2. **dirty 추적 시작**: 원본 QEMU가 KVM에게 "지금부터 게스트가 쓰는 페이지를 기록해 줘"라고 요청해요.
3. **1라운드**: RAM **전체**를 보내요. 시간이 가장 오래 걸려요. 그동안 게스트는 계속 돌면서 일부 페이지를 다시 써요.
4. **n라운드**: 직전 라운드 동안 **더러워진(dirty) 페이지만** 다시 보내요. 보낼 양이 줄었으니 라운드 시간도 짧아지고, 그 짧은 시간 동안 더러워지는 양도 줄어요.
5. **정지 판단**: "남은 dirty 양 ÷ 현재 전송 속도"로 예상 다운타임을 계산해요. 이 값이 허용 다운타임 이하가 되면 멈출 차례예요.
6. **stop-and-copy**: 원본 vCPU를 멈추고, 남은 dirty 페이지 + vCPU 레지스터 + 장치 상태를 보내요. **이 구간만 진짜 다운타임**이에요.
7. **전환**: 대상이 상태를 받아 vCPU를 시작하고, 네트워크에 자기 위치를 알려요. 원본 QEMU는 종료돼요.

전체 마이그레이션 시간은 길어졌지만(전체 RAM + 재전송분), **멈춘 시간은 마지막 조각 크기에만** 비례하게 됐어요. 이게 pre-copy가 바꾼 핵심이에요.

### 원본이 마지막까지 "정본"이라는 점

pre-copy에서는 6단계 전까지 **원본이 VM의 유일한 진짜 상태**를 갖고 있어요. 대상은 복사본을 받는 중일 뿐이에요. 그래서 중간에 네트워크가 끊기거나 대상 호스트가 죽어도 **원본에서 VM은 그대로 계속 돌아요.** 마이그레이션이 실패했다는 로그만 남아요. 이 안전성이 pre-copy가 기본값인 가장 큰 이유예요. 뒤에서 볼 post-copy와 비교하면 이 차이가 분명해져요.

## dirty page 추적: 누가 무엇을 언제 기록하나

pre-copy가 동작하려면 "지난 라운드 이후 바뀐 페이지"를 정확히 알아야 해요. 게스트 OS는 협조하지 않아요. 자기가 옮겨지는 중인지도 몰라요. 그래서 하이퍼바이저가 **게스트 모르게** 쓰기를 감시해야 해요. 이 일은 하드웨어, KVM, QEMU가 나눠서 해요.

![dirty page 추적 경로](assets/30-live-migration/dirty-tracking.png)

### 1단계: 하드웨어가 쓰기를 붙잡거나 기록한다

[04] VT-x와 메모리 가상화에서 본 EPT(2단계 페이지 테이블)가 여기서 다시 쓰여요. 방법은 두 가지예요.

- **쓰기 보호(write protection)**: KVM이 해당 메모리 영역의 EPT 항목을 **읽기 전용**으로 바꿔 둬요. 게스트가 그 페이지에 처음 쓰는 순간 EPT violation(EPT가 허용하지 않는 접근 때문에 생기는 VM exit, [04] VT-x와 메모리 가상화 참고)으로 VM exit이 일어나요. KVM은 "이 페이지 dirty"라고 비트맵에 표시하고, 쓰기를 다시 허용한 뒤 게스트로 돌아가요. 같은 라운드 안에서 그 페이지에 또 쓰면 더 이상 exit이 나지 않아요. 페이지마다 **라운드당 첫 쓰기 한 번만** 비용을 내요.
- **PML(Page Modification Logging)**: 인텔 CPU의 하드웨어 기능이에요. EPT의 dirty 비트가 처음 켜질 때 CPU가 그 게스트 물리 주소를 **메모리 안의 로그 버퍼에 직접 적어요.** 버퍼가 가득 찼을 때만 VM exit이 나요. 쓰기 보호 방식보다 exit 횟수가 크게 줄어요. KVM은 CPU가 지원하면 PML을 써요.

어느 쪽이든 추적 단위는 **4 KiB 페이지**예요. 그래서 게스트 메모리가 2 MiB나 1 GiB 큰 페이지(huge page)로 매핑돼 있어도, dirty 추적 중에는 KVM이 매핑을 4 KiB로 쪼개서 추적해요. 큰 페이지 하나에 1바이트만 써도 2 MiB 전체를 다시 보내면 낭비니까요. 대신 마이그레이션 중에는 TLB 효율이 떨어져서 게스트가 조금 느려져요.

### 2단계: KVM이 비트맵으로 모은다

KVM은 게스트 메모리를 **memslot**이라는 구간 단위로 관리해요. QEMU가 memslot에 `KVM_MEM_LOG_DIRTY_PAGES` 플래그를 켜면, KVM은 그 구간에 대해 위의 추적을 시작하고 **페이지당 1비트짜리 dirty 비트맵**을 유지해요.

QEMU는 라운드마다 `KVM_GET_DIRTY_LOG` ioctl로 이 비트맵을 가져가요. 가져가는 동시에 KVM은 비트맵을 비우고 해당 페이지들을 다시 쓰기 보호해요. 그래야 다음 라운드의 쓰기를 새로 잡을 수 있으니까요. 메모리가 아주 큰 VM에서는 "가져오기 + 전부 다시 보호"가 한 번에 일어나면 그 자체가 오래 걸려서, 비우는 동작을 따로 떼어 낸 `KVM_CLEAR_DIRTY_LOG`와, 비트맵 대신 vCPU별 링 버퍼로 dirty 페이지 주소를 넘기는 **dirty ring** 방식도 생겼어요. 어떤 방식을 쓰든 "바뀐 페이지 목록을 QEMU에 넘긴다"는 역할은 같아요.

### 3단계: QEMU가 보낼 목록을 만든다

QEMU는 KVM에서 받은 비트맵을 자기 **마이그레이션 비트맵**에 합쳐요. 이 비트맵에서 1인 페이지가 "아직 보내야 할 페이지"예요. 전송 스레드는 비트맵을 훑으며 페이지를 보내고 비트를 0으로 바꿔요. 다음 동기화 때 KVM에서 새로 dirty가 된 페이지가 다시 1로 합쳐져요.

> 💡 KVM만 메모리에 쓰는 게 아니에요. **QEMU 자신도** 게스트 메모리에 써요. 예를 들어 virtio 장치가 디스크에서 읽은 데이터를 게스트 버퍼에 넣을 때요. 이건 CPU의 EPT를 거치지 않으니 하드웨어가 잡지 못해요. 그래서 QEMU는 자기 장치 모델이 쓰는 메모리도 따로 dirty로 표시해요. vhost-net처럼 커널이 게스트 메모리에 직접 쓰는 경우도 vhost 쪽에서 dirty 로그를 남겨요([07] virtio 깊이 보기).

## 수렴: dirty 속도와 대역폭의 경주

pre-copy가 끝나려면 라운드마다 남은 양이 줄어야 해요. 이걸 **수렴(convergence)** 이라고 해요. 간단한 모델로 보면 이래요.

```
B = 전송 대역폭 (바이트/초)
D = 게스트의 dirty 속도 (바이트/초)
R(n) = n번째 라운드에 보낼 양

n번째 라운드 시간  t(n) = R(n) / B
그동안 새로 dirty  R(n+1) ≈ D × t(n) = R(n) × (D / B)
```

**D/B < 1이면 매 라운드 남은 양이 일정 비율로 줄어요.** D/B ≥ 1이면 줄지 않아요. 보내는 동안 그만큼 또 더러워지니까요.

숫자로 예를 들어 볼게요. RAM 16 GiB, 실효 전송 1 GiB/s, 허용 다운타임 100ms라고 해요.

| 라운드 | D = 200 MiB/s (D/B ≈ 0.2) | D = 1.2 GiB/s (D/B ≈ 1.2) |
|---|---|---|
| 1 | 16 GiB 전송, 16초 | 16 GiB 전송, 16초 |
| 2 | 약 3.2 GiB, 3.2초 | 거의 전체(최대 16 GiB)가 다시 dirty |
| 3 | 약 640 MiB | 줄지 않음 |
| 4 | 약 128 MiB | 줄지 않음 |
| 5 | 약 26 MiB → 예상 26ms ≤ 100ms → **정지** | 끝나지 않음 |

실제로는 이 모델보다 상황이 나아요. 게스트가 쓰는 페이지는 대부분 **같은 페이지를 반복해서** 쓰기 때문이에요. 이렇게 자주 쓰이는 페이지 집합을 Clark 논문은 **WWS(Writable Working Set)** 라고 불렀어요. dirty 양은 무한히 늘지 않고 WWS 크기에서 멈춰요. 그래서 마지막 라운드의 크기는 대략 WWS에 가까워지고, **다운타임은 RAM 크기가 아니라 WWS 크기가 정해요.**

반대로 수렴이 어려운 워크로드도 분명히 있어요.

- 메모리 내 데이터베이스나 캐시가 넓은 영역을 계속 갱신할 때
- 큰 배열을 계속 쓰는 과학 계산, JVM의 GC가 힙 전체를 훑을 때
- 네트워크가 느리거나 다른 트래픽과 공유될 때 (B가 작아짐)

### 허용 다운타임과 정지 판단

QEMU는 매 라운드마다 "남은 양 ÷ 측정된 대역폭"을 예상 다운타임으로 보고, 이 값이 **downtime-limit** 파라미터 이하가 되면 정지 단계로 넘어가요. 이 값을 작게 잡을수록 다운타임은 짧지만 수렴은 어려워져요. 크게 잡을수록 빨리 끝나지만 더 오래 멈춰요.

Proxmox는 이 값을 VM 설정 `migrate_downtime`(초 단위, 기본 0.1)으로 넘겨요. 관리자 가이드에 따르면 **수렴하지 못하면 이 한도를 단계적으로 올려요.** "영원히 안 끝나는 마이그레이션"보다 "조금 더 긴 다운타임"을 택하는 셈이에요.

### 수렴하지 않을 때 쓰는 도구들

QEMU에는 수렴을 돕는 기능(migration capability)이 여러 개 있어요. 각각 무엇을 희생하는지가 달라요.

| 기법 | 원리 | 희생하는 것 |
|---|---|---|
| **auto-converge** | 수렴이 안 되면 게스트 vCPU를 일정 비율로 **강제로 쉬게(throttle)** 해서 D를 낮춤 | 마이그레이션 동안 게스트 성능 |
| **XBZRLE** (XOR Based Zero Run Length Encoding) | 다시 보내는 페이지를 캐시해 둔 이전 버전과 XOR해요. 안 바뀐 바이트는 0이 되니, 0이 길게 이어지는 구간을 짧게 줄여(run-length) **바뀐 바이트만** 보내는 셈이에요 | 원본의 CPU와 캐시 메모리 |
| **multifd** | 여러 스레드·여러 연결로 나눠 보내서 B를 높임 | CPU, 네트워크 연결 수 |
| 압축¹ | 페이지를 압축해 실효 B를 높임 | 양쪽 CPU |
| **post-copy** | 수렴을 기다리지 않고 **먼저 대상으로 넘어감** | 실패 시 안전성 (아래에서 설명) |

¹ QEMU의 예전 다중 스레드 압축 기능은 QEMU 8.2에서 사용 중단(deprecated)되고 9.1에서 제거된 것으로 알려져 있어요. 요즘은 multifd에 압축을 얹는 방식을 써요. 쓰는 QEMU 버전의 문서를 확인하세요.

auto-converge는 "게스트가 덜 어지르게 만든다", XBZRLE·multifd·압축은 "더 빨리 옮긴다"는 쪽이에요. 앞의 식으로 말하면 D를 낮추거나 B를 올려서 D/B를 1 아래로 끌어내리는 거예요.

## post-copy: 먼저 넘어가고, 필요한 페이지는 나중에

pre-copy가 끝나지 않는 워크로드를 위해 반대 순서의 방법이 있어요. **post-copy**는 2009년 Hines와 Gopalan의 논문(*Post-copy based live virtual machine migration*, VEE '09)에서 체계화됐어요.

1. 원본 vCPU를 멈추고 vCPU·장치 상태만 대상에 보내요. (보통 먼저 pre-copy를 몇 라운드 돌린 뒤 전환해요.)
2. **대상에서 바로 실행을 시작해요.** RAM은 아직 대부분 원본에 있어요.
3. 게스트가 아직 안 온 페이지에 접근하면 **페이지 폴트**가 나요. 리눅스의 **userfaultfd**(페이지 폴트를 커널이 직접 처리하지 않고, 파일 디스크립터를 통해 사용자 공간 프로그램에 넘겨 대신 처리하게 하는 기능)가 이 폴트를 QEMU에 알려 주고, QEMU는 원본에 그 페이지를 요청해요. 페이지가 도착하면 게스트가 계속 진행해요.
4. 동시에 백그라운드로 나머지 페이지도 계속 밀어 보내요. 다 오면 끝이에요.

각 페이지는 **정확히 한 번만** 전송돼요. 재전송이 없으니 dirty 속도가 아무리 높아도 반드시 끝나요. 다운타임도 짧아요.

![pre-copy와 post-copy의 비교](assets/30-live-migration/precopy-vs-postcopy.png)

### 대가: 상태가 두 곳에 쪼개진다

post-copy의 진짜 비용은 성능보다 **장애 모델**이에요.

- 전환 이후 VM의 상태는 **두 호스트에 나뉘어** 있어요. CPU와 최근에 쓴 페이지는 대상에, 아직 안 보낸 페이지는 원본에 있어요.
- 이 상태에서 원본 호스트가 죽거나 네트워크가 끊기면, **어느 쪽에도 완전한 VM이 없어요.** VM을 잃어요.
- 전환 직후에는 원격 페이지 폴트가 몰려서 게스트가 한동안 느려져요. 페이지 하나마다 네트워크 왕복 시간을 기다려야 하니까요.

pre-copy는 "끝나지 않을 수 있지만 실패해도 안전", post-copy는 "반드시 끝나지만 실패하면 위험"이에요. 그래서 대부분의 관리 도구는 pre-copy를 기본으로 두고, post-copy는 명시적으로 고르게 해요.

## 메모리 말고 남은 것들

### 장치 상태

정지 단계에서 QEMU는 각 장치의 상태를 직렬화해서 보내요. 장치마다 "어떤 필드를 어떤 순서와 버전으로 보낼지"를 적은 기술서(QEMU 내부의 VMState)가 있어요. 이 형식은 **QEMU 버전과 머신 타입**에 묶여 있어요. 그래서 대상 호스트의 QEMU가 원본보다 너무 오래되었으면 상태를 해석하지 못해요. Proxmox가 VM에 머신 타입 버전(예: `pc-q35-8.1`)을 고정해 두는 이유가 이거예요([11] Proxmox 설치와 첫 VM).

### CPU 호환성

대상 호스트의 CPU가 원본보다 기능이 적으면 문제가 생겨요. 게스트는 부팅할 때 CPUID로 확인한 명령(예: AVX-512)을 계속 쓸 거라 믿는데, 대상 CPU에 그 명령이 없으면 마이그레이션 직후 죽을 수 있어요. 그래서 CPU 타입을 `host`로 두면 같은 CPU끼리만 안전하게 옮길 수 있어요. 여러 세대가 섞인 클러스터에서는 공통 분모 모델을 써야 해요. 자세한 기준은 [12] vCPU와 CPU 타입에서 다뤄요. 시간(TSC, kvmclock)이 호스트마다 달라지는 문제는 [06] 인터럽트와 타이머 가상화에서 다뤄요.

### 네트워크 위치 알리기

VM의 MAC 주소는 그대로지만, 스위치는 아직 그 MAC이 **원본 호스트의 포트**에 있다고 알고 있어요. 그래서 대상에서 vCPU가 시작되면 QEMU가 VM의 MAC으로 알림 패킷(self-announce, RARP 형태)을 몇 번 보내요. 스위치는 이 패킷을 보고 MAC 테이블을 새 포트로 갱신해요. 브리지와 MAC 학습의 원리는 [20] Linux bridge와 tap에서 다뤄요.

### 로컬 디스크

공유 스토리지가 없으면 디스크도 옮겨야 해요. 원리는 RAM의 pre-copy와 같아요.

![로컬 디스크 마이그레이션: NBD와 drive-mirror](assets/30-live-migration/local-disk-mirror.png)

1. 대상에 빈 디스크를 만들고 **NBD(Network Block Device) 서버**로 노출해요.
2. 원본 QEMU가 **블록 미러(drive-mirror)** 작업을 시작해요. 디스크 전체를 대상으로 복사하면서, 그사이 게스트가 쓴 블록은 dirty 비트맵으로 추적해 다시 보내요.
3. 미러가 따라잡으면(동기화 상태) 이후의 쓰기는 양쪽에 함께 써요.
4. 그다음 RAM 마이그레이션을 진행하고, 마지막 정지 순간에 디스크도 대상 것으로 전환해요.

디스크는 RAM보다 수십~수백 배 클 수 있어서 시간이 훨씬 오래 걸려요. 전송 중에는 디스크 I/O와 네트워크를 함께 써서 다른 VM에도 영향을 줘요. 로컬 디스크 마이그레이션은 "가능하다"이지 "가볍다"는 아니에요.

## 분류 기준 정리

라이브 마이그레이션 방식은 두 축으로 나눠 보면 깔끔해요.

| 축 | 질문 | 선택지 |
|---|---|---|
| ① 전환 시점 | 실행을 언제 대상으로 넘기나? | 메모리를 거의 다 보낸 **뒤**(pre-copy) / 먼저 넘기고 **나중에** 가져옴(post-copy) / 섞어서(hybrid) |
| ② 디스크 | 디스크도 옮기나? | 공유 스토리지(옮기지 않음) / 로컬 디스크 미러링 |

여기에 수렴 보조 기법(auto-converge, XBZRLE, multifd)은 ①의 pre-copy를 **어떻게 빨리 끝내느냐**에 대한 답이에요. 서로 다른 층의 선택이에요.

## Proxmox에서는

### 마이그레이션 명령과 옵션

```bash
qm migrate 100 pve2 --online                      # 실행 중인 VM 100을 pve2로 라이브 마이그레이션
qm migrate 100 pve2 --online --with-local-disks   # 로컬 디스크도 함께 (NBD + 블록 미러)
qm migrate 100 pve2 --online --with-local-disks --targetstorage local-lvm   # 대상 스토리지 지정
```

| 옵션 / 설정 | 의미 | 원리와의 연결 |
|---|---|---|
| `--online` | VM이 실행 중이면 라이브 마이그레이션 | pre-copy 사용 |
| `--with-local-disks` | 로컬 디스크도 라이브로 옮김 | NBD + 블록 미러 |
| `--targetstorage` | 원본 스토리지를 대상 스토리지에 매핑 | 미러 대상 위치 |
| `--migration_type secure\|insecure` | 기본은 SSH 터널로 암호화(secure) | 암호화 CPU 비용 ↔ 보안 |
| `--migration_network <CIDR>` | 마이그레이션에 쓸 네트워크 | 대역폭 B를 확보 |
| `--bwlimit` | 대역폭 제한(KiB/s) | B를 일부러 낮춤 → 수렴은 어려워짐 |
| `--with-conntrack-state` | 방화벽 conntrack 항목도 옮김 (최선 노력) | 연결 추적 상태 |
| VM 설정 `migrate_downtime` | 허용 다운타임(초, 기본 0.1). 수렴 안 되면 단계적으로 증가 | downtime-limit |
| VM 설정 `migrate_speed` | 최대 속도(MB/s, 기본 0 = 무제한) | B의 상한 |

클러스터 전체 기본값은 `/etc/pve/datacenter.cfg`에 둬요.

```
migration: secure,network=10.10.10.0/24
```

이렇게 하면 마이그레이션 트래픽이 관리망이 아니라 지정한 전용망으로 가요. 앞의 수식에서 B를 키우는 가장 확실한 방법은 **전용 고속 네트워크**예요. `insecure`는 SSH 암호화를 빼서 CPU 부담을 줄이지만, 마이그레이션 스트림에는 **게스트 메모리 전체**가 담겨 있어요. 완전히 격리된 망에서만 써야 해요.

### 마이그레이션이 막히는 경우

관리자 가이드는 라이브 마이그레이션의 조건으로 "옮길 수 없는 로컬 자원이 없을 것"을 들어요.

- **PCI/USB 패스스루 장치**: 장치 상태가 물리 하드웨어 안에 있어서 QEMU가 직렬화할 수 없어요([33] PCI 패스스루와 SR-IOV).
- **CPU 아키텍처**: 같은 아키텍처 사이에서만 가능해요.
- 로컬 디스크: `--with-local-disks`가 있으면 가능해요.

### HA와의 관계

HA로 묶인 VM은 노드 유지보수 때 자동으로 라이브 마이그레이션되기도 해요. 하지만 **노드가 갑자기 죽었을 때 HA가 하는 일은 마이그레이션이 아니에요.** 죽은 노드의 RAM은 이미 사라졌으니까요. 그때는 다른 노드에서 VM을 **새로 부팅**해요. 이 차이는 [31] HA Manager에서 다뤄요.

## 직접 확인해 보기

```bash
# 1) 마이그레이션 실행 (원본 노드에서)
qm migrate 100 pve2 --online
```

작업 로그는 이런 형태로 흘러가요. 줄마다 "지금까지 보낸 양 / 전체", 전송 속도, 남은 양 같은 값이 찍혀요. 지켜볼 것은 **남은 양(remaining)이 라운드마다 줄어드는지**예요. 줄다가 어느 값에서 멈추고 오르내린다면 dirty 속도와 대역폭이 비슷하다는 신호예요. 마지막에는 실제 다운타임(downtime)이 ms 단위로 나와요.

```bash
# 2) 마이그레이션 도중 QEMU에게 직접 묻기 (원본 노드, 다른 터미널)
qm monitor 100
qm> info migrate
```

`info migrate`는 QEMU의 HMP 명령이에요. QEMU 버전에 따라 항목 이름과 배치가 조금 다르지만, 이런 값들을 봐요.

- `Migration status`: active, completed, failed 등
- `transferred ram`, `remaining ram`, `total ram`: 진행 정도
- `dirty pages rate`: 초당 dirty 페이지 수. 이게 앞의 식에서 **D**예요.
- `expected downtime`: 지금 멈추면 예상되는 다운타임
- `dirty sync count`: 지금까지 KVM에서 dirty 비트맵을 가져온 횟수. 대략 **라운드 수**예요.

```bash
qm> info migrate_capabilities   # 켜진 기능 (xbzrle, auto-converge, postcopy-ram 등)
qm> info migrate_parameters     # downtime-limit, max-bandwidth 등 현재 값
```

**실험 추천: 수렴 실패 만들어 보기.** 게스트 안에서 메모리를 계속 쓰는 부하를 걸고 마이그레이션해 보세요.

```bash
# 게스트 안에서 (stress-ng 설치 필요): 워커 2개가 각각 1 GiB 영역을 계속 씀
stress-ng --vm 2 --vm-bytes 1G
```

부하 없이 옮길 때와 비교하면, `dirty pages rate`가 크게 오르고 `remaining ram`이 잘 줄지 않으며 전체 시간과 다운타임이 늘어나는 걸 볼 수 있어요. 이어서 `--migration_network`로 더 빠른 망을 쓰거나 `--bwlimit`로 일부러 대역폭을 줄여 보면, 수식의 B가 결과를 어떻게 바꾸는지 체감할 수 있어요.

## 정리

- 라이브 마이그레이션에서 옮겨야 할 핵심은 **크고 계속 바뀌는 RAM**이에요. 디스크는 공유 스토리지면 옮기지 않아요.
- **pre-copy**는 RAM을 반복해서 보내고 dirty 페이지만 재전송하다가, 남은 양이 허용 다운타임 안에 들어오면 잠깐 멈춰 마무리해요. 다운타임은 RAM 크기가 아니라 **쓰기 작업 집합(WWS)** 크기가 정해요.
- dirty 추적은 **EPT 쓰기 보호나 PML(하드웨어) → KVM dirty 비트맵 → QEMU 마이그레이션 비트맵** 순으로 흘러요.
- 수렴 조건은 **dirty 속도 < 전송 대역폭**이에요. 안 되면 auto-converge(D 낮추기), XBZRLE·multifd(B 높이기), 다운타임 한도 올리기, post-copy를 써요.
- **post-copy**는 반드시 끝나지만 전환 후 장애가 나면 VM을 잃어요. pre-copy는 실패해도 원본이 안전해서 기본값이에요.

## 더 읽을거리

- C. Clark et al., *Live Migration of Virtual Machines*, NSDI 2005
- M. Hines, K. Gopalan, *Post-copy based live virtual machine migration using adaptive pre-paging and dynamic self-ballooning*, VEE 2009
- QEMU 문서: Migration framework (docs/devel/migration), Postcopy
- Linux 커널 문서 *The Definitive KVM API Documentation*: `KVM_GET_DIRTY_LOG`, `KVM_CLEAR_DIRTY_LOG`, dirty ring 항목
- Proxmox VE 관리자 가이드: Migration (qm 장), `qm` 매뉴얼의 `migrate` 옵션

## 관련 글

- 선수 지식: [B03] 가상 메모리: 페이지 테이블과 TLB / [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B25] 네트워크 스토리지 프로토콜: NFS, SMB, iSCSI, NVMe-oF
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법


---

# 057. Proxmox HA: 죽은 노드를 확실히 죽이는 법

> 분류: 가상화 · 본편 31 · 원문(티스토리): https://nyam-dh.tistory.com/102

> **한 줄 요약**: Proxmox HA의 핵심은 "VM을 다른 노드에서 다시 켜는 것"이 아니라, **다시 켜기 전에 원래 노드가 확실히 멈췄음을 보장하는 것(펜싱)** 이에요. Proxmox는 이걸 외부 전원 장치 없이 **watchdog 자기 펜싱**과 **pmxcfs 락의 시간 차이**로 풀어요.

## 이 글에서 답할 질문

- 노드가 응답하지 않을 때, 그 노드가 "죽은 건지" "고립된 건지" 왜 구분할 수 없을까요?
- 구분할 수 없다면 HA는 어떻게 안전하게 VM을 다른 곳에서 켤까요?
- CRM과 LRM은 각각 무엇을 하고, 서로 어떻게 대화할까요?
- HA를 켰는데 왜 노드가 멀쩡히 재부팅될까요? 왜 장애 복구에 2분 가까이 걸릴까요?

## 💡 비유로 먼저 잡기

**교대 근무하는 경비원**을 떠올려 보세요. 규칙은 이래요.

- 경비원은 **1분마다 본부에 무전**을 해야 해요. 본부와 연락이 안 되면, 경비원은 스스로 **근무지를 떠나야** 해요(자기 펜싱).
- 본부는 경비원의 무전이 끊겨도 바로 대타를 보내지 않아요. "경비원이 스스로 떠났을 시간"보다 **조금 더 기다린 뒤에** 대타를 보내요.
- 그래서 같은 초소에 경비원이 두 명 서 있는 일이 절대 생기지 않아요.

여기서 경비원은 노드, 무전은 quorum과 락 갱신, 대타는 다른 노드에서 다시 켜지는 VM이에요. 비유가 깨지는 지점은 "떠나는 방식"이에요. 노드는 정중하게 떠나지 않아요. **하드웨어 타이머가 노드를 강제로 리셋**해요.

## 문제: "응답 없음"은 "죽음"이 아니다

노드 A에서 VM 100이 돌고 있어요. 디스크는 공유 스토리지(Ceph, NFS 등)에 있어요. 어느 순간 노드 B와 C가 A와 통신할 수 없게 됐어요. 가능한 상황은 적어도 세 가지예요.

| 상황 | A의 VM 100은? | B에서 VM 100을 켜면? |
|---|---|---|
| A가 전원이 나감 | 이미 멈춤 | 안전 |
| A의 커널이 멈춤(hang) | 멈췄지만 언제 깨어날지 모름 | 깨어나면 위험 |
| **A의 클러스터 네트워크만 끊김** | **아직 돌면서 디스크에 쓰는 중** | **같은 디스크에 두 VM이 동시에 씀 → 파일시스템 손상** |

B와 C의 입장에서 세 상황은 **똑같이 보여요.** 그냥 "응답 없음"이에요. 분산 시스템에서는 메시지가 안 오는 이유가 "상대가 죽어서"인지 "길이 끊겨서"인지 원리적으로 구분할 수 없어요.

세 번째 경우가 최악이에요. 하나의 디스크 이미지에 두 개의 VM이 동시에 쓰면, 각자 자기 캐시를 믿고 메타데이터를 덮어써서 파일시스템이 회복할 수 없게 깨질 수 있어요. 이건 "서비스가 잠깐 멈추는 것"보다 훨씬 나빠요. **데이터 손실**이니까요.

그래서 HA의 제1원칙은 이거예요.

> 💡 **"켜는 것"보다 "확실히 꺼져 있음을 보장하는 것"이 먼저다.** 이걸 펜싱(fencing)이라고 해요.

### 펜싱의 두 가지 방식

| 방식 | 원리 | 필요한 것 | 약점 |
|---|---|---|---|
| **외부 펜싱** (STONITH, "Shoot The Other Node In The Head") | 살아 있는 노드가 **고장 난 노드의 전원을 직접 끔** (IPMI, 관리형 PDU 등) | 전원 제어 장치, 그 장치까지의 별도 경로 | 장치 설정이 복잡. 장치로 가는 길도 끊기면 실패 |
| **자기 펜싱** (self-fencing) | 고립된 노드가 **스스로를 리셋** | watchdog 타이머 | "스스로 리셋했을 것"이라는 **시간 가정**에 의존 |

Proxmox HA는 **자기 펜싱**을 기본으로 써요. 추가 하드웨어 없이 동작하는 대신, 시간 가정이 깨지지 않게 설계해야 해요. 그 설계를 이제 하나씩 볼게요.

## 구조: 세 층 위에 올라탄 두 데몬

Proxmox HA는 혼자 동작하지 않아요. 앞 글에서 본 두 층 위에 올라가 있어요.

- **Corosync와 quorum** ([28] Corosync와 quorum): 누가 클러스터의 과반(quorum)에 속하는지 정해요.
- **pmxcfs** ([29] pmxcfs: /etc/pve의 비밀): quorum이 있는 노드에서만 쓰기가 되는 공유 설정 파일시스템이에요. 그리고 **클러스터 전역 락**을 제공해요.

이 위에서 HA 데몬 두 개가 일해요.

![Proxmox HA의 구조](assets/31-ha-manager/ha-architecture.png)

### CRM: 클러스터 전체의 결정을 내리는 쪽

**CRM(Cluster Resource Manager, `pve-ha-crm`)** 은 모든 노드에서 돌지만, 실제로 일하는 건 **하나뿐**이에요. pmxcfs의 **manager 락**을 잡은 노드의 CRM이 마스터가 되고, 나머지는 대기해요.

마스터 CRM이 하는 일은 이래요.

- `/etc/pve/ha/resources.cfg`(어떤 VM을 HA로 관리할지)와 규칙을 읽어요.
- 각 노드 LRM이 보고한 상태를 읽어요.
- 서비스마다 "어느 노드에서, 어떤 상태여야 하는지"를 정해서 `/etc/pve/ha/manager_status`에 써요.
- 노드가 사라지면 **펜싱을 확인**하고, 서비스를 다른 노드로 **복구(recovery)** 해요.

### LRM: 자기 노드에서 실제로 실행하는 쪽

**LRM(Local Resource Manager, `pve-ha-lrm`)** 은 노드마다 하나씩 돌아요. 자기 노드의 **agent 락**을 잡고 있을 때만 일해요.

- manager_status를 읽어서 "내 노드에서 무엇을 해야 하는지" 확인해요.
- 그에 따라 VM을 시작, 정지, 마이그레이션해요. 실제 동작은 `qm start` 같은 일반 명령과 같은 코드를 써요.
- 자기 노드의 서비스 상태를 클러스터에 보고해요.
- 그리고 가장 중요한 일: **watchdog을 주기적으로 갱신**해요.

### 둘은 어떻게 대화하나: 파일과 락

> 📌 **여기서 말하는 락**: [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체에서 본 **`/etc/pve/priv/lock/` 아래의 디렉터리**예요. 마스터 CRM이 쥐는 **manager 락**이 하나, 노드마다 그 노드의 LRM이 쥐는 **agent 락**이 하나씩 있어요. mkdir에 성공한 쪽이 주인이 되고, 주인은 디렉터리 시각을 계속 갱신해야 락을 유지해요. 갱신이 끊기면 **약 120초 뒤 만료**돼서 다른 노드가 가져갈 수 있어요.

CRM과 LRM은 서로 직접 네트워크로 메시지를 주고받지 않아요. **pmxcfs의 파일**을 통해 대화해요. CRM은 manager_status에 "지시"를 쓰고, LRM은 그걸 읽고 실행한 뒤 자기 상태를 써요. 그리고 각자의 **락**이 "나는 아직 살아 있고, 권한이 있다"는 증명이에요.

이 구조가 영리한 이유는, pmxcfs가 **quorum이 있을 때만 쓰기를 허용**한다는 점이에요. quorum을 잃은 노드는 manager_status를 쓸 수도, 자기 락을 갱신할 수도 없어요. 그래서 "quorum 없는 노드가 HA 결정을 내리는" 일이 구조적으로 막혀요.

## 자기 펜싱: watchdog과 시간 차이

### watchdog이란

**watchdog**은 "주기적으로 신호를 주지 않으면 시스템을 리셋하는 타이머"예요. 정상일 때는 소프트웨어가 계속 타이머를 되감아요(흔히 "개에게 먹이를 준다"고 표현해요). 소프트웨어가 멈추거나 일부러 되감기를 그만두면, 타이머가 0이 되는 순간 리셋이 일어나요.

| 종류 | 리셋하는 주체 | 장점 | 약점 |
|---|---|---|---|
| **하드웨어 watchdog** (메인보드·BMC의 타이머, 예: `iTCO_wdt`) | 메인보드 칩 | 커널이 완전히 멈춰도 동작 | 하드웨어·드라이버 지원 필요 |
| **softdog** (리눅스 커널의 소프트웨어 타이머) | 커널 자신 | 어디서나 동작 | 커널이 통째로 멈추면 리셋도 못 할 수 있음 |

Proxmox는 기본으로 **softdog**를 써요. 하드웨어 watchdog을 쓰려면 `/etc/default/pve-ha-manager`의 `WATCHDOG_MODULE`에 모듈 이름을 지정해요. 하드웨어 watchdog 모듈은 기본적으로 로드되지 않게 막혀 있어요.

### watchdog-mux: 개는 한 마리, 먹이 주는 사람은 여럿

리눅스의 `/dev/watchdog`은 보통 한 프로세스만 열 수 있어요. 그런데 CRM과 LRM 둘 다 watchdog이 필요해요. 그래서 **`watchdog-mux`** 라는 작은 데몬이 `/dev/watchdog`을 혼자 열어 두고, CRM과 LRM은 watchdog-mux에 연결해요. watchdog-mux는 **연결된 클라이언트가 모두 제때 신호를 줄 때만** 진짜 watchdog을 되감아요. 하나라도 늦으면 되감기를 멈추고, 결국 노드가 리셋돼요.

그래서 관리자 가이드는 `pve-ha-crm`, `pve-ha-lrm`, `watchdog-mux`를 **강제로 죽이지 말라**고 경고해요. 정상 종료 절차 없이 죽으면 그 자체로 노드가 리셋될 수 있어요.

### 언제 먹이를 그만 주나

LRM은 **자기 agent 락을 갱신할 수 있을 때만** watchdog을 되감아요. 락 갱신은 pmxcfs 쓰기라서 quorum이 있어야 돼요. 연쇄는 이래요.

```
클러스터 네트워크 단절
  → 이 노드는 quorum을 잃음 (소수 쪽 파티션)
  → pmxcfs가 읽기 전용이 됨
  → LRM이 agent 락을 갱신하지 못함
  → LRM이 watchdog 되감기를 멈춤
  → watchdog 타이머 만료 → 노드 리셋 (관리자 가이드 기준 60초)
```

중요한 건, 이 노드가 **스스로 고장 났는지 알 필요가 없다**는 점이에요. "quorum이 없다"는 사실만으로 충분해요. 소수 쪽에 남은 노드는 자기가 정상이라고 생각하더라도 리셋돼요. 그래야 다수 쪽이 안심하고 VM을 켤 수 있으니까요.

단, 관리자 가이드에 따르면 **HA 서비스가 없는(LRM이 할 일이 없는) 노드는 quorum을 잃어도 리셋되지 않아요.** 지킬 서비스가 없으면 펜싱할 이유도 없으니까요. LRM은 서비스가 하나라도 배정되어야 watchdog을 **켜고(active)**, 할 일이 없으면 watchdog을 내려놓은 상태로 대기해요.

### 다수 쪽은 언제 VM을 켜나: 락의 시간 차이

다수 쪽의 마스터 CRM은 노드 A가 사라진 걸 알아도 바로 VM을 켜지 않아요. 대신 **A의 agent 락을 자기가 가져올 수 있을 때까지** 기다려요.

pmxcfs 락에는 만료 시간이 있어요. 락 주인이 갱신하지 않으면 **약 120초** 뒤 다른 노드가 가져갈 수 있어요. 여기서 설계의 핵심이 나와요.

> 💡 **watchdog 리셋(60초) < 락 만료(약 120초).** A가 마지막으로 락을 갱신한 순간부터 따져 보면, A는 그 뒤 60초 안에 watchdog에 리셋되고, 다수 쪽은 약 120초가 지나야 A의 락을 가져갈 수 있어요. 둘 사이에 1분쯤 여유가 있어요. 그래서 "A의 락을 얻었다"는 사실이 곧 "A는 이미 리셋됐다"는 증명이 돼요.

A가 정말 죽었든, 네트워크만 끊겼든 상관없어요. 어느 쪽이든 락이 풀릴 무렵에는 A의 watchdog이 이미 A를 리셋했어요. 이렇게 **외부와 통신하지 않고도** 펜싱을 보장해요. 대신 이 보장은 "watchdog이 제때 리셋한다"는 가정에 기대요. softdog를 쓰는데 커널이 통째로 멈춰 버리면 이 가정이 약해져요. 하드웨어 watchdog을 권장하는 이유예요.

![노드 장애부터 복구까지의 시간선](assets/31-ha-manager/fencing-timeline.png)

이 시간 차이 때문에 Proxmox HA의 장애 감지와 복구는 관리자 가이드 기준 **대략 2분**이 걸려요. 빠르지 않아요. 하지만 이 2분이 "VM이 두 개 뜨는 사고"를 막는 비용이에요.

## 서비스 상태 머신

CRM은 HA 리소스마다 상태를 관리해요. 관리자가 정하는 **요청 상태**와, CRM이 내부적으로 거치는 **실제 상태**가 있어요.

**요청 상태** (`resources.cfg`의 `state`): `started`, `stopped`, `disabled`, `ignored`

| 요청 상태 | 의미 |
|---|---|
| `started` | 실행 중이어야 함. 꺼져 있으면 LRM이 켬. 노드 장애 시 다른 노드에서 복구 |
| `stopped` | 꺼져 있어야 함. 하지만 HA 관리 대상이라 노드 장애 시 다른 노드로 **재배치**는 됨 |
| `disabled` | 꺼져 있고, 복구도 하지 않음. 오류 상태에서 빠져나올 때도 씀 |
| `ignored` | HA가 손을 뗌. 수동으로 다룰 때 씀 |

**내부 상태** (`ha-manager status`에 보이는 것)

![HA 서비스 상태 머신](assets/31-ha-manager/service-states.png)

| 상태 | 의미 |
|---|---|
| `queued` | 막 추가돼서 CRM이 아직 보지 못함 |
| `starting` / `started` | 시작 대기 중 / 실행 중 |
| `request_stop` / `stopping` / `stopped` | 정지 요청됨 / 정지 진행 / 정지 확인됨 |
| `migrate` | 다른 노드로 라이브 마이그레이션 중 |
| **`fence`** | 서비스가 있던 노드가 사라져서 **그 노드의 펜싱을 기다리는 중** |
| **`recovery`** | 펜싱이 확인돼서 **새 노드를 고르는 중** |
| `freeze` | 노드나 LRM 재시작 동안 손대지 않음 (재부팅 시 불필요한 복구 방지) |
| `error` | 재시도를 다 써서 사람이 개입해야 함 |
| `disabled` | 정지되고 비활성화됨 |

핵심 경로는 **started → fence → recovery → started(다른 노드)** 예요. `fence` 상태에서 머무는 시간이 바로 앞에서 본 "락 만료를 기다리는 시간"이에요. 이 상태를 건너뛰는 지름길은 없어요.

### 노드는 살아 있는데 VM이 안 켜질 때

노드 장애가 아니라 VM 자체가 시작에 실패하는 경우도 있어요. 이때는 두 숫자가 동작을 정해요.

- `max_restart` (기본 1): 같은 노드에서 다시 시작해 보는 횟수
- `max_relocate` (기본 1): 재시작을 다 쓴 뒤 다른 노드로 옮겨서 시도하는 횟수

둘 다 소진되면 `error` 상태가 돼요. 끝없이 재시작을 반복해서 클러스터를 흔드는 걸 막기 위해서예요.

## 어디로 복구할 것인가: 규칙

CRM은 복구할 노드를 고를 때 규칙을 따라요.

- **노드 선호도**: "이 VM은 노드 A를 가장 선호하고, 안 되면 B, 그다음 C" 같은 우선순위예요. 특정 노드 집합 밖으로 절대 나가지 못하게 제한할 수도 있어요(예: 라이선스가 특정 노드에 묶인 경우, 패스스루 장치가 특정 노드에만 있는 경우).
- **리소스 간 선호도**: "이 두 VM은 같은 노드에", "이 두 VM은 반드시 다른 노드에" 같은 관계예요. 이중화된 DB 두 대가 한 노드에 몰려 있으면, 그 노드 하나만 죽어도 둘 다 멈추니까요.

Proxmox VE 8까지는 이걸 **HA 그룹**(`/etc/pve/ha/groups.cfg`)으로 표현했어요. 최근 버전(Proxmox VE 9 계열)에서는 **그룹 대신 HA 규칙**(`/etc/pve/ha/rules.cfg`)으로 옮겨 가고 있는 것으로 알려져 있어요. 정확히 어느 버전부터 그룹이 폐기 예정인지는 이 글에서 확인하지 못했어요. 규칙에는 **node-affinity**(노드 선호도)와 **resource-affinity**(리소스 간 관계) 두 종류가 있어요. 개념은 같고, 표현이 더 일반화된 거예요. 사용하는 버전의 관리자 가이드에서 정확한 문법을 확인하세요.

선호도가 높은 노드가 돌아왔을 때 VM을 **되돌릴지(failback)** 도 선택이에요. 되돌리면 배치가 원래대로 깔끔해지지만, 노드가 불안정하게 오르내리면 VM이 계속 왔다 갔다 해요.

## 계획된 정지: 재부팅도 장애인가

노드를 업데이트하려고 재부팅할 때, HA가 이걸 장애로 보고 VM을 다른 데서 켜면 곤란해요. 이 동작은 `datacenter.cfg`의 `ha: shutdown_policy=<값>`으로 정해요.

| 정책 | 동작 |
|---|---|
| `conditional` (기본) | **종료**면 서비스를 멈춰서 다른 노드가 넘겨받게 하고, **재부팅**이면 freeze해서 같은 노드에서 다시 켬 |
| `freeze` | 항상 freeze. 노드가 돌아올 때까지 복구 안 함 |
| `failover` | 멈추고, 노드가 곧 돌아오지 않으면 다른 노드에서 복구 |
| `migrate` | 종료 전에 서비스를 다른 노드로 **라이브 마이그레이션** |

더 명시적인 방법은 **유지보수 모드**예요.

```bash
ha-manager crm-command node-maintenance enable pve1    # pve1의 HA 서비스를 다른 노드로 옮김
ha-manager crm-command node-maintenance disable pve1   # 해제. 원래 있던 서비스가 돌아옴
```

계획된 이동은 **라이브 마이그레이션**([30] 라이브 마이그레이션의 원리)이라서 VM이 꺼지지 않아요. 반면 장애 복구는 **다시 부팅**이에요. 죽은 노드의 메모리는 이미 사라졌으니까요. 이 차이를 꼭 기억해야 해요.

## 대가: HA가 해 주지 않는 것들

| HA가 해 주는 것 | HA가 해 주지 않는 것 |
|---|---|
| 노드가 죽으면 VM을 다른 노드에서 **다시 부팅** | 무중단. VM은 재부팅되고 메모리 상태는 사라짐 |
| QEMU 프로세스가 죽으면 다시 시작 | 게스트 안의 앱 장애 감지. 앱이 멈춰도 프로세스가 살아 있으면 모름 |
| 같은 VM이 두 번 뜨지 않게 펜싱 | 스토리지 이중화. 공유 스토리지가 죽으면 다 같이 멈춤 |
| 규칙에 따른 배치 | 수 초 이내 복구. 감지와 펜싱에 대략 2분 |

그리고 몇 가지 비용이 더 있어요.

- **quorum이 필수예요.** 2노드 클러스터에서 한 노드가 죽으면 남은 노드도 quorum을 잃어서 복구할 수 없어요. 3노드 이상이나 QDevice가 필요해요([28] Corosync와 quorum).
- **오탐도 펜싱돼요.** corosync 네트워크가 잠깐 불안정해서 quorum을 잃으면, 멀쩡한 노드가 리셋돼요. 그래서 **corosync 전용 네트워크**(가능하면 이중화)가 HA의 전제 조건이에요. 백업이나 마이그레이션 트래픽이 corosync 링크를 꽉 채우면 지연이 늘어 이런 일이 생길 수 있어요.
- **디스크는 모든 후보 노드에서 보여야 해요.** 공유 스토리지가 아니라 ZFS 복제(storage replication)를 쓰면 복구는 되지만, **마지막 복제 이후의 쓰기는 잃어요.**

## Proxmox에서는

| 파일 / 명령 | 역할 |
|---|---|
| `/etc/pve/ha/resources.cfg` | HA로 관리하는 리소스와 요청 상태, `max_restart`, `max_relocate` |
| `/etc/pve/ha/rules.cfg` | (최근 버전) node-affinity, resource-affinity 규칙 |
| `/etc/pve/ha/groups.cfg` | (PVE 8 이하) HA 그룹 |
| `/etc/pve/ha/manager_status` | 마스터 CRM이 쓰는 현재 상태와 지시 |
| `/etc/default/pve-ha-manager` | `WATCHDOG_MODULE` 등 watchdog 설정 |
| `datacenter.cfg`의 `ha:` | `shutdown_policy` |
| `pve-ha-crm`, `pve-ha-lrm`, `watchdog-mux` | 세 데몬 |

```bash
ha-manager add vm:100 --state started      # VM 100을 HA로 등록
ha-manager set vm:100 --state stopped      # 요청 상태 변경
ha-manager migrate vm:100 pve2             # HA를 통한 라이브 마이그레이션
ha-manager relocate vm:100 pve2            # 정지 후 다른 노드에서 시작
ha-manager remove vm:100                   # HA 관리에서 제외
```

HA로 관리되는 VM에 `qm start`, `qm stop`을 하면 직접 실행되지 않고 **HA로 요청이 넘어가요.** 그래서 "VM을 껐는데 다시 켜진다"면 HA 요청 상태가 `started`로 남아 있는 거예요.

## 직접 확인해 보기

```bash
# 1) 전체 상태 한눈에 보기
ha-manager status
```

이런 형태로 나와요. 지켜볼 줄은 네 종류예요.

- `quorum OK`: 이 노드가 quorum을 갖고 있는지
- `master <노드> (active, <시각>)`: 지금 마스터 CRM이 어느 노드인지
- `lrm <노드> (active|idle, <시각>)`: 노드별 LRM 상태. **active면 그 노드의 watchdog이 켜져 있다**는 뜻이에요. idle이면 할 일이 없어서 watchdog을 내려놓은 상태예요.
- `service vm:100 (<노드>, started)`: 서비스별 위치와 내부 상태

시각이 계속 갱신되는지도 보세요. 멈춰 있으면 그 데몬이 락을 갱신하지 못하고 있다는 뜻이에요.

```bash
# 2) watchdog이 무엇인지
systemctl status watchdog-mux
lsmod | grep -E 'softdog|wdt'
#   → softdog가 보이면 소프트웨어 watchdog, iTCO_wdt 같은 이름이면 하드웨어 watchdog

# 3) CRM이 쓰는 지시서 원본 (JSON)
cat /etc/pve/ha/manager_status

# 4) 결정 과정의 로그
journalctl -u pve-ha-crm -u pve-ha-lrm --since "10 min ago"
#   → 서비스 상태 전이(started → fence → recovery ...)가 로그에 남아요
```

**실험 추천 (테스트 클러스터에서만): 고립된 노드가 스스로 죽는 걸 보기.** 3노드 테스트 클러스터에서 HA VM이 도는 노드의 **corosync 네트워크만** 끊어 보세요. 다른 노드에서 `ha-manager status`를 반복해서 보면, 서비스가 `fence` → `recovery` → 다른 노드에서 `started`로 바뀌는 걸 볼 수 있어요. 동시에 고립된 노드의 콘솔을 보면, 네트워크 말고는 멀쩡한데도 일정 시간 뒤 **리셋되는** 걸 볼 수 있어요. 이게 자기 펜싱이에요. 처음 끊은 시각부터 VM이 다시 켜질 때까지 시간을 재 보면 "왜 2분인가"가 체감돼요.

## 정리

- 노드가 응답하지 않는 이유는 구분할 수 없어요. 그래서 HA는 **다시 켜기 전에 반드시 펜싱**해요. 안 그러면 같은 디스크에 VM 두 개가 써서 데이터가 깨져요.
- Proxmox는 **자기 펜싱**을 써요. quorum을 잃은 노드는 락을 갱신하지 못하고, watchdog 되감기를 멈춰서 스스로 리셋돼요.
- **락 만료 시간 > watchdog 시간**이라서, 다수 쪽이 락을 얻었다는 사실이 곧 펜싱 완료의 증명이에요. 이 차이 때문에 복구에 대략 2분이 걸려요.
- **CRM**(마스터 하나)이 결정하고 **LRM**(노드마다)이 실행하며, 둘은 pmxcfs 파일과 락으로 대화해요.
- HA 복구는 **재부팅**이에요. 무중단 이동은 계획된 라이브 마이그레이션뿐이에요.

## 더 읽을거리

- Proxmox VE 관리자 가이드: High Availability 장 (CRM/LRM, 펜싱, 서비스 상태, 규칙, shutdown policy)
- Linux 커널 문서: *The Linux Watchdog driver API* (Documentation/watchdog)
- Linux-HA / Pacemaker 문서의 펜싱(STONITH) 설명: 외부 펜싱과 비교할 때

## 관련 글

- 선수 지식: [B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft
- [28] 과반수가 아니면 아무것도 못 한다: Corosync와 quorum
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지


---

# 058. Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지

> 분류: 가상화 · 본편 32 · 원문(티스토리): https://nyam-dh.tistory.com/103

> **한 줄 요약**: Ceph는 "이 데이터가 어디 있지?"를 중앙 서버에 **물어보지 않고**, 모든 클라이언트가 **같은 공식(CRUSH)으로 직접 계산**하게 만든 분산 스토리지예요. 객체 → PG → OSD라는 두 번의 사상(mapping)과, 주(primary) OSD가 복제를 책임지는 쓰기 경로를 이해하면 Ceph의 거의 모든 동작이 설명돼요.

## 이 글에서 답할 질문

- 수백 개 디스크에 흩어진 데이터의 위치를 Ceph는 어떻게 아나요? 왜 위치 테이블이 없나요?
- PG(Placement Group)는 왜 필요한가요? 객체를 바로 디스크에 배치하면 안 되나요?
- `size 3, min_size 2`는 정확히 무엇을 보장하나요? 왜 `min_size 1`은 위험한가요?
- VM 디스크(RBD)는 RADOS 위에서 어떤 모양으로 저장되나요? 복제와 이레이저 코딩은 무엇을 맞바꾸나요?

## 💡 비유로 먼저 잡기

**주소 체계가 완벽한 도시의 우편 배달**을 떠올려 보세요.

- 보통의 창고는 "이 물건은 3번 선반에 있음"이라는 **장부**가 있어야 물건을 찾아요. 장부를 관리하는 사람이 바쁘면 모두가 기다려요.
- 이 도시는 장부가 없어요. 대신 **"이름을 넣으면 주소가 나오는 공식"** 과 **도시 지도**를 모두가 갖고 있어요. 누구든 직접 계산해서 바로 찾아가요.
- 지도가 바뀌면(건물이 새로 생기거나 무너지면) 지도만 새로 나눠 주면 돼요. 공식은 그대로예요.

여기서 공식은 CRUSH, 지도는 클러스터 맵(MON이 관리), 건물은 OSD예요. 비유가 깨지는 지점은 "복사본"이에요. Ceph는 물건 하나를 **여러 건물에 동시에** 보관하고, 그중 한 건물(primary)이 나머지에 복사를 책임져요.

## 문제: 공유 스토리지가 필요한데, 중앙은 싫다

라이브 마이그레이션과 HA는 **모든 노드가 같은 디스크를 볼 수 있어야** 제대로 동작해요([30] 라이브 마이그레이션의 원리, [31] HA Manager). 전통적인 답은 SAN이나 NAS 같은 **중앙 스토리지**예요. 하지만 이건 세 가지 한계가 있어요.

| 한계 | 설명 |
|---|---|
| 단일 장애점 | 스토리지 장비(또는 컨트롤러 쌍)가 멈추면 모든 VM이 멈춰요 |
| 확장 한계 | 용량과 성능을 늘리려면 더 큰 장비로 바꿔야 해요(scale-up) |
| 비용 | 전용 하드웨어와 라이선스 |

**분산 스토리지**는 여러 서버의 로컬 디스크를 묶어서 하나의 스토리지처럼 쓰는 방식이에요. 서버를 추가하면 용량과 성능이 같이 늘어요(scale-out). 그런데 여기서 근본적인 질문이 생겨요.

> 💡 **데이터 조각이 수백만 개, 디스크가 수백 개라면, 어떤 조각이 어떤 디스크에 있는지 누가 기억하나?**

가장 쉬운 답은 **메타데이터 서버**예요. "객체 X는 디스크 17, 42, 88에 있음" 같은 테이블을 한 곳에서 관리하는 거예요. 하지만 모든 읽기·쓰기가 이 서버를 거쳐야 하니 **병목이자 단일 장애점**이 돼요. 그래서 이 서버를 또 이중화하고 샤딩해야 하고, 시스템이 복잡해져요.

Ceph의 답은 이 테이블을 **없애는 것**이에요. 위치는 저장하지 않고 **계산**해요. 2006년 Sage Weil 등이 발표한 *CRUSH: Controlled, Scalable, Decentralized Placement of Replicated Data*(SC '06)가 그 공식이고, 같은 연구 그룹의 *RADOS*(2007) 논문이 그 위의 객체 저장소예요.

## RADOS와 세 종류의 데몬

Ceph의 바닥은 **RADOS(Reliable Autonomic Distributed Object Store)** 예요. RADOS가 저장하는 단위는 **객체(object)** 하나뿐이에요. 객체는 이름, 데이터(바이트), 약간의 메타데이터로 이뤄져요. 객체는 **풀(pool)** 이라는 이름 공간에 들어가요. 디렉터리 계층은 없어요.

VM 디스크(RBD), 파일시스템(CephFS), S3 호환 저장소(RGW)는 모두 **RADOS 객체 위에 만든 인터페이스**예요. Proxmox VM 디스크는 RBD를 써요.

| 데몬 | 개수 | 역할 |
|---|---|---|
| **MON** (Monitor) | 보통 3개 (홀수) | **클러스터 맵**의 정본을 관리. MON 지도(monmap), OSD 지도(osdmap), CRUSH 지도 등. MON끼리 Paxos 합의로 맵을 갱신하고, 과반이 살아 있어야 동작 |
| **OSD** (Object Storage Daemon) | **디스크 하나당 하나** | 객체를 실제로 저장. 복제, 장애 복구, 다른 OSD와의 생존 확인(heartbeat), 데이터 검사(scrub)까지 직접 함 |
| **MGR** (Manager) | 1개 활성 + 대기 | 통계 수집, 대시보드, PG 자동 조정(autoscaler), 데이터 균형(balancer) 같은 부가 기능 |
| MDS (Metadata Server) | CephFS를 쓸 때만 | 파일시스템의 디렉터리와 파일 메타데이터. **RBD에는 필요 없음** |

중요한 건 **MON이 데이터 경로에 없다**는 점이에요. MON은 "지도"만 나눠 줘요. 클라이언트는 지도를 한 번 받아 두면, 이후 읽기·쓰기는 **OSD와 직접** 해요. 지도가 바뀔 때(OSD가 죽거나 추가될 때)만 새 지도를 받아요. 이게 중앙 메타데이터 서버와의 결정적 차이예요.

MON이 과반을 이뤄야 하는 이유는 [28] Corosync와 quorum과 같아요. 맵이 두 갈래로 갈라지면, 서로 다른 지도를 받은 클라이언트가 서로 다른 OSD에 쓰게 되니까요.

## 위치 계산: 객체 → PG → OSD

Ceph에서 클라이언트가 객체 하나를 읽거나 쓸 때 거치는 계산은 두 단계예요.

![객체가 OSD에 도착하기까지의 두 단계 사상](assets/32-ceph-basics/object-pg-osd.png)

### 1단계: 객체 → PG (해시)

```
PG ID = 풀 ID . (hash(객체 이름) mod pg_num)

예) 풀 ID 3, pg_num 128, hash("rbd_data.1a2b.0000000000000005") mod 128 = 0x2c
    → PG 3.2c
```

객체 이름을 해시해서 풀의 PG 개수로 나눈 나머지예요. (실제로는 단순 mod 대신 **stable_mod**라는 변형된 나머지 연산을 써요. pg_num이 2의 거듭제곱이 아닐 때도 고르게 나뉘고, pg_num을 늘릴 때 기존 PG가 깔끔하게 둘로 쪼개지도록 만든 연산이에요.) 누구든 같은 이름이면 같은 PG가 나와요.

### 2단계: PG → OSD 목록 (CRUSH)

```
CRUSH(PG ID, CRUSH 지도, 규칙) → [OSD.7, OSD.2, OSD.11]
                                    ↑ 첫 번째가 primary
```

CRUSH는 PG ID와 클러스터 지도를 넣으면 **OSD 목록**을 돌려주는 결정적(deterministic) 함수예요. 같은 입력이면 어디서 계산하든 같은 답이 나와요. 목록의 **첫 번째 OSD가 primary**이고, 그 PG의 모든 읽기·쓰기를 책임져요.

> 📌 **up set과 acting set**: **up set**은 CRUSH가 지금 지도로 계산한 "있어야 할" OSD 목록이에요. **acting set**은 그 PG를 **실제로 서비스하고 있는** OSD 목록이에요. 평소에는 둘이 같아요. 새로 들어온 OSD가 아직 데이터를 다 받지 못했을 때처럼, 잠시 예전 OSD가 대신 서비스하면(pg_temp) 둘이 달라져요.

### 왜 중간에 PG를 두나

객체를 CRUSH로 바로 OSD에 매핑해도 계산은 돼요. 그런데도 PG라는 중간 단계를 두는 이유가 있어요.

- **관리 단위를 줄이려고**: 객체는 수억 개일 수 있어요. 장애 복구 때 "어떤 객체가 어디 복사본이 부족한지"를 객체 단위로 추적하면 감당이 안 돼요. PG는 수천 개 수준이에요. OSD들은 **PG 단위로** 서로의 상태를 맞추고(peering), 복구하고, 검사해요.
- **지도가 바뀔 때 계산량을 줄이려고**: OSD 하나가 죽으면 "영향받는 PG 목록"만 다시 계산하면 돼요.

그래서 PG 수는 트레이드오프예요.

| PG가 너무 적으면 | PG가 너무 많으면 |
|---|---|
| 데이터가 OSD에 고르게 퍼지지 않음. 어떤 디스크는 꽉 차고 어떤 디스크는 놂 | PG마다 OSD의 메모리·CPU·peering 비용이 듦 |
| 복구할 때 참여하는 OSD가 적어서 느림 | 장애 시 peering할 PG가 많아짐 |

Ceph는 OSD 하나당 대략 100개 안팎의 PG(복제본 포함)를 목표로 삼아요. 현재 릴리스(Reef, Squid, Tentacle) 기준 `mon_target_pg_per_osd` 기본값이 100이에요. 개발 브랜치에서는 200으로 올라가 있어서, 이후 릴리스에서는 달라질 수 있어요. 요즘은 MGR의 **PG autoscaler**가 풀의 데이터 양을 보고 pg_num을 추천하거나 자동으로 조정해요.

## CRUSH: 장애 영역을 아는 의사 난수

CRUSH는 그냥 해시가 아니에요. **클러스터의 물리적 구조**를 알아요.

### CRUSH 지도: 계층과 가중치

```
root default
├── host pve1
│   ├── osd.0  (weight 3.64)   ← 대략 TiB 단위 용량
│   └── osd.1  (weight 3.64)
├── host pve2
│   ├── osd.2  (weight 3.64)
│   └── osd.3  (weight 3.64)
└── host pve3
    ├── osd.4  (weight 3.64)
    └── osd.5  (weight 3.64)
```

계층은 더 깊을 수 있어요. 데이터센터 → 랙 → 호스트 → OSD처럼요. 각 OSD에는 보통 용량에 비례하는 **가중치**가 있어서 큰 디스크가 더 많은 PG를 받아요.

### 규칙: 장애 영역(failure domain)

CRUSH 규칙은 "어느 계층에서 서로 다른 것을 고를지"를 정해요. Proxmox가 만드는 기본 복제 규칙은 **호스트 단위**예요. 즉 **복제본 3개는 반드시 서로 다른 호스트**에 놓여요. 같은 호스트의 디스크 두 개에 복제본 두 개가 놓이면, 그 호스트 하나만 죽어도 두 복제본을 동시에 잃으니까요. 랙 단위로 바꾸면 랙 전원이 나가도 버틸 수 있어요.

**장치 클래스(device class)** 도 규칙에 넣을 수 있어요. OSD마다 `hdd`, `ssd`, `nvme` 같은 클래스가 붙어 있어서, "이 풀은 SSD에만" 같은 규칙을 만들 수 있어요.

### 지도가 바뀔 때 조금만 움직인다

CRUSH의 중요한 성질은 **지도가 바뀌어도 꼭 옮겨야 할 데이터만 옮긴다**는 거예요. 단순한 `hash mod OSD 수` 방식이면 OSD 하나를 추가하는 순간 거의 모든 데이터의 위치가 바뀌어요. CRUSH(현재 기본 버킷 알고리즘은 straw2)는 각 후보에 대해 독립적인 "추첨"을 해서 가장 큰 값을 고르기 때문에, OSD 하나가 추가되면 **그 OSD가 이긴 추첨분만** 옮겨 가요. 대략 그 OSD가 가져갈 몫만큼만 움직여요.

예를 들어 가중치가 같은 OSD 3개에 4번째 OSD를 더하면, 각 PG에서 새 OSD가 추첨에 이길 확률은 약 1/4이에요. 그러니 PG의 약 1/4만 새 OSD로 옮겨 가고, 나머지 3/4는 원래 자리에 그대로 있어요. 기존 OSD끼리 데이터를 주고받는 일은 거의 없어요.

## 쓰기와 읽기의 경로

![RBD 쓰기 경로: primary OSD가 복제를 책임진다](assets/32-ceph-basics/write-path.png)

VM이 디스크에 4 KiB를 쓰면 이렇게 흘러가요.

1. **게스트 → QEMU**: 게스트의 virtio 디스크 요청이 QEMU에 도착해요([18] 디스크 I/O 경로).
2. **QEMU의 librbd**: "디스크의 이 오프셋은 몇 번째 RADOS 객체인가"를 계산해요(RBD 구조는 아래에서 봐요). 객체 이름 → PG → CRUSH로 primary OSD를 **직접 계산**해요. MON에게 묻지 않아요.
3. **primary OSD**: 요청을 받아 자기 디스크(BlueStore)에 쓰는 동시에, acting set의 **나머지 OSD들에게 같은 쓰기를 전달**해요.
4. **replica OSD들**: 각자 쓰고 primary에게 완료를 알려요.
5. **primary → 클라이언트**: acting set의 **모든** OSD가 커밋하면 그제야 클라이언트에 "완료"를 보내요.

이 구조를 **primary-copy 복제**라고 해요. 클라이언트는 복제본 수와 상관없이 **한 번만** 보내요. 복제 트래픽은 OSD끼리 주고받아요. 그래서 Ceph는 **public 네트워크**(클라이언트 ↔ OSD)와 **cluster 네트워크**(OSD ↔ OSD 복제·복구)를 나눌 수 있어요.

"모두 커밋한 뒤 완료"라는 점이 중요해요. 덕분에 완료를 받은 데이터는 언제나 모든 복제본에 있어요(강한 일관성). 대신 쓰기 지연은 **가장 느린 복제본**이 정해요. 네트워크 왕복 두 번(클라이언트→primary, primary→replica)과 디스크 커밋이 포함되니, 로컬 NVMe보다 지연이 클 수밖에 없어요.

읽기는 기본적으로 **primary에서만** 해요. primary는 자기가 가진 데이터가 최신임을 알기 때문이에요.

### BlueStore: OSD가 디스크에 쓰는 방식

요즘 OSD는 **BlueStore**로 디스크를 직접 다뤄요. 파일시스템 없이 블록 장치에 데이터를 쓰고, 메타데이터(어떤 객체가 디스크 어디에 있는지)는 내장된 RocksDB에 넣어요. 그래서 HDD OSD의 경우 RocksDB의 DB와 WAL만 **빠른 SSD/NVMe에 따로** 둬서 작은 쓰기 지연을 줄이는 구성이 흔해요.

- **WAL(Write-Ahead Log)**: RocksDB가 변경 내용을 먼저 순서대로 적는 로그예요. 작은 쓰기도 여기에 먼저 적고 완료를 알릴 수 있어서 지연이 줄어요.
- **DB**: RocksDB의 본체예요. 객체 이름 → 디스크 위치, 체크섬 같은 메타데이터가 들어 있어요. 읽기·쓰기마다 조회하니 빠른 장치에 있을수록 좋아요.
 BlueStore는 데이터마다 **체크섬**을 저장해서 읽을 때 손상(bit rot)을 감지해요. 주기적인 **scrub**(메타데이터 비교)과 **deep-scrub**(데이터까지 비교)이 복제본끼리 내용이 같은지도 확인해요.

## size와 min_size: 무엇을 보장하나

복제 풀에는 두 숫자가 있어요. Proxmox 기본값은 **size 3, min_size 2**예요.

- **size**: 복제본 개수. 3이면 OSD 3개(서로 다른 호스트)에 저장해요.
- **min_size**: **I/O를 허용하는 최소 복제본 수.** 살아 있는 복제본이 이보다 적으면 그 PG는 **I/O를 멈춰요.**

왜 일부러 멈출까요? 시나리오를 보면 알 수 있어요.

| 상황 (size 3) | min_size 2 | min_size 1 |
|---|---|---|
| OSD 1개 다운 → 복제본 2개 | 정상 I/O, 백그라운드 복구 | 정상 I/O |
| OSD 2개 다운 → 복제본 1개 | **I/O 정지** (데이터 보호) | I/O 계속 → 이 사이의 쓰기는 **복제본 1개에만** 존재 |
| 그 마지막 OSD마저 죽으면 | 정지 전까지의 데이터는 다른 두 OSD가 돌아오면 복구됨 | 정지 이후 쓴 데이터는 **영구 손실** |

min_size 1은 "가용성"을 위해 "내구성"을 버리는 선택이에요. 복제본이 하나뿐인 순간에 받은 쓰기는 그 디스크가 죽으면 끝이에요. 게다가 나중에 다른 OSD가 돌아왔을 때 어느 쪽이 최신인지 판단이 꼬일 수 있어요. 그래서 Proxmox 관리자 가이드는 **min_size를 1로 두지 말라**고 명시해요. 같은 이유로 size 2도 권장되지 않아요. 디스크 하나가 죽는 순간 이미 min_size 경계에 서게 되니까요.

### OSD가 죽으면 일어나는 일

1. 다른 OSD들이 heartbeat 응답이 없는 걸 알아채고 MON에 보고해요.
2. MON이 그 OSD를 **down**으로 표시하고 새 osdmap을 배포해요. 영향받는 PG는 **degraded**(복제본 부족) 상태로 I/O를 계속해요(min_size 이상이면).
3. 일정 시간이 지나도 돌아오지 않으면 MON이 그 OSD를 **out**으로 표시해요. out은 "CRUSH 계산에서 빼라"는 뜻이에요.
4. CRUSH가 그 PG들의 새 위치를 계산하고, 남은 OSD들이 **복구(recovery/backfill)** 를 시작해요. 이때 cluster 네트워크와 디스크가 바빠져요.

![OSD 장애 뒤의 타임라인: down → out → backfill](assets/32-ceph-basics/failure-timeline.png)

`ceph -s`에 보이는 PG 상태 이름을 정리하면 이래요.

| 상태 | 뜻 |
|---|---|
| **peering** | acting set의 OSD들이 "누가 어떤 쓰기까지 가졌나"를 맞추는 중. 끝나기 전에는 I/O를 받지 않아요 |
| **degraded** | 일부 객체의 복제본이 size보다 적음 |
| **undersized** | acting set의 OSD 수 자체가 size보다 적음 (예: 3개여야 하는데 2개) |
| **recovery** | 잠깐 빠졌던 OSD에 그동안 바뀐 객체만 골라서 맞추는 복구 (PG 로그 기반) |
| **backfill** | 새로 배정된 OSD에 PG 전체를 처음부터 복사하는 복구 |

down과 out을 나누는 이유는, 재부팅처럼 **잠깐** 사라지는 경우에 대규모 데이터 이동을 피하려는 거예요. 계획된 유지보수 때는 `noout` 플래그로 out 처리를 막기도 해요.

## RBD: VM 디스크가 객체가 되는 방식

**RBD(RADOS Block Device)** 는 블록 장치(디스크)를 RADOS 객체 여러 개로 쪼개서 저장해요.

```
VM 디스크 vm-100-disk-0 (32 GiB)
  = 객체 크기 4 MiB(기본)로 잘라서
  rbd_data.<이미지ID>.0000000000000000   ← 오프셋 0 ~ 4 MiB
  rbd_data.<이미지ID>.0000000000000001   ← 4 ~ 8 MiB
  ...
  rbd_data.<이미지ID>.0000000000001fff   ← 마지막 조각
  + rbd_header.<이미지ID>                ← 크기, 기능, 스냅샷 목록 등 메타데이터
```

- 디스크 오프셋 ÷ 객체 크기 = 객체 번호. librbd는 이 계산만으로 객체 이름을 알아요.
- **씬 프로비저닝**: 한 번도 쓰지 않은 구간의 객체는 아예 만들어지지 않아요. 32 GiB 디스크라도 처음엔 거의 공간을 안 써요.
- 디스크 하나가 수천 개 객체로 나뉘고, 각 객체는 서로 다른 PG에 해시되니 **한 VM 디스크의 I/O가 클러스터 전체 OSD에 퍼져요.** 이게 Ceph의 병렬성의 원천이에요.
- 스냅샷과 클론은 RADOS의 객체 스냅샷 기능 위에서 동작해요([19] 스냅샷의 실제 동작).

### librbd vs krbd

| | librbd | krbd |
|---|---|---|
| 위치 | QEMU 프로세스 안의 라이브러리(사용자 공간) | 리눅스 커널 모듈. `/dev/rbdX` 장치로 나타남 |
| 기능 | 최신 RBD 기능을 빠르게 지원 | 커널 버전에 따라 기능 지원이 늦을 수 있음 |
| 쓰는 곳 | Proxmox VM의 기본 | Proxmox LXC 컨테이너(커널 블록 장치가 필요), 또는 storage.cfg에서 `krbd 1`을 켠 VM |

## 복제 vs 이레이저 코딩

이레이저 코딩(EC)은 데이터를 **k개 조각**으로 나누고, 그걸로 **m개의 패리티 조각**을 계산해서 **k+m개 OSD**에 나눠 저장해요. 아무 m개를 잃어도 나머지 k개로 원본을 복원할 수 있어요. RAID 5/6을 클러스터 규모로 일반화한 거예요.

![복제와 이레이저 코딩의 비교](assets/32-ceph-basics/replica-vs-ec.png)

| | 복제 (size 3) | EC (k=4, m=2) |
|---|---|---|
| 1 GiB 저장 시 원시 용량 | 3 GiB | 1.5 GiB |
| 사용 효율 | 약 33% | 약 67% |
| 견딜 수 있는 장애 | OSD(호스트) 2개 | OSD(호스트) 2개 |
| 필요한 장애 영역 수 | 최소 3 | 최소 6 (k+m) |
| 작은 쓰기 | 복제본에 그대로 씀 | 조각 일부를 고치려면 **읽고-계산하고-다시 씀** |
| CPU | 적음 | 인코딩·디코딩 비용 |
| 복구 | 남은 복제본에서 복사 | k개 조각을 읽어서 다시 계산 |

EC는 **용량**을 얻고 **지연과 CPU**를 잃어요. VM 디스크는 작은 임의 쓰기가 많아서 EC와 궁합이 좋지 않아요. 대용량 순차 데이터(백업, 미디어)에 어울려요.

RBD를 EC 풀에 두려면 조건이 있어요. EC 풀이 부분 덮어쓰기를 허용해야 하고(풀 옵션 `allow_ec_overwrites`를 켬), RBD의 메타데이터(헤더, 객체 맵 등)는 EC를 지원하지 않는 연산을 쓰기 때문에 **복제 풀**에 둬야 해요. 그래서 Proxmox에서 `pveceph pool create <이름> --erasure-coding k=2,m=1`로 만들면 **`<이름>-data`(EC)와 `<이름>-metadata`(복제) 두 풀**이 함께 생겨요.

## 대가: Ceph가 공짜가 아닌 이유

- **최소 규모**: 호스트 단위 장애 영역으로 size 3을 쓰려면 최소 3노드가 필요해요. 3노드에서 하나가 죽으면 복제본을 다시 3개로 맞출 곳이 없어서, 그 노드가 돌아올 때까지 degraded 상태로 버텨요. 관리자 가이드는 노드당 OSD를 고르게, 전체로는 더 많은 OSD를 권장해요.
- **네트워크**: 모든 쓰기가 네트워크를 최소 두 번 건너요. 관리자 가이드는 최소 10 Gbps, 가능하면 전용 네트워크를 권해요. 복구 중에는 이 네트워크가 꽉 찰 수 있어요.
- **메모리와 CPU**: OSD 데몬은 기본 4 GiB 정도의 메모리 목표(`osd_memory_target`)를 가져요. 여기에 여유분과 MON·MGR 몫까지 생각하면 OSD 수만큼 메모리를 넉넉히 잡아야 해요. VM에 줄 자원을 Ceph가 가져가요.
- **지연**: 로컬 NVMe보다 쓰기 지연이 커요. 대신 수평 확장과 장애 내성을 얻어요.
- **RAID 컨트롤러 금지**: Ceph가 디스크를 직접 봐야 장애를 정확히 알 수 있어요. HBA를 쓰라고 권해요.

## Proxmox에서는

Proxmox는 Ceph를 **하이퍼컨버지드(HCI)** 방식으로 통합해요. 같은 노드가 VM도 돌리고 OSD도 돌려요.

```bash
pveceph install                                  # Ceph 패키지 설치
pveceph init --network 10.10.10.0/24             # /etc/pve/ceph.conf 생성 (public 네트워크)
pveceph mon create                               # 이 노드에 MON 생성 (보통 3개 노드에서)
pveceph mgr create                               # MGR 생성
pveceph osd create /dev/sdb                      # 디스크 하나를 BlueStore OSD로
pveceph osd create /dev/sdc -db_dev /dev/nvme0n1 # DB를 빠른 장치에 분리
pveceph pool create vmpool --add_storages        # 풀 생성 + Proxmox 스토리지로 등록
```

- `ceph.conf`가 `/etc/pve/` 안에 있어서 pmxcfs로 모든 노드에 자동 배포돼요([29] pmxcfs: /etc/pve의 비밀).
- 풀 기본값은 size 3, min_size 2예요.
- `--add_storages`를 주면 `/etc/pve/storage.cfg`에 `rbd` 타입 스토리지가 추가돼요([16] Proxmox 스토리지 모델). 여기에 `krbd` 옵션을 켜면 VM도 커널 RBD를 써요.

## 직접 확인해 보기

```bash
# 1) 클러스터 건강 상태
ceph -s
```

이런 형태로 나와요. 볼 곳은 이래요.
- `health`: `HEALTH_OK`, `HEALTH_WARN`, `HEALTH_ERR`. WARN이면 아래에 이유가 나와요.
- `mon`: MON 개수와 quorum에 든 MON
- `osd`: 전체 OSD 수, **up**(살아 있음) 수, **in**(CRUSH 계산에 포함) 수
- `pgs`: PG 상태별 개수. 모두 `active+clean`이면 정상이에요. `degraded`, `undersized`, `backfilling`, `peering` 등이 보이면 복구 중이에요.

```bash
# 2) CRUSH 계층과 OSD 상태
ceph osd tree
#   → root / host / osd 계층, 각 OSD의 WEIGHT(용량 가중치), STATUS(up/down), REWEIGHT
ceph osd df tree
#   → OSD별 사용률과 PG 수. 사용률이 크게 차이 나면 PG 분포가 고르지 않다는 뜻

# 3) 풀 설정
ceph osd pool ls detail
#   → 풀마다 size, min_size, pg_num, crush_rule, autoscale 모드
```

```bash
# 4) VM 디스크가 RADOS 객체로 어떻게 보이는지
rbd ls vmpool                          # vm-100-disk-0 같은 이미지 목록
rbd info vmpool/vm-100-disk-0
#   → size, order 22 (4 MiB objects), block_name_prefix: rbd_data.<ID> 같은 줄을 봐요
rados -p vmpool ls | grep rbd_data | head
#   → 실제로 존재하는 데이터 객체. 쓴 적 있는 구간만 있어요 (씬 프로비저닝)
```

```bash
# 5) 위치 계산을 눈으로 보기: 이 객체는 어느 PG, 어느 OSD에?
ceph osd map vmpool rbd_data.<ID>.0000000000000000
#   → "pg 3.2c ... up ([7,2,11], p7) acting ([7,2,11], p7)" 같은 형태
#     PG ID, acting set의 OSD 목록, 그리고 p 뒤의 숫자가 primary OSD예요
```

`ceph osd map`은 존재하지 않는 객체 이름을 넣어도 답을 줘요. **위치는 저장된 게 아니라 계산된 것**이라는 증거예요. 이 글에서 가장 보여 주고 싶은 명령이에요.

**실험 추천 (테스트 클러스터에서만):** OSD 하나를 멈추고(`systemctl stop ceph-osd@<id>`) `ceph -s`를 반복해서 보세요. PG가 `active+undersized+degraded`로 바뀌고, 일정 시간 뒤 out 처리되면 `backfilling`이 시작되는 걸 볼 수 있어요. 앞에서 본 `ceph osd map`을 다시 실행하면 acting set에서 그 OSD가 빠지고 다른 OSD가 들어온 것도 확인할 수 있어요.

## 정리

- Ceph는 위치 테이블 대신 **계산**으로 데이터를 찾아요. 객체 → (해시) → PG → (CRUSH) → OSD 목록.
- **MON**은 지도만 관리하고 데이터 경로에 없어요. 클라이언트는 **OSD와 직접** 통신해요.
- **PG**는 수억 개 객체를 수천 개 관리 단위로 묶어서 복구와 peering을 감당 가능하게 만들어요.
- 쓰기는 **primary OSD**가 받아서 복제본에 전달하고, **모두 커밋해야** 완료예요. `min_size`는 복제본이 부족할 때 I/O를 멈춰 내구성을 지켜요.
- **RBD**는 디스크를 4 MiB 객체들로 쪼개 클러스터 전체에 퍼뜨려요. EC는 용량을 얻는 대신 작은 쓰기 지연과 CPU를 잃어요.

## 더 읽을거리

- S. Weil et al., *CRUSH: Controlled, Scalable, Decentralized Placement of Replicated Data*, SC 2006
- S. Weil et al., *RADOS: A Scalable, Reliable Storage Service for Petabyte-scale Storage Clusters*, PDSW 2007
- S. Weil et al., *Ceph: A Scalable, High-Performance Distributed File System*, OSDI 2006
- Ceph 공식 문서 (docs.ceph.com): Architecture, Placement Groups, CRUSH Maps, Erasure Code
- Proxmox VE 관리자 가이드: Deploy Hyper-Converged Ceph Cluster (pveceph 장)

## 관련 글

- 선수 지식: [B07] RAID와 이레이저 코딩 / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write / [B09] 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft
- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [19] 스냅샷은 복사가 아니다
- [28] 과반수가 아니면 아무것도 못 한다: Corosync와 quorum
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [31] Proxmox HA: 죽은 노드를 확실히 죽이는 법


---

# 059. PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법

> 분류: 가상화 · 본편 33 · 원문(티스토리): https://nyam-dh.tistory.com/104

> **한 줄 요약**: 진짜 장치를 VM에 넘겨줄 때의 핵심 문제는 **DMA**예요. 장치는 CPU를 거치지 않고 메모리에 직접 쓰니까요. **IOMMU**가 장치의 메모리 접근을 VM의 메모리 안으로 가두고, **VFIO**가 그 장치를 QEMU에 안전하게 넘겨요. **SR-IOV**는 장치 하나를 하드웨어 수준에서 여러 개로 쪼개서, 이 방식을 여러 VM이 나눠 쓰게 해요.

## 이 글에서 답할 질문

- 장치를 그냥 VM에 연결하면 왜 안 될까요? DMA가 왜 문제일까요?
- IOMMU group은 무엇이고, 왜 "그룹 단위로만" 넘길 수 있을까요?
- 패스스루한 VM은 왜 메모리 풍선(ballooning)도, 라이브 마이그레이션도 안 될까요?
- SR-IOV의 VF, vGPU의 mdev는 통째 패스스루와 무엇이 다를까요?

## 💡 비유로 먼저 잡기

**호텔 객실의 룸서비스**를 떠올려 보세요.

- 에뮬레이션과 virtio는 **프런트를 거치는 주문**이에요. 손님(게스트)이 프런트(하이퍼바이저)에 말하면, 프런트가 주방(진짜 장치)에 전달해요. 안전하지만 한 단계를 더 거쳐요([05] KVM과 QEMU, I/O 가상화).
- 패스스루는 **손님 방에 전용 주방을 붙여 주는 것**이에요. 빠르지만, 주방 직원(장치)이 호텔 복도를 마음대로 돌아다니며 **아무 방에나 음식을 배달**할 수 있으면 큰일이에요.
- 그래서 **이 방 문만 열리는 출입 카드**(IOMMU)를 직원에게 줘요. 직원은 그 방 안에서만 움직일 수 있어요.
- SR-IOV는 큰 주방 하나를 **칸막이로 나눠** 여러 방에 하나씩 붙여 주는 거예요.

비유가 깨지는 지점은 "출입 카드의 대가"예요. IOMMU는 직원이 배달할 방의 **모든 위치를 미리 고정**해 두길 요구해요. 그래서 방의 크기를 마음대로 줄였다 늘렸다(ballooning) 할 수 없게 돼요.

## 문제: 장치는 CPU를 거치지 않는다

### 에뮬레이션과 virtio의 한계

[05] KVM과 QEMU, I/O 가상화에서 본 것처럼, 에뮬레이션과 virtio는 모두 **호스트 소프트웨어가 중간에서** 요청을 받아 진짜 장치로 전달해요. virtio는 이 비용을 크게 줄였지만 없앨 수는 없어요. 그리고 근본적인 한계가 있어요.

- **기능**: GPU의 3D 가속이나 CUDA, 특수한 하드웨어 기능(암호화 가속기, 캡처 카드, HBA)은 "흉내"로는 제공할 수 없어요. 게스트가 진짜 장치의 드라이버를 써야 해요.
- **성능**: 고속 네트워크(수십~수백 Gbps)에서는 호스트가 패킷마다 개입하는 비용이 CPU를 상당히 차지해요.

그래서 "진짜 장치를 게스트에게 직접 주자"는 생각이 나와요. 이게 **장치 할당(device assignment)**, 흔히 **패스스루(passthrough)** 예요.

### 그냥 주면 생기는 일: DMA

장치가 메모리에 데이터를 넣는 방식은 **DMA(Direct Memory Access)** 예요. 네트워크 카드가 패킷을 받으면, CPU에게 하나씩 옮겨 달라고 하지 않고 **장치가 직접 메모리 버스에 써요.** 드라이버는 미리 "이 주소에 써 줘"라고 버퍼 주소를 장치에 알려 줘요.

가상화 환경에서 이게 두 가지 문제를 만들어요.

**1. 주소가 틀려요.** 게스트 드라이버가 장치에 알려 주는 주소는 **게스트 물리 주소(GPA)** 예요. 하지만 장치는 **호스트 물리 주소(HPA)** 로 메모리 버스에 써요. [04] VT-x와 메모리 가상화에서 본 EPT는 **CPU의 메모리 접근**만 GPA → HPA로 바꿔 줘요. 장치의 DMA는 CPU를 거치지 않으니 EPT를 지나지 않아요. 그래서 게스트가 "GPA 0x1000에 써 줘"라고 하면, 장치는 호스트의 **물리 주소 0x1000**에 써 버려요. 거기엔 호스트 커널이나 다른 VM의 데이터가 있어요.

**2. 격리가 깨져요.** 더 나쁜 건 악의적인 게스트예요. 게스트가 장치에게 "호스트 물리 주소 X를 읽어서 네트워크로 보내"라고 시키면, **호스트 메모리 전체를 읽고 쓸 수 있어요.** [01] 가상화란? VM의 조건과 분류 지도에서 본 Popek–Goldberg의 **자원 제어** 조건이 무너져요.

> 💡 CPU의 메모리 접근에 EPT라는 "번역 + 검문소"가 있듯이, **장치의 메모리 접근에도 같은 장치가 필요해요.** 그게 IOMMU예요.

## IOMMU: 장치를 위한 MMU

**IOMMU(I/O Memory Management Unit)** 는 장치와 메모리 사이에 놓인 주소 변환 장치예요. 인텔은 **VT-d**, AMD는 **AMD-Vi**라고 불러요. CPU의 MMU가 프로세스마다 다른 페이지 테이블을 쓰듯이, IOMMU는 **장치마다 다른 페이지 테이블**을 써요.

![CPU 경로와 장치 경로: EPT와 IOMMU](assets/33-pci-passthrough-sriov/iommu-dma.png)

### 어떻게 동작하나

1. PCIe에서 장치가 보내는 모든 메모리 요청에는 **요청자 ID(Requester ID)** 가 붙어 있어요. 버스:장치.기능 번호, 흔히 **BDF**(예: `01:00.0`)예요.
2. IOMMU는 BDF로 "이 장치는 어떤 변환 테이블을 쓰는가"를 찾아요.
3. 장치가 낸 주소(**IOVA**, I/O 가상 주소)를 그 테이블로 HPA로 바꿔요.
4. 테이블에 없는 주소면 **막고** 오류를 기록해요(DMA remapping fault).

패스스루에서는 이 테이블을 **"GPA → HPA"** 로 채워요. 즉 **패스스루에서는 IOVA = GPA**예요. 장치가 내는 주소가 곧 게스트가 아는 물리 주소예요. 그러면 게스트 드라이버가 장치에 GPA를 알려 줘도, IOMMU가 올바른 HPA로 바꿔 줘요. 게스트 드라이버는 아무것도 고칠 필요가 없어요. 그리고 테이블에는 **그 VM의 메모리만** 들어 있으니, 장치는 다른 곳에 접근할 수 없어요. 두 문제가 한 번에 풀려요.

### 대가: 메모리를 전부 고정해야 한다

CPU의 페이지 폴트는 복구할 수 있어요. 없는 페이지에 접근하면 OS가 그 페이지를 디스크에서 가져오거나 새로 할당한 뒤 명령을 다시 실행해요. 하지만 **대부분의 장치는 DMA 도중 폴트가 나면 다시 시도할 줄 몰라요.** 데이터를 잃거나 장치가 멈춰요.

그래서 패스스루 VM은 시작할 때 **게스트 메모리 전체를 미리 할당하고 물리 위치를 고정(pin)** 해요. 장치가 언제 어느 GPA에 DMA할지 모르니, 모든 GPA가 항상 유효한 HPA를 가리켜야 하니까요. 이 결과로 몇 가지가 따라와요.

| 결과 | 이유 |
|---|---|
| VM 시작이 느려짐 (메모리가 클수록) | 전체 메모리를 미리 할당하고 IOMMU 테이블을 채움 |
| 메모리 오버커밋 불가 | 설정한 메모리만큼 호스트 RAM을 실제로 점유 |
| ballooning이 사실상 의미 없음 | 풍선이 페이지를 돌려줘도 고정이 풀리지 않음 |
| KSM 병합, 스왑 불가 | 고정된 페이지는 옮기거나 합칠 수 없음 ([14] Guest Agent, ballooning, KSM) |

### 인터럽트 리매핑

장치는 인터럽트도 메모리 쓰기 형태로 보내요. **MSI(Message Signaled Interrupt)** 는 "특정 주소에 특정 값을 쓰는 것"이 곧 인터럽트예요. 그러면 게스트가 장치를 조종해서 **아무 인터럽트나 위조**할 수 있어요. 호스트에 가짜 인터럽트를 쏟아붓는 공격이 가능해요.

**인터럽트 리매핑(interrupt remapping)** 은 IOMMU가 MSI 쓰기도 검사해서, 장치마다 허용된 인터럽트로만 바꿔 주는 기능이에요. Proxmox 관리자 가이드는 패스스루의 하드웨어 조건으로 **IOMMU 인터럽트 리매핑 지원**을 명시해요. 인터럽트가 게스트까지 전달되는 경로(posted interrupt 포함)는 [06] 인터럽트와 타이머 가상화에서 다뤄요.

## IOMMU group: 격리할 수 있는 최소 단위

IOMMU는 BDF마다 다른 테이블을 쓸 수 있다고 했어요. 그런데 **IOMMU가 볼 수 없는 통신**이 있어요.

> 📌 **루트 포트와 스위치**: PCIe는 트리 구조예요. CPU 쪽 루트 컴플렉스에 달린 각 연결 지점이 **루트 포트(root port)** 이고, 포트 하나를 여러 개로 나누는 중간 장치가 **PCIe 스위치**예요. 메인보드 칩셋도 안쪽에 스위치처럼 동작하는 부분을 갖고 있어요.

PCIe에서 같은 스위치나 브리지 아래에 있는 두 장치는, 요청을 루트(CPU 쪽)까지 올려 보내지 않고 **스위치 안에서 직접 주고받을 수 있어요(peer-to-peer).** 이 요청은 IOMMU를 거치지 않아요. 그러면 VM에 넘긴 장치 A가 호스트에 남은 장치 B에게 직접 DMA를 할 수 있어요. 격리가 새어요.

이걸 막는 PCIe 기능이 **ACS(Access Control Services)** 예요. ACS를 지원하는 스위치·루트 포트는 하위 장치의 요청을 강제로 위로 올려 보내서 IOMMU를 거치게 해요.

리눅스 커널은 PCIe 토폴로지와 ACS 지원 여부를 보고, **서로 격리가 보장되지 않는 장치들을 하나의 IOMMU group으로** 묶어요.

![IOMMU group과 ACS](assets/33-pci-passthrough-sriov/iommu-groups.png)

| 상황 | 그룹 |
|---|---|
| 장치가 ACS를 지원하는 루트 포트에 혼자 연결됨 | 혼자 한 그룹 → 깔끔하게 넘길 수 있음 |
| 여러 장치가 ACS 없는 스위치·브리지 아래 있음 | 함께 한 그룹 → **모두 같이** 넘겨야 함 |
| 다기능 장치(GPU의 그래픽 기능 `.0` + 오디오 기능 `.1`) | 보통 같은 그룹. 함께 넘기는 게 자연스러움 |

규칙은 단순해요. **그룹은 쪼갤 수 없어요.** 그룹 안의 한 장치를 VM에 넘기려면, 그룹의 나머지 장치도 호스트 드라이버에서 떼어내야 해요(같은 VM에 넘기거나, 아무도 쓰지 않게). 그래서 소비자용 메인보드에서 칩셋 아래 슬롯에 꽂은 카드가 USB 컨트롤러, SATA 컨트롤러와 한 그룹으로 묶이는 일이 흔해요. 이럴 때 **CPU에 직결된 슬롯**으로 옮기면 그룹이 분리되기도 해요.

### ACS override: 거짓말의 대가

Proxmox 커널에는 `pcie_acs_override=downstream` 같은 커널 파라미터가 있어요. 이건 커널에게 "**ACS가 있는 것처럼** 그룹을 나눠라"라고 지시해요. 그룹은 잘게 나뉘지만, 하드웨어의 peer-to-peer 경로는 **그대로 남아 있어요.** 격리가 보장되는 척할 뿐이에요. 관리자 가이드도 이걸 "최후의 수단"이자 위험이 있는 옵션으로 소개해요. 홈랩에서는 쓸 수 있지만, 서로 신뢰하지 않는 VM이 섞인 환경에서는 쓰면 안 돼요.

## VFIO: 장치를 사용자 공간에 안전하게 넘기는 틀

IOMMU가 하드웨어 격리를 제공한다면, **VFIO(Virtual Function I/O)** 는 그 격리를 이용해 장치를 **사용자 공간 프로그램(QEMU)** 에 넘기는 리눅스 커널 프레임워크예요.

![VFIO 스택과 데이터 경로](assets/33-pci-passthrough-sriov/vfio-stack.png)

### 준비 단계

1. 장치를 원래 드라이버(예: `nvidia`, `ixgbe`)에서 떼고 **`vfio-pci` 드라이버**에 붙여요. 이제 호스트는 이 장치를 쓰지 않아요.
2. QEMU가 VFIO를 통해 장치가 속한 **IOMMU group**을 열어요. 그룹의 모든 장치가 vfio-pci에 붙어 있어야(또는 드라이버가 없어야) 열 수 있어요. 앞에서 본 "그룹은 쪼갤 수 없다"를 커널이 강제하는 지점이에요.
3. QEMU가 게스트 메모리 전체를 **DMA 매핑**해요(VFIO의 type1 IOMMU 드라이버 사용). 이때 메모리가 고정되고, IOMMU 테이블에 GPA → HPA가 채워져요.
4. QEMU가 게스트에게 이 장치를 PCI 장치로 보여 줘요.

### 실행 중: 누가 무엇을 처리하나

> 📌 **BAR(Base Address Register)**: 장치가 "내 레지스터와 메모리를 이만큼 크기로 주소 공간 어딘가에 놓아 달라"고 알리는 설정 공간의 항목이에요. OS가 BAR에 주소를 정해 주면, 그 주소 범위를 읽고 쓰는 것이 곧 장치 레지스터를 읽고 쓰는 것(MMIO)이 돼요.

| 접근 | 처리 방식 | 비용 |
|---|---|---|
| **BAR(MMIO) 접근** (드라이버가 장치 레지스터를 읽고 씀) | QEMU가 장치의 BAR를 mmap해서 **게스트 메모리 공간에 직접 매핑** (EPT로) | 대부분 **VM exit 없음**. 게스트가 진짜 장치 레지스터에 바로 씀. 단 **MSI-X 테이블**이 있는 영역은 예외로 트랩돼요. 게스트가 쓴 인터럽트 설정을 그대로 장치에 넣으면 안 되고 호스트가 실제 인터럽트로 바꿔 줘야 하니까요 |
| **PCI 설정 공간** (장치 ID, BAR 주소, MSI 설정 등) | VM exit → QEMU가 가로채서 일부는 가상화하고, 일부는 진짜 장치로 전달 | 느리지만 드물게 일어남 |
| **DMA** (장치 → 메모리) | 장치가 GPA로 쓰면 **IOMMU가 HPA로 변환** | 하드웨어가 처리. 소프트웨어 개입 없음 |
| **인터럽트** (장치 → CPU) | 호스트의 vfio-pci가 받아 eventfd로 알림 → KVM의 irqfd가 게스트에 주입. 하드웨어가 지원하면 posted interrupt로 호스트를 거의 거치지 않음 | 작음 |

정리하면, **설정 단계에만 소프트웨어가 개입하고, 데이터 경로(MMIO, DMA, 인터럽트)는 하드웨어가 처리해요.** 그래서 성능이 네이티브에 가까워요. virtio에서는 매 요청마다 호스트 쪽 소프트웨어(QEMU나 vhost)가 일했던 것과 대비돼요.

### 장치 리셋 문제

VM을 껐다 켜거나 다른 VM에 넘길 때, 장치를 깨끗한 상태로 **리셋**해야 해요. 이전 VM의 데이터가 장치 메모리에 남아 있으면 안 되니까요. PCIe에는 **FLR(Function Level Reset)**, 즉 다기능 장치에서 기능 하나만 골라 초기화하는 표준 리셋 같은 방법이 있지만, 모든 장치가 제대로 지원하지는 않아요. 일부 GPU는 리셋이 불완전해서 "VM을 한 번 재시작하면 장치가 안 잡힌다" 같은 문제가 생기기도 해요. 패스스루할 장치를 고를 때 커뮤니티의 경험담을 확인하는 이유예요.

## SR-IOV: 장치를 하드웨어로 쪼개기

통째 패스스루는 **장치 하나 = VM 하나**예요. 100 Gbps NIC 하나를 VM 하나가 독점하면 낭비예요. VM 수만큼 카드를 꽂을 수도 없어요.

**SR-IOV(Single Root I/O Virtualization)** 는 PCI-SIG가 정의한 표준이에요. 장치 하나가 PCIe 버스에 **여러 개의 기능(function)** 으로 나타나요.

| | PF (Physical Function) | VF (Virtual Function) |
|---|---|---|
| 정체 | 장치 본체. 모든 설정 권한 | PF가 만든 가벼운 기능 |
| 쓰는 쪽 | **호스트 드라이버** | **VM** (VFIO로 패스스루) |
| 할 수 있는 것 | VF 생성, VF의 MAC·VLAN 같은 정책 설정 | 데이터 송수신 (자기 큐, 자기 인터럽트) |
| PCIe 정체성 | 자기 BDF | **각자 자기 BDF** → 각자 IOMMU 변환 테이블 |

핵심은 **VF마다 자기 BDF를 가진다**는 점이에요. 그래서 IOMMU가 VF마다 다른 변환 테이블을 쓸 수 있고, 앞에서 본 패스스루 방식을 **VF 단위로 그대로** 적용할 수 있어요. NIC의 경우 카드 안에 작은 스위치(내장 스위치)가 있어서 들어온 패킷을 MAC·VLAN을 보고 해당 VF의 큐로 보내요.

![SR-IOV NIC의 내장 스위치: 패킷을 MAC·VLAN으로 VF에 나눠 준다](assets/33-pci-passthrough-sriov/sriov-nic.png)

### 대가

- **호스트 네트워크 스택을 건너뛰어요.** VF 트래픽은 Linux bridge를 거치지 않아요. 그래서 Proxmox 방화벽([22] Proxmox 방화벽)이나 브리지 기반 기능이 적용되지 않아요. 정책은 PF 드라이버로 VF에 거는 MAC·VLAN 제한 정도예요.
- **VF 개수가 하드웨어에 묶여 있어요.** 장치가 지원하는 최대 개수(`sriov_totalvfs`)까지만 만들 수 있어요.
- **라이브 마이그레이션이 어려워요.** 장치 상태가 하드웨어 안에 있어요(아래에서 다시 봐요).

## GPU: 통째로, 또는 쪼개서

GPU는 패스스루의 가장 흔한 용도예요. 세 가지 방식이 있어요.

| 방식 | 나누는 주체 | 원리 | 예 |
|---|---|---|---|
| **통째 패스스루** | 없음 (1 GPU = 1 VM) | 위의 VFIO 패스스루 그대로 | 게임용 VM, AI 학습 VM |
| **SR-IOV 기반 vGPU** | 하드웨어 | GPU가 VF를 만들고 VF를 패스스루 | 일부 최신 데이터센터 GPU, 일부 인텔 내장 GPU (세대에 따라 다름) |
| **mdev 기반 vGPU** | 호스트의 벤더 드라이버 (소프트웨어) | 벤더 드라이버가 GPU를 시간·메모리로 나눠 **가상 장치(mediated device)** 를 만들고, 민감한 접근은 드라이버가 중재 | NVIDIA vGPU(라이선스 필요), 인텔 GVT-g(구세대 내장 GPU) |

**mdev(mediated device)** 는 SR-IOV와 비슷해 보이지만 원리가 달라요. SR-IOV는 하드웨어가 기능을 쪼개고 IOMMU가 격리해요. mdev는 성능에 중요한 경로(예: GPU 명령 제출, 메모리 접근)는 게스트가 직접 쓰게 하되, **설정이나 위험한 작업은 호스트의 벤더 드라이버가 가로채서 검사**해요. 그래서 격리의 책임이 **벤더 드라이버**에 있어요. Proxmox에서는 VM 설정에 `mdev=<타입>`을 주면 VM이 시작할 때 mdev가 만들어지고, 멈출 때 없어져요.

통째 GPU 패스스루에는 몇 가지 추가 고려 사항이 있어요. 게스트의 **주 디스플레이**로 쓸 때는 `x-vga=on`을, PCIe 장치로 보이게 하려면 q35 머신 타입과 `pcie=on`을 써요. 펌웨어는 OVMF(UEFI)를 권장하고, GPU의 ROM이 UEFI를 지원해야 해요([13] Windows VM 제대로 만들기).

## 분류 기준: 무엇을 나누고, 누가 격리하나

| 축 | 질문 | 통째 패스스루 | SR-IOV VF | mdev |
|---|---|---|---|---|
| ① 공유 | 장치 하나를 몇 VM이? | 1 | 여러 개 (하드웨어 한도) | 여러 개 (드라이버 한도) |
| ② 쪼개는 주체 | 누가 나누나? | 없음 | **하드웨어** | **호스트 드라이버** |
| ③ 격리 | 누가 막나? | IOMMU | IOMMU (VF별 BDF) | 벤더 드라이버의 중재 |
| ④ 호스트 개입 | 데이터 경로에 호스트가? | 없음 | 없음 | 설정·민감 작업만 |

그리고 [05] KVM과 QEMU, I/O 가상화의 I/O 3방식(에뮬레이션, virtio, 패스스루)과 비교하면, 이 글의 방식들은 모두 세 번째 칸을 **어떻게 여러 VM에 나눠 주는가**에 대한 답이에요.

### 왜 라이브 마이그레이션이 안 되나

[30] 라이브 마이그레이션의 원리에서 라이브 마이그레이션은 **장치 상태를 직렬화해서** 보내야 한다고 했어요. 에뮬레이션 장치나 virtio는 상태가 QEMU 메모리 안에 있으니 쉬워요. 패스스루 장치는 상태가 **진짜 하드웨어의 레지스터와 내부 메모리 안**에 있어요. QEMU가 읽을 수도, 대상 호스트의 다른 장치에 써 넣을 수도 없어요. 게다가 장치가 DMA로 메모리에 직접 쓰는 것은 KVM의 dirty 추적에 잡히지 않아요.

그래서 Proxmox 관리자 가이드는 PCI 패스스루 장치가 라이브 마이그레이션을 막는다고 설명해요. 다만 VFIO에는 **장치 드라이버가 상태 저장과 dirty 추적을 지원하면** 마이그레이션할 수 있는 확장이 있고, Proxmox도 리소스 매핑에 `live-migration-capable` 표시를 두고 있어요. 관리자 가이드는 이를 **실험적 기능**이며 드라이버·하드웨어 지원이 필요하다고(현재는 최신 커널의 일부 NVIDIA GPU 정도) 설명해요.

## Proxmox에서는

### 1) IOMMU 켜기

- BIOS/UEFI에서 VT-d(인텔) 또는 AMD-Vi/IOMMU(AMD)를 켜요.
- 관리자 가이드에 따르면 **AMD는 기본으로 켜져 있고, 인텔도 커널 6.8 이상에서는 기본으로 켜져요.** 그 이전 커널에서는 커널 명령줄에 `intel_iommu=on`을 넣어요.
- `iommu=pt`를 넣으면 **호스트가 직접 쓰는 장치**는 IOMMU 변환을 건너뛰어요(identity 매핑, 즉 IOVA를 그대로 같은 물리 주소로 쓰는 1:1 매핑). 패스스루 장치는 여전히 변환을 거쳐요. 호스트 장치의 DMA 변환 비용을 줄이는 옵션이에요.

### 2) VFIO 모듈과 장치 바인딩

```bash
# /etc/modules-load.d/ 아래 파일에 (예: vfio.conf)
vfio
vfio_iommu_type1
vfio_pci

# /etc/modprobe.d/ 아래 파일에: 이 vendor:device ID는 vfio-pci가 잡게
options vfio-pci ids=10de:1b80,10de:10f0

# 반영
update-initramfs -u -k all   # 후 재부팅
```

ID는 예시예요. `lspci -nn`에서 대괄호 안의 `vendor:device` 값을 써요. 호스트 드라이버가 먼저 장치를 잡아 버리면, 그 드라이버를 블랙리스트하거나 `softdep <드라이버> pre: vfio-pci`로 순서를 정해요.

### 3) VM에 장치 붙이기

```bash
qm set 100 -hostpci0 01:00,pcie=on,x-vga=on
```

| 설정 | 의미 |
|---|---|
| `hostpci0: 01:00.0` | 기능 하나만 넘김 |
| `hostpci0: 01:00` | 기능 번호를 빼면 **모든 기능**을 함께 넘김 (GUI의 "All Functions") |
| `pcie=on` | PCIe 장치로 보이게. **q35 머신 타입에서만** |
| `x-vga=on` | 주 GPU로 사용. VM의 `vga` 설정은 무시됨 |
| `rombar=off` | 장치 ROM을 게스트에 노출하지 않음 (기본 on) |
| `romfile=<파일>` | `/usr/share/kvm/` 아래의 ROM 파일을 대신 사용 |
| `mdev=<타입>` | mediated device 타입으로 vGPU 생성 |
| `mapping=<이름>` | 클러스터 리소스 매핑 사용 |

**리소스 매핑**(Datacenter → Resource Mappings)은 "이 이름의 장치는 노드 A에선 01:00.0, 노드 B에선 02:00.0"처럼 노드별 장치를 하나의 이름으로 묶어요. HA나 오프라인 마이그레이션 때 대상 노드에서 맞는 장치를 찾게 해 줘요.

### 4) SR-IOV VF 만들기

```bash
cat /sys/bus/pci/devices/0000:01:00.0/sriov_totalvfs     # 최대 VF 수
echo 4 > /sys/bus/pci/devices/0000:01:00.0/sriov_numvfs  # VF 4개 생성
```

VF는 새로운 PCI 장치로 나타나고, 일반 장치처럼 `hostpci`로 넘겨요. 재부팅 후에도 유지하려면 관리자 가이드는 `sysfsutils` 패키지 같은 방법을 소개해요.

## 직접 확인해 보기

```bash
# 1) IOMMU와 인터럽트 리매핑이 켜졌는가
dmesg | grep -e DMAR -e IOMMU -e AMD-Vi
#   → "DMAR: IOMMU enabled", "Interrupt remapping enabled" 같은 줄을 찾아요.
#     리매핑 관련 줄이 없으면 패스스루가 불안정하거나 막힐 수 있어요.
```

```bash
# 2) IOMMU group 목록
for d in /sys/kernel/iommu_groups/*/devices/*; do
  g=${d#*/iommu_groups/}; g=${g%%/*}
  echo "group $g: $(lspci -nns ${d##*/})"
done | sort -V
#   → 넘기려는 장치가 어느 그룹에 누구와 함께 있는지 봐요.
#     같은 그룹에 다른 장치(USB, SATA 컨트롤러 등)가 있으면 그것도 함께 떼어내야 해요.

# Proxmox 방식으로 보기 (IOMMU 그룹 번호가 함께 나옴)
pvesh get /nodes/$(hostname)/hardware/pci --pci-class-blacklist ""
```

```bash
# 3) 장치가 vfio-pci에 붙었는가
lspci -nnk -s 01:00
#   → "Kernel driver in use: vfio-pci"면 준비 완료. nvidia, amdgpu 등이면 아직 호스트 드라이버가 잡고 있어요.
lsmod | grep vfio
```

```bash
# 4) 메모리가 고정되었는가 (VM 100 실행 중, 호스트에서)
grep -E 'VmLck|VmPin' /proc/$(cat /var/run/qemu-server/100.pid)/status
#   → 패스스루 VM이면 VM 메모리 크기 정도가 고정된 것으로 보여요.
#     어느 필드에 잡히는지는 VFIO 백엔드가 정해요. 기본(type1)은 VmLck에 잡히고 VmPin은 0이에요.
#     iommufd 백엔드를 쓰면 VmPin에 잡혀요. 패스스루 없는 VM과 비교해 보세요.
```

```bash
# 5) SR-IOV VF 확인
lspci | grep -i "virtual function"
ip link show <PF 인터페이스 이름>
#   → PF 아래에 "vf 0 ... MAC ..., vlan ..." 같은 줄로 VF별 설정이 보여요.
```

게스트 안에서 `lspci`를 실행하면 virtio 장치 대신 **진짜 장치 이름**(예: 실제 GPU나 NIC 모델명)이 보여요. 게스트가 진짜 하드웨어의 드라이버를 쓰고 있다는 증거예요.

## 정리

- 패스스루의 핵심 문제는 **DMA**예요. 장치는 CPU와 EPT를 거치지 않고 메모리에 직접 써요.
- **IOMMU**(VT-d, AMD-Vi)는 장치별 변환 테이블로 GPA → HPA를 바꾸고, VM 메모리 밖 접근을 막아요. 대가로 **VM 메모리 전체를 고정**해야 해서 오버커밋, ballooning, KSM이 안 돼요.
- **IOMMU group**은 하드웨어가 격리를 보장하는 최소 단위예요. ACS가 없으면 여러 장치가 한 그룹이 되고, 그룹은 통째로만 넘길 수 있어요.
- **VFIO**는 설정 단계만 소프트웨어가 처리하고, MMIO·DMA·인터럽트라는 데이터 경로는 하드웨어에 맡겨서 네이티브에 가까운 성능을 내요.
- **SR-IOV**는 하드웨어가 장치를 VF로 쪼개고, **mdev**는 호스트 드라이버가 소프트웨어로 쪼개요. 어느 쪽이든 장치 상태가 하드웨어에 있어서 라이브 마이그레이션은 기본적으로 어려워요.

## 더 읽을거리

- Linux 커널 문서: *VFIO - "Virtual Function I/O"* (Documentation/driver-api/vfio.rst)
- Linux 커널 문서: *VFIO Mediated devices* (Documentation/driver-api/vfio-mediated-device.rst)
- Intel, *Virtualization Technology for Directed I/O (VT-d) Architecture Specification*
- PCI-SIG, *Single Root I/O Virtualization and Sharing Specification*
- Proxmox VE 관리자 가이드: PCI(e) Passthrough, Resource Mapping (qm 장)

## 관련 글

- 선수 지식: [B03] 가상 메모리: 페이지 테이블과 TLB / [B04] 인터럽트 기초: IRQ부터 APIC까지 / [B05] 장치 I/O 기초: 포트 I/O, MMIO, DMA / [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd / [B10] PCI/PCIe 기초: BDF, BAR, 설정 공간, 토폴로지
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법


---

# 060. Proxmox 성능 튜닝: 원리로 고르는 체크리스트

> 분류: 가상화 · 본편 34 · 원문(티스토리): https://nyam-dh.tistory.com/105

> **한 줄 요약**: 가상화 성능 튜닝은 결국 **네 가지 비용을 줄이는 일**이에요. VM exit, 주소 변환(TLB 미스), 데이터 복사, 원격 메모리(NUMA) 접근이에요. 그리고 거의 모든 튜닝은 **유연성(마이그레이션, 오버커밋)을 성능과 맞바꾸는** 선택이에요. 무엇을 얻고 무엇을 내주는지 알고 골라야 해요.

## 이 글에서 답할 질문

- 튜닝 옵션이 이렇게 많은데, 무엇부터 봐야 할까요? 측정 없이 바꿔도 될까요?
- `cpu: host`, hugepages, iothread, multiqueue는 각각 **어떤 비용**을 줄이나요?
- 왜 Proxmox의 기본값은 "가장 빠른 값"이 아닐까요?
- 바꾼 뒤 효과가 있었는지는 어떻게 확인할까요?

## 💡 비유로 먼저 잡기

**물류 창고의 작업 동선**을 떠올려 보세요.

- 작업자가 관리자에게 허락받으러 가는 횟수(VM exit)를 줄이고,
- 물건 위치를 매번 장부에서 찾지 않게 큰 구역 단위로 외우게 하고(huge page로 TLB 미스 줄이기),
- 물건을 이 손에서 저 손으로 옮겨 담는 횟수(복사)를 줄이고,
- 작업자를 자기 물건이 있는 건물에 배치해요(NUMA).

다만 작업자를 특정 건물에 묶어 두면 다른 건물이 바쁠 때 도와주러 갈 수 없어요. 튜닝의 대가가 바로 이 **유연성 손실**이에요. 비유가 깨지는 지점도 있어요. 창고에서는 동선을 줄이면 거의 항상 이득이지만, 가상화에서는 **잘못된 튜닝이 오히려 느리게** 만들 수 있어요(예: 잘못된 pinning). 그래서 측정이 먼저예요.

## 원칙 1: 측정 → 병목 확인 → 원리로 처방 → 다시 측정

튜닝 글에서 가장 흔한 실수는 **체크리스트를 통째로 적용**하는 거예요. 각 옵션은 특정 비용을 줄이는데, 그 비용이 병목이 아니면 효과는 없고 대가만 남아요.

![튜닝 순서: 측정이 먼저다](assets/34-performance-tuning/tuning-loop.png)

1. **목표 지표를 정해요.** 처리량(MB/s, req/s)인가, 지연(p99 latency)인가? 둘은 다른 튜닝을 요구해요.
2. **어느 자원이 병목인지** 봐요. 호스트 CPU가 포화인지, 디스크 대기가 긴지, 네트워크 큐가 한 코어에 몰렸는지.
3. **그 병목의 원리**를 찾아요. 이 시리즈의 해당 글이 그 원리를 설명해요.
4. **한 번에 하나만** 바꾸고 다시 재요. 여러 개를 동시에 바꾸면 무엇이 효과였는지 알 수 없어요.

## 원칙 2: 가상화 비용은 네 가지다

시리즈 전체에서 본 원리를 성능 관점에서 다시 묶으면 이래요.

| 비용 | 무엇인가 | 어디서 다뤘나 | 줄이는 대표 수단 |
|---|---|---|---|
| **VM exit** | 게스트 → 하이퍼바이저 전환. 수백~수천 사이클 + 캐시 오염 | [04] VT-x와 메모리 가상화, [06] 인터럽트와 타이머 가상화 | virtio 알림 억제, APICv/posted interrupt, 패스스루 |
| **주소 변환** | 2단계 페이지 테이블(EPT) 탐색. TLB 미스 하나가 최대 수십 번의 메모리 참조로 커짐 | [04] VT-x와 메모리 가상화 | huge page |
| **데이터 복사·전달** | 게스트 ↔ QEMU ↔ 커널 ↔ 장치 사이를 데이터가 건너는 횟수와 스레드 전환 | [05] KVM과 QEMU, I/O 가상화, [07] virtio 깊이 보기, [08] QEMU 내부 구조 | vhost, iothread, multiqueue, 패스스루 |
| **원격 메모리** | 다른 NUMA 노드의 메모리 접근. 지역 접근보다 느리고 대역폭도 나눠 씀 | [12] vCPU와 CPU 타입 | NUMA 인식, pinning, hugepage를 노드에 맞춤 |

여기에 **경합**(오버커밋으로 vCPU가 실제 CPU를 기다리는 시간, 즉 steal time)이 더해져요. 이건 "비용을 줄이는" 문제가 아니라 "자원이 모자란" 문제예요. 튜닝으로 풀리지 않아요.

![튜닝 지도: 자원별로 어떤 비용을 무엇으로 줄이나](assets/34-performance-tuning/tuning-map.png)

이제 자원별로 보면서, 각 항목마다 **원리, 대가, 확인 방법**을 같이 적을게요.

## CPU

### 1. CPU 타입: `host` vs 공통 모델

```
cpu: host
cpu: x86-64-v2-AES
```

- **원리**: CPU 타입은 게스트에게 CPUID로 **어떤 명령어 확장이 있다고 알려 줄지** 정해요. `host`는 호스트 CPU의 기능을 거의 그대로 보여 줘서, 게스트가 AVX2·AVX-512, 최신 AES, 하드웨어 난수 등을 쓸 수 있어요. 일부 기능이 빠지면 게스트는 느린 대체 경로를 쓰거나, 보안 완화책을 더 비싸게 처리하거나 아예 못 하게 돼요. 예를 들어 `pcid` 플래그가 없으면 Meltdown 완화(KPTI)의 TLB 비우기 비용이 커지고, `md-clear` 플래그가 없으면 게스트가 MDS 계열 취약점 완화(CPU 버퍼 비우기)를 켤 수 없어요([12] vCPU와 CPU 타입).
- **대가**: 게스트가 쓴 명령이 대상 호스트에 없으면 **라이브 마이그레이션이 깨져요**([30] 라이브 마이그레이션의 원리). 같은 CPU 모델로만 이뤄진 클러스터가 아니면 `host`는 위험해요.
- **기준**: 클러스터의 CPU가 모두 같거나 마이그레이션을 안 하면 `host`. 세대가 섞였으면 **모든 노드가 지원하는 가장 높은 모델**.

### 2. vCPU 개수: 많을수록 좋지 않다

- **원리**: vCPU는 호스트에서 스레드 하나예요. 게스트가 여러 vCPU에 걸쳐 락을 잡고 동기화할 때, 일부 vCPU만 실제 CPU를 얻고 나머지는 대기하면 **락을 쥔 vCPU가 쫓겨나 있는 동안 다른 vCPU가 헛돌아요**(lock holder preemption). vCPU가 많을수록 이런 일이 잦아져요. 또 게스트 커널은 vCPU 수만큼 타이머·IPI(코어 간 인터럽트)를 관리해요.
- **기준**: 실제로 쓰는 만큼만 줘요. 호스트 물리 코어 수(또는 한 NUMA 노드의 코어 수)를 넘는 vCPU를 VM 하나에 주는 건 거의 항상 손해예요.
- **확인**: 게스트 `top`의 `%st`(steal). 높으면 vCPU가 실제 CPU를 기다리고 있다는 뜻이에요. vCPU를 늘리기보다 **호스트의 경합을 줄여야** 해요.

### 3. NUMA

```
numa: 1
```

- **원리**: 소켓이 둘 이상인(또는 칩렛 구조로 NUMA 노드가 여러 개인) 서버에서, 각 CPU는 **가까운 메모리**에 빠르게 접근해요. `numa: 1`은 게스트에게 NUMA 토폴로지를 알려서, 게스트 OS의 스케줄러와 메모리 할당자가 **지역성을 유지**하게 해요. 그러지 않으면 게스트는 모든 메모리가 똑같이 가깝다고 착각해요.
- **대가**: 거의 없어요. 다만 게스트 NUMA 노드가 호스트 NUMA 노드와 실제로 맞아야 의미가 있어요. VM이 한 노드에 다 들어가면 오히려 게스트를 단일 노드로 두는 게 단순해요.
- **기준**: VM의 vCPU나 메모리가 **호스트 NUMA 노드 하나보다 클 때** 켜요.

![NUMA 2소켓 서버에서 VM 배치: 노드를 넘는 배치 vs 맞춘 배치](assets/34-performance-tuning/numa-placement.png)

### 4. CPU pinning (affinity)

```
affinity: 0-7
```

- **원리**: VM의 스레드를 특정 호스트 코어에서만 돌게 묶어요. 캐시가 따뜻하게 유지되고, 한 NUMA 노드 안에 머물러서 원격 메모리 접근이 줄어요. 지연에 민감한 워크로드(실시간 처리, 게임 VM, 고속 패킷 처리)에서 **지연의 흔들림(jitter)** 을 줄여요.
- **대가**: 호스트 스케줄러의 **부하 분산을 포기**해요. 묶인 코어가 바쁘면 옆 코어가 놀아도 못 가요. 여러 VM을 같은 코어에 실수로 묶으면 오히려 느려져요. 하이퍼스레딩 형제 코어를 고려하지 않으면 두 vCPU가 같은 물리 코어를 나눠 쓰게 돼요.
- **기준**: 지연 지표가 목표일 때, 그리고 NUMA 노드 경계를 맞출 때. 처리량 중심의 일반 서버 VM에는 대개 불필요해요.
- **확인**: `numactl --hardware`로 노드별 코어 번호를 먼저 보고, 그 경계 안에서 묶어요.

### 5. 호스트 CPU 전원 관리

- **원리**: CPU가 깊은 절전 상태(C-state)에 들어가면 깨어나는 데 시간이 걸려요. 주파수 조절(governor)이 보수적이면 갑작스런 부하에 늦게 반응해요. 둘 다 **지연**을 늘려요.
- **대가**: 전력과 발열. 유휴 상태가 많은 홈랩에서는 전기료가 체감될 수 있어요.
- **확인**: `cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor`로 현재 governor를 봐요. 깊은 C-state 제한은 대부분 BIOS 설정이에요.

## 메모리

### 6. Huge page

```
hugepages: 1024      # 1 GiB 페이지 (2 = 2 MiB, any = 아래 설명 참고)
```

- **원리**: [04] VT-x와 메모리 가상화에서 본 것처럼, EPT를 쓰면 TLB 미스 하나가 **게스트 페이지 테이블 × EPT**를 모두 걷는 2차원 탐색이 돼요. 페이지가 크면 같은 TLB 항목 수로 훨씬 넓은 메모리를 덮어서 **TLB 미스 자체가 줄고**, 탐색 단계도 짧아져요. [04]에서 본 2차원 페이지 워크는 게스트 4단계 × EPT 4단계라 최악의 경우 메모리 참조가 24번이에요. 2 MiB 페이지를 게스트와 EPT 양쪽에서 쓰면 각각 3단계에서 끝나서 최악이 15번으로 줄어요. 메모리를 많이, 넓게 쓰는 워크로드(DB, JVM 힙, 인메모리 캐시)에서 효과가 커요.
- **리눅스는 이미 일부를 자동으로 해요**: 투명 huge page(THP)가 켜져 있으면 QEMU의 게스트 메모리도 가능할 때 2 MiB 페이지로 매핑돼요. 명시적 `hugepages` 설정은 **미리 예약한** huge page를 쓰게 해서, 1 GiB 페이지나 확실한 보장이 필요할 때 써요. `any`는 VM 메모리 크기와 호스트가 지원하는 크기에 맞춰 1 GiB와 2 MiB 중에서 고르는 동작에 가까운 것으로 보여요. 정확한 선택 규칙은 버전에 따라 다를 수 있으니, 확실히 하려면 크기를 명시하는 편이 나아요.
- **대가**: 미리 예약한 huge page는 **그 VM 전용으로 고정**돼요. ballooning·KSM이 효과가 없고, 오버커밋이 안 돼요. 호스트가 부팅할 때(또는 미리) 충분한 huge page를 예약해 둬야 VM이 시작돼요. 라이브 마이그레이션 중에는 dirty 추적 때문에 4 KiB로 쪼개 추적해요([30] 라이브 마이그레이션의 원리).
- **확인**: `grep Huge /proc/meminfo`에서 `HugePages_Total`, `HugePages_Free`를 봐요. VM을 켜면 Free가 VM 메모리만큼 줄어야 해요.

### 7. Ballooning과 KSM: 밀도 vs 예측 가능성

```
balloon: 0           # ballooning 장치 비활성
```

- **원리**: ballooning은 게스트에게서 메모리를 회수하고, KSM은 같은 내용의 페이지를 합쳐요([14] Guest Agent, ballooning, KSM). 둘 다 **더 많은 VM을 한 호스트에 올리기(밀도)** 위한 기능이에요.
- **대가**: KSM은 페이지를 훑는 CPU를 쓰고, 합쳐진 페이지에 쓰면 그 순간 복사(CoW)가 일어나 지연이 튀어요. 페이지 병합은 사이드 채널 공격의 통로가 될 수도 있어요. ballooning은 회수할 때 게스트가 캐시를 잃어요.
- **기준**: 성능 예측성이 중요한 VM(DB 등)은 ballooning을 끄고 메모리를 고정적으로 줘요. 많은 수의 비슷한 VM(VDI, 테스트 환경)은 밀도가 이득이에요.

### 8. 오버커밋의 한계

메모리 오버커밋이 실제 압박으로 이어지면 호스트가 스왑하거나 OOM이 일어나요. 게스트는 자기 메모리가 디스크로 밀려난 줄 모르고 쓰다가 **극단적으로 느려져요.** 튜닝으로 해결되지 않아요. 호스트의 `free -h`와 스왑 사용량을 늘 봐야 해요. 패스스루 VM은 애초에 메모리를 전부 고정하니 오버커밋 대상이 아니에요([33] PCI 패스스루와 SR-IOV).

## 디스크

디스크 경로는 층이 많아서, **어느 층을 줄이는지**를 구분해야 해요([18] 디스크 I/O 경로).

![디스크와 네트워크 I/O 경로의 튜닝 지점](assets/34-performance-tuning/io-path-knobs.png)

### 9. 컨트롤러와 iothread

```
scsihw: virtio-scsi-single
scsi0: local-lvm:vm-100-disk-0,iothread=1
```

- **원리**: QEMU에서 디스크 I/O 요청 처리는 기본적으로 **메인 루프 스레드**에서 일어나요. 메인 루프는 다른 장치 에뮬레이션과 관리 명령(QMP)도 함께 처리하고, QEMU 전체에 걸린 큰 락인 **BQL(Big QEMU Lock)** 과 엮여 있어요([08] QEMU 내부 구조). `iothread=1`은 그 디스크 전용 **I/O 스레드**를 만들어 요청 처리를 메인 루프에서 떼어내요. 여러 디스크가 서로, 그리고 vCPU와 덜 부딪혀요.
- `virtio-scsi-single`은 **디스크마다 SCSI 컨트롤러를 하나씩** 만들어요. iothread는 컨트롤러 단위로 붙기 때문에, 디스크마다 별도 iothread를 주려면 이 컨트롤러가 필요해요. PVE 7.3부터 **GUI의 새 VM 마법사**가 이 컨트롤러를 기본으로 고르고, 지원하는 OS 타입이면 iothread도 함께 켜요. 반면 `qm create`(CLI)나 설정 파일에서 `scsihw`를 빼면 스키마 기본값은 여전히 `lsi`로 남아 있는 것으로 보여요. CLI로 만들 때는 명시하는 게 안전해요.
- **대가**: 디스크마다 스레드가 늘어요. 디스크가 하나뿐이고 I/O가 적으면 차이가 거의 없어요.

### 10. 캐시 모드

```
scsi0: ...,cache=none
```

| 모드 | 호스트 페이지 캐시 | 게스트의 flush 존중 | 성격 |
|---|---|---|---|
| `none` (기본) | 거치지 않음 (O_DIRECT) | 예 | 이중 캐시를 피함. 게스트가 자기 캐시를 관리 |
| `writeback` | 거침 | 예 | 호스트 메모리를 캐시로 써서 빠르게 보이지만, 호스트 메모리를 소비 |
| `writethrough` | 거침 (읽기만 캐시) | 예 (매 쓰기가 이미 동기라 flush가 할 일이 거의 없음) | 안전하지만 쓰기가 느림 |
| `unsafe` | 거침 | **무시** | 빠르지만 호스트가 죽으면 데이터 손실. 일회성 설치 등에만 |

- **원리**: 게스트 OS는 이미 자기 페이지 캐시를 가지고 있어요. 호스트도 캐시하면 같은 데이터가 **두 번** 메모리에 올라가요. `none`은 이 이중 캐시를 피하고 메모리를 예측 가능하게 써요. 그래서 기본값이에요.
- **대가**: `none`은 호스트 캐시의 이득(반복 읽기 가속)을 포기해요. 하지만 그 이득은 대개 게스트 캐시가 이미 줘요.
- **주의**: Ceph RBD는 자체 캐시 정책이 있고, ZFS는 ARC라는 자기 캐시가 있어서 각각 맞는 설정이 따로 있어요([17] LVM-thin vs ZFS, [32] Ceph 기초).

### 11. 비동기 I/O 엔진

```
scsi0: ...,aio=io_uring     # 또는 native, threads
```

- **원리**: QEMU가 호스트 커널에 I/O를 내는 방식이에요. `threads`는 스레드 풀이 블로킹 I/O를 대신 해요(가장 호환성 높지만 오버헤드). `native`는 리눅스 AIO(O_DIRECT와 함께), `io_uring`은 커널과 공유하는 링 버퍼로 시스템 콜을 줄여요. 최근 Proxmox는 대부분의 스토리지에서 `io_uring`을 기본으로 써요.
- **기준**: 특별한 문제가 없으면 기본값을 둬요. 특정 스토리지 조합에서 문제가 알려진 경우에만 바꿔요.

### 12. discard와 ssd

```
scsi0: ...,discard=on,ssd=1
```

- **원리**: `discard=on`은 게스트가 파일을 지울 때 보내는 TRIM/UNMAP을 스토리지까지 전달해요. 씬 프로비저닝 스토리지(LVM-thin, ZFS, Ceph)에서 **공간을 실제로 돌려받아요**. `ssd=1`은 게스트에게 "회전하지 않는 디스크"라고 알려서, 게스트 OS가 SSD에 맞는 I/O 스케줄링과 TRIM을 하게 해요.
- **대가**: discard 처리 자체에 비용이 있어요. 게스트 쪽에서 주기적 TRIM(`fstrim` 타이머)으로 몰아서 보내는 방식이 일반적이에요.

### 13. 스토리지 자체

VM 설정을 아무리 바꿔도 **아래 스토리지의 한계**를 넘을 수는 없어요. ZFS의 sync 쓰기와 SLOG, LVM-thin의 메타데이터, Ceph의 네트워크 왕복은 각각 다른 지연 특성을 가져요([17] LVM-thin vs ZFS, [32] Ceph 기초). VM 안에서 측정한 수치와 호스트에서 같은 스토리지에 직접 측정한 수치를 비교하면 **가상화 계층의 비용**과 **스토리지의 비용**을 분리할 수 있어요.

## 네트워크

### 14. virtio-net과 vhost

```
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0
```

- **원리**: e1000 같은 에뮬레이션 NIC는 레지스터 접근마다 VM exit이 일어나요. virtio-net은 공유 링 버퍼로 묶어서 처리하고, **vhost-net**은 데이터 경로를 QEMU 사용자 공간이 아니라 **호스트 커널**에서 처리해서 복사와 전환을 줄여요([07] virtio 깊이 보기). Proxmox의 virtio NIC는 vhost-net을 써요.
- **기준**: 게스트에 virtio 드라이버가 있으면 항상 virtio. Windows는 virtio-win 드라이버가 필요해요([13] Windows VM 제대로 만들기).

### 15. Multiqueue

```
net0: virtio=...,bridge=vmbr0,queues=4
```

- **원리**: 큐가 하나면 모든 패킷 처리가 **한 vCPU와 한 vhost 스레드**에 몰려요. 고속 네트워크에서는 그 코어 하나가 병목이 돼요. `queues=N`은 송수신 큐를 N쌍으로 늘려서, 게스트의 여러 vCPU와 호스트의 여러 vhost 스레드가 나눠 처리하게 해요.
- **기준**: 보통 vCPU 수 이하로 맞춰요. 큐를 늘린다고 단일 연결 하나가 빨라지지는 않아요. 연결이 많을 때 효과가 있어요.
- **대가**: 호스트 스레드와 인터럽트가 늘어요. 패킷이 적으면 오히려 낭비예요.
- **확인**: 게스트에서 `ethtool -l eth0`으로 큐 수를 보고, 리눅스 게스트라면 필요 시 `ethtool -L eth0 combined 4`로 활성 큐를 맞춰요. `/proc/interrupts`에서 virtio 큐 인터럽트가 여러 vCPU에 퍼지는지 봐요.

### 16. MTU, 브리지, 그리고 그 너머

- 큰 MTU(점보 프레임)는 패킷 수를 줄여서 패킷당 비용을 줄여요. 단, **경로 전체**(스위치, 브리지, 게스트)가 같은 MTU여야 해요([20] Linux bridge와 tap, [21] VLAN과 bond).
- 방화벽을 켜면 패킷이 방화벽 브리지(fwbr)를 한 번 더 지나요([22] Proxmox 방화벽). 비용은 작지만 0은 아니에요.
- 그래도 부족하면 **SR-IOV VF**나 패스스루로 호스트 스택을 건너뛰어요. 대신 방화벽·마이그레이션을 포기해요([33] PCI 패스스루와 SR-IOV).

## 대가의 지도: 성능 vs 유연성

모든 항목을 한 장으로 보면, 튜닝이 **무엇을 내주는지**가 보여요.

| 튜닝 | 얻는 것 | 내주는 것 |
|---|---|---|
| `cpu: host` | 최신 명령어, 보안 완화책 비용 감소 | 이종 CPU 간 라이브 마이그레이션 |
| pinning (`affinity`) | 지연 안정성, 캐시·NUMA 지역성 | 호스트 스케줄러의 부하 분산 |
| 예약 hugepages | TLB 미스 감소 | 오버커밋, ballooning, KSM, 시작 유연성 |
| `balloon: 0` | 메모리 예측성 | 밀도 |
| `cache=unsafe` | 쓰기 속도 | **데이터 안전** (쓰지 마세요) |
| SR-IOV / 패스스루 | 네이티브에 가까운 I/O | 라이브 마이그레이션, 호스트 방화벽, 오버커밋 |
| multiqueue | 다중 연결 처리량 | 호스트 스레드·인터럽트 |

Proxmox의 기본값(`x86-64-v2-AES`, ballooning 켜짐, pinning 없음)이 "가장 빠른 값"이 아닌 이유가 이 표에 있어요. 기본값은 **어떤 클러스터에서도 마이그레이션되고, 자원을 유연하게 나눠 쓰는** 쪽을 택해요. 성능은 측정해서 필요한 VM에만 올리는 거예요.

## Proxmox에서는

VM 설정 파일(`/etc/pve/qemu-server/<VMID>.conf`)에 튜닝을 반영한 예시는 이런 모양이에요. **이 조합을 그대로 쓰라는 게 아니라, 각 줄이 어떤 원리에 대응하는지 보이기 위한 예**예요.

```
cores: 8
cpu: host                                        # 동일 CPU 클러스터일 때만
numa: 1                                          # VM이 NUMA 노드 하나보다 클 때
memory: 32768
balloon: 0                                       # 메모리 예측성 우선
hugepages: 1024                                  # 호스트에 1 GiB 페이지를 미리 예약했을 때
scsihw: virtio-scsi-single
scsi0: local-zfs:vm-100-disk-0,iothread=1,discard=on,ssd=1
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0,queues=8
```

설정이 실제 QEMU 옵션으로 어떻게 바뀌는지는 이 명령으로 확인해요.

```bash
qm showcmd 100 --pretty
#   → -cpu host..., -object iothread,id=iothread-virtioscsi0, -netdev ...,queues=8,vhost=on
#     같은 항목이 보이면 설정이 반영된 거예요 (정확한 문자열은 버전에 따라 달라요)
```

## 직접 확인해 보기

**병목 찾기부터.** 바꾸기 전에 이것들을 먼저 봐요.

```bash
# 1) CPU: 호스트가 포화인가, 게스트가 CPU를 기다리는가
top                       # 호스트: kvm 프로세스의 CPU%, 전체 idle
# 게스트 안에서 top → %st (steal). 높으면 호스트 경합. vCPU를 늘려도 해결 안 됨

# 2) VM exit: 어떤 이유로 얼마나 나가는가 (호스트, perf 설치 필요)
perf kvm stat live
#   → exit reason별 횟수와 평균 처리 시간. 인텔(VT-x) 호스트라면 EPT_VIOLATION, IO_INSTRUCTION,
#     MSR_WRITE, EXTERNAL_INTERRUPT, HLT 등이 보여요. (아래 이름은 모두 인텔 기준이에요.
#     AMD 호스트는 npf처럼 SVM의 exit 이름으로 나와요.) 특정 이유가 폭증하면 그 원인을 찾아요.
#     (예: IO_INSTRUCTION이 많으면 에뮬레이션 장치를 쓰고 있지 않은지)
```

```bash
# 3) NUMA: 호스트 토폴로지와 VM 메모리 배치
numactl --hardware                                   # 노드별 CPU 번호와 메모리 크기
numastat -p $(cat /var/run/qemu-server/100.pid)      # VM 100의 메모리가 어느 노드에 있는지
#   → 한 VM의 메모리가 여러 노드에 고르게 흩어져 있고 vCPU는 한 노드에 있다면 원격 접근이 많다는 신호
```

```bash
# 4) 디스크: 지연과 대기열
iostat -x 1               # 호스트: 장치별 r_await/w_await(ms), %util
# 게스트와 호스트에서 같은 fio 작업을 돌려 비교
fio --name=randread --rw=randread --bs=4k --iodepth=32 --numjobs=1 \
    --size=2G --direct=1 --ioengine=libaio --runtime=30 --time_based --filename=/path/testfile
#   → IOPS와 지연 분포(clat percentiles)를 봐요. 게스트/호스트 차이가 가상화 계층 비용이에요.
```

```bash
# 5) 네트워크: 큐 하나에 몰렸는가
iperf3 -c <서버> -P 4     # 병렬 연결 4개
# 게스트 안에서
ethtool -l eth0           # 큐 수 (Combined)
grep virtio /proc/interrupts   # 큐별 인터럽트가 여러 CPU에 퍼지는지
```

```bash
# 6) 메모리: huge page와 오버커밋
grep Huge /proc/meminfo   # HugePages_Total / Free, AnonHugePages(THP 사용량)
free -h                   # 호스트 스왑 사용량. 0이 아니면 오버커밋 압박을 의심
```

**실험 추천: 한 번에 하나씩.** 같은 VM에서 기준 측정 → `iothread=1` 추가 → 측정 → `queues` 추가 → 측정 순서로 해 보세요. 각 단계에서 **무엇이 좋아졌고, 무엇은 그대로인지**를 기록하면, 다음에 다른 VM을 튜닝할 때 어떤 옵션이 어떤 워크로드에 듣는지 감이 생겨요.

## 정리

- 튜닝은 **측정 → 병목 확인 → 원리로 처방 → 재측정**이에요. 체크리스트를 통째로 적용하지 마세요.
- 가상화 비용은 **VM exit, 주소 변환, 데이터 복사·전달, 원격 메모리** 네 가지예요. 각 튜닝 옵션은 이 중 하나를 줄여요.
- CPU는 타입·vCPU 수·NUMA·pinning, 메모리는 huge page와 밀도 기능의 선택, 디스크는 iothread·캐시·aio·discard, 네트워크는 virtio·vhost·multiqueue가 핵심이에요.
- 거의 모든 튜닝은 **유연성(마이그레이션, 오버커밋, 부하 분산)** 을 성능과 맞바꿔요. Proxmox 기본값이 보수적인 이유예요.

## 더 읽을거리

- Proxmox VE 관리자 가이드: Qemu/KVM Virtual Machines 장 (CPU, Memory, Hard Disk, Network Device 절)
- QEMU 문서: Block device options (`cache`, `aio`), IOThreads
- Linux 커널 문서: HugeTLB Pages (admin-guide/mm/hugetlbpage), Transparent Hugepage Support
- `perf-kvm(1)` 매뉴얼
- Red Hat, *Virtualization Tuning and Optimization Guide* (RHEL 문서. KVM 일반 원리에 해당)

## 관련 글

- 선수 지식: [B11] NUMA와 CPU 토폴로지 / [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring / [B26] 부채널 공격 기초: Spectre, 타이밍, Rowhammer
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [08] QEMU 프로세스 속을 열어 보면
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
