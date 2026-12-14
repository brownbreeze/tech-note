# 047. VXLAN과 EVPN, 노드를 넘는 가상 스위치

> 분류: 가상화 · 본편 23 · 원문(티스토리): https://nyam-dh.tistory.com/94

> **한 줄 요약**: VXLAN은 VM의 이더넷 프레임을 **UDP 패킷 안에 통째로 싸서** IP 망 위로 실어 나르는 기술이에요. 그러면 물리망은 노드 사이에 IP만 통하면 되고, 가상 L2 네트워크는 24비트 VNI로 1,600만 개까지 만들 수 있어요. EVPN은 여기에 **"어떤 MAC이 어느 노드에 있는지"를 BGP로 미리 알려 주는 제어 평면**을 얹어서, 모르는 목적지를 찾느라 온 사방에 뿌리는(flood) 일을 줄여요.

## 이 글에서 답할 질문

- VLAN으로도 VM 네트워크를 나눌 수 있는데, 왜 오버레이(overlay)가 필요할까요?
- VXLAN 패킷은 정확히 어떻게 생겼고, MTU는 왜 1450이 될까요?
- 상대 노드에 어떤 VM이 있는지 VXLAN은 어떻게 알까요? EVPN은 그걸 어떻게 바꿀까요?
- Proxmox의 zone, VNet, subnet은 이 원리의 어디에 대응할까요?

## 💡 비유로 먼저 잡기

회사 건물이 여러 도시에 흩어져 있다고 해 볼게요.

- 각 건물 안에서는 **사내 우편**(L2 프레임)이 오가요. 봉투에는 부서 이름(MAC)만 적혀 있어요.
- 다른 도시 건물로 사내 우편을 보내려면, 사내 봉투를 **택배 상자**(UDP/IP)에 넣고 겉에 상대 건물 주소(VTEP IP)를 적어서 일반 택배(물리 IP 망)로 보내요. 받는 쪽 건물에서 상자를 뜯으면 사내 봉투가 그대로 나와요. 이게 **VXLAN 캡슐화**예요.
- 문제는 "영업팀이 어느 건물에 있지?"를 모를 때예요. 처음엔 **모든 건물에 복사본을 보내고**(flood), 답장 오는 곳을 기억해요. 이게 VXLAN의 기본 방식이에요.
- **EVPN**은 각 건물이 "우리 건물에는 영업팀, 인사팀이 있어요"라고 **본사 게시판(BGP)에 미리 공지**하는 방식이에요. 보내기 전에 게시판만 보면 돼요.

비유가 깨지는 곳도 있어요. 택배는 느리지만, VXLAN 캡슐화는 커널이 패킷마다 헤더 몇십 바이트를 붙였다 떼는 일이라 지연이 아주 작아요. 대신 **상자 크기(MTU)가 고정**이라 내용물을 그만큼 줄여야 해요.

## 문제: VLAN만으로는 왜 부족한가

`[21] VLAN과 bond`에서 본 802.1Q VLAN은 프레임에 4바이트 태그를 붙여 L2 망을 나눠요. 작은 클러스터에선 충분해요. 규모가 커지면 세 가지 벽에 부딪혀요.

| 한계 | 이유 | 결과 |
|---|---|---|
| **개수** | VLAN ID는 12비트. 0과 4095는 예약이라 쓸 수 있는 건 4094개 | 테넌트마다 망을 몇 개씩 주면 금방 바닥나요 |
| **물리망 결합** | VLAN은 L2예요. VM이 있는 모든 노드 사이의 **모든 스위치 포트**에 그 VLAN이 허용돼 있어야 해요 | VNet 하나 만들 때마다 네트워크 팀에 스위치 설정을 요청해야 해요 |
| **L2 확장의 위험** | 큰 L2 도메인은 브로드캐스트가 전체로 퍼지고, 루프 방지(STP) 때문에 링크 일부가 놀아요 | 데이터센터 간, 랙 간을 L2로 길게 늘이기 어려워요 |

현대 데이터센터 물리망은 대부분 **L3 라우팅 망**(leaf-spine)으로 짜요. 랙과 랙 사이에는 IP 라우팅만 있고 L2는 랙 안에서 끝나요.

> 📌 **leaf-spine**: 랙마다 있는 스위치(leaf)가 모든 상위 스위치(spine)에 하나씩 연결되는 2단 구조예요. 어떤 두 랙 사이도 "leaf → spine → leaf" 두 홉이고, spine이 여러 대라 경로도 여러 개예요. 이 여러 경로에 트래픽을 나눠 싣는 게 **ECMP(Equal-Cost Multi-Path, 같은 비용 경로 여러 개에 분산)** 예요. 그런데 VM은 라이브 마이그레이션(`[30] 라이브 마이그레이션의 원리`)을 해도 **같은 IP, 같은 L2 망**에 있어야 해요. 이 모순을 푸는 게 오버레이예요.

> **오버레이(overlay)**: 물리망(언더레이, underlay) 위에 소프트웨어로 만든 논리 망. 언더레이는 **노드끼리 IP로 통하기만** 하면 되고, 가상 망의 개수·구조는 언더레이 설정과 무관해져요.

## 원리 1: VXLAN 캡슐화

VXLAN(Virtual eXtensible LAN)은 2014년 RFC 7348로 정리됐어요. 아이디어는 단순해요. **이더넷 프레임 전체를 UDP 페이로드로 넣는다.**

![VXLAN 캡슐화와 MTU](assets/23-sdn-vxlan-evpn/vxlan-encap.png)

### 패킷 구조

바깥에서 안쪽 순서로 보면 이래요.

| 계층 | 크기 | 내용 |
|---|---|---|
| 바깥 이더넷 헤더 | 14바이트 | 노드 물리 NIC의 MAC → 다음 홉의 MAC |
| 바깥 IP 헤더 | 20바이트 (IPv4) | **출발 VTEP IP → 도착 VTEP IP** |
| 바깥 UDP 헤더 | 8바이트 | 목적지 포트 **4789** (IANA 지정, Proxmox 기본값) |
| VXLAN 헤더 | 8바이트 | 플래그 + **VNI 24비트** + 예약 비트 |
| 안쪽 이더넷 프레임 | 원래 크기 | VM이 보낸 프레임 그대로 (VM MAC, VM IP, …) |

**VTEP**(VXLAN Tunnel End Point)은 캡슐화하고 푸는 지점이에요. Proxmox에서는 **각 노드의 커널**이 VTEP이에요. 리눅스 커널에는 `vxlan` 타입 네트워크 장치가 있어서, 이 장치로 보낸 프레임은 커널이 VXLAN 헤더를 붙여 UDP로 내보내요.

**VNI**(VXLAN Network Identifier)는 VLAN ID의 역할이에요. 24비트라서 약 1,677만 개를 구분할 수 있어요. 받는 VTEP은 VNI를 보고 "이 프레임은 어느 가상 망 소속인지" 판단해 해당 브리지로 넘겨요.

### 바깥 UDP 출발지 포트의 비밀

목적지 포트는 4789로 고정인데, **출발지 포트는 안쪽 프레임의 헤더(주소, 포트)를 해시한 값**을 써요. 왜일까요?

언더레이 라우터는 여러 경로에 트래픽을 나눌 때(ECMP, 위 용어 박스) 보통 바깥 헤더의 5-튜플(출발지/목적지 IP, 프로토콜, 출발지/목적지 포트)을 해시해요. 두 노드 사이 VXLAN 트래픽은 바깥 IP가 늘 같으니, 출발지 포트까지 고정이면 **모든 VM 트래픽이 한 경로로만** 몰려요. 안쪽 흐름마다 출발지 포트를 다르게 해 주면 언더레이가 자연스럽게 경로를 분산해요. UDP를 고른 이유 중 하나가 이거예요. 새 프로토콜 번호를 만들면 기존 라우터의 해시·방화벽이 이해하지 못하니까요.

### MTU: 50바이트는 어디서 오나

MTU는 **IP 패킷의 최대 크기**예요. 이더넷 헤더는 MTU에 포함되지 않아요. 언더레이 MTU가 1500이면 바깥 IP 패킷이 1500바이트를 넘을 수 없어요.

```
바깥 IP 패킷 1500 = 바깥 IP 20 + UDP 8 + VXLAN 8 + 안쪽 이더넷 14 + 안쪽 IP 패킷
                → 안쪽 IP 패킷 ≤ 1500 − 50 = 1450
```

바깥 이더넷 헤더 14바이트는 MTU 계산에 안 들어가고, 대신 **안쪽 이더넷 헤더 14바이트가 들어가요.** 그래서 합이 50이에요. VM의 NIC MTU를 1450으로 낮추거나, 언더레이 MTU를 키워야(예: 점보 프레임 9000) 해요.

이걸 안 맞추면 증상이 묘해요. `ping`(작은 패킷)이나 SSH 로그인은 되는데, 큰 파일 전송이나 HTTPS 페이지 로딩이 멈춰요. 큰 패킷만 언더레이에서 버려지기 때문이에요. 경로 MTU 탐색(PMTUD)이 ICMP 차단 등으로 제대로 안 되면 더 그래요.

> 📌 **PMTUD(Path MTU Discovery)**: 보내는 쪽이 "쪼개지 마시오(DF)" 표시를 단 패킷을 보내고, 중간 라우터가 "너무 커서 못 보내요"라는 ICMP 메시지를 돌려주면 그걸 보고 패킷 크기를 줄이는 방식이에요. 방화벽이 이 ICMP를 막으면 보내는 쪽은 이유도 모른 채 큰 패킷만 계속 잃어요.

## 원리 2: "그 MAC은 어느 노드에 있나?" 데이터 평면 학습

캡슐화 방법은 정해졌어요. 그런데 VM A(노드 1)가 VM B에게 프레임을 보낼 때, 노드 1의 VTEP은 **바깥 목적지 IP를 무엇으로 적어야 할까요?** VM B가 노드 2에 있는지 노드 3에 있는지 알아야 해요.

일반 스위치가 MAC 학습(`[20] Linux bridge와 tap`)으로 푸는 문제와 같아요. VXLAN의 기본 답도 같아요. **flood and learn**이에요.

1. VM A가 VM B의 IP에 대한 **ARP 요청**(브로드캐스트)을 보내요.
2. 노드 1의 VTEP은 목적지를 모르니, 이 프레임을 **같은 VNI에 속한 모든 VTEP**에 복사해서 보내요. 이런 트래픽을 BUM(Broadcast, Unknown unicast, Multicast)이라고 해요.
3. 노드 2가 받아 풀어서 VM B에게 전달하고, 동시에 **"VM A의 MAC은 노드 1 IP 뒤에 있다"** 를 자기 포워딩 테이블(FDB)에 적어요.
4. VM B의 ARP 응답은 유니캐스트로 노드 1에 바로 가고, 노드 1도 "VM B의 MAC은 노드 2 뒤"를 배워요.

2번에서 "모든 VTEP에 복사"하는 방법은 두 가지예요.

| 방법 | 동작 | 장단점 |
|---|---|---|
| **멀티캐스트** | VNI마다 멀티캐스트 그룹을 정하고, 언더레이가 복제 | 언더레이가 멀티캐스트 라우팅을 지원해야 해요. 실제 환경에선 부담이 커요 |
| **헤드엔드 복제** (head-end/ingress replication) | 보내는 VTEP이 **피어 목록의 노드마다 유니캐스트로 하나씩** 복사해서 보냄 | 언더레이는 평범한 유니캐스트만 있으면 돼요. 대신 노드 수에 비례해 복사본이 늘어요 |

Proxmox의 **VXLAN zone**은 피어 주소 목록(Peers Address List)을 받아요. 공식 문서도 "클러스터의 모든 노드를 여기 적어야 한다"고 해요. 멀티캐스트 대신 이 목록의 노드들에 BUM 트래픽을 복제해 보내는 구조예요. 소규모 클러스터에선 이 방식이 간단하고 충분해요.

### flood and learn의 대가

- **BUM 트래픽이 노드 수만큼 증폭돼요.** ARP, DHCP 요청 하나가 피어 수만큼 복사돼요.
- **학습은 시간이 걸리고 잊혀요.** FDB 항목은 일정 시간이 지나면 지워지고, 그러면 다시 flood해요.
- **L3 정보가 없어요.** VTEP은 MAC 위치만 알지, 그 MAC이 어떤 IP를 쓰는지는 몰라요. 그래서 ARP를 대신 답해 주거나(ARP 억제), 노드에서 바로 라우팅해 주는 일을 할 수 없어요.

이 문제를 **제어 평면**으로 푸는 게 EVPN이에요.

## 원리 3: EVPN, BGP로 MAC과 IP를 광고하기

EVPN(Ethernet VPN)은 원래 통신사 MPLS 망을 위해 RFC 7432(2015)로 만들어졌고, 나중에 VXLAN 같은 오버레이에 쓰는 방법이 RFC 8365로 정리됐어요. 핵심은 **"학습"을 "광고"로 바꾸는 것**이에요.

![flood and learn과 EVPN 제어 평면](assets/23-sdn-vxlan-evpn/evpn-control-plane.png)

### 왜 하필 BGP인가

BGP는 인터넷에서 수십만 개 경로를 교환하는 프로토콜이에요. 처음부터 **"이 목적지는 저쪽으로"라는 도달 정보를 대량으로, 안정적으로 퍼뜨리는** 데 최적화돼 있어요. 멀티프로토콜 확장(MP-BGP) 덕분에 IP 경로 말고 다른 종류의 정보도 실을 수 있어서, EVPN은 `l2vpn evpn`이라는 주소 계열(address family)로 MAC/IP 정보를 실어요. 새 프로토콜을 만드는 대신 이미 검증된 배포 수단을 재사용한 거예요.

### 주요 경로 타입

EVPN 메시지는 "경로 타입(route type)"으로 나뉘어요. VXLAN 환경에서 중요한 건 세 가지예요.

| 타입 | 이름 | 담는 정보 | 쓰임 |
|---|---|---|---|
| **2** | MAC/IP Advertisement | "MAC m(그리고 IP i)은 VTEP v 뒤, VNI n에 있다" | 유니캐스트 목적지를 flood 없이 바로 찾음. ARP 억제에 사용 |
| **3** | Inclusive Multicast Ethernet Tag | "VTEP v는 VNI n에 참여한다" | BUM을 복제해 보낼 **피어 목록을 자동으로** 만듦 |
| **5** | IP Prefix | "서브넷 p는 VTEP v(또는 VRF)로" | 서브넷 경로, 외부로 나가는 기본 경로 광고 |

### 흐름

1. VM B가 노드 2에서 시작해 첫 패킷을 보내요. 노드 2의 리눅스 브리지가 VM B의 MAC을 로컬에서 학습해요.
2. 노드 2의 라우팅 데몬(FRR)이 커널 테이블 변화를 보고, **타입 2 경로**로 "MAC_B / IP_B는 VTEP 노드2, VNI 10000"을 BGP 피어에게 광고해요.
3. 노드 1의 FRR이 이 경로를 받아 **커널의 VXLAN FDB와 이웃(ARP) 테이블에 미리 넣어요.**
4. 이제 VM A가 IP_B로 ARP 요청을 보내면, 노드 1은 이미 답을 알아요. **ARP 억제(ARP suppression)** 가 켜져 있으면 노드 1이 로컬에서 대신 답하고, 요청을 flood하지 않아요.
5. 실제 데이터 프레임은 처음부터 노드 2로 유니캐스트 캡슐화돼서 가요.

중요한 구분이 있어요. **EVPN은 데이터 평면을 바꾸지 않아요.** 패킷은 여전히 VXLAN으로 캡슐화돼서 UDP 4789로 가요. 바뀌는 건 **"어디로 보낼지"를 아는 방법**뿐이에요. 데이터 평면(VXLAN)과 제어 평면(BGP EVPN)이 분리돼 있다는 게 이 구조의 핵심이에요.

### 분산 게이트웨이와 VRF

EVPN zone이 단순 L2 확장을 넘어서는 지점은 **라우팅**이에요.

- **애니캐스트 게이트웨이(anycast gateway)**: 서브넷의 게이트웨이 IP(예: 10.0.1.1)를 **모든 노드의 VNet 브리지에 똑같이** 설정해요. MAC도 같은 값(VNet MAC Address)을 써요. 공식 문서 표현대로, 브리지 IP가 모든 노드에서 같아서 게스트가 그 주소를 게이트웨이로 쓸 수 있어요. 그래서 VM은 **자기가 돌고 있는 노드에서 바로 라우팅**돼요. 중앙 라우터까지 갔다 오는 헤어핀 트래픽이 없고, 마이그레이션 후에도 게이트웨이 MAC이 같아서 VM의 ARP 캐시가 그대로 유효해요.
- **VRF(Virtual Routing and Forwarding)**: 한 노드 안에 **라우팅 테이블을 여러 벌** 두는 기능이에요. Proxmox EVPN에서는 **zone 하나 = VRF 하나 = 테넌트 하나의 라우터**라고 보면 돼요. 서로 다른 zone은 라우팅 테이블이 아예 따로라서 기본적으로 서로 보이지 않아요. 멀티테넌트 격리의 단위예요.
- **VRF VXLAN ID (L3 VNI)**: 같은 zone 안에서 **서로 다른 VNet(서브넷) 사이**를 오가는 패킷은 어느 VNet의 VNI로 보내야 할까요? 어느 쪽도 아니에요. 그래서 zone마다 **라우팅 전용 VNI를 하나 더** 정해요. 이게 VRF VXLAN ID예요. 정리하면 VNet의 VNI(L2 VNI)는 "같은 서브넷 안 프레임", zone의 VRF VXLAN ID(L3 VNI)는 "라우팅된 패킷"을 실어요.
- **출구 노드(exit node)**: EVPN 망 밖(인터넷, 사내망)으로 나가는 문이에요. 지정한 노드가 EVPN 안쪽에 "밖으로 가려면 나한테 와"라는 기본 경로를 광고하고, 안과 밖 사이를 라우팅해요. 출구 노드가 여러 대면 안쪽 노드들은 트래픽을 그들에게 나눠 보내요.
- **SNAT와 Primary Exit Node**: 서브넷에 SNAT를 켜면 VM의 사설 IP가 출구 노드의 IP로 바뀌어 나가요(20편의 MASQUERADE와 같은 원리). 그런데 conntrack(연결 추적) 표는 노드마다 따로라서, 가는 패킷은 출구 노드 A로, 돌아오는 패킷은 출구 노드 B로 오면 B는 그 연결을 몰라 주소를 되돌리지 못해요. 상위 라우터가 ECMP를 지원하지 않아 들어오는 길을 하나로 정해야 할 때도 마찬가지예요. 그래서 이런 경우에는 **Primary Exit Node**로 한 노드를 정해 **나가고 들어오는 길을 그 노드 하나로** 모아요.

## 분류 기준: Proxmox의 zone 타입

Proxmox SDN은 세 층으로 추상화해요.

- **zone**: 격리 방식과 범위를 정하는 틀. "이 가상 망들을 어떤 기술로 나눌까?"
- **VNet**: zone 안의 가상 L2 망 하나. 각 노드에 같은 이름의 브리지 장치로 생기고, VM NIC는 vmbr0 대신 이 VNet에 붙어요.
- **subnet**: VNet에 붙는 IP 대역과 게이트웨이. IPAM·DHCP·SNAT 같은 L3 기능의 기준이에요.

이 세 층이 각 노드에서 실제로 어떤 장치가 되는지 VXLAN zone을 예로 보면 이래요.

![zone·VNet·subnet이 노드마다 만드는 장치](assets/23-sdn-vxlan-evpn/sdn-objects-to-devices.png)

zone 타입을 가르는 축은 두 개예요. **① 프레임을 무엇으로 구분하나(데이터 평면)**, **② 위치 정보를 어떻게 얻나(제어 평면)**.

| zone | ① 구분 방식 | ② 제어 평면 | 언더레이 요구 | VNet의 Tag 의미 |
|---|---|---|---|---|
| **Simple** | 노드 로컬 브리지 (노드 밖으로 안 나감) | 없음 | 없음 | 없음 |
| **VLAN** | 802.1Q 태그 | 없음 (스위치 MAC 학습) | 모든 스위치에 VLAN 허용 | VLAN ID |
| **QinQ** | 802.1Q 태그 2겹 (zone=바깥, VNet=안쪽) | 없음 | 스위치가 이중 태그 지원 | 안쪽 VLAN ID |
| **VXLAN** | VXLAN 캡슐화 (UDP) | 없음 (flood and learn, 피어 목록) | 노드 간 IP 통신, MTU 여유 | VNI |
| **EVPN** | VXLAN 캡슐화 (UDP) | **BGP EVPN** (FRR) | 노드 간 IP 통신, MTU 여유 | VNI |

> 💡 **QinQ의 MTU**: 태그가 하나 더 붙어 4바이트가 늘어요. 공식 문서는 1500 업링크라면 1496처럼 4바이트 줄이라고 안내해요.

## 대가

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| VLAN zone | 단순함, 캡슐화 비용 없음, 기존 스위치와 바로 연동 | VLAN 개수 한계, 스위치 설정에 종속 |
| VXLAN zone | 언더레이와 분리, VNI 1,600만 개, L3 언더레이 위에서 동작 | MTU 50바이트 손해, BUM이 피어 수만큼 복제, 캡슐화 CPU 비용(NIC 오프로드로 완화) |
| EVPN zone | flood 감소, ARP 억제, 분산 라우팅, VRF 격리 | FRR·BGP 운영 지식 필요, 장애 시 원인 추적이 어려움, 일부 기능은 기술 미리보기 |

공식 문서 기준으로 **SDN 코어는 정식 지원**이지만, IPAM(DHCP 포함)과 FRRouting 기반 컨트롤러 연동은 **기술 미리보기(tech preview)** 로 표시돼 있어요. 운영에 들이기 전에 현재 버전 문서를 꼭 확인하세요.

## Proxmox에서는

### 설정 파일과 적용 흐름

```
GUI / API 편집
   └→ /etc/pve/sdn/*.cfg      (zones.cfg, vnets.cfg, subnets.cfg, controllers.cfg, ipams.cfg, dns.cfg)  ← "pending" 상태
        └→ Apply (Datacenter → SDN)
             ├→ 각 노드: /etc/network/interfaces.d/sdn 생성 → ifupdown2로 리로드
             └→ EVPN이면: /etc/frr/frr.conf 생성 → FRR 리로드
```

- PVE 8.1부터 SDN 코어 패키지가 기본 설치돼요.
- 생성된 설정이 읽히려면 각 노드의 `/etc/network/interfaces` 끝에 `source /etc/network/interfaces.d/*` 줄이 있어야 해요.
- 변경은 바로 반영되지 않고 **pending**으로 쌓였다가, Apply할 때 클러스터 전체에 한 번에 반영돼요. GUI의 Apply는 API의 `PUT /cluster/sdn`에 해당하고, CLI로는 `pvesh set /cluster/sdn`이에요.
- EVPN을 쓰려면 각 노드에 FRR이 켜져 있어야 해요. 공식 문서는 `frr-pythontools` 설치와 `frr.service` 활성화를 안내해요.
- EVPN 컨트롤러에는 **ASN**(BGP에서 쓰는 "자율 시스템 번호")과 **피어 목록**(클러스터 노드 IP들)을 넣어요. 보통 EVPN 컨트롤러는 클러스터에 **하나** 만들고, 모든 노드가 그 ASN 하나를 함께 써서 서로 iBGP(같은 ASN끼리의 BGP)로 경로를 주고받아요. 노드마다 FRR의 BGP 인스턴스는 ASN 하나로 돌기 때문에, EVPN 컨트롤러를 여러 개 만들더라도 **같은 노드에 걸리는 것끼리는 ASN이 같아야** 해요. 사설 ASN 범위(64512–65534 등)를 쓰라고 권장해요.

### VM 쪽에서 보이는 것

VNet을 만들고 Apply하면, VM의 네트워크 장치 브리지 목록에 vmbr0 옆으로 VNet 이름이 생겨요. VM 설정 파일에서는 이렇게 보여요.

```
net0: virtio=BC:24:11:xx:xx:xx,bridge=myvnet1
```

VM 입장에서는 그냥 브리지에 붙은 것과 같아요. 캡슐화는 전부 노드 커널이 VNet 브리지 뒤의 vxlan 장치에서 처리해요. VM은 자기가 오버레이 위에 있는지 몰라요. 다만 **MTU만은 VM이 알아야** 해요. 게스트 NIC MTU를 1450으로 맞추거나, NIC 설정의 MTU 옵션으로 넘겨 줘야 해요.

## 직접 확인해 보기

```bash
# 1) 노드에 만들어진 vxlan 장치와 VNI, 포트 확인
ip -d link show type vxlan
#   → 각 장치 줄에서 "vxlan id <VNI>", "dstport 4789", "local <이 노드 VTEP IP>"를 보세요.
#     VNI가 VNet의 Tag와 같아야 해요.

# 2) SDN이 생성한 네트워크 설정
cat /etc/network/interfaces.d/sdn
#   → VNet 브리지와 vxlan 장치 정의가 보여요. VXLAN zone이면 피어 IP 목록이 들어가 있어요.

# 3) VXLAN 포워딩 테이블: 어느 MAC이 어느 VTEP 뒤에 있나
bridge fdb show dev <vxlan장치이름>
#   → "<MAC> dst <원격 노드 IP>" 형태의 줄을 보세요.
#     00:00:00:00:00:00 dst <IP> 줄들은 BUM을 복제해 보낼 피어 목록이에요(헤드엔드 복제).

# 4) 언더레이에서 실제 캡슐화된 패킷 보기
tcpdump -ni <물리 NIC> udp port 4789
#   → 바깥은 노드 IP ↔ 노드 IP, 안쪽(tcpdump가 "VXLAN, ... vni N"으로 해석)에 VM의 MAC/IP가 보여요.

# 5) EVPN: BGP 세션과 학습한 경로 (FRR)
vtysh -c "show bgp l2vpn evpn summary"
#   → 피어마다 상태와 받은 경로 수가 보여요. 숫자 대신 Active/Connect가 보이면 세션이 안 붙은 거예요.
vtysh -c "show evpn vni"
#   → 로컬 VNI 목록과 각 VNI의 원격 VTEP 수를 보세요.
vtysh -c "show evpn mac vni all"
#   → MAC마다 local인지, remote면 어느 VTEP인지 나와요. 이게 타입 2 경로로 받은 정보예요.

# 6) MTU가 맞는지: VM 안에서 단편화 금지 ping
ping -M do -s 1422 <다른 노드의 VM IP>
#   → 1422 + ICMP 8 + IP 20 = 1450. 이게 되고 더 큰 크기에서 실패하면 MTU가 1450으로 맞춰진 거예요.
```

## 정리

- 오버레이는 **언더레이(물리망)와 가상 망을 분리**해요. 언더레이는 노드 간 IP 통신만 제공하고, 가상 L2 망의 개수와 구조는 소프트웨어가 정해요.
- VXLAN은 이더넷 프레임을 **UDP(4789) 안에** 넣고 24비트 **VNI**로 망을 구분해요. 오버헤드 50바이트 때문에 1500 언더레이에선 VM MTU가 1450이 돼요.
- 기본 VXLAN은 **flood and learn**으로 MAC 위치를 배워요. Proxmox VXLAN zone은 피어 목록에 BUM을 복제해 보내요.
- EVPN은 **BGP로 MAC/IP 위치를 미리 광고**해 flood를 줄이고, 애니캐스트 게이트웨이와 VRF로 분산 라우팅·테넌트 격리를 제공해요. 데이터 평면은 여전히 VXLAN이에요.
- Proxmox SDN은 **zone(기술) → VNet(L2 망) → subnet(L3)** 으로 이 원리를 감싸고, `/etc/pve/sdn`의 설정을 Apply 때 각 노드의 ifupdown2·FRR 설정으로 바꿔 넣어요.

## 더 읽을거리

- RFC 7348, *Virtual eXtensible Local Area Network (VXLAN)*
- RFC 7432, *BGP MPLS-Based Ethernet VPN*
- RFC 8365, *A Network Virtualization Overlay Solution Using Ethernet VPN (EVPN)*
- Proxmox VE Administration Guide, *Software-Defined Network* 장 (pve.proxmox.com/pve-docs/chapter-pvesdn.html)
- FRRouting 문서, EVPN 항목 (docs.frrouting.org)

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B18] BGP 기초: ASN, 피어, 경로 광고
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [30] 라이브 마이그레이션: 달리는 VM을 옮기는 법
