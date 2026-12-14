# 017. virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O

> 분류: 가상화 · 본편 07 · 원문(티스토리): https://nyam-dh.tistory.com/78

> **한 줄 요약**: virtio는 "가짜 하드웨어를 흉내 내지 말고, 게스트와 호스트가 **공유 메모리의 링 버퍼(virtqueue)** 로 요청을 주고받자"는 약속이에요. 빠른 이유는 세 가지예요. **데이터는 복사 없이 주소만 넘기고**, **알림(kick/인터럽트)은 꼭 필요할 때만 보내고**, **처리하는 쪽을 QEMU에서 커널(vhost)이나 전용 프로세스(vhost-user)로 옮길 수 있기** 때문이에요.

## 이 글에서 답할 질문

- virtqueue는 정확히 어떤 자료구조일까요? split ring과 packed ring은 무엇이 다를까요?
- 게스트가 "보냈어요"라고 알리는 데 VM exit가 필요하다면, 패킷마다 exit가 날까요? `EVENT_IDX`는 이걸 어떻게 줄일까요?
- 같은 virtio-net인데 QEMU, vhost-net, vhost-user는 무엇이 다를까요?
- 오래된 게스트와 최신 호스트는 어떻게 서로 기능을 맞출까요?

## 💡 비유로 먼저 잡기

식당 주방(호스트)과 홀(게스트) 사이의 **주문 회전판**을 떠올려 보세요.

- 홀 직원은 주문서를 회전판에 **꽂기만** 해요. 음식 재료(데이터)를 주방에 들고 가지 않아요. 주문서에는 "3번 냉장고 둘째 칸"처럼 **위치**만 적혀 있어요.
- 주방은 처리한 주문서를 **완료 칸**에 돌려놓아요.
- 매번 벨을 울리면 시끄러워요. 그래서 "주문이 10장 쌓이면 벨 울려", "지금 바쁘니 벨 울리지 마" 같은 **신호 약속**을 해요.
- 주방장이 바뀌어도(QEMU → vhost → 외부 프로세스) 회전판 규칙은 그대로예요.

비유가 깨지는 곳: 진짜 회전판은 하나지만, virtqueue는 **보내는 칸(available)** 과 **돌려받는 칸(used)** 이 따로 있고(split ring), 최신 방식(packed ring)은 이걸 다시 하나로 합쳐요.

## 문제: 에뮬레이션 장치는 왜 느린가

[05] KVM과 QEMU, I/O 가상화에서 본 것처럼, e1000 같은 에뮬레이션 NIC는 진짜 하드웨어의 레지스터를 흉내 내요. 진짜 드라이버는 패킷 하나를 보낼 때 레지스터를 여러 번 읽고 써요. 가상화에서는 그 **접근 하나하나가 VM exit**예요.

문제의 본질은 **인터페이스가 실리콘을 위해 설계됐다**는 점이에요. 하드웨어에게 레지스터 접근은 공짜에 가깝지만, 하이퍼바이저에게는 exit 한 번이에요. 그렇다면 **하이퍼바이저에게 싼 연산만 쓰는 인터페이스**를 새로 만들면 돼요. 하이퍼바이저에게 싼 건 **공유 메모리 읽고 쓰기**이고, 비싼 건 **exit와 인터럽트**예요.

virtio는 이 원칙으로 설계됐어요. Rusty Russell이 2008년 논문 *virtio: Towards a De-Facto Standard For Virtual I/O Devices*에서 제안했고, 지금은 OASIS가 **VIRTIO 스펙**으로 표준화하고 있어요(1.0, 1.1, 1.2 …).

## virtio 장치의 세 층

virtio 장치는 세 층으로 나눠 볼 수 있어요.

| 층 | 역할 | 예 |
|---|---|---|
| **장치 종류 (device type)** | 무엇을 하는 장치인지, 요청 형식 | net(1), block(2), console(3), entropy(4), balloon(5), SCSI(8), GPU(16), vsock(19), fs(26) … |
| **virtqueue** | 요청과 응답을 주고받는 링 버퍼 | split ring, packed ring |
| **전송 계층 (transport)** | 장치를 게스트가 어떻게 "발견"하고 설정하나 | **virtio-pci**(x86 VM의 기본), virtio-mmio(ARM·마이크로VM), virtio-ccw(s390) |

x86 VM에서는 virtio 장치가 **PCI 장치**로 보여요. 벤더 ID는 `0x1af4`(Red Hat)이에요. 게스트 OS는 PCI 열거로 장치를 찾고, PCI capability를 통해 **공통 설정 영역**, **알림(notify) 영역**, **ISR status**, **장치별 설정 영역**의 위치를 알아내요. (여기서 ISR status는 "인터럽트가 왜 왔는지(큐 완료인지, 설정 변경인지)"를 알려 주는 virtio의 1바이트 상태 값이에요. [06]편의 LAPIC **ISR**(In-Service Register)과는 이름만 같은 별개예요.) 그러니까 virtio는 "PCI처럼 생긴 겉모습" 안에 "virtqueue라는 진짜 엔진"이 들어 있는 구조예요.

## 원리 1: split virtqueue

virtqueue는 게스트 메모리에 있는 세 개의 배열이에요. 게스트 드라이버가 할당하고, 그 주소를 전송 계층을 통해 장치에 알려 줘요.

![split virtqueue의 세 영역과 요청 한 건의 흐름](assets/07-virtio-deep-dive/split-ring.png)

### 세 영역

**① 디스크립터 테이블 (descriptor table)**: 버퍼 하나당 16바이트 항목이에요.

| 필드 | 크기 | 의미 |
|---|---|---|
| `addr` | 64비트 | 버퍼의 **게스트 물리 주소** |
| `len` | 32비트 | 버퍼 길이 |
| `flags` | 16비트 | `NEXT`(다음 항목과 연결), `WRITE`(장치가 쓰는 버퍼), `INDIRECT`(이 버퍼가 또 다른 디스크립터 테이블) |
| `next` | 16비트 | `NEXT`일 때 이어지는 항목 번호 |

요청 하나는 여러 버퍼의 **체인**일 수 있어요. 예를 들어 virtio-blk 읽기 요청은 "헤더(장치가 읽음) → 데이터 버퍼(장치가 씀) → 상태 1바이트(장치가 씀)" 세 항목의 체인이에요.

**② available ring (driver → device)**: 드라이버가 "처리해 주세요"라고 내놓은 체인의 **머리 번호**를 차례로 적는 링이에요. `idx`는 드라이버가 지금까지 몇 개를 내놓았는지를 계속 늘려 가는 카운터예요.

**③ used ring (device → driver)**: 장치가 "끝났어요"라고 돌려준 체인의 머리 번호(`id`)와 **장치가 쓴 바이트 수**(`len`)를 적는 링이에요. 여기도 `idx` 카운터가 있어요.

### 요청 한 건의 흐름

1. 드라이버가 빈 디스크립터를 골라 버퍼 주소와 길이를 채워요.
2. available ring의 다음 칸에 체인 머리 번호를 쓰고, **메모리 배리어** 후 `avail->idx`를 하나 올려요. (배리어가 없으면 장치가 아직 안 채워진 칸을 볼 수 있어요.)

   > 📌 **메모리 배리어**(memory barrier): "이 앞의 메모리 쓰기가 다른 CPU에 먼저 보이게 하라"는 CPU 명령이에요. CPU와 컴파일러는 성능을 위해 쓰기 순서를 바꿀 수 있어서, 칸 내용보다 `idx` 증가가 먼저 보일 수 있거든요. 자세한 건 [B16] 동시성 기초: 원자 연산, 메모리 배리어, 락.
3. 필요하면 장치에 **알림(kick)** 을 보내요. virtio-pci에서는 notify 영역에 큐 번호를 쓰는 것이에요. 이 쓰기가 VM exit를 일으키고, KVM은 ioeventfd로 백엔드를 깨워요.
4. 장치(QEMU나 vhost)가 `avail->idx`가 자기가 마지막으로 본 값보다 커진 걸 보고, 새 체인을 따라가며 **게스트 메모리를 직접** 읽고 써요. 장치는 게스트 메모리 전체에 접근할 수 있으니 복사할 필요가 없어요.
5. 처리가 끝나면 used ring에 `(id, len)`을 쓰고 `used->idx`를 올려요.
6. 필요하면 게스트에 **인터럽트**를 보내요(MSI-X → irqfd → KVM 주입, [06] 인터럽트와 타이머 가상화).
7. 드라이버가 used ring을 보고 디스크립터를 회수해요.

핵심은 **각 영역의 쓰는 주체가 한 명**이라는 점이에요. available ring은 드라이버만, used ring은 장치만 써요. 그래서 락 없이 배리어만으로 동기화가 돼요.

### 간접 디스크립터 (INDIRECT)

큐 크기가 256이면 디스크립터도 256개예요. 요청 하나가 버퍼 17개를 쓰면 큐가 금방 차요. `VIRTIO_F_INDIRECT_DESC` 기능을 협상하면, 디스크립터 한 칸이 **별도의 디스크립터 테이블**을 가리킬 수 있어요. 큐 칸 하나로 긴 체인을 표현해요.

### split ring의 약점

split ring은 장치가 요청 하나를 처리하려면 **세 곳**(available ring → descriptor table → used ring)을 오가야 해요. 호스트와 게스트가 서로 다른 물리 CPU에서 돌면, 이 메모리들이 CPU 캐시 사이를 왔다 갔다 해요(cache line bouncing). 하드웨어로 virtio를 구현하려는 경우(SmartNIC, vDPA)에는 PCIe 왕복 횟수가 늘어나는 것도 문제예요. **SmartNIC**은 패킷 처리를 맡는 자체 프로세서가 달린 NIC이고, **vDPA**는 virtqueue를 NIC 하드웨어가 직접 처리하게 하는 방식이에요(아래 "한 걸음 더"에서 다시 봐요). 장치가 PCIe 너머에 있으면 메모리 한 곳을 읽을 때마다 PCIe 왕복이 생기니, 세 곳을 오가는 구조가 그대로 지연이 돼요.

## 원리 2: packed virtqueue

VIRTIO 1.1에서 추가된 **packed ring**(`VIRTIO_F_RING_PACKED`)은 세 영역을 **하나의 디스크립터 링**으로 합쳐요.

![split ring과 packed ring 비교](assets/07-virtio-deep-dive/split-vs-packed.png)

### 어떻게 "누가 썼는지" 구분하나: wrap counter

링이 하나면 "이 칸은 드라이버가 막 내놓은 것인가, 장치가 처리를 끝낸 것인가?"를 구분해야 해요. packed ring은 디스크립터의 `flags` 안에 **AVAIL 비트**와 **USED 비트**를 두고, 양쪽이 각자 **wrap counter**(링을 한 바퀴 돌 때마다 뒤집히는 1비트)를 들고 있어요.

- 드라이버가 칸을 내놓을 때: `AVAIL = 내 wrap counter`, `USED = !내 wrap counter`
- 장치는 다음 칸을 볼 때 **AVAIL 비트를 자기 wrap counter와 비교**해요. AVAIL이 자기 wrap counter와 같고 USED와 다르면 "이번 바퀴에 새로 들어온 요청"이에요.
- 장치가 처리를 끝낼 때: 같은 칸(또는 체인의 첫 칸)에 `AVAIL = USED = 장치 wrap counter`
- 드라이버는 AVAIL과 USED가 **둘 다 자기 wrap counter와 같으면** "완료"로 읽어요.

핵심은 "AVAIL과 USED가 다른가"만 보지 않고 **자기 wrap counter와 비교**한다는 점이에요. 링을 한 바퀴 돌면 wrap counter가 뒤집혀서, 지난 바퀴에 남은 칸(예: AVAIL=1)은 이번 바퀴의 기준(0)과 맞지 않아요. 그래서 지난 바퀴의 흔적을 새 요청으로 착각하지 않아요. 아래 그림의 "2바퀴째" 줄이 그 예예요.

장치는 디스크립터를 **순서대로** 읽어 나가면 되고, 완료 표시도 같은 칸에 덮어써요. 메모리 접근이 한 곳에 몰려서 캐시에 유리해요.

| | split ring | packed ring |
|---|---|---|
| 도입 | VIRTIO 초기부터 (1.0 표준) | VIRTIO 1.1 |
| 구조 | descriptor table + avail ring + used ring | descriptor ring 하나 |
| 완료 표시 | used ring에 별도 기록 | 같은 디스크립터 칸의 플래그 |
| 큐 크기 | 2의 거듭제곱 | 2의 거듭제곱이 아니어도 됨 |
| 장점 | 단순, 모든 게스트·백엔드가 지원 | 캐시 친화적, 하드웨어 구현에 유리 |
| 현실 | 대부분의 VM 기본값 | 게스트 드라이버와 백엔드가 모두 지원해야 켜짐 |

## 원리 3: 알림 억제 — exit를 아끼는 기술

virtqueue 자체는 공유 메모리라 exit가 없어요. **exit가 나는 곳은 알림**이에요.

- 드라이버 → 장치 **kick**: notify 레지스터 쓰기 = VM exit (ioeventfd로 처리돼도 exit 자체는 남아요)
- 장치 → 드라이버 **인터럽트**: 인터럽트 주입 비용 + 게스트 핸들러 실행

초당 수십만 패킷이면 매번 알리는 건 낭비예요. 상대가 **이미 깨어서 링을 보고 있다면** 알릴 필요가 없으니까요. virtio는 이걸 두 단계로 억제해요.

### 1단계: 켜고 끄는 플래그

- 드라이버가 `avail->flags`에 `NO_INTERRUPT`를 켜면: "지금 내가 폴링 중이니 인터럽트 보내지 마"
- 장치가 `used->flags`에 `NO_NOTIFY`를 켜면: "지금 내가 링을 처리 중이니 kick 하지 마"

리눅스 virtio-net은 NAPI에 들어가면 인터럽트를 끄고, 링을 다 비우면 다시 켜요.

> 📌 **NAPI**(New API)는 리눅스 네트워크 드라이버의 수신 방식이에요. 첫 패킷의 인터럽트가 오면 인터럽트를 끄고, 소프트IRQ에서 쌓인 패킷을 한 번에 최대 N개(budget)씩 **폴링**으로 꺼내요. 다 비우면 인터럽트를 다시 켜요. 패킷이 몰릴 때 "패킷마다 인터럽트"를 "묶음마다 인터럽트 한 번"으로 바꾸는 장치예요.

 하지만 이 플래그는 "켜/꺼" 두 상태뿐이라 정밀하지 않아요.

### 2단계: EVENT_IDX

`VIRTIO_F_EVENT_IDX`를 협상하면 플래그 대신 **"몇 번째까지 오면 알려 줘"라는 인덱스**를 써요.

- 드라이버가 **available ring 끝**에 `used_event` = K를 써 두면: "used idx가 K를 **넘어설 때** 한 번만 인터럽트 줘"
- 장치가 **used ring 끝**에 `avail_event` = M을 써 두면: "avail idx가 M을 **넘어설 때** 한 번만 kick 해 줘"

위치가 헷갈리기 쉬운데, "각 링은 쓰는 주체가 한 명"이라는 원칙을 떠올리면 돼요. available ring은 드라이버가 쓰는 곳이라 드라이버의 요청(`used_event`)이 그 끝에 붙고, used ring은 장치가 쓰는 곳이라 장치의 요청(`avail_event`)이 그 끝에 붙어요.

알림을 보내는 쪽은 "이번에 idx를 old에서 new로 올렸는데, 그 사이에 상대가 원한 지점이 있었나?"를 계산해서 그때만 알려요. 이렇게 하면 **배치 처리**가 자연스럽게 돼요. 장치가 바쁘게 처리 중인 동안 드라이버가 10개를 더 내놓아도 kick은 0번일 수 있어요.

packed ring에서는 같은 역할을 **event suppression 구조체**(드라이버용, 장치용 각각)가 해요. "켜기 / 끄기 / 특정 디스크립터 위치에서 알림" 세 모드가 있어요.

> 💡 알림 억제는 **처리량과 지연의 교환**이에요. 알림을 많이 줄이면 CPU 효율과 처리량이 좋아지지만, 마지막 몇 개 요청은 상대가 알아챌 때까지 기다려야 해요. 그래서 리눅스 드라이버와 백엔드는 "다 비우고 나서 다시 알림을 켜고, 그 사이 새로 들어온 게 없는지 한 번 더 확인"하는 식으로 경쟁 조건을 막아요.

## 원리 4: 기능 협상과 장치 초기화

virtio의 강점 중 하나는 **오래된 게스트와 새 호스트가 같이 동작**한다는 거예요. 비결은 **기능 비트(feature bits) 협상**이에요.

- 장치는 자기가 지원하는 기능을 비트로 제시해요. 예: `VIRTIO_NET_F_MQ`(다중 큐), `VIRTIO_NET_F_CSUM`(체크섬 오프로드), `VIRTIO_F_EVENT_IDX`, `VIRTIO_F_RING_PACKED`, `VIRTIO_F_VERSION_1`(1.0 이상 규격 준수)
- 드라이버는 그중 **자기가 이해하는 것만** 골라 돌려줘요.
- 양쪽 모두 아는 기능만 켜져요. 모르는 비트는 무시돼요.

초기화 순서는 스펙에 정해져 있고, 장치의 **status 레지스터**에 단계별 비트를 켜 가며 진행해요.

| 순서 | status 비트 | 의미 |
|---|---|---|
| 0 | (0 쓰기) | 장치 리셋 |
| 1 | `ACKNOWLEDGE` | "virtio 장치인 걸 알아봤어요" |
| 2 | `DRIVER` | "드라이버가 있어요" |
| 3 | (기능 읽고 쓰기) | 장치 기능을 읽고, 쓸 기능을 골라 씀 |
| 4 | `FEATURES_OK` | "이 조합으로 할게요". 드라이버가 다시 읽어서 **장치가 이 비트를 유지하는지** 확인. 장치가 받아들일 수 없는 조합이면 비트가 꺼져 있음 |
| 5 | (큐 설정) | virtqueue 주소, 크기, MSI-X 벡터 설정 |
| 6 | `DRIVER_OK` | "이제 동작해요". 이때부터 장치가 큐를 처리 |
| - | `FAILED` / `DEVICE_NEEDS_RESET` | 드라이버 포기 / 장치에 복구 불가 오류 |

### legacy, transitional, modern

VIRTIO 1.0 이전 장치를 **legacy**라고 불러요. 1.0부터 레지스터 배치와 바이트 순서(리틀 엔디언 고정) 등이 바뀌어서, 두 규격을 모두 말할 수 있는 **transitional** 장치가 생겼어요. PCI 장치 ID로 구분할 수 있어요.

- `0x1000`~`0x103f`: transitional 장치 (legacy 드라이버도 붙을 수 있음)
- `0x1040` + 장치 종류 번호: modern 전용 장치 (예: virtio-net modern = `0x1041`)

## 원리 5: 백엔드를 어디서 돌리나 — QEMU, vhost-net, vhost-user

virtqueue 규칙은 같아도, **장치 쪽을 누가 처리하느냐**는 바꿀 수 있어요. 이게 virtio 성능 이야기의 절반이에요.

![virtio-net 백엔드 세 가지의 데이터 경로](assets/07-virtio-deep-dive/backends.png)

### ① QEMU 안에서 (userspace virtio)

kick → KVM → ioeventfd → **QEMU의 이벤트 루프**가 깨어나 링을 처리 → tap 장치에 `write()` 시스템 콜 → 커널 네트워크 스택. 패킷이 커널 → 사용자 공간 → 커널을 오가고, QEMU 스레드의 스케줄링도 끼어요. 기능은 가장 풍부하지만 가장 느려요.

### ② vhost-net: 데이터 경로를 커널로

**vhost**는 "virtqueue 처리(데이터 평면)만 커널로 옮기고, 설정(제어 평면)은 QEMU에 남기자"는 설계예요.

1. QEMU가 `/dev/vhost-net`을 열고, ioctl로 이렇게 알려 줘요.
   - 게스트 메모리 배치 (게스트 물리 주소 → QEMU 가상 주소 표)
   - 각 virtqueue의 주소
   - **kick용 eventfd**(KVM의 ioeventfd와 같은 것), **인터럽트용 eventfd**(KVM의 irqfd와 같은 것)
   - 패킷을 보낼 tap 장치의 파일 디스크립터
2. 그 뒤로 데이터 경로에서 QEMU는 빠져요. 게스트가 kick하면 KVM이 eventfd에 신호 → 커널의 **vhost 워커**가 링을 읽고 → tap에 바로 넣어요. 완료되면 irqfd에 신호 → KVM이 인터럽트를 주입해요.

사용자 공간 왕복이 사라져서 지연과 CPU 사용량이 크게 줄어요. 호스트에서 `vhost-<QEMU PID>` 이름의 워커가 보이는 게 이거예요. 기능 협상, 마이그레이션 같은 제어는 여전히 QEMU가 해요.

### ③ vhost-user: 데이터 경로를 다른 프로세스로

vhost 프로토콜을 **커널이 아닌 다른 사용자 공간 프로세스**와 하는 방식이에요.

- QEMU와 백엔드 프로세스가 **유닉스 소켓**으로 vhost 메시지를 주고받아요.
- 게스트 메모리는 **파일 디스크립터 전달**로 백엔드 프로세스에 공유돼요. 그래서 게스트 메모리가 공유 가능한 메모리(예: hugepage, memfd)로 잡혀 있어야 해요.
- 백엔드 예: **DPDK 기반 OVS**(커널 네트워크 스택을 우회하는 폴링 스위치), **SPDK**(블록), **virtiofsd**(호스트 디렉터리 공유, virtio-fs)

커널을 거치지 않고 폴링으로 처리하니 패킷 처리량이 매우 높지만, 대신 **CPU 코어를 폴링에 전용**으로 쓰고 구성이 복잡해요.

### 한 걸음 더: vDPA

**vDPA**(virtio Data Path Acceleration)는 virtqueue를 **하드웨어 NIC가 직접** 처리하게 하는 방식이에요. 게스트는 평범한 virtio 드라이버를 쓰지만 데이터 경로는 하드웨어예요. 패스스루([33] PCI 패스스루와 SR-IOV)의 성능에 가깝고, 게스트 입장에서는 표준 virtio라서 드라이버 종속이 없어요.

### 비교

| | QEMU (userspace) | vhost-net | vhost-user | 패스스루/SR-IOV |
|---|---|---|---|---|
| 데이터 경로 | QEMU 스레드 | 호스트 커널 워커 | 별도 사용자 공간 프로세스 | 하드웨어 |
| 처리량 | 낮음 | 높음 | 매우 높음 (폴링) | 최고 |
| 지연 | 김 | 짧음 | 매우 짧음 (폴링) | 가장 짧음 |
| CPU 비용 | 큼 | 중간 | 폴링 코어 전용 | 거의 없음 |
| 호스트 기능(브리지, 방화벽) | 사용 | 사용 | 백엔드(예: OVS-DPDK)에 따라 | 우회됨 |
| 라이브 마이그레이션 | 쉬움 | 쉬움 | 백엔드 지원 필요 | 어려움 |

## 대가: virtio가 잃는 것

- **게스트 드라이버가 필요해요.** virtio는 반가상화 계약이라([03] 전가상화 vs 반가상화) 게스트에 드라이버가 있어야 해요. 리눅스는 커널에 내장돼 있지만, Windows는 virtio-win 드라이버를 따로 넣어야 해요([13] Windows VM 제대로 만들기).
- **장치가 게스트 메모리 전체를 믿고 접근해요.** 성능의 원천이지만, 기밀 컴퓨팅(게스트 메모리를 호스트에서 숨기는 기술)에서는 이 가정이 깨져서 별도 기능(`VIRTIO_F_ACCESS_PLATFORM` 등)이 필요해요.
- **알림 억제는 지연을 대가로** 해요. 처리량 중심 튜닝과 지연 중심 튜닝이 다를 수 있어요.

## Proxmox에서는

Proxmox VM 설정의 장치 대부분이 virtio를 고르는 선택지예요. (`/etc/pve/qemu-server/VMID.conf`)

| 설정 | 의미 |
|---|---|
| `net0: virtio=XX:XX:XX:XX:XX:XX,bridge=vmbr0` | virtio-net. 모델이 `virtio`이고 호스트 커널에 vhost-net이 있으면 Proxmox가 tap 백엔드에 **`vhost=on`** 을 붙여요. `e1000` 같은 다른 모델에는 붙지 않아요 |
| `net0: ...,queues=4` | virtio-net **다중 큐**. 큐마다 virtqueue 쌍과 vhost 워커가 생겨서 여러 vCPU가 병렬로 패킷을 처리해요. 게스트에서도 큐 수를 맞춰야 효과가 있어요 |
| `virtio0: local-lvm:vm-100-disk-0` | **virtio-blk**. 디스크 하나 = PCI 장치 하나 |
| `scsihw: virtio-scsi-pci` / `virtio-scsi-single` + `scsi0: ...` | **virtio-scsi**. SCSI 컨트롤러 하나에 디스크 여러 개. `single`은 디스크마다 컨트롤러를 따로 둬서 디스크별 iothread를 쓸 수 있게 해요 ([18] 디스크 I/O 경로) |
| `balloon: ...` | virtio-balloon ([14] Guest Agent, ballooning, KSM) |
| `rng0: source=/dev/urandom` | virtio-rng. 게스트에 호스트의 엔트로피를 줘요 |
| `agent: 1` | Guest Agent용 **virtio-serial** 채널 |

`qm showcmd VMID`로 실제 QEMU 명령을 보면 `-netdev type=tap,...,vhost=on`과 `-device virtio-net-pci,...` 같은 인자가 이런 형태로 나와요. `vhost=on`이 위의 ②번 경로라는 뜻이에요. qemu-server는 NIC 모델이 `virtio`일 때만 이 옵션을 붙여요(`QemuServer.pm`의 `kernel_has_vhost_net() && model eq 'virtio'` 조건).

## 직접 확인해 보기

### 게스트(리눅스)에서

```bash
# 1) virtio PCI 장치 목록 (벤더 1af4)
lspci -nn | grep -i 1af4
#   → [1af4:1000] 같은 transitional ID인지, [1af4:1041] 같은 modern ID인지 보세요.

# 2) virtio 버스에서 본 장치와 협상된 기능 비트
ls /sys/bus/virtio/devices/
cat /sys/bus/virtio/devices/virtio0/device     # 장치 종류 번호 (1=net, 2=block ...)
cat /sys/bus/virtio/devices/virtio0/features   # 0과 1로 된 긴 문자열
#   → 맨 왼쪽 글자가 비트 0이에요. 0부터 세어서 28번 자리(INDIRECT_DESC), 29번(EVENT_IDX),
#     32번(VERSION_1), 34번(RING_PACKED)이 1인지 보면 이 글의 기능이 켜졌는지 알 수 있어요.
#     예: cut -c30 features 는 29번 비트(EVENT_IDX)를 보여 줘요.

# 3) 다중 큐 상태
ethtool -l eth0          # Combined의 최대값(Pre-set)과 현재값(Current)
ethtool -L eth0 combined 4   # 현재값을 늘리기 (Proxmox의 queues 값 이내)

# 4) 큐별 인터럽트
grep virtio /proc/interrupts
#   → virtio0-input.0, virtio0-output.0 처럼 큐마다 MSI-X 벡터가 따로 있어요.
```

### 호스트(Proxmox)에서

```bash
# 5) vhost 워커 확인
ps -eLo pid,tid,comm | grep vhost
#   → vhost-<QEMU PID> 이름의 항목이 VM의 네트워크 큐 수만큼 보여요.
#     커널 버전에 따라 독립 커널 스레드로 보이기도 하고, QEMU 프로세스에 속한 스레드로 보이기도 해요.

# 6) QEMU가 virtio 장치를 어떻게 만들었나
qm showcmd VMID --pretty | grep -E 'virtio|vhost'

# 7) QEMU 모니터에서 장치 트리 보기
qm monitor VMID
qm> info qtree      # virtio-net-pci 아래 virtio-net-device, 속성(mq, vectors 등)
```

**실험 추천**: 같은 VM에서 NIC 모델을 `e1000`과 `virtio`로 바꿔 가며 `iperf3`를 돌리고, 호스트에서 `perf kvm stat live`로 exit 수를 비교해 보세요. 에뮬레이션 NIC는 패킷당 exit가 많고, virtio는 배치와 알림 억제 덕분에 훨씬 적어요.

## 정리

- virtio는 **공유 메모리 링(virtqueue)** 으로 요청을 주고받는 반가상화 장치 규격이에요. 데이터는 주소만 넘기고 복사하지 않아요.
- **split ring**은 디스크립터 테이블 + available ring + used ring, **packed ring**은 이를 디스크립터 링 하나와 wrap counter로 합쳐 캐시 효율을 높여요.
- exit는 알림에서만 나요. 플래그와 **EVENT_IDX**로 "필요할 때만" 알려서 배치 처리해요.
- **기능 비트 협상**과 status 단계 덕분에 오래된 게스트와 새 호스트가 함께 동작해요.
- 같은 virtqueue를 **QEMU, vhost-net(커널), vhost-user(외부 프로세스), vDPA(하드웨어)** 중 어디서 처리할지 고를 수 있어요. Proxmox의 virtio-net은 기본적으로 vhost-net이에요.

## 더 읽을거리

- OASIS, *Virtual I/O Device (VIRTIO) Version 1.2* 스펙 (2.7 Split Virtqueues, 2.8 Packed Virtqueues, 3.1 Device Initialization)
- R. Russell, *virtio: Towards a De-Facto Standard For Virtual I/O Devices*, ACM SIGOPS Operating Systems Review, 2008
- QEMU 문서: *Vhost-user Protocol* (docs/interop/vhost-user)
- Linux 커널 소스: `drivers/virtio/virtio_ring.c`, `drivers/vhost/net.c`

## 관련 글

- 선수 지식: [B05] 장치 I/O 기초: 포트 I/O, MMIO, DMA / [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd / [B10] PCI/PCIe 기초: BDF, BAR, 설정 공간, 토폴로지 / [B16] 동시성 기초: 원자 연산, 메모리 배리어, 락
- [03] 전가상화 vs 반가상화, 왜 또 나눌까?
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [08] QEMU 프로세스 속을 열어 보면
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
