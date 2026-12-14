# 042. 리눅스 패킷 필터: netfilter, iptables, nftables

> 분류: 가상화 · 기초 지식 B14 · 원문(티스토리): https://nyam-dh.tistory.com/64

> **한 줄 요약**: 리눅스 커널의 네트워크 경로에는 **netfilter**라는 갈고리(hook)가 다섯 군데 걸려 있고, 패킷은 그 지점을 지날 때마다 등록된 **규칙**의 심사를 받아요. **iptables**와 **nftables**는 그 규칙을 써 넣는 도구예요. 커널은 **conntrack**으로 연결마다 상태를 기억해서, 첫 패킷만 규칙을 꼼꼼히 보고 나머지는 빠르게 통과시키며, 같은 표로 **NAT**의 주소 바꾸기와 되돌리기도 해요.

## 이 글에서 답할 질문

- 패킷은 리눅스 커널 안에서 어떤 길로 흐르고, 방화벽 규칙은 그 길의 어디에 걸릴까요?
- iptables의 테이블, 체인, 타깃은 각각 무엇일까요? 규칙은 어떤 순서로 평가될까요?
- "상태 기반 방화벽"의 상태(NEW, ESTABLISHED, INVALID)는 누가 어떻게 기억할까요? NAT는 그 위에서 어떻게 동작할까요?
- 브리지를 지나가는 프레임은 왜 원래 iptables를 안 거치고, nftables는 iptables와 무엇이 다를까요?

## 💡 비유로 먼저 잡기

**공항의 검문 구역**을 떠올려 보세요.

- 공항에는 **검문 지점(hook)** 이 정해져 있어요. 입국장 들어오자마자, 국내선으로 갈아타기 전, 출국장 나가기 직전 같은 곳이에요.
- 각 지점에는 **업무별 창구(테이블)** 가 있어요. 신원 확인(filter), 짐표 바꿔 붙이기(nat) 같은 일이에요.
- 창구 직원은 **규정집(체인)** 을 위에서부터 읽다가 맞는 조항이 나오면 그대로 처리해요(타깃: 통과, 거부, 다른 규정집으로).
- 한 번 심사를 통과한 승객에게는 **팔찌(conntrack 항목)** 를 채워요. 같은 일행은 다음 지점에서 팔찌만 보여 주면 바로 통과예요.

비유가 깨지는 곳도 있어요. 공항은 사람이 한 방향으로 흐르지만, 네트워크는 **응답이 반대 방향**으로 돌아와요. conntrack은 반대로 돌아오는 응답도 같은 일행으로 알아봐요. 이게 상태 기반 방화벽과 NAT의 핵심이에요.

## 1. netfilter: 커널 경로 위의 갈고리 다섯 개

**netfilter**는 리눅스 커널의 패킷 처리 프레임워크예요. IP 패킷이 커널을 지나는 길 위에 **훅(hook)** 다섯 개를 두고, 각 훅에 함수(규칙 처리기)를 등록할 수 있게 해요.

![netfilter의 훅 다섯 개와 패킷이 흐르는 세 가지 길](assets/B14-linux-packet-filter/netfilter-hooks.png)

| 훅 | 위치 | 지나는 패킷 |
|---|---|---|
| **PREROUTING** | NIC로 들어온 직후, 라우팅 결정 **전** | 들어오는 모든 패킷 |
| **INPUT** | 라우팅 결과 "**나(이 호스트)에게** 온 것"일 때 | 호스트의 프로세스로 가는 패킷 |
| **FORWARD** | 라우팅 결과 "**남에게 넘겨줄** 것"일 때 | 이 호스트를 지나가는 패킷 (라우터, NAT, VM 트래픽) |
| **OUTPUT** | 호스트 프로세스가 **만든** 패킷이 나가기 시작할 때 | 호스트가 보내는 패킷 |
| **POSTROUTING** | NIC로 나가기 직전, 라우팅 결정 **후** | 나가는 모든 패킷 |

그래서 패킷이 가는 길은 세 가지예요.

```
나에게 오는 패킷:   NIC → PREROUTING → (라우팅) → INPUT → 프로세스
남에게 넘기는 패킷: NIC → PREROUTING → (라우팅) → FORWARD → POSTROUTING → NIC
내가 보내는 패킷:   프로세스 → OUTPUT → (라우팅) → POSTROUTING → NIC
```

**FORWARD를 지나려면 포워딩이 켜져 있어야 해요.** 리눅스는 기본적으로 남의 패킷을 넘겨주지 않아요. `net.ipv4.ip_forward = 1`이어야 라우터나 NAT 게이트웨이로 동작해요.

## 2. iptables: 테이블, 체인, 규칙, 타깃

**iptables**는 netfilter에 규칙을 등록하는 오래된 사용자 공간 도구예요(IPv6는 `ip6tables`). 규칙은 세 단계로 정리돼요.

### 테이블: 무슨 일을 하나

| 테이블 | 목적 | 쓸 수 있는 훅(기본 체인) |
|---|---|---|
| **filter** (기본) | 통과/차단 | INPUT, FORWARD, OUTPUT |
| **nat** | 주소·포트 바꾸기 | PREROUTING, INPUT, OUTPUT, POSTROUTING |
| **mangle** | 헤더 표시·수정(TTL, 마크 등) | 다섯 훅 모두 |
| **raw** | conntrack 전에 처리(추적 제외 등) | PREROUTING, OUTPUT |

같은 훅에 여러 테이블이 걸려 있으면 정해진 순서로 돌아요. 대략 **raw → (conntrack) → mangle → nat(DNAT) → filter → nat(SNAT)** 흐름이에요. 그래서 filter 규칙이 볼 때는 이미 DNAT으로 **목적지가 바뀐 뒤**예요.

### 체인과 규칙: 위에서부터 차례로

**체인**은 규칙의 목록이에요. 훅에 연결된 **기본 체인**(INPUT, FORWARD 등)이 있고, 사용자가 이름을 붙여 만든 **사용자 체인**도 있어요.

```
iptables -A FORWARD -p tcp --dport 22 -s 10.0.0.0/24 -j ACCEPT
         │  │        └──────── 매치(조건) ─────────┘   └ 타깃(처리)
         │  └ 체인 이름
         └ -A: 체인 끝에 추가 (-I: 앞에 끼워 넣기, -D: 지우기)
```

- 규칙은 **위에서부터 한 줄씩** 비교해요. 처음으로 맞은 규칙의 타깃이 **최종 결정**(ACCEPT, DROP, REJECT)이면 거기서 끝나요.
- 아무 규칙도 안 맞으면 기본 체인의 **정책**(policy, `-P`)을 적용해요. 예: `iptables -P FORWARD DROP`.
- 매치는 주소(`-s`, `-d`), 프로토콜(`-p`), 포트, 장치(`-i` 들어온 NIC, `-o` 나갈 NIC), 그리고 `-m` 확장 매치(`conntrack`, `set`, `physdev` 등)로 써요.

### 타깃: 무엇을 할까

| 타깃 | 뜻 |
|---|---|
| `ACCEPT` | 이 체인에서는 통과 (다음 훅·테이블은 계속 거침) |
| `DROP` | 조용히 버림. 보낸 쪽은 타임아웃까지 기다림 |
| `REJECT` | 버리고 거부 응답(ICMP 등)을 돌려줌. 보낸 쪽이 바로 앎 |
| `LOG` / `NFLOG` | 기록만 하고 다음 규칙으로 계속 |
| `-j 사용자체인` | 그 체인으로 점프. 끝까지 결정이 없으면 돌아와서 이어서 평가 |
| `RETURN` | 사용자 체인에서 호출한 곳으로 돌아감 |
| `SNAT` / `MASQUERADE` / `DNAT` | 주소 바꾸기 (nat 테이블, 아래에서) |

사용자 체인은 규칙을 **묶어서 재사용**하고 **불필요한 비교를 건너뛰는** 도구예요. "이 VM으로 가는 패킷이면 그 VM 전용 체인으로 점프"처럼 나무 모양으로 짜면, 다른 VM의 규칙은 아예 비교하지 않아요.

## 3. conntrack: 연결을 기억하는 표

**conntrack**(connection tracking)은 netfilter가 지나가는 흐름마다 **항목 하나**를 만들어 기억하는 기능이에요. 항목에는 양방향 정보가 들어 있어요.

```
tcp  ESTABLISHED  src=10.10.10.5 dst=93.184.216.34 sport=51000 dport=443
                  src=93.184.216.34 dst=203.0.113.7 sport=443 dport=51000
                  └ 원래 방향                         └ 응답이 돌아올 모습(NAT 반영)
```

패킷마다 conntrack이 붙이는 **상태**가 규칙의 매치 조건이 돼요(`-m conntrack --ctstate`).

| 상태 | 뜻 |
|---|---|
| **NEW** | 표에 없는 새 흐름의 첫 패킷 (TCP라면 보통 SYN) |
| **ESTABLISHED** | 이미 양방향으로 오간 흐름에 속한 패킷 |
| **RELATED** | 기존 연결과 관련된 새 흐름 (예: 그 연결에 대한 ICMP 오류) |
| **INVALID** | 어느 흐름에도 맞지 않거나 상태가 말이 안 되는 패킷 (예: SYN 없이 온 ACK) |
| UNTRACKED | raw 테이블에서 추적을 끈 패킷 |

이걸로 **상태 기반**(stateful) 방화벽의 정석 구조가 나와요.

```
-A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   ← 맨 위
-A FORWARD -m conntrack --ctstate INVALID -j DROP
-A FORWARD ... (새 연결에 대한 세부 규칙들)
-P FORWARD DROP
```

- 응답 패킷은 맨 위 한 줄에서 바로 통과해요. 그래서 "안으로 들어오는 건 막고 나가는 건 허용"이라고만 써도, 내가 시작한 연결의 응답은 들어와요.
- 세부 규칙은 **연결의 첫 패킷(NEW)** 에서만 평가돼요. 규칙이 많아도 대부분의 패킷은 conntrack 조회 한 번으로 끝나요.

대가도 있어요. conntrack 항목은 **커널 메모리**를 쓰고, 표 크기에 상한(`nf_conntrack_max`)이 있어요. 연결이 아주 많은 장비에서 표가 가득 차면 **새 연결이 버려져요.** 항목은 프로토콜과 상태별 타임아웃이 지나면 지워져요.

## 4. NAT: conntrack 위에서 주소 바꾸기

**NAT**(Network Address Translation)은 패킷의 주소를 바꿔 쓰는 거예요. 리눅스 NAT는 **흐름의 첫 패킷에서만 nat 테이블 규칙을 보고**, 그 결정을 conntrack 항목에 적어 둬요. 이후 패킷과 **응답 패킷**은 규칙을 다시 보지 않고 conntrack이 알아서 바꾸고 되돌려요.

| 종류 | 바꾸는 것 | 훅 | 쓰임 |
|---|---|---|---|
| **SNAT** | **출발지** 주소(와 포트) | POSTROUTING | 사설망을 고정 공인 IP 뒤에 숨기기 |
| **MASQUERADE** | 출발지를 **나가는 NIC의 현재 주소**로 | POSTROUTING | SNAT와 같지만 주소가 바뀌는 NIC(DHCP 등)에 편리 |
| **DNAT** | **목적지** 주소(와 포트) | PREROUTING (로컬 생성은 OUTPUT) | 포트 포워딩: 바깥 8080 → 안쪽 10.10.10.5:80 |

MASQUERADE의 흐름을 따라가 볼게요. 사설망 `10.10.10.0/24`가 호스트 뒤에 있고, 호스트의 바깥 주소는 `203.0.113.7`이에요.

```
1) VM 10.10.10.5:51000 → 93.184.216.34:443  (SYN)
2) 호스트 FORWARD 통과 → POSTROUTING의 MASQUERADE 규칙에 맞음
3) 출발지를 203.0.113.7:51000 으로 바꿔 내보냄 (포트가 겹치면 다른 포트로)
   conntrack: "203.0.113.7:51000 ↔ 10.10.10.5:51000" 기록
4) 응답 93.184.216.34:443 → 203.0.113.7:51000 도착
5) conntrack이 항목을 찾아 목적지를 10.10.10.5:51000 으로 되돌림 → FORWARD → VM
```

여기서 NAT의 성질이 나와요. **바깥에서 먼저 시작한 연결**은 conntrack 항목이 없어서 누구에게 보낼지 몰라요. 그래서 받으려면 DNAT(포트 포워딩)을 따로 넣어야 해요.

## 5. 브리지와 netfilter: br_netfilter

지금까지는 **IP 계층**(라우팅되는 패킷) 이야기였어요. 그런데 리눅스 **브리지**는 L2 스위치라, 프레임을 MAC만 보고 포트에서 포트로 넘겨요. 라우팅을 안 하니 원래는 **iptables의 훅을 지나지 않아요.** L2 전용 필터인 `ebtables`(브리지 훅)만 있어요.

**`br_netfilter`** 커널 모듈은 이 틈을 메워요. 켜져 있으면 브리지를 지나는 IP 프레임도 iptables의 훅(주로 **FORWARD**)을 거쳐요.

| 설정 | 뜻 |
|---|---|
| `net.bridge.bridge-nf-call-iptables = 1` | 브리지 IPv4 트래픽을 iptables에 보임 (ip6tables용 설정도 따로 있음) |
| `-m physdev --physdev-in/--physdev-out <포트>` | IP 주소가 아니라 **브리지의 어느 포트**로 들어와서 어디로 나가는지로 매치 |

대가는 브리지를 지나는 모든 프레임이 iptables와 conntrack을 거친다는 거예요. CPU를 더 쓰고, 브리지 트래픽도 conntrack 표를 채워요.

## 6. nftables: iptables의 후속

**nftables**는 netfilter 위의 새 규칙 엔진이자 도구(`nft`)예요. 같은 훅과 conntrack을 쓰지만 구조가 달라요.

| 축 | iptables | nftables |
|---|---|---|
| 도구 | `iptables`, `ip6tables`, `arptables`, `ebtables`가 따로 | `nft` 하나. 패밀리(`ip`, `ip6`, `inet`, `arp`, `bridge`, `netdev`)로 구분. `inet`은 IPv4·IPv6를 한 번에 |
| 테이블·체인 | filter/nat 등 **미리 정해진** 테이블과 체인 | **아무것도 없이 시작**. 사용자가 테이블을 만들고, 체인에 훅과 우선순위를 지정 |
| 집합 | 별도 도구 **ipset** 필요 | **set, map이 언어에 내장**. 해시·구간 집합 |
| 규칙 처리 | 커널 안의 고정된 매치 모듈 | 커널 안의 작은 가상 머신이 규칙을 바이트코드로 실행 |
| 갱신 | 규칙 하나 바꿔도 테이블 전체를 다시 올리는 경우가 많음 | 여러 변경을 **원자적으로** 한 번에 적용 |

nftables 규칙은 이렇게 생겼어요.

```
table inet myfw {
    set admins { type ipv4_addr; elements = { 10.0.0.1, 10.0.0.2 } }
    chain forward {
        type filter hook forward priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        ip saddr @admins tcp dport 22 accept
    }
}
```

요즘 배포판의 `iptables` 명령은 **nftables 위의 호환 계층**(iptables-nft)인 경우가 많아요. 명령은 iptables 문법인데 실제 규칙은 nftables로 들어가요. `iptables -V`에 `(nf_tables)`가 붙으면 이쪽, `(legacy)`면 옛 방식이에요. 두 방식을 한 머신에서 섞으면 규칙이 서로 안 보여서 헷갈려요.

**ipset**을 왜 쓰는지도 여기서 정리돼요. 규칙 체인은 한 줄씩 비교하니 주소 100개를 100줄로 쓰면 최악의 경우 100번 비교해요. 집합(ipset, nftables set)은 해시라서 **주소가 몇 개든 조회 한 번**이고, 집합 내용만 바꾸면 규칙을 다시 만들 필요가 없어요.

## 대가: 무엇을 얻고 무엇을 잃나

| 기능 | 얻는 것 | 잃는 것 |
|---|---|---|
| 규칙 체인 | 단순하고 예측 가능한 평가 순서 | 규칙이 길면 선형 비교 비용 |
| 사용자 체인 | 묶음, 재사용, 불필요한 비교 건너뛰기 | 구조가 복잡해져 추적이 어려움 |
| conntrack | 상태 기반 규칙, 첫 패킷만 평가, NAT의 기반 | 메모리, 표 상한, 항목 관리 비용 |
| NAT | 주소 숨기기, 주소 절약 | 바깥에서 먼저 연결 불가(DNAT 필요), 상태 의존 |
| br_netfilter | L2 브리지에서 L3/L4 규칙 | 모든 브리지 프레임이 iptables·conntrack을 거침 |
| nftables | 단일 도구, 내장 집합, 원자적 갱신 | 기존 iptables 기반 도구·지식과의 전환 비용 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| FORWARD 훅, `ip_forward` | [20] 라우팅·NAT 구성에서 호스트가 VM 트래픽을 넘겨주려면 포워딩이 켜져 있어야 해요 |
| MASQUERADE, DNAT, conntrack | [20] `iptables -t nat -A POSTROUTING -s '10.10.10.0/24' -o eno1 -j MASQUERADE` 한 줄이 이 글 4절의 흐름이에요. 바깥에서 VM에 접속하려면 DNAT(포트 포워딩)이 필요한 이유도 같아요 |
| br_netfilter, physdev | [22] VM 트래픽은 L2 브리지를 지나니, Proxmox 방화벽은 `bridge-nf-call-iptables`와 `physdev` 매치로 "어느 tap 포트로 나가는지"를 조건으로 써요 |
| 사용자 체인, 점프 | [22] `PVEFW-FORWARD` → `PVEFW-FWBR-IN/OUT` → `tap100i0-IN/OUT`처럼 VM NIC마다 체인을 만들어 점프해요. 보안 그룹도 체인 점프로 바뀌어요 |
| conntrack 상태 | [22] `PVEFW-FORWARD`가 ESTABLISHED/RELATED를 먼저 통과시키고 INVALID를 버려서, VM 규칙은 새 연결의 첫 패킷에서만 평가돼요. `nf_conntrack_max`를 봐야 하는 이유도 여기 있어요 |
| ipset | [22] `[IPSET 이름]`이 커널 ipset이 되고, 규칙은 "이 집합에 속하나?"만 물어요 |
| iptables vs nftables | [22] `pve-firewall`(iptables + ipset + ebtables + fwbr 꼼수)과 `proxmox-firewall`(nftables)의 차이가 이 글 6절의 차이예요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요. 대부분 root 권한이 필요하고, **보기만 하는 명령**이에요. 규칙을 바꾸는 실험은 원격 접속이 끊길 수 있으니 콘솔이 있는 테스트 머신에서 하세요.

```bash
# 1) 지금 쓰는 iptables가 어느 쪽인가
iptables -V
#   → "iptables v1.8.x (nf_tables)"면 nftables 호환 계층, "(legacy)"면 옛 방식이에요.

# 2) filter 테이블 규칙과 카운터
iptables -L -n -v --line-numbers
#   → 체인마다 "Chain FORWARD (policy DROP ...)"처럼 정책이 보이고,
#     규칙마다 pkts/bytes 카운터가 있어요. 카운터가 느는 줄이 실제로 맞고 있는 규칙이에요.

# 3) 규칙 전체를 저장 형식으로 (nat 테이블 포함)
iptables-save | head -40
#   → "*filter", "*nat" 같은 테이블 구획과 "-A 체인 ..." 줄이 보여요.
#     Proxmox 방화벽이 켜진 노드라면 PVEFW- 로 시작하는 체인이 많이 보여요.

# 4) nftables 규칙 전체
nft list ruleset | head -60
#   → table, chain, "type filter hook forward priority ..." 같은 줄이 보여요.
#     iptables-nft를 쓰는 머신이면 iptables 규칙도 여기 nftables 형태로 보여요.

# 5) 포워딩과 br_netfilter
sysctl net.ipv4.ip_forward
lsmod | grep br_netfilter
sysctl net.bridge.bridge-nf-call-iptables
#   → br_netfilter 모듈이 없으면 마지막 설정 자체가 없다고 나와요.

# 6) conntrack 표의 크기와 내용
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
#   → 현재 항목 수와 상한이에요. count가 max에 가까우면 위험 신호예요.
conntrack -L 2>/dev/null | head      # conntrack 패키지 필요
#   → 3절에서 본 형태로, 프로토콜·상태·양방향 주소가 한 줄에 보여요.

# 7) ipset 목록 (ipset 패키지)
ipset list -n
#   → 집합 이름 목록이에요. Proxmox라면 PVEFW- 로 시작하는 이름이 보여요.
```

## 정리

- **netfilter**는 커널 경로 위의 훅 다섯 개(PREROUTING, INPUT, FORWARD, OUTPUT, POSTROUTING)예요. 나에게 오는 패킷, 넘겨주는 패킷, 내가 보내는 패킷이 각각 다른 훅을 지나요.
- **iptables**는 테이블(filter, nat, mangle, raw) → 체인 → 규칙 → 타깃 구조예요. 규칙은 위에서부터, 첫 결정에서 멈추고, 안 맞으면 정책을 따라요. 사용자 체인으로 나무 모양을 짜요.
- **conntrack**은 흐름마다 상태(NEW, ESTABLISHED, RELATED, INVALID)를 기억해요. 그래서 세부 규칙은 첫 패킷에서만 평가되고, 응답은 자동으로 통과해요. 표 상한을 넘으면 새 연결이 버려져요.
- **NAT**는 첫 패킷에서 결정해 conntrack에 적고 나머지와 응답은 자동 변환해요. SNAT/MASQUERADE는 출발지(POSTROUTING), DNAT는 목적지(PREROUTING)를 바꿔요.
- 브리지 트래픽은 **br_netfilter**가 있어야 iptables를 지나요. **nftables**는 도구를 하나로 합치고 집합을 내장한 후속 엔진이에요.

## 더 읽을거리

- netfilter 프로젝트 문서 (netfilter.org): *Packet Filtering HOWTO*, *NAT HOWTO*, nftables wiki
- 리눅스 man 페이지: `iptables(8)`, `iptables-extensions(8)`, `nft(8)`, `conntrack(8)`, `ipset(8)`
- 리눅스 커널 문서: *Documentation/networking/nf_conntrack-sysctl.rst*

## 관련 글

- [20] vmbr0의 정체: 커널 안의 스위치와 tap 장치
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [24] 컨테이너는 가벼운 VM이 아니다
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B13] 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP
