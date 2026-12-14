# 043. vmbr0의 정체: 커널 안의 스위치와 tap 장치

> 분류: 가상화 · 본편 20 · 원문(티스토리): https://nyam-dh.tistory.com/91

> **한 줄 요약**: Proxmox의 `vmbr0`은 **리눅스 커널 안에 있는 소프트웨어 L2 스위치**이고, VM의 NIC마다 생기는 `tap100i0` 같은 장치는 **한쪽 끝이 QEMU(또는 vhost-net) 손에 쥐어진 가상 랜선**이에요. VM이 보낸 프레임은 virtqueue → tap → bridge의 MAC 학습 표 → 물리 NIC 순서로 흘러가요. 이 구조를 알면 브리지 대신 라우팅이나 NAT를 써야 하는 상황도 원리로 보여요.

## 이 글에서 답할 질문

- VM의 가상 NIC는 호스트 커널에서 무엇으로 보이고, 프레임은 어떻게 그 경계를 넘을까요?
- `vmbr0`은 정확히 무엇을 하고, 왜 호스트 IP가 `eno1`이 아니라 `vmbr0`에 붙어 있을까요?
- 브리지는 처음 보는 MAC 주소를 어떻게 처리할까요?
- 브리지, 라우팅, NAT는 무엇을 기준으로 골라야 할까요? Wi-Fi에서는 왜 브리지가 안 될까요?

## 💡 비유로 먼저 잡기

사무실의 **스위칭 허브**를 떠올려 보세요.

- 허브에는 포트가 여러 개 있고, 컴퓨터마다 랜선으로 꽂혀 있어요. 벽으로 나가는 업링크 포트도 하나 있어요. 이게 **bridge(vmbr0)** 와 **물리 NIC(eno1)** 예요.
- VM은 컴퓨터예요. 그런데 VM은 진짜 랜선을 꽂을 수 없으니, **소프트웨어 랜선**이 필요해요. 한쪽 끝은 허브 포트에 꽂히고, 다른 쪽 끝은 VM을 돌리는 프로그램이 쥐고 있어요. 이게 **tap 장치**예요.
- 똑똑한 허브(스위치)는 "어느 포트 뒤에 어떤 MAC이 있는지"를 스스로 배워요. 처음 보는 목적지면 모든 포트로 뿌리고, 답이 오면 기억해요. 이게 **MAC 학습과 FDB**예요.

비유가 깨지는 지점도 있어요. 호스트 자신도 이 허브에 꽂힌 **한 대의 컴퓨터**로 참여해요. 진짜 사무실 허브에는 그런 포트가 없죠. 이 "호스트 자신의 포트"가 `vmbr0`에 IP를 주는 이유예요.

## 문제: VM의 NIC는 어디에 꽂혀야 하나

[05] KVM과 QEMU, I/O 가상화에서 봤듯이, 게스트가 보는 NIC(virtio-net, e1000)는 QEMU가 만든 **가짜 장치**예요. 게스트가 이 장치로 프레임을 보내면, 결국 누군가가 그 프레임을 받아서 **호스트의 진짜 네트워크**로 보내야 해요.

여기서 두 가지 질문이 생겨요.

1. **경계 넘기**: QEMU는 사용자 공간 프로그램이에요. 이더넷 프레임을 통째로 커널 네트워크 스택에 "들어온 패킷"으로 넣으려면 어떤 통로가 필요할까요? 일반 소켓은 IP 패킷이나 TCP 스트림을 다루지, **이더넷 프레임**을 다루지 않아요.
2. **연결 방식**: 커널에 들어온 VM의 프레임을 바깥 네트워크와 어떤 관계로 이을까요? VM이 바깥 LAN에 **직접 꽂힌 것처럼** 보이게 할까요(L2), 호스트가 **라우터**가 되어 줄까요(L3), 호스트 주소 뒤에 **숨길까요**(NAT)?

1번의 답이 **tap**이고, 2번의 기본 답이 **Linux bridge**예요.

## tap: 사용자 공간에 손잡이가 달린 NIC

### TUN/TAP의 원리

리눅스의 TUN/TAP 드라이버는 **한쪽은 네트워크 인터페이스, 다른 쪽은 파일 디스크립터**인 가상 장치를 만들어요.

- 프로그램이 `/dev/net/tun`을 열고 ioctl(`TUNSETIFF`)로 "TAP 모드로 이런 이름의 인터페이스를 만들어 줘"라고 요청해요.
- 그러면 커널에 `tap100i0` 같은 **진짜 네트워크 인터페이스**가 생기고, 프로그램 손에는 그 인터페이스와 연결된 **fd**가 남아요.
- 프로그램이 fd에 이더넷 프레임을 `write()`하면, 커널 입장에서는 **그 인터페이스로 프레임이 수신된 것**처럼 처리돼요.
- 커널이 그 인터페이스로 프레임을 **송신**하면, 프로그램이 fd에서 `read()`로 꺼낼 수 있어요.

TUN과 TAP의 차이는 다루는 층이에요.

| | TUN | TAP |
|---|---|---|
| 다루는 단위 | IP 패킷 (L3) | 이더넷 프레임 (L2) |
| MAC 주소 | 없음 | 있음 |
| 브리지에 꽂기 | 불가 (L2가 없으니까) | 가능 |
| 주 용도 | VPN(WireGuard 등 L3 터널) | VM NIC, L2 VPN |

VM은 게스트 OS가 직접 ARP를 하고 이더넷 프레임을 만드니까 **TAP**이어야 해요.

### Proxmox의 tap 이름과 연결

Proxmox는 VM 설정의 `net0`, `net1` ...마다 tap 장치를 하나씩 만들어요. 이름 규칙은 `tap<VMID>i<번호>`예요. VM 100의 `net0`이면 `tap100i0`이에요. VM을 시작할 때 QEMU가 tap을 열고, Proxmox의 네트워크 스크립트가 그 tap을 설정에 적힌 브리지(`bridge=vmbr0`)의 포트로 꽂아요.

### vhost-net: QEMU를 건너뛰는 지름길

tap의 fd를 QEMU가 쥐고 있다면, 프레임 하나가 이렇게 움직여요.

```
게스트 virtqueue → (kick) → QEMU 스레드가 깨어남 → 버퍼를 읽어 tap fd에 write()
                → 커널 네트워크 스택
```

프레임마다 **커널 → 사용자 공간(QEMU) → 커널**을 왕복해요. 문맥 전환과 복사가 비싸요.

그래서 **vhost-net**이 생겼어요. 커널 모듈이 `/dev/vhost-net` 장치를 제공하고, QEMU는 "이 virtqueue와 이 tap fd를 연결해 줘"라고 커널에 맡겨요. 그 뒤로는 **커널 스레드(`vhost-<QEMU PID>`)** 가 게스트 메모리의 virtqueue에서 버퍼를 직접 꺼내 tap에 넣고, 반대 방향도 직접 처리해요. 게스트 알림은 ioeventfd로, 게스트로의 인터럽트는 irqfd로 처리해서 **데이터 경로에서 QEMU가 빠져요**.

> 📌 **ioeventfd / irqfd**: 둘 다 KVM이 eventfd(커널이 주는 신호용 fd)를 통로로 쓰는 장치예요. **ioeventfd**는 "게스트가 이 주소에 쓰면(kick) VM exit를 QEMU까지 올리지 말고 이 eventfd만 울려 줘", **irqfd**는 "이 eventfd가 울리면 게스트에 이 인터럽트를 넣어 줘"예요. 자세한 건 [05] KVM과 QEMU, I/O 가상화와 [07] virtio 깊이 보기에서 다뤄요.

 QEMU는 설정과 제어만 맡아요. virtio-net을 쓰는 Proxmox VM은 호스트에 vhost-net이 있으면 기본으로 이걸 써요. 동작의 세부(virtqueue 구조, 알림 억제)는 [07] virtio 깊이 보기에서 다뤄요.

## Linux bridge: 커널 안의 L2 스위치

![VM이 보낸 프레임이 바깥 스위치까지 가는 길](assets/20-linux-bridge-and-tap/packet-path.png)

### bridge가 하는 일

Linux bridge는 커널 안에 구현된 **IEEE 802.1D 방식의 투명 브리지**, 즉 L2 스위치예요. 인터페이스를 bridge의 **포트**로 넣으면(enslave), 그 인터페이스로 들어오는 모든 프레임을 **bridge가 먼저 가로채요.** 구현으로 보면 bridge는 포트 인터페이스에 수신 처리기(rx handler)를 걸어 둬요. 그래서 프레임이 그 인터페이스의 일반 IP 스택으로 올라가기 전에 bridge의 전달 로직으로 들어가요.

프레임 하나를 받으면 bridge는 두 가지를 해요.

**① 학습 (learning)**

프레임의 **출발지 MAC**과 **들어온 포트**를 **FDB(Forwarding Database)** 에 기록해요. "MAC `bc:24:11:aa:00:01`은 `tap100i0` 뒤에 있다." 기록에는 시각도 함께 남고, 일정 시간(기본 300초) 동안 그 MAC에서 프레임이 다시 오지 않으면 지워져요(aging). VM이 다른 호스트로 마이그레이션되거나 케이블이 옮겨지면 옛 기록이 자연스럽게 사라지게 하려는 장치예요.

**② 전달 (forwarding)**

프레임의 **목적지 MAC**을 FDB에서 찾아요.

| 목적지 | 처리 |
|---|---|
| FDB에 있는 유니캐스트 MAC | 그 포트로만 내보냄. 들어온 포트와 같으면 버림 |
| FDB에 없는 유니캐스트 MAC | **들어온 포트를 뺀 모든 포트로 flood** |
| 브로드캐스트(ff:ff:ff:ff:ff:ff), 멀티캐스트 | 모든 포트로 flood (멀티캐스트는 IGMP snooping 설정에 따라 다름) |
| bridge 자신의 MAC | 호스트의 IP 스택으로 올림 (local delivery) |

처음 보는 목적지에 대한 flood가 이상해 보일 수 있지만, 이게 학습을 가능하게 해요. 목적지 장비가 답장을 보내면 그 답장의 **출발지 MAC**으로 위치를 배우니까요. 그 뒤로는 그 포트로만 보내요.

### 호스트 IP가 vmbr0에 붙는 이유

기본 Proxmox 설정을 보면 `eno1`에는 IP가 없고 `vmbr0`에 IP가 있어요.

```
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.10.2/24
        gateway 192.168.10.1
        bridge-ports eno1
        bridge-stp off
        bridge-fd 0
```

이유는 앞의 "가로채기"예요. `eno1`이 bridge의 포트가 되는 순간, `eno1`로 들어오는 프레임은 전부 bridge가 먼저 가져가요. `eno1`에 IP를 붙여 봐야 그 IP로 오는 패킷이 `eno1`의 IP 스택까지 올라오지 않아요.

그래서 리눅스는 bridge 장치 자체(`vmbr0`)를 **호스트가 bridge에 참여하는 포트**로 써요. `vmbr0`은 자기 MAC을 가지고, 목적지가 그 MAC인 프레임은 호스트 IP 스택으로 올라가요. 호스트는 bridge에 꽂힌 **또 하나의 컴퓨터**인 셈이에요. 그래서 호스트와 VM은 같은 LAN에 나란히 있는 이웃처럼 보여요.

### 물리 NIC는 왜 promiscuous가 되나

평소 NIC는 **자기 MAC이 목적지인 프레임**(과 브로드캐스트·구독한 멀티캐스트)만 받아요. 그런데 bridge의 업링크가 된 `eno1`은 VM들의 MAC으로 오는 프레임도 받아야 해요. 그래서 bridge는 포트를 보통 **promiscuous 모드**로 바꿔요. 이건 뒤에서 볼 "업링크가 여러 MAC을 허용해야 한다"는 조건과 이어져요.

### bridge-stp off, bridge-fd 0의 의미

- **STP(Spanning Tree Protocol)** 는 스위치가 고리 모양으로 연결됐을 때 브로드캐스트가 무한히 도는 걸 막는 프로토콜이에요. 켜 두면 포트가 처음 올라올 때 **고리가 없는지 확인하는 대기 단계**를 거쳐요.
- **forward delay(`bridge-fd`)** 는 그 대기 단계의 길이예요.

VM을 켤 때마다 tap 포트가 새로 올라와요. STP 대기를 거치면 VM이 부팅 직후 한동안 네트워크를 못 쓸 수 있어요. 일반적인 Proxmox 호스트는 bridge에 업링크가 하나뿐이라 bridge 안에서 고리가 생길 일이 없으니, STP를 끄고 대기를 0으로 둬요. 고리 방지는 바깥 물리 스위치가 맡아요.

## 경로 전체: 송신과 수신

**VM → 바깥 (송신)**

1. 게스트가 이더넷 프레임을 만들고 virtio-net TX virtqueue에 넣은 뒤 kick해요.
2. ioeventfd가 vhost-net 커널 스레드를 깨워요.
3. vhost-net이 버퍼를 꺼내 `tap100i0`에 넣어요. 커널 입장에서는 `tap100i0`에서 **수신**된 프레임이에요.
4. `tap100i0`은 `vmbr0`의 포트라서 bridge가 가로채요. 출발지 MAC을 학습해요.
5. 목적지 MAC을 FDB에서 찾아요. 게이트웨이 MAC이 `eno1` 뒤에 있다고 배워 뒀다면 `eno1`로 내보내요.
6. `eno1` 드라이버가 물리 NIC로 송신해요.

**바깥 → VM (수신)**

1. `eno1`이 프레임을 받아요(promiscuous라서 VM MAC도 받아요).
2. bridge가 가로채 목적지 MAC을 찾아요. `tap100i0`이에요.
3. bridge가 `tap100i0`으로 **송신**해요.
4. tap의 다른 쪽 끝을 쥔 vhost-net이 프레임을 꺼내 게스트의 RX virtqueue에 넣어요.
5. irqfd로 게스트에 인터럽트를 넣어요. 게스트 드라이버가 프레임을 받아 올려요.

> 💡 같은 호스트의 VM 100과 VM 101이 통신하면, 프레임은 `tap100i0` → bridge → `tap101i0`로 가고 **물리 NIC를 전혀 거치지 않아요.** 그래서 같은 호스트 VM끼리는 물리 NIC 속도보다 빠를 수 있어요. CPU가 복사 속도의 한계예요.

### 방화벽을 켜면 경로가 달라진다

VM NIC에 `firewall=1`을 켜면 Proxmox(iptables 기반 방화벽 기준)는 tap을 vmbr0에 바로 꽂지 않고, 중간에 **VM 전용 작은 bridge(`fwbr100i0`)** 와 **veth 쌍(`fwln100i0` ↔ `fwpr100p0`)** 을 끼워 넣어요. 그래서 `bridge link`에 이 이름들이 보여요. 왜 이렇게 하는지는 [22] Proxmox 방화벽에서 다뤄요.

## 분류 기준: 브리지 vs 라우팅 vs NAT

![VM을 바깥 네트워크에 잇는 세 가지 방법](assets/20-linux-bridge-and-tap/bridge-route-nat.png)

세 방식은 **"바깥 네트워크가 VM을 무엇으로 보느냐"** 로 갈려요.

| | 브리지 (L2) | 라우팅 (L3) | NAT (마스커레이드) |
|---|---|---|---|
| 바깥에서 보이는 것 | VM의 **MAC과 IP** | 호스트 MAC, VM의 **IP** | 호스트의 IP만 |
| 호스트의 역할 | 스위치 | 라우터 | 주소를 바꿔 주는 공유기 |
| VM의 IP | 바깥 LAN 대역 (LAN DHCP 가능) | 호스트에 라우팅된 별도 대역 | 사설 대역 |
| 바깥에서 VM으로 접속 | 바로 가능 | 바로 가능 | 포트 포워딩(DNAT) 필요 |
| 업링크 요구 조건 | **여러 MAC을 받아 줘야 함** | MAC 하나면 됨 | MAC 하나, IP 하나면 됨 |
| 비용 | 가장 적음 (학습·조회만) | 라우팅 조회, TTL 감소 | + 연결 추적(conntrack) 상태 유지 |

### 브리지가 안 되는 상황 1: 업링크가 MAC 하나만 허용할 때

브리지는 VM의 MAC을 그대로 바깥으로 내보내요. 그런데 어떤 네트워크는 **포트당 MAC 하나만** 허용해요.

- 많은 서버 호스팅 업체는 서버 포트에서 **등록된 MAC 외의 프레임을 차단**해요. VM MAC이 나가면 막히거나 경고를 받아요.
- 스위치의 포트 보안(port security)이 MAC 수를 제한하는 경우도 같아요.

### 브리지가 안 되는 상황 2: Wi-Fi 업링크

Wi-Fi 클라이언트(station)로 AP에 붙은 NIC는 bridge 포트로 잘 동작하지 않아요. 원리는 802.11의 주소 체계예요. 일반적인 station → AP 프레임에는 주소가 세 개만 들어가고, AP는 **자기에게 연결(association)된 station의 MAC**에서 온 프레임만 받아들여요. VM의 MAC을 출발지로 단 프레임은 AP 입장에서 연결되지 않은 장치가 보낸 것이라 버려져요. (4주소 모드나 특수한 AP 설정으로 우회할 수는 있지만 일반적인 환경은 아니에요.)

이 두 상황에서는 **바깥에 호스트 MAC 하나만 보이게** 해야 해요. 그게 라우팅과 NAT예요.

### 라우팅 구성

VM에 줄 IP 대역이 따로 있을 때 써요. Proxmox 관리자 가이드의 예시는 이런 형태예요. (가이드의 인터페이스 이름은 이 글 전체에 맞춰 `eno1`로 바꿨어요.)

```
auto eno1
iface eno1 inet static
        address  198.51.100.5/29
        gateway  198.51.100.1
        post-up echo 1 > /proc/sys/net/ipv4/ip_forward
        post-up echo 1 > /proc/sys/net/ipv4/conf/eno1/proxy_arp

auto vmbr0
iface vmbr0 inet static
        address  203.0.113.17/28
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```

- `vmbr0`에 **물리 포트가 없어요(`bridge-ports none`).** VM들끼리와 호스트만 연결된 내부 스위치예요.
- `ip_forward`로 호스트가 `eno1`과 `vmbr0` 사이에서 IP 패킷을 **라우팅**해요.
- `proxy_arp`는 바깥 게이트웨이가 "203.0.113.18 누구야?"라고 ARP로 물을 때 **호스트가 자기 MAC으로 대신 답하게** 해요. 그러면 바깥에서는 VM IP로 가는 모든 패킷이 호스트 MAC으로 오고, 호스트가 `vmbr0`으로 넘겨줘요. 업링크에는 호스트 MAC 하나만 보여요.

### NAT 구성

IP가 호스트 하나뿐일 때 써요. 관리자 가이드 예시예요.

> 📌 **conntrack(연결 추적)**: 커널 netfilter가 지나가는 연결마다 "누가 누구의 몇 번 포트와 통신 중인지"를 표로 기억하는 기능이에요. **SNAT/MASQUERADE**는 나가는 패킷의 **출발지** 주소를, **DNAT**는 들어오는 패킷의 **목적지** 주소를 바꿔요. 포트 포워딩이 DNAT예요.


```
auto vmbr0
iface vmbr0 inet static
        address  10.10.10.1/24
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        post-up   echo 1 > /proc/sys/net/ipv4/ip_forward
        post-up   iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o eno1 -j MASQUERADE
        post-down iptables -t nat -D POSTROUTING -s '10.10.10.0/24' -o eno1 -j MASQUERADE
```

**MASQUERADE**는 VM이 보낸 패킷이 `eno1`으로 나갈 때 **출발지 IP를 호스트 IP로 바꿔요.** 커널의 연결 추적(conntrack)이 "어느 VM의 어느 포트가 바깥 어디와 연결 중인지"를 기억해 두었다가, 답장이 오면 목적지를 원래 VM으로 되돌려요. 그래서 바깥에서 먼저 시작하는 연결은 받을 수 없고, 받으려면 DNAT(포트 포워딩) 규칙을 따로 넣어야 해요. VM은 `10.10.10.1`을 게이트웨이로 쓰고, 이 구성에서는 DHCP 서버가 없으니 IP를 직접 넣거나 cloud-init 등으로 넣어요.

> 💡 QEMU 자체에도 "user 네트워킹"(SLIRP 계열)이라는 NAT가 있어요. tap 없이 QEMU가 사용자 공간에서 TCP/IP를 흉내 내는 방식이라 느리고 기능이 제한돼요. Proxmox 관리자 가이드도 이걸 테스트용으로만 언급하고, GUI에서는 고를 수 없어요. 위의 NAT는 **호스트 커널의 netfilter**가 하는 NAT라 전혀 다른 것이에요.

### 왜 기본값이 브리지인가

- **가장 투명해요.** VM이 물리 서버와 똑같이 LAN에 참여해요. DHCP, 브로드캐스트 기반 서비스 발견, IPv6 SLAAC가 그대로 동작해요.
- **가장 싸요.** MAC 조회만 하고 상태(conntrack)를 유지하지 않아요.
- **마이그레이션이 자연스러워요.** VM이 다른 노드로 옮겨가도 같은 L2에 있으니 IP를 바꿀 필요가 없고, 바깥 스위치는 새 포트에서 VM MAC을 다시 배우면 돼요. ([30] 라이브 마이그레이션의 원리)

대가는 **바깥 L2를 VM과 공유한다**는 점이에요. VM이 브로드캐스트를 많이 보내면 LAN 전체가 영향을 받고, VM이 다른 MAC이나 IP를 사칭하는 것도 기본으로는 막지 않아요. 이걸 다루는 게 [21] VLAN과 bond(분리)와 [22] Proxmox 방화벽(필터링)이에요.

## Proxmox에서는

| 위치 | 의미 |
|---|---|
| `/etc/network/interfaces` | bridge, bond, VLAN 정의. Proxmox는 **ifupdown2**를 써서 `ifreload -a`로 재부팅 없이 적용 |
| GUI: 노드 → System → Network | 위 파일을 편집하는 화면. 변경은 `/etc/network/interfaces.new`에 먼저 쓰이고 "Apply Configuration"으로 반영 |
| `/etc/pve/qemu-server/<VMID>.conf`의 `net0:` | VM NIC 설정 |

VM NIC 설정은 이렇게 생겼어요.

```
net0: virtio=BC:24:11:AA:00:01,bridge=vmbr0,firewall=1
```

- `virtio=<MAC>`: NIC 모델과 MAC이에요. Proxmox는 NIC마다 MAC을 무작위로 만들어 줘요. 같은 L2에 같은 MAC이 두 개 있으면 FDB가 계속 뒤바뀌어 통신이 깨지니, VM을 복제할 때 MAC이 겹치지 않게 하는 게 중요해요.
- `bridge=vmbr0`: 이 NIC의 tap을 꽂을 bridge예요.
- `firewall=1`: 위에서 본 fwbr 구조를 끼울지 여부예요.
- 그 밖에 `tag=`(VLAN), `trunks=`, `queues=`(멀티큐), `rate=`(대역폭 제한) 같은 옵션이 있어요. VLAN은 [21]편에서 봐요.

## 직접 확인해 보기

```bash
# 1) bridge와 포트 구성 보기
bridge link show
#   → "tap100i0: ... master vmbr0 state forwarding" 같은 줄이 포트마다 나와요.
#     master 뒤가 그 포트가 꽂힌 bridge예요. eno1도 같은 형태로 보여요.
#     firewall=1인 NIC라면 tap100i0의 master가 vmbr0이 아니라 fwbr100i0으로 보여요.
```

```bash
# 2) tap 장치의 정체
ip -d link show tap100i0
#   → 상세 출력에 "tun type tap" 같은 표시가 있으면 TAP 장치예요.
#     "master vmbr0"(또는 fwbr...)으로 어느 bridge의 포트인지도 보여요.
#     MAC 주소는 VM 안의 NIC MAC과 다를 수 있어요. tap은 "랜선의 호스트 쪽 끝"이라
#     VM의 MAC은 tap을 지나가는 프레임의 출발지로만 등장해요.
```

```bash
# 3) MAC 학습 표(FDB) 보기
bridge fdb show br vmbr0 | grep -v permanent
#   → "<MAC> dev tap100i0 master vmbr0" 형태로, 학습된 MAC과 그 포트가 나와요.
#     VM 안의 NIC MAC(net0의 MAC)이 tap100i0 쪽에 학습돼 있는지 확인해 보세요.
#     permanent 항목은 포트 자신의 MAC처럼 고정된 것이라 걸러냈어요.
cat /sys/class/net/vmbr0/bridge/ageing_time
#   → 학습 기록의 수명이에요. 초가 아니라 1/100초 단위로 나와요. 기본 300초면 30000이에요.
```

```bash
# 4) vhost-net이 데이터 경로를 맡고 있는지
ps -ef | grep '\[vhost-'
#   → "[vhost-<QEMU PID>]" 형태의 커널 스레드가 보여요. PID가 VM의 QEMU PID
#     (cat /var/run/qemu-server/100.pid)와 같으면, 그 VM의 virtio-net 데이터 경로를
#     커널이 직접 처리하고 있다는 뜻이에요.
```

```bash
# 5) tap에서 프레임 보기 (MAC 헤더 포함)
tcpdump -i tap100i0 -e -n -c 10
#   → -e 옵션으로 각 줄 앞에 "출발지 MAC > 목적지 MAC"이 찍혀요.
#     VM에서 ping을 하면 ARP 요청(목적지 ff:ff:ff:ff:ff:ff)이 먼저 보이고,
#     답장이 온 뒤부터는 유니캐스트로 바뀌어요. 위에서 본 flood → 학습 과정이에요.
```

**실험 추천: flood 눈으로 보기.** 같은 호스트에 VM 두 개(100, 101)를 띄우고 `tcpdump -i tap101i0 -e -n arp`를 켜 두세요. VM 100에서 아직 통신한 적 없는 IP로 ping을 보내면, VM 100의 ARP 브로드캐스트가 VM 101의 tap에도 나타나요. bridge가 브로드캐스트를 모든 포트로 flood하기 때문이에요. 그다음 VM 100 → 게이트웨이 유니캐스트는 `tap101i0`에 나타나지 않아요. FDB가 게이트웨이 위치를 이미 배웠으니까요.

## 정리

- **tap**은 한쪽은 네트워크 인터페이스, 다른 쪽은 fd인 가상 장치예요. Proxmox는 NIC마다 `tap<VMID>i<N>`을 만들고, vhost-net이 그 fd를 커널 안에서 직접 다뤄 QEMU를 데이터 경로에서 빼요.
- **Linux bridge(vmbr0)** 는 커널 안의 L2 스위치예요. 출발지 MAC으로 **학습**하고, 목적지 MAC으로 **전달**하며, 모르는 목적지는 **flood**해요.
- 포트가 된 `eno1`의 프레임은 bridge가 먼저 가로채요. 그래서 호스트 IP는 bridge 자신(`vmbr0`)에 붙고, 호스트는 bridge에 꽂힌 한 대의 컴퓨터가 돼요.
- 브리지·라우팅·NAT는 **바깥이 VM을 MAC으로 보느냐, IP로 보느냐, 안 보느냐**로 갈려요. 업링크가 MAC 하나만 허용하면(호스팅 업체, Wi-Fi) 라우팅이나 NAT를 써요.

## 더 읽을거리

- Linux 커널 문서: *Universal TUN/TAP device driver* (Documentation/networking/tuntap.rst)
- Linux 커널 문서: *Ethernet Bridging* (Documentation/networking/bridge.rst)
- IEEE 802.1D (MAC 브리지, 학습과 STP)
- Proxmox VE 관리자 가이드: *Network Configuration* (기본 브리지, 라우팅, NAT 예시)
- `bridge(8)`, `ip-link(8)` 매뉴얼

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B14] 리눅스 패킷 필터: netfilter, iptables, nftables
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [23] VXLAN과 EVPN, 노드를 넘는 가상 스위치
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
