# 019. QEMU 프로세스 속을 열어 보면

> 분류: 가상화 · 본편 08 · 원문(티스토리): https://nyam-dh.tistory.com/79

> **한 줄 요약**: Proxmox VM 하나는 호스트에서 **QEMU 프로세스 하나**예요. 그 안에는 vCPU마다 스레드가 하나씩 있고, 장치 이벤트를 처리하는 **메인 루프**와 선택적인 **iothread**가 있어요. 이 스레드들은 **BQL**이라는 큰 락 하나를 나눠 쓰고, 장치는 **QOM** 객체 트리로, 디스크는 **블록 노드 그래프**로 조립돼요. 바깥에서는 **QMP**라는 JSON 소켓으로 이 모든 걸 조작해요.

## 이 글에서 답할 질문

- QEMU 프로세스 안에는 어떤 스레드가 있고, 각자 무엇을 할까요?
- 게스트가 MMIO 주소에 쓰면, QEMU 안에서 어떤 코드가 어떤 순서로 불릴까요?
- BQL은 왜 생겼고, iothread는 BQL의 어떤 문제를 풀까요?
- Proxmox는 실행 중인 VM에 디스크를 붙이거나 백업을 걸 때 QEMU에게 어떻게 말할까요?

## 💡 비유로 먼저 잡기

QEMU 프로세스를 **작은 공장**이라고 생각해 보세요.

- **생산 라인 작업자**(vCPU 스레드)는 대부분 진짜 기계(KVM)에서 일해요. 가끔 "이 부품은 사람이 처리해야 해요"(VM exit)라며 공장 사무실로 와요.
- **공장 사무실**(메인 루프)은 택배, 전화, 타이머 같은 이벤트를 하나씩 처리해요.
- 사무실에는 **열쇠가 하나뿐인 문서고**(BQL)가 있어요. 공장 상태를 바꾸려면 이 열쇠를 들고 있어야 해요. 작업자가 늘면 열쇠 줄이 길어져요.
- 그래서 일이 많은 부서(디스크 I/O)에는 **전용 별관**(iothread)을 지어 따로 일하게 해요.
- **부품 카탈로그**(QOM)에는 모든 장치가 계층으로 정리돼 있고, **본사와의 전화선**(QMP)으로 공장 밖에서 지시가 들어와요.

비유가 깨지는 곳: 진짜 공장 작업자는 사무실 일을 기다리지만, vCPU 스레드는 **직접 열쇠를 들고** 사무실 일을 처리해요. 메인 루프에 일을 넘기는 게 아니에요.

## 문제: 장치 수십 개를 한 프로세스에서 어떻게 흉내 내나

[05] KVM과 QEMU, I/O 가상화에서 본 것처럼, KVM은 CPU와 메모리를 맡고 **장치는 QEMU가** 맡아요. QEMU가 풀어야 할 문제는 이래요.

1. **동시성**: vCPU 여러 개가 동시에 장치 레지스터를 건드려요. 동시에 디스크 완료, 네트워크 패킷, 타이머, 관리 명령도 와요.
2. **다양성**: PCI 버스, USB 컨트롤러, 디스크 컨트롤러, NIC, 그래픽까지 수백 종류의 장치 모델을 조합해야 해요. 머신 종류(i440fx, q35)마다 조합이 달라요.
3. **실행 중 변경**: 실행 중에 디스크를 붙이고, 스냅샷을 찍고, 다른 호스트로 옮겨야 해요.

QEMU의 내부 구조는 이 세 문제에 대한 답이에요. 동시성은 **스레드 모델과 BQL**, 다양성은 **QOM과 메모리 API**, 실행 중 변경은 **블록 그래프와 QMP**가 맡아요.

## 원리 1: 스레드 모델

KVM 가속을 쓰는 QEMU 프로세스 안에는 보통 이런 스레드가 있어요.

![QEMU 프로세스의 스레드 모델과 BQL](assets/08-qemu-internals/thread-model.png)

| 스레드 | 수 | 하는 일 |
|---|---|---|
| **메인 루프 스레드** | 1 | 이벤트 루프. 파일 디스크립터(tap, 소켓, eventfd), 타이머, 하단 처리(bottom half)를 기다렸다가 콜백 실행. QMP 명령도 여기서 처리 |
| **vCPU 스레드** | vCPU당 1 | `ioctl(KVM_RUN)`으로 게스트 실행. exit가 나면 돌아와서 MMIO/PIO를 처리하고 다시 `KVM_RUN` |
| **iothread** | 설정한 만큼 | 자기만의 이벤트 루프(AioContext)를 돌리며 특정 장치(주로 virtio-blk/scsi)의 I/O만 처리 |
| **워커 스레드** | 필요에 따라 | 블로킹 시스템 콜(예: `aio=threads`일 때 `pread`/`pwrite`)을 대신 실행하는 스레드 풀. `aio=threads`는 디스크 읽기·쓰기를 비동기 인터페이스 대신 **일반 시스템 콜을 워커 스레드에서 돌려** 처리하는 방식이에요([18] 디스크 I/O 경로) |
| 기타 | 몇 개 | RCU 콜백 처리, 마이그레이션, VNC/SPICE 등 |

여기에 vhost-net을 쓰면 호스트 커널 쪽 vhost 워커도 생겨요([07] virtio 깊이 보기).

### 이벤트 루프와 AioContext

메인 루프는 GLib 이벤트 루프 위에 QEMU의 **AioContext**를 얹은 구조예요. (**GLib**은 GNOME 프로젝트에서 나온 C 범용 라이브러리예요. 자료구조와 함께 "파일 디스크립터·타이머를 등록해 두면 준비됐을 때 콜백을 불러 주는" 이벤트 루프(`GMainLoop`)를 제공해요. QEMU는 그 루프를 빌려 쓰고, 블록 I/O처럼 빨라야 하는 부분은 자체 AioContext로 처리해요.) AioContext는 "이 파일 디스크립터가 읽을 수 있게 되면 이 함수를 불러 줘", "이 시각이 되면 이 타이머를 불러 줘", "다음 루프 반복 때 이 함수를 불러 줘(bottom half)" 같은 등록을 받아요. 루프는 `ppoll`(리눅스에서는 상황에 따라 `epoll`이나 io_uring)로 기다리다가, 준비된 것의 콜백을 차례로 실행해요.

중요한 규칙은 **콜백은 절대 오래 막히면 안 된다**는 거예요. 콜백 하나가 디스크 읽기를 동기적으로 기다리면 루프 전체(= 그 루프가 맡은 모든 장치)가 멈춰요. 그래서 QEMU는 두 가지 도구를 써요.

- **비동기 I/O**: io_uring, Linux AIO 같은 커널 비동기 인터페이스로 요청을 던지고, 완료 알림을 이벤트 루프의 파일 디스크립터로 받아요.
- **코루틴**: 블록 계층 코드는 코루틴 안에서 돌아요. "읽기 요청을 던지고 결과를 기다린다"를 순차 코드처럼 쓰되, 기다리는 순간 코루틴이 **양보(yield)** 해서 이벤트 루프가 다른 일을 해요. 완료되면 그 지점부터 다시 이어져요.

### BQL: 큰 락 하나

QEMU 초기에는 스레드가 하나뿐이었어요. vCPU도 그 스레드에서 번갈아 돌렸어요(TCG). KVM과 멀티코어 게스트가 나오면서 vCPU마다 스레드를 만들었는데, 수백 개 장치 모델의 코드는 **"동시에 불리지 않는다"는 가정**으로 쓰여 있었어요. 장치마다 락을 넣는 건 너무 큰 작업이었어요.

그래서 택한 방법이 **BQL**(Big QEMU Lock, 옛 이름 "iothread mutex")이에요. 장치마다 락을 따로 두는 대신, **프로세스 전체에 락 하나**를 두고 장치 코드를 실행하는 동안 그 락을 잡게 하는 방식이에요. 리눅스 커널도 SMP 초기에 같은 이유로 커널 전체를 감싸는 큰 락(Big Kernel Lock)을 썼다가 오랜 시간에 걸쳐 걷어냈어요.

- 게스트 코드를 실행하는 동안(`KVM_RUN` 안)에는 BQL을 **놓아요**. 그래서 vCPU들은 진짜로 병렬로 돌아요.
- exit가 나서 장치를 처리해야 하면 BQL을 **잡고** 처리해요.
- 메인 루프도 콜백을 실행할 때 BQL을 잡아요.

결과적으로 **장치 에뮬레이션 코드는 한 번에 한 스레드만** 실행돼요. 장치 코드 작성자는 동시성을 거의 신경 쓰지 않아도 돼요. 대신 대가가 있어요.

- 디스크 I/O 완료가 많으면 메인 루프가 BQL을 오래 잡고, 그동안 다른 vCPU의 MMIO 처리가 기다려요.
- vCPU가 많을수록 BQL 경쟁이 심해져요.
- 메인 루프가 QMP 명령(예: 큰 디스크 작업 시작)을 처리하느라 바쁘면 장치 반응이 늦어져요.

KVM 덕분에 자주 쓰는 경로 상당수는 이미 BQL을 피해요. LAPIC는 커널에 있고([06] 인터럽트와 타이머 가상화), virtio-net 데이터 경로는 vhost가 처리해요. 남은 큰 덩어리가 **디스크 I/O**예요.

### iothread: 디스크 I/O를 BQL 밖으로

**iothread**는 메인 루프와 별개의 이벤트 루프를 가진 스레드예요. virtio-blk나 virtio-scsi 장치를 iothread에 붙이면 그 장치의 virtqueue 알림(ioeventfd), 비동기 I/O 완료, 인터럽트 발생(irqfd)이 전부 **iothread 안에서, BQL 없이** 처리돼요. 이 경로를 예전에는 "dataplane"이라고 불렀어요.

- 장점: 디스크 I/O가 메인 루프와 BQL 경쟁에서 벗어나요. 디스크가 여러 개면 각자 다른 iothread에서 병렬로 처리돼요.
- 제약: 블록 계층 코드가 여러 AioContext에서 안전하게 돌도록 만드는 작업이 오래 걸렸어요. 일부 기능은 BQL을 잡고 **drain**한 뒤 처리해요. drain은 그 블록 노드로 **새 요청이 들어가지 못하게 막고, 이미 나간 요청(in-flight)이 모두 끝날 때까지 기다리는 것**이에요. 그동안 게스트가 낸 디스크 요청은 큐에서 대기하고, 그래프를 바꾸는 작업이 끝나면 다시 흘러가요. 그래서 iothread 장치에 대한 관리 작업(스냅샷, 백업 시작 등)이 순간적으로 그 디스크의 I/O를 멈추게 할 수 있어요. vCPU나 다른 디스크가 멈추는 건 아니에요.

## 원리 2: 장치 모델 — QOM과 메모리 API

### QOM: QEMU의 객체 시스템

QEMU는 C로 쓰였지만 장치들을 **클래스 계층**으로 관리해요. 이게 **QOM**(QEMU Object Model)이에요.

- 타입마다 `TypeInfo`를 등록해요. 이름, 부모 타입, 인스턴스 크기, 클래스 초기화 함수, 인스턴스 초기화 함수가 들어 있어요.
- 상속 예: `object` → `device` → `pci-device` → `virtio-pci` → `virtio-net-pci`
- 객체는 **속성(property)** 을 가져요. 명령줄의 `-device virtio-net-pci,mac=...,netdev=...`에서 `mac`, `netdev`가 속성이에요. 실행 중에도 QMP의 `qom-get`/`qom-set`으로 읽고 쓸 수 있어요.
- 장치는 만들기(instance init)와 **실현(realize)** 이 분리돼요. 속성을 다 채운 뒤 realize에서 실제로 버스에 꽂히고 자원(메모리 영역, 인터럽트)을 할당받아요. 핫플러그는 실행 중에 realize를 하는 것과 같아요.
- 모든 객체는 `/machine/...` 같은 경로로 하나의 **객체 트리**에 매달려요. 장치는 버스(PCI 버스, virtio 버스, SCSI 버스)를 통해 부모-자식 관계를 가져요.

이 구조 덕분에 Proxmox가 만든 긴 명령줄은 사실 "어떤 타입의 객체를 어떤 속성으로 만들어 어느 버스에 꽂아라"는 목록이에요. `qm showcmd`의 `-device` 줄 하나하나가 QOM 객체 하나예요.

### 메모리 API: 주소를 장치로 연결하기

게스트가 주소 X에 접근했을 때 "이건 RAM인가, 어느 장치의 레지스터인가?"를 정하는 게 **메모리 API**예요.

- **MemoryRegion**: 주소 공간의 한 조각이에요. 종류는 RAM(호스트 메모리가 뒷받침), **MMIO**(읽기/쓰기 콜백을 가진 장치 영역), alias(다른 영역의 일부를 다른 주소에 보이기), container(하위 영역 묶음)가 있어요.
- 장치는 realize 때 자기 레지스터용 MemoryRegion을 만들고 `read`/`write` 콜백을 달아요. PCI 장치라면 게스트가 BAR 주소를 정하는 순간 그 위치에 매핑돼요. virtio-pci는 BAR 하나를 container 영역으로 만들고, 그 **안에** common·isr·device·notify 하위 영역을 둬요. 그래서 BAR가 옮겨지면 하위 영역도 함께 옮겨져요.
- 모든 영역을 합친 트리를 우선순위에 따라 납작하게 펴서 **FlatView**(겹침 없는 구간 목록)를 만들어요.
- **KVM과의 연결**: QEMU는 FlatView에서 RAM 구간만 골라 KVM에 **memslot**으로 등록해요(`KVM_SET_USER_MEMORY_REGION`). 그래서 RAM 접근은 EPT로 바로 처리되고([04] VT-x와 메모리 가상화), memslot이 없는 MMIO 구간에 접근하면 exit가 나서 QEMU로 와요.

![게스트의 MMIO 쓰기 하나가 장치 콜백에 도착하기까지](assets/08-qemu-internals/mmio-dispatch.png)

정리하면 MMIO 쓰기 하나의 경로는 이래요.

1. 게스트가 virtio 장치의 BAR 주소에 쓰기 → memslot 없음 → VM exit
2. KVM이 `KVM_RUN`에서 돌아오며 `exit_reason = KVM_EXIT_MMIO`, 주소, 크기, 데이터를 공유 구조체(`kvm_run`)에 담아요.
3. vCPU 스레드가 **BQL을 잡고** `address_space_memory`에서 그 주소를 찾아요(FlatView 검색).
4. 찾은 MemoryRegion의 `write` 콜백(장치 코드)을 불러요.
5. 장치 코드가 상태를 바꾸고, 필요하면 bottom half나 타이머를 등록해요.
6. BQL을 놓고 다시 `KVM_RUN`.

virtio의 notify 쓰기처럼 자주 오는 쓰기는 **ioeventfd**로 등록해서 3~4단계 없이 커널에서 eventfd 신호로 끝나게 해요([05] KVM과 QEMU, I/O 가상화).

## 원리 3: 블록 계층 — 디스크는 노드 그래프

게스트가 보는 디스크 하나 뒤에는 **블록 노드(BlockDriverState)의 그래프**가 있어요.

![QEMU 블록 계층: 장치에서 파일까지의 노드 그래프](assets/08-qemu-internals/block-graph.png)

| 층 | 예 | 하는 일 |
|---|---|---|
| **BlockBackend** | (장치에 붙는 손잡이) | 게스트 장치(virtio-blk 등)가 붙잡는 지점. 그래프의 뿌리 |
| **필터 노드** | throttle, copy-before-write | 지나가는 요청을 가로채서 속도 제한, 백업용 복사 등 |
| **포맷 노드** | qcow2, raw, vmdk | 이미지 형식 해석. qcow2라면 **L1/L2 테이블**(qcow2 파일 안의 2단계 주소 변환표)로 게스트 오프셋을 파일 오프셋으로 변환하고, 백킹 파일(backing) 자식을 가질 수 있음 |
| **프로토콜 노드** | file, host_device, rbd, iscsi, nbd | 실제 저장소에 접근. 로컬 파일, 블록 장치, Ceph RBD, 네트워크 블록 |

> 📌 여기서 L1/L2는 qcow2의 주소 변환표 이름이에요. [06]편의 CPU 캐시 L1/L2, [09]편의 중첩 가상화 L0/L1/L2와는 관계없어요.

포맷 노드는 저마다 자기 **file 자식**(프로토콜 노드)을 가져요. 스냅샷으로 생긴 backing qcow2 노드도 자기 파일을 여는 file 노드가 따로 있어요.

요청은 뿌리에서 잎으로 내려가며 각 노드의 드라이버 함수를 거쳐요. 이 구조가 주는 힘은 **실행 중에 그래프를 바꿀 수 있다**는 거예요.

- **스냅샷**: 기존 노드 위에 새 qcow2 노드를 얹고 기존 것을 backing으로 둬요.
- **블록 작업(block job)**: mirror(다른 노드로 복제하면서 계속 동기화 → 디스크 이동, 로컬 디스크 마이그레이션), backup(시점 복사), stream/commit(백킹 체인 합치기)이 모두 그래프 위의 작업이에요.
- **dirty bitmap**: 노드에 "마지막 백업 이후 바뀐 블록" 비트맵을 달아 증분 백업을 해요.

이 기능들이 Proxmox의 디스크 이동, 백업, 스냅샷의 바탕이에요. 각 기능의 실제 동작은 [19] 스냅샷의 실제 동작, [26] vzdump 백업의 원리, [30] 라이브 마이그레이션의 원리에서 다뤄요. 캐시 모드와 aio 방식 같은 I/O 경로 설정은 [18] 디스크 I/O 경로에서 다뤄요.

## 원리 4: QMP — 바깥과 대화하는 창구

**QMP**(QEMU Machine Protocol)는 유닉스 소켓 위의 **JSON 프로토콜**이에요. 명령은 **QAPI**라는 스키마로 정의되고, 여기서 C 코드와 문서가 자동 생성돼요. 그래서 명령의 인자와 반환 형식이 엄격해요.

대화는 이런 순서예요.

```
← {"QMP": {"version": {...}, "capabilities": [...]}}      # 연결하면 서버가 인사
→ {"execute": "qmp_capabilities"}                          # 협상. 이걸 보내야 명령 모드로 들어가요
← {"return": {}}
→ {"execute": "query-status"}
← {"return": {"status": "running", "running": true, ...}}
← {"event": "STOP", "timestamp": {...}}                     # 언제든 비동기 이벤트가 올 수 있어요
```

- **명령(command)**: `query-status`, `query-block`, `query-cpus-fast`, `device_add`, `blockdev-add`, `migrate`, `qom-list`, `qom-get` 등
- **이벤트(event)**: `SHUTDOWN`, `STOP`, `RESUME`, `BLOCK_JOB_COMPLETED`, `DEVICE_DELETED` 등. 요청하지 않아도 QEMU가 알려 줘요.

**HMP**(Human Monitor Protocol)는 사람용 텍스트 모니터예요(`info status` 같은 명령). 스크립트에서는 QMP를 써야 해요. HMP 출력 형식은 버전마다 바뀔 수 있지만 QMP는 호환성을 지키니까요. QMP에는 HMP 명령을 대신 실행하는 `human-monitor-command`도 있어요.

QMP 명령은 대부분 **메인 루프에서 BQL을 잡고** 실행돼요. 오래 걸리는 작업은 명령이 바로 돌아오고, 실제 일은 job으로 백그라운드에서 진행되면서 이벤트로 진행 상황을 알려요.

## 분류 기준: QEMU 안의 일은 어디서 도나

이 글의 내용을 "어떤 스레드가, BQL을 잡고 하나"로 정리하면 이래요.

| 일 | 실행 위치 | BQL |
|---|---|---|
| 게스트 명령 실행 | vCPU 스레드 (`KVM_RUN` 안) | 안 잡음 |
| MMIO/PIO 장치 에뮬레이션 | vCPU 스레드 | **잡음** |
| 타이머, 네트워크(비 vhost), 일반 장치 이벤트 | 메인 루프 | **잡음** |
| QMP 명령 처리 | 메인 루프 | **잡음** |
| iothread에 붙은 디스크의 I/O | iothread | 안 잡음 |
| vhost-net 패킷 처리 | 호스트 커널 vhost 워커 | QEMU와 무관 |
| LAPIC 접근, 인터럽트 주입 | 호스트 커널 KVM | QEMU와 무관 |

성능 튜닝은 대체로 **BQL을 잡는 줄에서 일을 빼서 아래 줄로 옮기는 작업**이에요.

## 대가: 왜 이렇게 생겼나

- **BQL**은 수백 개 장치 모델을 고치지 않고 멀티 vCPU를 지원한 실용적인 선택이에요. 대가는 확장성이에요. 장기적으로 핵심 장치부터 BQL 밖으로 빼는 작업이 계속되고 있어요.
- **iothread**는 디스크 성능을 얻는 대신 설정이 늘고, 일부 관리 작업에서 순간 정지(drain)가 생길 수 있어요.
- **QOM과 블록 그래프**는 유연하지만 복잡해요. 그래서 Proxmox 같은 관리 도구가 이 조립을 대신해 줘요.
- **QEMU는 큰 C 프로그램**이에요. 게스트가 다룰 수 있는 장치 모델 코드가 곧 공격 면적이에요. 그래서 배포판들은 QEMU를 권한이 제한된 상태로 돌리고, 쓰지 않는 장치는 빼서 빌드하기도 해요.

## Proxmox에서는

Proxmox의 `qemu-server`는 VM 설정을 읽어 QEMU 명령줄을 만들고, 실행 중에는 QMP로 QEMU를 조작해요. ([10] Proxmox란? 구조 한눈에)

| 무엇 | 어디서 보나 |
|---|---|
| QEMU 명령줄 | `qm showcmd VMID --pretty` |
| QEMU 프로세스 PID | `/var/run/qemu-server/VMID.pid` |
| QMP 소켓 | `/var/run/qemu-server/VMID.qmp` (Proxmox가 쓰는 소켓) |
| HMP 모니터 | `qm monitor VMID` (Proxmox가 QMP를 통해 HMP 명령을 대신 실행) |
| iothread | 디스크 옵션 `iothread=1` → 그 디스크 전용 iothread 객체가 만들어져요. virtio-scsi라면 `scsihw: virtio-scsi-single`이어야 디스크마다 따로 붙일 수 있어요 |
| 스레드 이름 | 스레드에 "CPU 0/KVM" 같은 이름이 붙어요. 예전 Proxmox는 `-name ...,debug-threads=on`을 붙여 이름을 켰어요. QEMU 11부터는 스레드 이름이 항상 켜지고 이 옵션은 deprecated라서, 최신 qemu-server는 QEMU 버전에 따라 `-name <이름>`만 붙여요 |

GUI에서 디스크를 붙이거나(핫플러그), 백업·스냅샷·마이그레이션을 시작하면 Proxmox가 QMP로 `device_add`, `blockdev-add`, 블록 작업, `migrate` 같은 명령을 보내는 거예요. VM이 꺼질 때 Proxmox의 `qmeventd`가 QMP 이벤트를 받아 후처리를 해요.

> 💡 QMP 소켓에 직접 `socat` 등으로 붙어 명령을 보낼 수도 있지만, Proxmox가 쓰는 소켓이라 Proxmox의 작업과 충돌할 수 있어요. 공부할 때는 `qm monitor`의 HMP 명령으로 충분해요.

## 직접 확인해 보기

```bash
# 1) QEMU 프로세스의 스레드 보기
PID=$(cat /var/run/qemu-server/VMID.pid)
ps -T -p $PID -o spid,comm,pcpu
#   → "CPU 0/KVM", "CPU 1/KVM" 같은 vCPU 스레드, iothread(이름이 "IO ..."로 시작),
#     "worker" 같은 스레드 풀 스레드가 이런 형태로 보여요.
#     부하를 줄 때 어느 스레드의 pcpu가 오르는지 보면, 일이 vCPU에서 도는지 메인 루프에서 도는지 알 수 있어요.

top -H -p $PID       # 스레드별 CPU 사용률을 실시간으로
```

```bash
# 2) QEMU 모니터로 내부 구조 보기
qm monitor VMID
qm> info status        # running / paused 등
qm> info cpus          # vCPU와 그 스레드 ID(thread_id) → 위 ps의 SPID와 비교해 보세요
qm> info iothreads     # iothread 목록과 스레드 ID
qm> info qtree         # 버스-장치 트리 (QOM 장치와 속성)
qm> info qom-tree      # QOM 객체 트리 전체 (/machine/...)
qm> info mtree         # 메모리 영역 트리. RAM과 각 장치의 MMIO 영역, 주소 범위
qm> info block         # 블록 장치와 그 뒤의 노드(포맷, 파일 경로, 캐시 모드)
```

- `info mtree`에서 virtio 장치의 BAR 영역을 찾아보세요. 이 주소에 게스트가 쓰면 위 그림의 경로를 타요.
- `info cpus`의 thread_id와 `ps -T`의 SPID가 같은 걸 확인하면 "vCPU = 호스트 스레드"가 눈에 보여요.

```bash
# 3) 이 VM의 QEMU 명령줄에서 장치·블록·iothread 인자만 보기
qm showcmd VMID --pretty | grep -E '^\s*-(device|object|drive|blockdev|machine)'
```

**실험 추천**: 디스크 하나에 `iothread=1`을 켠 VM과 끈 VM에서 `fio`로 랜덤 I/O를 주고, `top -H`로 어느 스레드가 바쁜지 비교해 보세요. 끈 쪽은 메인 루프 스레드가, 켠 쪽은 iothread가 바빠져요.

## 정리

- VM 하나 = QEMU 프로세스 하나. 안에는 **vCPU 스레드, 메인 루프, iothread, 워커**가 있어요.
- 장치 코드는 **BQL** 하나로 보호돼요. 단순하지만 확장성의 한계가 있어서, 디스크 I/O는 **iothread**로 BQL 밖에서 처리할 수 있어요.
- 장치는 **QOM** 객체로 조립되고, **메모리 API**가 게스트 주소를 RAM(KVM memslot)이나 장치 콜백(MMIO exit)으로 연결해요.
- 디스크는 **블록 노드 그래프**예요. 실행 중 그래프 변경으로 스냅샷, 미러, 백업을 해요.
- Proxmox는 명령줄로 QEMU를 띄우고 **QMP**로 조작해요.

## 더 읽을거리

- QEMU 문서: *The QEMU Object Model (QOM)* (docs/devel/qom)
- QEMU 문서: *The memory API* (docs/devel/memory)
- QEMU 문서: *QEMU QMP Reference Manual*, *QEMU Machine Protocol Specification* (docs/interop/qmp-spec)
- Stefan Hajnoczi 블로그의 QEMU 이벤트 루프·iothread 해설 글 (QEMU 메인테이너의 글)

## 관련 글

- 선수 지식: [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd / [B10] PCI/PCIe 기초: BDF, BAR, 설정 공간, 토폴로지 / [B12] 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring / [B16] 동시성 기초: 원자 연산, 메모리 배리어, 락
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [10] Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [19] 스냅샷은 복사가 아니다
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
