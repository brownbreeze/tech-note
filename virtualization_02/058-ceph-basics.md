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
