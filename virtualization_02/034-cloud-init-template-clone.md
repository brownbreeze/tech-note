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
