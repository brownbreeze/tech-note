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
