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
