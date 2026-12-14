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
