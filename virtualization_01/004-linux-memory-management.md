# 004. 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable

> 분류: 가상화 · 기초 지식 B23 · 원문(티스토리): https://nyam-dh.tistory.com/73

> **한 줄 요약**: 리눅스는 빈 메모리를 놀리지 않고 **페이지 캐시**로 채워요. 그래서 `free`가 작아도 문제가 아니고, 진짜 봐야 할 숫자는 "캐시를 버리면 얼마나 더 쓸 수 있나"를 어림한 **MemAvailable**이에요. 메모리가 모자라면 커널은 **회수(reclaim)** 로 캐시를 버리고, 그래도 모자라면 **스왑**으로 내보내고, 마지막에는 **OOM killer**로 프로세스를 죽여요. KVM에서 VM 하나는 QEMU 프로세스 하나라서, 이 순서가 그대로 VM의 운명이 돼요.

## 이 글에서 답할 질문

- `free`를 보면 free가 거의 0인데, 왜 괜찮다고 할까요? MemAvailable은 무엇을 어림한 값일까요?
- 메모리가 모자랄 때 커널은 어떤 순서로 메모리를 마련할까요? 스왑은 언제 나쁘고 언제 괜찮을까요?
- OOM killer는 누구를 죽일까요? 왜 Proxmox 호스트에서는 VM이 갑자기 꺼질까요?
- overcommit, THP, KSM은 이 그림 어디에 끼어 있을까요?

## 💡 비유로 먼저 잡기

**책상 위 작업 공간**을 떠올려 보세요.

- 책상(RAM)에는 **지금 쓰는 서류(앱 메모리)** 와, 다시 볼지도 몰라 **펼쳐 둔 참고 자료(페이지 캐시)** 가 있어요. 참고 자료는 책장(디스크)에 원본이 있어서, 자리가 필요하면 그냥 덮어서 치우면 돼요.
- 책상이 비어 보이지 않는다고 꽉 찬 게 아니에요. "참고 자료를 치우면 얼마나 더 펼칠 수 있나"가 진짜 여유예요. 이게 **MemAvailable**이에요.
- 참고 자료를 다 치워도 모자라면, 지금 안 보는 **내 메모지**를 서랍(스왑)에 넣어요. 메모지는 원본이 없으니 버릴 수 없고, 넣었다 꺼내는 데 시간이 걸려요.
- 서랍도 꽉 차면 관리자가 **가장 자리를 많이 차지한 사람을 내보내요.** 이게 OOM killer예요.

비유가 깨지는 곳도 있어요. 참고 자료 중에는 **고쳐 쓴 흔적이 있는 것(dirty 페이지)** 도 있어서, 그건 치우기 전에 책장에 먼저 옮겨 적어야 해요. 그래서 "캐시는 언제든 공짜로 버린다"는 말은 반만 맞아요.

## 1. RAM은 어디에 쓰이나

물리 메모리는 크게 네 곳에 쓰여요. 단위는 페이지(보통 4KiB)예요([B03] 가상 메모리).

| 사용처 | 무엇 | 버릴 수 있나? |
|---|---|---|
| **익명 메모리** (anonymous) | 프로세스의 힙, 스택, `mmap(MAP_ANONYMOUS)`. 파일과 연결되지 않은 메모리 | 버릴 수 없음. 내보내려면 **스왑**이 필요 |
| **페이지 캐시** (page cache) | 파일 내용의 사본. 읽은 파일, 쓰고 아직 디스크에 안 내려간 파일 | 깨끗한(clean) 건 바로 버림. 더러운(dirty) 건 먼저 디스크에 쓰고 버림 |
| **커널 메모리** | 슬랩(slab) 캐시(inode, dentry 등), 페이지 테이블, 커널 스택, 드라이버 버퍼 | 일부만. 슬랩 중 `SReclaimable`은 회수 가능 |
| **빈 메모리** (free) | 아무도 안 쓰는 페이지 | - |

여기서 핵심 구분은 **"원본이 디스크에 있나"** 예요. 페이지 캐시는 원본이 파일이니 버려도 다시 읽으면 돼요. 익명 메모리는 원본이 없어서, 내보내려면 어딘가(스왑)에 저장해야 해요.

리눅스는 **빈 메모리를 낭비로 봐요.** 파일을 읽으면 그 내용을 페이지 캐시에 남겨 두고, 다음에 같은 파일을 읽을 때 디스크 대신 메모리에서 줘요. 그래서 오래 켜 둔 서버는 free가 거의 0에 가까워져요. 정상이에요.

> 📌 dirty 페이지와 writeback, `fsync`가 정확히 무엇을 보장하는지는 [B12] 디스크 I/O와 이벤트 루프에서 자세히 봐요.

![RAM의 사용처와 메모리가 모자랄 때 커널이 움직이는 순서](assets/B23-linux-memory-management/memory-pressure.png)

## 2. free와 MemAvailable 읽는 법

`free -m`은 이런 형태로 나와요.

```
               total        used        free      shared  buff/cache   available
Mem:           64000       41000         800         500       22200       21500
Swap:           8000         100        7900
```

| 열 | 뜻 |
|---|---|
| `total` | 커널이 관리하는 전체 RAM (펌웨어와 커널 이미지가 쓰는 일부는 빠져 있어요) |
| `used` | 익명 메모리와 회수 못 하는 커널 메모리가 주로 들어가요. 계산식은 `free` 버전에 따라 total − free − buff/cache 이거나 total − available 이에요 |
| `free` | 정말로 아무도 안 쓰는 페이지 |
| `shared` | tmpfs, 공유 메모리(`Shmem`). 파일처럼 보이지만 **스왑 없이는 버릴 수 없어요** |
| `buff/cache` | 페이지 캐시 + 버퍼 + 회수 가능한 슬랩 |
| `available` | **새 프로그램이 스왑 없이 더 쓸 수 있는 양의 추정치** = `MemAvailable` |

`available`이 `free + buff/cache`가 아닌 이유가 있어요. 캐시 중에도 지금 바로 못 버리는 게 있거든요. 커널은 대략 이렇게 어림해요.

- free에서 커널이 비상용으로 남겨 두는 몫(워터마크, 아래 3절)을 빼요.
- 파일 페이지 중 일부(전부가 아니라)를 더해요. 활발히 쓰는 캐시를 다 버리면 성능이 무너지니까요.
- 회수 가능한 슬랩 중 일부를 더해요.
- `shared`(tmpfs) 같은 건 캐시처럼 보여도 넣지 않아요.

`MemAvailable`은 리눅스 3.14(2014년)에 들어왔어요. 그 전에는 사람들이 `free + cached`로 계산했는데, tmpfs나 못 버리는 캐시까지 세서 여유를 과대평가했어요. 요즘 모니터링 도구 대부분이 이 값을 써요.

> 💡 "메모리가 부족한가?"를 볼 때는 `free`가 아니라 **`available`** 과 **스왑 입출력(초당 얼마나 오가나)** 을 보세요. 스왑을 **조금 차지하고 있는 것**보다 **계속 오가는 것**이 문제예요.

`/proc/meminfo`에는 더 자세한 항목이 있어요. 자주 보는 것만 추리면 이래요.

| 항목 | 뜻 |
|---|---|
| `MemTotal`, `MemFree`, `MemAvailable` | 위와 같음 |
| `Cached` | 페이지 캐시 (tmpfs 포함) |
| `Dirty`, `Writeback` | 디스크에 아직 안 쓴 / 지금 쓰는 중인 페이지 |
| `AnonPages` | 익명 메모리 |
| `Shmem` | tmpfs, 공유 메모리 |
| `SReclaimable`, `SUnreclaim` | 회수 가능 / 불가능 슬랩 |
| `SwapTotal`, `SwapFree` | 스왑 공간 |
| `Committed_AS`, `CommitLimit` | 약속한 메모리 총량과 한도 (6절 overcommit) |
| `AnonHugePages` | THP로 잡힌 익명 메모리 (7절) |

## 3. 회수(reclaim): 메모리를 마련하는 순서

새 페이지가 필요한데 free가 모자라면, 커널은 **이미 쓰이고 있는 페이지 중 덜 중요한 것**을 골라 비워요. 이걸 **회수**(reclaim)라고 해요.

### 누가, 언제

커널은 메모리 영역(zone)마다 세 개의 **워터마크**(min < low < high)를 둬요.

| 상황 | 누가 움직이나 |
|---|---|
| free가 **low** 아래로 | 커널 스레드 **kswapd**가 깨어나 뒤에서 회수해요. high까지 채우면 다시 잠들어요. 앱은 기다리지 않아요 |
| free가 **min** 근처까지 | 메모리를 달라고 한 그 프로세스가 **직접 회수**(direct reclaim)해요. 이때부터 앱이 눈에 띄게 멈칫해요 |
| 회수해도 안 됨 | OOM killer (5절) |

### 무엇부터

커널은 페이지를 **LRU 목록**으로 관리해요. 익명 페이지와 파일 페이지가 따로, 각각 "최근에 쓴 것(active)"과 "한동안 안 쓴 것(inactive)" 목록이 있어요. 회수는 inactive 쪽 꼬리부터 봐요.

| 페이지 종류 | 회수 방법 | 비용 |
|---|---|---|
| 깨끗한 파일 페이지 | 그냥 버림 | 가장 쌈. 다시 필요하면 파일에서 읽음 |
| 더러운 파일 페이지 | 디스크에 쓰고(writeback) 버림 | 디스크 쓰기만큼 |
| 익명 페이지 | 스왑에 쓰고 버림 | 스왑이 없으면 **불가능** |
| 회수 가능한 슬랩 | 커널 캐시(dentry, inode)를 줄임 | 나중에 파일 찾기가 느려질 수 있음 |

파일 페이지와 익명 페이지 중 어느 쪽을 더 먼저 회수할지는 `vm.swappiness`(0~200, 기본 60)로 기울여요. 값이 작을수록 파일 캐시를 먼저 버리고 스왑을 덜 써요. 0이라고 해서 스왑을 절대 안 쓰는 건 아니에요.

## 4. 스왑: 원본 없는 페이지의 서랍

**스왑**(swap)은 익명 페이지를 내보내 두는 디스크 공간이에요. 스왑 파티션이나 스왑 파일로 만들어요. 압축해서 RAM 안에 두는 **zram**, 스왑으로 가기 전에 압축 캐시를 두는 **zswap**도 있어요.

동작은 [B03] 가상 메모리의 page fault 그대로예요.

1. 커널이 익명 페이지를 스왑에 쓰고, 페이지 테이블 항목을 "없음 + 스왑 위치"로 바꿔요.
2. 프로세스가 그 주소를 다시 건드리면 page fault가 나요.
3. 커널이 스왑에서 읽어 와 새 물리 페이지에 넣고 페이지 테이블을 고쳐요. 디스크를 기다리니 이걸 **major fault**라고 해요.

스왑이 나쁜 경우와 괜찮은 경우를 나눠야 해요.

| 상황 | 평가 |
|---|---|
| 부팅 때만 쓰고 안 쓰는 페이지가 스왑에 조용히 앉아 있음 | **이득.** 그 RAM을 페이지 캐시에 쓸 수 있어요 |
| 자주 쓰는 페이지가 계속 나갔다 들어옴 (**스래싱**, thrashing) | **재앙.** CPU는 놀고 모두가 디스크를 기다려요 |

스래싱 상태는 "아직 OOM은 아닌데 기계가 거의 멈춘" 상태라서 OOM보다 더 나쁠 수 있어요. 최근 커널은 `/proc/pressure/memory`(PSI, Pressure Stall Information)로 "메모리 때문에 태스크가 멈춰 있던 시간 비율"을 보여 줘요. systemd-oomd 같은 도구는 이 값을 보고 커널 OOM보다 먼저 손을 써요.

## 5. OOM killer: 마지막 수단

회수와 스왑으로도 페이지를 못 만들면, 커널은 **프로세스 하나를 죽여서** 그 메모리를 돌려받아요. 이게 **OOM**(Out Of Memory) **killer**예요.

- 후보마다 **oom_score**를 매겨요. 기본은 **그 프로세스가 차지한 메모리**(RSS + 스왑 + 페이지 테이블)를 전체 대비 비율로 본 값이에요. 많이 쓸수록 먼저 죽어요.
- 여기에 **`oom_score_adj`**(−1000~1000)를 더해 조정해요. −1000이면 절대 안 죽이고, 양수면 더 잘 죽어요. `/proc/<PID>/oom_score_adj`에 있어요.
- 죽이면 커널 로그에 `Out of memory: Killed process <PID> (<이름>)` 같은 줄이 남아요.

OOM은 **범위**가 있어요.

| 범위 | 언제 | 누가 죽나 |
|---|---|---|
| 시스템 전체 OOM | 기계 전체에 메모리가 없음 | 기계 전체에서 점수가 가장 높은 프로세스 |
| cgroup OOM | 그룹이 `memory.max`를 넘었는데 그룹 안에서 회수가 안 됨 | **그 그룹 안**에서 고름. 다른 그룹은 무사 |

cgroup의 메모리 한도와 계층은 [B17] systemd, cgroup, 스케줄러 기초에서 봐요.

## 6. overcommit: 약속과 실제 사이

`malloc(8GB)`이 성공했다고 8GB가 생긴 건 아니에요. 리눅스는 주소만 내주고, 실제 페이지는 **처음 건드릴 때** 붙여요([B06] 시스템 콜과 사용자/커널 공간의 mmap과 RSS). 그래서 프로세스들이 약속받은 총량(`Committed_AS`)은 실제 RAM보다 훨씬 클 수 있어요. 이걸 **overcommit**이라고 해요.

| `vm.overcommit_memory` | 정책 |
|---|---|
| `0` (기본) | 휴리스틱. 터무니없이 큰 요청만 거절하고 대부분 허락 |
| `1` | 항상 허락 |
| `2` | 엄격. 약속 총량이 `CommitLimit`(스왑 + RAM × `overcommit_ratio`%)을 넘으면 거절 |

기본 정책에서는 **실패가 할당 시점이 아니라 사용 시점에 와요.** `malloc`은 성공했는데, 나중에 그 메모리를 실제로 채우다 RAM이 바닥나면 OOM killer가 나서요. 대신 안 쓰는 예약 때문에 프로그램이 거절당하는 일은 거의 없어요. 이게 리눅스가 overcommit을 기본으로 하는 이유예요.

## 7. THP와 KSM: 메모리 관리자의 두 가지 부가 기능

**THP**(Transparent Huge Pages)는 2MiB 큰 페이지를 **앱이 요청하지 않아도** 자동으로 쓰는 기능이에요. 큰 페이지 하나가 TLB 항목 하나로 2MiB를 덮으니 TLB miss가 줄어요([B03] 가상 메모리).

- `/sys/kernel/mm/transparent_hugepage/enabled`가 `always`, `madvise`(요청한 영역만), `never` 중 하나예요. 배포판마다 기본값이 달라요.
- 커널 스레드 **khugepaged**가 뒤에서 4KiB 페이지들을 2MiB로 합치기도 해요.
- 대가: 2MiB 연속 공간을 마련하려고 메모리를 정리(compaction)하다 지연이 튈 수 있고, 조금만 쓰는 영역에도 2MiB를 잡아 메모리가 늘 수 있어요.

미리 예약해 두는 **hugetlbfs**(정적 huge page)는 THP와 달라요. 부팅 때 떼어 둔 큰 페이지는 회수도 스왑도 안 되는 대신 확실해요.

**KSM**(Kernel Samepage Merging)은 내용이 같은 페이지를 찾아 하나로 합치는 기능이에요. 합친 페이지는 쓰기 금지로 두고, 누가 쓰려고 하면 그때 복사해요(쓰기 시 복사). 원리와 보안 문제는 [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM과 [B26] 부채널 공격 기초에서 봐요.

## 대가: 메모리를 "꽉 채워 쓰는" 설계의 양면

| 설계 | 얻는 것 | 잃는 것 |
|---|---|---|
| 빈 메모리를 페이지 캐시로 채움 | 파일 읽기가 빨라짐 | free 숫자로는 여유를 알 수 없음 |
| 회수를 kswapd가 미리 | 앱이 기다리지 않음 | 압박이 크면 direct reclaim으로 지연 |
| 스왑 | 안 쓰는 익명 페이지를 치움 | 잘못 쓰면 스래싱 |
| overcommit | 예약만 하고 안 쓰는 프로그램도 잘 돎 | 실패가 나중에, OOM이라는 형태로 옴 |
| OOM killer | 기계 전체가 멈추는 것보다 하나를 희생 | 희생자가 가장 큰 프로세스, 즉 **가장 중요한 것**일 수 있음 |

## 가상화와의 연결

KVM에서 **VM 하나 = QEMU 프로세스 하나**이고, 게스트 RAM은 그 프로세스의 **익명 메모리**예요([02] 하이퍼바이저 Type 1 vs Type 2, 진짜 기준은?). 이 글의 모든 규칙이 VM에 그대로 적용돼요.

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 게스트 RAM = 익명 메모리, RSS | [02] VM 메모리가 QEMU의 `VmRSS`로 잡히는 이유. 게스트가 처음 건드려야 늘어요 |
| 페이지 캐시가 빈 메모리를 채움 | [14] 게스트 리눅스도 남는 RAM을 캐시로 채우고, 해제한 페이지를 하드웨어에 알리지 않아요. 그래서 호스트에서 본 VM 메모리는 **한 번 커지면 줄지 않아요** |
| 호스트의 스왑 | [14] 호스트가 VM 메모리를 스왑하면 게스트는 그걸 모르고, **이중 페이징**이 생겨요. ballooning은 이 문제를 게스트 협조로 풀어요 |
| 게스트 안의 회수·스왑·OOM | [14] 풍선이 부풀면 게스트 커널이 평범한 회수를 해서 페이지를 내줘요. 너무 부풀면 게스트 안에서 스왑, 최후에는 OOM |
| MemAvailable | [14] balloon의 stats 큐가 게스트의 사용 가능 메모리를 보고해서, Proxmox가 진짜 사용량을 알 수 있어요 |
| 페이지 캐시가 아닌 캐시 | [17] ZFS의 **ARC**는 리눅스 페이지 캐시가 아니라 커널 모듈이 따로 잡은 메모리예요. 그래서 `free`에서 `buff/cache`가 아니라 **`used`** 쪽에 보이고, ARC가 VM과 같은 RAM을 두고 경쟁해요 |
| 호스트 OOM killer | 호스트 RAM이 바닥나면 점수가 가장 높은 프로세스, 보통 **가장 큰 VM의 QEMU**가 죽어요. 게스트 입장에서는 전원이 뽑힌 것과 같아요 |
| cgroup OOM | [24] 컨테이너의 `memory.max`를 넘으면 **그 컨테이너 안에서만** OOM kill이 일어나요 |
| THP, 정적 huge page, KSM | [02] KVM이 리눅스에서 공짜로 받는 기능들. [34] 예약 hugepage는 ballooning·KSM·오버커밋과 함께 쓸 수 없어요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) 메모리 요약
free -m
#   → free보다 available을 보세요. buff/cache가 크면 캐시로 잘 쓰고 있는 거예요.

# 2) 자세한 항목
grep -E 'MemTotal|MemFree|MemAvailable|^Cached|Dirty|AnonPages|Shmem:|SReclaimable|Committed_AS|CommitLimit|AnonHugePages' /proc/meminfo

# 3) 페이지 캐시가 차는 모습 (큰 파일을 한 번 읽고 다시 free)
cat /some/big/file > /dev/null
free -m
#   → buff/cache가 그 파일 크기만큼 늘어요. 다시 읽으면 훨씬 빨라요.

# 4) 스왑이 "오가는지" 보기
vmstat 1 5
#   → si(swap in), so(swap out) 열이 계속 0이 아니면 스왑이 오가고 있는 거예요.
#     swpd(스왑에 있는 양)만 크고 si/so가 0이면 대개 괜찮아요.

# 5) 메모리 압박 정도
cat /proc/pressure/memory
#   → some avg10=... 형태로, 최근 10초/60초/300초 동안 메모리 때문에 멈춘 시간 비율이 나와요.

# 6) OOM 기록
journalctl -k | grep -i -E 'out of memory|oom'
#   → "Out of memory: Killed process ..." 줄이 있으면 OOM killer가 움직인 거예요.

# 7) THP와 swappiness
cat /sys/kernel/mm/transparent_hugepage/enabled   # [always] madvise never 처럼 대괄호가 현재 값
sysctl vm.swappiness vm.overcommit_memory
```

Proxmox 노드라면 VM 하나를 켜 두고 이렇게 봐요. `100`은 VM ID예요.

```bash
PID=$(cat /var/run/qemu-server/100.pid)
grep -E 'VmRSS|VmSwap' /proc/$PID/status   # 게스트 RAM 중 실제로 붙은 양과 스왑된 양
cat /proc/$PID/oom_score                  # 클수록 OOM 때 먼저 죽어요. 큰 VM일수록 높아요

# ZFS 호스트라면 ARC 크기 (바이트)
awk '$1=="size"{print $3}' /proc/spl/kstat/zfs/arcstats
#   → 이 값이 free의 used 안에 들어 있어요.
```

## 정리

- RAM은 **익명 메모리, 페이지 캐시, 커널 메모리, 빈 메모리**로 나뉘어요. 페이지 캐시는 원본이 파일이라 버릴 수 있고, 익명 메모리는 스왑 없이는 못 버려요.
- 여유는 `free`가 아니라 **`MemAvailable`**(available)로 봐요. 스왑은 차지한 양보다 **오가는 속도**가 문제예요.
- 메모리가 모자라면 **kswapd 회수 → direct reclaim → 스왑 → OOM killer** 순으로 버텨요. OOM은 기본적으로 **가장 많이 쓰는 프로세스**를 죽이고, cgroup 안에서만 일어날 수도 있어요.
- 리눅스는 기본으로 **overcommit**해서, 실패가 할당이 아니라 사용 시점에 와요.
- KVM의 VM은 QEMU의 익명 메모리라서 호스트의 회수·스왑·OOM 규칙을 그대로 받아요.

## 더 읽을거리

- 리눅스 커널 문서 *Documentation/filesystems/proc.rst* (`/proc/meminfo` 항목 설명)
- 리눅스 커널 문서 *Documentation/admin-guide/sysctl/vm.rst* (swappiness, overcommit, watermark)
- 리눅스 커널 문서 *Documentation/admin-guide/mm/transhuge.rst*, *ksm.rst*
- 리눅스 커널 문서 *Documentation/accounting/psi.rst*
- M. Gorman, *Understanding the Linux Virtual Memory Manager*, Prentice Hall, 2004 (옛 커널 기준이지만 회수 개념의 고전)

## 관련 글

- [02] 하이퍼바이저 Type 1 vs Type 2, 진짜 기준은?
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [24] 컨테이너는 가벼운 VM이 아니다
- [34] Proxmox 성능 튜닝: 원리로 고르는 체크리스트
- [B03] 가상 메모리: 페이지 테이블과 TLB
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring
- [B17] systemd, cgroup, 스케줄러 기초
- [B26] 부채널 공격 기초: Spectre, 타이밍, Rowhammer
