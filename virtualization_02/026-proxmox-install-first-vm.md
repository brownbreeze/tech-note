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
