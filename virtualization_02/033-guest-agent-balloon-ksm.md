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
