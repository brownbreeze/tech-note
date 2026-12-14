# 045. Proxmox 방화벽은 어디서 패킷을 거를까

> 분류: 가상화 · 본편 22 · 원문(티스토리): https://nyam-dh.tistory.com/93

> **한 줄 요약**: Proxmox 방화벽은 별도의 장비가 아니라 **각 노드의 리눅스 커널 netfilter에 규칙을 심어 주는 컴파일러**예요. `/etc/pve`에 적힌 데이터센터·노드·VM 규칙을 노드마다 iptables(또는 nftables) 규칙으로 바꿔 넣고, VM 트래픽은 **VM의 tap 포트 바로 앞**에서 걸러요. 그래서 같은 브리지에 붙은 VM끼리도 서로 막을 수 있어요.

## 이 글에서 답할 질문

- 데이터센터, 노드, VM 세 곳에 규칙을 쓸 수 있는데, 각각 **어떤 트래픽**에 적용될까요?
- VM 트래픽은 브리지를 지나는 L2 프레임인데, 어떻게 L3/L4 규칙(iptables)으로 거를 수 있을까요?
- 방화벽을 켜면 생기는 `fwbr`, `fwpr`, `fwln` 장치는 왜 필요할까요?
- iptables 기반 `pve-firewall`과 nftables 기반 `proxmox-firewall`은 무엇이 다를까요?

## 💡 비유로 먼저 잡기

아파트 단지의 보안을 떠올려 보세요.

- **데이터센터 규칙**은 관리사무소가 정한 **단지 공통 규정**이에요. 보안 그룹(security group)은 "택배 기사 출입 규정"처럼 이름 붙은 규정 묶음이고, 각 세대가 가져다 쓸 수 있어요.
- **노드 규칙**은 **관리동 건물 출입구**예요. 관리동(호스트) 자체로 들어오는 사람만 검사해요.
- **VM 규칙**은 **각 세대 현관문의 도어락**이에요. 복도(브리지)까지는 누구나 다녀도, 현관문을 통과하려면 그 세대 규칙을 지나야 해요.

비유가 깨지는 지점도 있어요. 실제 아파트는 경비원이 한 명씩 서 있지만, Proxmox에는 **중앙 방화벽 장비가 없어요.** 규정집(`/etc/pve/firewall`)은 하나인데, 모든 노드가 그걸 읽어서 **자기 커널에 직접** 규칙을 깔아요.

## 문제: 가상 환경의 방화벽은 어디에 있어야 하나

물리 서버 시절에는 방화벽 위치가 명확했어요. 서버 앞에 방화벽 장비를 두거나, 서버 OS 안에서 `iptables`를 돌리면 됐어요.

가상화에서는 두 가지가 꼬여요.

1. **같은 호스트 안의 VM끼리는 물리 네트워크를 거치지 않아요.** `[20] Linux bridge와 tap`에서 봤듯이, VM A에서 나온 프레임은 vmbr0 안에서 바로 VM B의 tap으로 전달돼요. 상단 스위치의 방화벽은 이 트래픽을 **볼 수조차 없어요.**
2. **게스트 안의 방화벽은 게스트를 믿어야 해요.** 게스트 OS의 방화벽은 게스트 관리자가 꺼 버릴 수 있어요. 게스트가 뚫리면 공격자가 제일 먼저 끄는 것도 이거예요. 호스트 관리자가 강제하는 경계가 되지 못해요.

그래서 필요한 건 **"게스트 밖, 그러나 VM 바로 앞"** 에서 거르는 방화벽이에요. 하이퍼바이저가 VM의 가상 NIC가 브리지에 꽂히는 지점을 쥐고 있으니, 그 지점이 가장 좋은 검문소예요. Proxmox 방화벽은 정확히 그 자리에 규칙을 넣어요.

## 원리 1: 방화벽 = 분산된 규칙 컴파일러

### 구성 요소

| 구성 요소 | 역할 |
|---|---|
| `/etc/pve/firewall/cluster.fw` | 데이터센터 수준 설정. 전체 on/off, 보안 그룹, ipset, 별칭(alias), 호스트 공통 규칙 |
| `/etc/pve/nodes/<노드>/host.fw` | 노드(호스트) 수준 설정과 규칙 |
| `/etc/pve/firewall/<VMID>.fw` | VM·CT 수준 설정과 규칙 |
| `pve-firewall` 데몬 | 위 파일을 읽어 **iptables/ip6tables/ipset/ebtables 규칙으로 컴파일**하고 커널에 반영 |
| `proxmox-firewall` (선택) | 같은 파일을 읽어 **nftables 규칙**으로 반영하는 새 구현. 아직 tech preview |
| `pvefw-logger` | 커널이 NFLOG로 넘긴 로그를 받아 GUI 로그로 남김 |

> 📌 **NFLOG**: netfilter 규칙의 동작(target) 중 하나로, 걸린 패킷 정보를 커널 로그(dmesg)가 아니라 **사용자 공간 프로그램에 넘겨 주는** 통로예요. Proxmox는 이걸 `pvefw-logger`가 받아요.

`/etc/pve`는 클러스터 파일시스템이라 모든 노드에 똑같이 보여요. (`[29] pmxcfs: /etc/pve의 비밀`) 그래서 규칙을 한 번 쓰면 **각 노드의 `pve-firewall`이 그 파일을 읽어 자기 커널에 적용**해요. 패킷을 거르는 일 자체는 언제나 **그 VM이 돌고 있는 노드의 커널**이 해요. 방화벽 트래픽이 어딘가 중앙으로 모이지 않아요.

이 구조에는 좋은 결과가 하나 있어요. VM을 다른 노드로 마이그레이션해도 규칙 파일은 VMID에 묶여 있으니 **규칙이 VM을 따라가요.** 새 노드의 `pve-firewall`이 같은 `<VMID>.fw`를 읽어서 그 노드에 규칙을 깔기 때문이에요.

### 파일 형식

`.fw` 파일은 대괄호 섹션으로 나뉘어요.

```ini
# /etc/pve/firewall/cluster.fw
[OPTIONS]
enable: 1
policy_in: DROP
policy_out: ACCEPT

[ALIASES]
office 203.0.113.0/24

[IPSET admins]
office
198.51.100.7

[group webserver]
IN HTTP(ACCEPT)
IN HTTPS(ACCEPT)

[RULES]
IN SSH(ACCEPT) -source +admins
```

```ini
# /etc/pve/firewall/100.fw
[OPTIONS]
enable: 1
policy_in: DROP
macfilter: 1

[IPSET ipfilter-net0]
192.168.10.50

[RULES]
GROUP webserver
IN SSH(ACCEPT) -i net0 -source +admins
|IN ACCEPT -p tcp -dport 8080   # 맨 앞의 | 는 비활성화된 규칙
```

규칙 한 줄의 문법은 `방향 동작 [옵션]` 또는 `방향 매크로(동작) [옵션]`이에요.

- 방향: `IN`, `OUT` (그리고 nftables 구현에서만 쓰이는 `FORWARD`)
- 동작: `ACCEPT`, `DROP`, `REJECT`
- 매크로: `SSH`, `HTTP`, `HTTPS`, `Ping` 같은 미리 정의된 포트 묶음
- 옵션: `-source`, `-dest`, `-p`(프로토콜), `-dport`, `-sport`, `-i`(인터페이스), `-log` 등. `+이름`은 ipset, 그냥 이름은 alias를 가리켜요.

규칙은 **위에서부터 순서대로 평가하고, 처음 맞는 규칙에서 끝나요(first match).** 아무 규칙에도 안 맞으면 `policy_in`/`policy_out`이 적용돼요.

## 원리 2: 세 계층은 "덮어쓰기"가 아니라 "적용 대상"이 다르다

가장 흔한 오해가 "데이터센터 규칙 → 노드 규칙 → VM 규칙 순서로 상속된다"는 거예요. 실제로는 **각 계층이 거르는 트래픽 자체가 달라요.**

![방화벽 세 계층과 적용 대상](assets/22-proxmox-firewall/firewall-layers.png)

공식 문서는 트래픽을 **영역(zone)** 으로 나눠요.

| 영역 | 어떤 트래픽인가 | 규칙을 쓰는 곳 |
|---|---|---|
| **Host** | 노드 자체로 들어오고 나가는 트래픽 (웹 GUI 8006, SSH, corosync, 마이그레이션 등) | `cluster.fw`의 `[RULES]` + `host.fw`의 `[RULES]` |
| **VM** | VM·CT의 가상 NIC로 들어가고 나오는 트래픽 | `<VMID>.fw`의 `[RULES]` |
| **VNet** | SDN VNet을 지나 **라우팅되는** 트래픽 (nftables 구현 전용) | `/etc/pve/sdn/firewall/<vnet>.fw` |

그래서 이렇게 정리돼요.

- `cluster.fw`의 `[RULES]`는 **모든 노드의 Host 영역**에 깔려요. VM에는 적용되지 않아요. "데이터센터에서 SSH를 막았는데 VM SSH가 열려 있다"는 질문이 자주 나오는 이유가 이거예요.
- `host.fw`의 규칙은 그 노드에만 적용되고, 같은 Host 영역에서 데이터센터 규칙보다 **먼저** 평가돼요.
- 데이터센터에서 정의한 **보안 그룹(security group)**, 즉 `[group 이름]` 섹션에 적은 이름 붙은 규칙 목록은 규칙 묶음일 뿐이고, VM 규칙에서 `GROUP 이름`으로 **불러와야** 효과가 생겨요. 함수 정의와 함수 호출의 관계예요.

### on/off 스위치도 계층마다 있다

| 스위치 | 위치 | 기본값 |
|---|---|---|
| 데이터센터 `enable` | `cluster.fw` `[OPTIONS]` | **0 (꺼짐)**. 이게 꺼져 있으면 아래가 다 무의미해요 |
| 노드 `enable` | `host.fw` `[OPTIONS]` | 데이터센터가 켜지면 함께 동작 (노드별로 끌 수 있음) |
| VM `enable` | `<VMID>.fw` `[OPTIONS]` | 0 |
| NIC별 `firewall=1` | `/etc/pve/qemu-server/<VMID>.conf`의 `netN:` 줄 | GUI에서 NIC를 만들면 기본 체크 |

VM 트래픽이 실제로 걸러지려면 **데이터센터 + VM + NIC 플래그** 세 개가 모두 켜져 있어야 해요. NIC 플래그는 VM 설정 파일에서 이렇게 보여요.

```
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0,firewall=1
```

NIC 플래그가 따로 있는 이유는 다음 섹션의 패킷 경로 때문이에요. 이 플래그는 **규칙을 적용할지**가 아니라, **VM의 tap을 방화벽이 끼어들 수 있는 구조로 연결할지**를 정해요.

### 잠금 사고를 막는 기본 허용

데이터센터를 켜고 `policy_in: DROP`으로 두면, 노드 웹 GUI까지 막혀 버릴 것 같죠. 그래서 Host 영역에는 정책과 상관없이 허용되는 트래픽이 있어요.

- 루프백, 이미 맺어진 연결(established), IGMP
- **management** 호스트에서 오는 TCP 8006(웹 GUI), 5900–5999(VNC), 3128(SPICE 프록시), 22(SSH), 60000–60050(마이그레이션)
- 클러스터 네트워크 안의 UDP 5405–5412(corosync)

여기서 management 호스트는 `management`라는 이름의 ipset이에요. 비워 두면 클러스터 네트워크(`local_network` 별칭)가 자동으로 들어가요. `pve-firewall localnet`으로 이 값이 무엇으로 잡혔는지 볼 수 있어요. 관리 PC가 다른 대역에 있다면 `[IPSET management]`에 넣어 줘야 해요.

## 원리 3: L2 브리지 위에서 L3 규칙을 거는 방법

이제 핵심 질문이에요. VM 트래픽은 vmbr0라는 **L2 브리지**를 지나가요. 그런데 규칙은 IP와 포트를 보는 **L3/L4 규칙**이에요. 리눅스에서 iptables는 원래 **라우팅되는** 패킷(IP 계층)을 보는 도구예요. 브리지가 MAC 주소만 보고 넘기는 프레임은 원래 iptables를 지나가지 않아요.

### br_netfilter: 브리지 프레임을 iptables에 보여 주기

리눅스에는 이 틈을 메우는 `br_netfilter` 모듈이 있어요. 켜져 있으면 브리지를 지나는 IP 프레임도 iptables의 `FORWARD` 체인을 통과하고, `physdev` 매치로 **"어느 브리지 포트로 들어와서 어느 포트로 나가는지"** 를 조건으로 쓸 수 있어요. 관련 sysctl은 `net.bridge.bridge-nf-call-iptables`예요. physdev 매치는 이렇게 생겼어요.

```
# 브리지 포트 tap100i0 쪽으로 나가는(=VM으로 들어가는) TCP 22번만 허용
iptables -A FORWARD -m physdev --physdev-out tap100i0 --physdev-is-bridged \
         -p tcp --dport 22 -j ACCEPT
```

`--physdev-in`/`--physdev-out`은 IP 주소가 아니라 **브리지의 어느 포트로 들어왔는지/나가는지**를 조건으로 써요.

그럼 vmbr0에 tap을 그대로 꽂고, `physdev --physdev-out tap100i0` 같은 규칙을 걸면 될 것 같아요. 실제로 단순한 경우는 그렇게도 돼요. 문제는 vmbr0가 늘 단순하지 않다는 거예요.

- **VLAN aware 브리지** (`[21] VLAN과 bond`): vmbr0 안에서 프레임에 802.1Q 태그가 붙어 다니면, iptables는 기본적으로 태그 달린 프레임 속 IP 헤더를 들여다보지 않아요.
- **Open vSwitch 브리지**: OVS는 리눅스 브리지가 아니라서 `br_netfilter` 경로를 아예 타지 않아요.

### fwbr: VM마다 작은 리눅스 브리지를 하나 끼워 넣기

그래서 iptables 기반 `pve-firewall`은 NIC에 `firewall=1`이 있으면 연결 구조를 바꿔요.

![방화벽이 켜진 VM NIC의 패킷 경로](assets/22-proxmox-firewall/fwbr-path.png)

```
VM(eth0) ─ tap100i0 ─ [fwbr100i0] ─ fwln100i0 ═veth═ fwpr100p0 ─ [vmbr0] ─ 물리 NIC
                       ↑ VM 전용 리눅스 브리지              ↑ vmbr0에 꽂히는 쪽
```

| 장치 | 정체 | 역할 |
|---|---|---|
| `tap100i0` | VM 100의 NIC 0을 위한 tap | QEMU가 프레임을 주고받는 창구 (`[20] Linux bridge와 tap`) |
| `fwbr100i0` | VM NIC마다 하나씩 생기는 **리눅스 브리지** | 여기서 `br_netfilter`가 iptables를 부름 |
| `fwln100i0` / `fwpr100p0` | **veth 쌍**의 양 끝 | fwbr와 vmbr0를 잇는 가상 케이블 |

이 구조가 문제를 푸는 방식은 이래요.

> 📌 **veth**: 항상 쌍으로 생기는 가상 NIC예요. 한쪽에 넣은 프레임이 그대로 다른 쪽에서 나와요. 양 끝을 서로 다른 브리지(또는 네임스페이스)에 꽂는 **가상 랜선**이에요. [24] 컨테이너의 원리에서도 다시 나와요.

1. fwbr는 **언제나 단순한 리눅스 브리지**예요. vmbr0가 OVS든 VLAN aware든 상관없이요.
2. VLAN 태그는 veth가 vmbr0에 꽂히는 `fwpr` 포트에서 붙어요. 즉 **fwbr 안에서는 프레임이 아직 태그 없는 상태**라 iptables가 IP 헤더를 그대로 봐요.
3. fwbr에는 포트가 딱 두 개(tap, fwln)뿐이에요. 그래서 "fwln에서 tap 쪽으로 가는 프레임 = VM으로 들어가는 트래픽(IN)", "tap에서 fwln 쪽으로 가는 프레임 = VM에서 나가는 트래픽(OUT)"으로 **방향이 명확하게** 갈려요.

대가도 있어요. VM NIC마다 브리지 1개와 veth 2개가 더 생겨서 `ip link` 목록이 길어지고, 프레임이 브리지를 두 번 지나는 만큼 약간의 CPU를 더 써요. `firewall=1`을 NIC마다 끌 수 있게 한 이유 중 하나예요. 규칙이 필요 없는 NIC(예: 스토리지 전용 NIC)는 끄면 tap이 vmbr0에 바로 꽂혀요.

### 체인 구조: 패킷 하나가 겪는 일

컴파일된 iptables 규칙은 Proxmox 전용 체인으로 정리돼요.

- `PVEFW-INPUT`, `PVEFW-OUTPUT`: 호스트 자체 트래픽 (Host 영역)
- `PVEFW-FORWARD`: 브리지를 지나는 트래픽의 입구. 여기서 **conntrack 상태**를 먼저 봐요
- `PVEFW-FWBR-IN`, `PVEFW-FWBR-OUT`: fwbr를 지나는 프레임을 방향별로 나눔
- `tap100i0-IN`, `tap100i0-OUT`: **VM NIC별 체인**. VM 규칙, 보안 그룹, ipfilter, MAC 필터가 여기 들어가요

VM으로 들어가는 TCP SYN 하나를 따라가 보면 이래요.

1. 물리 NIC → vmbr0 → `fwpr100p0` → veth → `fwln100i0` → fwbr100i0에 도착해요.
2. fwbr가 목적지 포트로 tap100i0를 고르고, `br_netfilter`가 iptables `FORWARD`를 불러요.
3. `PVEFW-FORWARD`에서 conntrack을 봐요. **이미 맺어진 연결(ESTABLISHED/RELATED)이면 여기서 바로 통과**예요. 상태가 깨진 패킷(INVALID)은 버려요.
4. 새 연결(NEW)이면 physdev 매치로 방향을 판단해 `tap100i0-IN`으로 점프해요.
5. `tap100i0-IN` 안에서 VM 규칙을 위에서부터 평가해요. `GROUP webserver` 줄은 보안 그룹 체인으로 점프하는 규칙으로 바뀌어 있어요.
6. 맞는 규칙이 없으면 `policy_in`(예: DROP)을 적용하고, 로그 설정이 있으면 NFLOG로 남겨요.

여기서 3번이 성능에 중요해요. **규칙 평가는 연결의 첫 패킷에서만** 일어나고, 그 뒤 패킷은 conntrack 테이블 조회 한 번으로 끝나요. 그래서 규칙이 수십 줄이어도 처리량 손실이 생각보다 작아요. 반대로 conntrack 테이블이 가득 차면(`nf_conntrack_max`) 새 연결이 버려지니, 연결이 아주 많은 노드는 이 값을 봐야 해요.

> 💡 **상태 기반(stateful)의 의미**: `policy_in: DROP` + `policy_out: ACCEPT`인 VM이 외부에 HTTP 요청을 보내면, 돌아오는 응답은 IN 방향인데도 막히지 않아요. 응답 패킷은 3번 단계에서 ESTABLISHED로 인식돼 규칙 평가 없이 통과하기 때문이에요.

### 스푸핑 방지: macfilter와 ipfilter

게스트 관리자가 VM 안에서 MAC이나 IP를 바꿔 다른 VM인 척하는 걸 막는 옵션이에요. 둘 다 **OUT 방향**(VM에서 나가는 쪽)에 걸려요.

| 옵션 | 기본값 | 동작 |
|---|---|---|
| `macfilter` | 1 | VM 설정에 적힌 MAC이 아닌 출발지 MAC으로 나가는 프레임을 버림 |
| `ipfilter` | 0 | 켜면 NIC마다 `ipfilter-netN` ipset에 있는 IP로만 보낼 수 있음 |
| `[IPSET ipfilter-net0]` | 없음 | 이 ipset이 존재하면 `ipfilter` 옵션 없이도 출발지 IP 필터가 적용됨 |

멀티테넌트 환경에서는 ipfilter가 중요해요. VM 규칙이 아무리 엄격해도, 게스트가 **다른 VM의 IP를 출발지로 위조**해 보내면 그 IP를 신뢰하는 규칙(`-source`)이 무력해지기 때문이에요.

## 원리 4: ipset, 왜 규칙 대신 집합인가

`-source 10.0.0.1`, `-source 10.0.0.2`, … 를 100줄 쓰는 것과 `-source +admins` 한 줄은 의미가 같아요. 차이는 커널 안의 자료구조예요.

- iptables 규칙은 **체인을 위에서부터 한 줄씩** 비교해요. 주소 100개면 최악의 경우 100번 비교해요.
- **ipset**은 커널의 해시 기반 집합이에요. 주소가 몇 개든 **해시 조회 한 번**이에요.

그래서 Proxmox는 `[IPSET 이름]`을 실제 커널 ipset으로 만들고, 규칙에서는 "이 집합에 속하나?" 한 번만 물어요. 집합 내용이 바뀌어도 **규칙 체인을 다시 만들 필요 없이 집합만 갱신**하면 돼요.

특별한 이름을 가진 ipset도 있어요.

| 이름 | 위치 | 의미 |
|---|---|---|
| `management` | 데이터센터 | 노드 관리(GUI, SSH, VNC, SPICE) 접근을 허용할 주소. **Host 영역에만** 적용 |
| `blacklist` | 데이터센터 | 모든 호스트와 VM의 방화벽에서 이 주소의 트래픽을 버림 |
| `ipfilter-netN` | VM | 그 NIC가 출발지로 쓸 수 있는 IP |

## 분류 기준: pve-firewall vs proxmox-firewall

같은 `.fw` 파일을 두 구현이 읽을 수 있어요. 무엇이 갈리는지 축을 나눠 보면 이래요.

![iptables 구현과 nftables 구현 비교](assets/22-proxmox-firewall/iptables-vs-nftables.png)

| 축 | `pve-firewall` (기본) | `proxmox-firewall` (선택) |
|---|---|---|
| 커널 인터페이스 | iptables / ip6tables / ipset / ebtables | nftables |
| 켜는 법 | 기본 | 노드 옵션 `nftables: 1` (`host.fw` `[OPTIONS]` 또는 GUI) |
| VM 트래픽 연결 | NIC마다 fwbr + veth 쌍 | 리눅스 브리지는 **fwbr 없이** 처리 (OVS는 여전히 fwbr 사용) |
| FORWARD 규칙, VNet 방화벽 | 무시됨 | 지원 |
| 게스트 REJECT | 가능 | 게스트 트래픽은 REJECT 대신 DROP |
| 성숙도 | 오래 쓰인 구현 | 8.x에서 도입된 새 구현. PVE 9.x 기준으로도 **tech preview**라 운영 환경에는 권장되지 않음 |

nftables는 iptables의 후속으로 만들어진 netfilter 프런트엔드예요. 테이블·체인·집합을 한 문법으로 다루고, 집합(set)과 맵(map)이 언어에 내장돼 있어서 ipset 같은 별도 도구가 필요 없어요. Proxmox가 nftables 구현을 따로 만든 이유도 결국 **iptables + ipset + ebtables + 브리지 꼼수**라는 여러 겹을 하나로 줄이려는 거예요.

> ⚠️ 공식 문서의 경고: `nftables: 1`을 켰는데 `proxmox-firewall` 패키지가 설치돼 있지 않으면 **방화벽 규칙이 전혀 생성되지 않아요.** iptables 구현은 비활성화되고, 대신 깔아 줄 구현이 없기 때문이에요. 켜기 전에 패키지와 서비스 상태(`systemctl status proxmox-firewall`)를 먼저 확인하세요.

> 💡 구현을 바꾸면 실행 중인 VM·CT는 재시작해야 새 연결 구조(fwbr 유무)가 적용돼요. tap을 브리지에 꽂는 방식은 VM이 시작될 때 정해지기 때문이에요.

## 대가: 방화벽을 켜면 무엇을 잃나

| 얻는 것 | 잃는 것 |
|---|---|
| 같은 브리지 위 VM 사이도 격리 | NIC마다 장치가 늘고 브리지 경로가 길어짐 (iptables 구현) |
| 게스트가 끌 수 없는 강제 경계 | 규칙 실수 한 줄로 서비스가 끊김. 원인이 게스트 밖이라 찾기 어려움 |
| 규칙이 VM을 따라 마이그레이션 | conntrack 테이블 관리 필요. 비대칭 라우팅이면 INVALID로 버려질 수 있음 |
| 중앙 관리 (`/etc/pve`) | 패킷을 거르는 건 각 노드. 노드 간 상태(conntrack)는 공유되지 않음 |

> 💡 **비대칭 라우팅이면 왜 INVALID인가**: conntrack은 한 연결의 **양방향 패킷을 모두 봐야** 상태를 따라갈 수 있어요. 가는 패킷은 이 노드를, 돌아오는 패킷은 다른 경로(다른 노드나 다른 NIC)를 지나면, 이 노드는 연결의 한쪽 방향만 보게 돼요. 그러면 conntrack이 TCP 상태(시퀀스 번호, 핸드셰이크 단계)를 제대로 따라가지 못해 패킷을 INVALID로 분류하는 경우가 생기고, `PVEFW-FORWARD`가 이를 버려요. (커널 설정에 따라 중간부터 연결을 주워 담기도 해서, 항상 그런 건 아니에요.)

데이터센터 방화벽이 **기본으로 꺼져 있는 이유**도 여기 있어요. 켜는 순간 노드 접근 경로까지 규칙의 영향을 받아요. 설치 직후 바로 켜져 있으면 관리망 구성이 다른 환경에서 노드에 접속을 못 하는 사고가 날 수 있어요. 그래서 관리자가 management ipset을 확인한 뒤 명시적으로 켜도록 해 둔 거예요.

## Proxmox에서는

| 하고 싶은 것 | 어디서 |
|---|---|
| 방화벽 전체 켜기 | Datacenter → Firewall → Options → Firewall: Yes (`cluster.fw` `enable: 1`) |
| 관리망 지정 | Datacenter → Firewall → IPSet → `management` |
| 재사용 규칙 묶음 | Datacenter → Firewall → Security Group → VM에서 Insert: Security Group |
| VM 규칙 | VM → Firewall → Rules / Options (`<VMID>.fw`) |
| NIC별 적용 여부 | VM → Hardware → Network Device → Firewall 체크 (`netN:`의 `firewall=1`) |
| 스푸핑 방지 | VM → Firewall → Options → MAC filter / IP filter |
| nftables 구현으로 전환 | Node → Firewall → Options → nftables |

## 직접 확인해 보기

```bash
# 1) 방화벽 데몬 상태와 컴파일 결과
pve-firewall status
#   → "Status: enabled/running" 형태로 나와요. 규칙 파일에 문법 오류가 있으면 여기서 경고가 보여요.

# 2) management/local_network가 무엇으로 잡혔는지
pve-firewall localnet
#   → 로컬 호스트 이름, IP, 그리고 "using detected local_network: x.x.x.x/yy" 같은 줄을 보세요.
#     관리 PC가 이 대역 밖이라면 management ipset에 직접 넣어야 해요.

# 3) VM 100의 NIC가 fwbr 구조로 연결됐는지 (iptables 구현)
ip -br link | grep 100
#   → tap100i0, fwbr100i0, fwln100i0, fwpr100p0 네 개가 보이면 firewall=1 구조예요.
bridge link | grep -E 'tap100i0|fwln100i0|fwpr100p0'
#   → 각 장치의 "master" 필드를 보세요. tap과 fwln은 fwbr100i0에, fwpr은 vmbr0에 붙어 있어야 해요.

# 4) VM 규칙이 어떤 체인으로 컴파일됐는지
iptables-save | grep -E '^-A tap100i0-(IN|OUT)'
#   → VM 규칙 한 줄 한 줄이 -A tap100i0-IN ... 형태로 보여요.
#     GROUP을 쓴 경우 보안 그룹 체인으로 점프(-j)하는 줄을 찾아보세요.

# 5) ipset 내용
ipset list -n
#   → PVEFW- 로 시작하는 집합 이름들이 보여요. ipset list <이름> 으로 원소를 볼 수 있어요.

# 6) br_netfilter가 켜져 있는지
sysctl net.bridge.bridge-nf-call-iptables
#   → 1이면 브리지 프레임이 iptables를 지나요.

# 7) nftables 구현을 쓰는 경우
systemctl status proxmox-firewall
nft list ruleset | less
#   → proxmox-firewall, proxmox-firewall-guests 테이블을 찾아보세요.
```

**실험 추천: stateful 동작 확인.** VM 100에 `policy_in: DROP`만 걸고 IN 규칙은 하나도 두지 마세요. 그 상태에서 VM 안에서 `curl`로 외부 사이트에 접속하면 잘 돼요. 반대로 밖에서 VM으로 `ping`하면 안 돼요. 돌아오는 응답이 conntrack에서 ESTABLISHED로 처리된다는 걸 직접 볼 수 있어요. `conntrack -L` 명령(conntrack 패키지)으로 테이블 항목도 확인할 수 있어요.

## 정리

- Proxmox 방화벽은 `/etc/pve`의 규칙을 **각 노드가 자기 커널(netfilter)에 컴파일해 넣는** 분산 구조예요. 중앙 장비가 없고, 규칙은 VM을 따라 마이그레이션돼요.
- 데이터센터·노드 규칙은 **Host 영역**, VM 규칙은 **VM 영역**이에요. 상속 관계가 아니라 적용 대상이 달라요. 보안 그룹은 VM에서 `GROUP`으로 불러야 효과가 있어요.
- VM 트래픽이 걸러지려면 **데이터센터 enable + VM enable + NIC `firewall=1`** 이 모두 필요해요.
- iptables 구현은 VM NIC마다 **fwbr 브리지 + veth 쌍**을 끼워, 어떤 vmbr0 위에서도 태그 없는 프레임을 방향이 명확한 상태로 iptables에 보여 줘요.
- 규칙 평가는 연결의 첫 패킷에서만 일어나고(conntrack), 많은 주소는 **ipset**으로 해시 조회 한 번에 처리해요.

## 더 읽을거리

- Proxmox VE Administration Guide, *Proxmox VE Firewall* 장 (pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
- netfilter 프로젝트 문서: iptables, ipset, nftables (netfilter.org)
- Linux 커널 문서, bridge netfilter(`br_netfilter`) 관련 sysctl 설명 (kernel.org, networking)

## 관련 글

- 선수 지식: [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP / [B14] 리눅스 패킷 필터: netfilter, iptables, nftables
- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [21] VLAN과 bond: 랜선 하나로 여럿, 둘로 하나
- [23] VXLAN과 EVPN, 노드를 넘는 가상 스위치
- [29] /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체
