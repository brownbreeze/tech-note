# 050. 컨테이너 안의 root는 진짜 root일까

> 분류: 가상화 · 본편 25 · 원문(티스토리): https://nyam-dh.tistory.com/96

> **한 줄 요약**: privileged 컨테이너의 root는 **호스트의 UID 0 그 자체**예요. namespace가 시야를 가려 줄 뿐, 신분은 그대로예요. unprivileged 컨테이너는 **user namespace**로 안의 UID 0을 호스트의 UID 100000에 대응시켜요. 그래서 컨테이너를 탈출해도 손에 쥐는 건 아무 권한 없는 일반 사용자예요. 대신 파일 소유권, 마운트, 장치 접근에서 치르는 비용이 있어요.

## 이 글에서 답할 질문

- privileged와 unprivileged는 **정확히 무엇이** 다를까요? 단순히 권한이 많고 적은 차이일까요?
- user namespace는 UID를 어떻게 "번역"하고, 커널은 권한을 어느 쪽 UID로 판단할까요?
- 바인드 마운트한 폴더가 컨테이너 안에서 `nobody`로 보이는 이유는 무엇이고, idmap으로 어떻게 고칠까요?
- AppArmor, seccomp, capability는 각각 어떤 공격을 막을까요? 보안 경계는 결국 어디에 있을까요?

## 💡 비유로 먼저 잡기

회사 건물의 출입증을 떠올려 보세요.

- **privileged 컨테이너**는 **진짜 사장님 출입증**을 가진 사람을 회의실 하나에 들여보내고 문을 닫아 둔 거예요. 회의실 안에서는 다른 층이 안 보여요(namespace). 하지만 회의실 벽에 틈이 있어 밖으로 나오면, 그 사람은 **어디든 열 수 있는 사장님 출입증**을 그대로 들고 있어요.
- **unprivileged 컨테이너**는 회의실 안에서만 통하는 **"회의실 사장" 출입증**을 준 거예요. 회의실 안에서는 무엇이든 할 수 있어요. 하지만 그 출입증의 실제 번호는 **방문객 100000번**이에요. 벽 틈으로 나와도 로비 문 하나 못 열어요.

비유가 깨지는 지점도 있어요. 실제 출입증은 문마다 검사하지만, 커널은 **번호 번역표(UID 매핑)** 를 보고 "안에서 0번 = 밖에서 100000번"을 매번 계산해요. 그리고 벽의 틈(커널 버그)이 어디 있는지에 따라 방문객 출입증으로도 위험한 곳이 있을 수 있어요. 이 얘기는 뒤에서 다뤄요.

## 문제: namespace는 신분을 바꾸지 않는다

`[24] 컨테이너의 원리`에서 컨테이너를 **프로세스 + namespace + cgroup + 보안 장치**로 정리했어요. 여기서 user namespace를 **빼면** 무슨 일이 생길까요?

컨테이너 안에서 `id`를 치면 `uid=0(root)`가 나와요. 호스트에서 그 프로세스를 보면 역시 **UID 0**이에요. 커널이 권한을 판단할 때 쓰는 신분이 호스트 root와 똑같아요. namespace는 **"무엇이 보이나"** 만 바꿔요. 파일을 열 때, 커널 인터페이스에 쓸 때, 커널은 "이 프로세스는 UID 0이고 capability를 다 가졌네"라고 판단해요.

그러면 컨테이너를 지키는 건 **"보이지 않게 하기"와 "위험한 동작을 금지 목록으로 막기"** 뿐이에요.

- 호스트 파일이 컨테이너 mount namespace에 **어떤 경로로든 보이면**, root니까 읽고 쓸 수 있어요.
- `/proc`나 `/sys` 중 namespace로 나뉘지 않은 곳(커널 전역 설정)에 쓸 수 있으면, **호스트 커널 설정**이 바뀌어요.
- 장치 파일에 접근할 수 있으면 호스트 디스크를 날것으로 읽을 수 있어요.
- 커널 버그로 namespace 밖으로 나가면, 그 순간 **진짜 호스트 root**예요.

이 모든 걸 AppArmor와 seccomp, capability 제거로 하나하나 막아야 해요. 금지 목록 방식은 **하나라도 빠뜨리면 끝**이에요. 그래서 LXC 프로젝트는 privileged 컨테이너를 **root-safe하지 않다**고 봐요. Proxmox 공식 문서도 "LXC 팀은 이런 종류의 컨테이너를 안전하지 않다고 본다"며, 신뢰할 수 있는 환경에서만 쓰라고 해요.

필요한 건 **신분 자체를 바꾸는 것**이에요. 컨테이너 안에서는 root처럼 동작하되, 호스트가 보기엔 아무 권한 없는 사용자여야 해요. 이게 user namespace예요.

## 원리 1: user namespace와 UID 매핑

### 매핑 표

user namespace는 **UID/GID 번역표**를 가진 namespace예요. 표는 세 숫자로 된 줄들이에요.

```
안쪽_시작   바깥쪽_시작   개수
    0        100000      65536
```

뜻은 "안쪽 0~65535번을 바깥쪽 100000~165535번에 대응시킨다"예요. 이 표는 `/proc/<PID>/uid_map`, `/proc/<PID>/gid_map` 파일로 보여요.

![user namespace의 UID 매핑](assets/25-privileged-vs-unprivileged-lxc/uid-mapping.png)

| 컨테이너 안 UID | 호스트 UID (커널 내부 kuid) | 의미 |
|---|---|---|
| 0 (root) | 100000 | 컨테이너 root |
| 33 (www-data) | 100033 | 안쪽 서비스 계정 |
| 1000 (첫 사용자) | 101000 | 안쪽 일반 사용자 |
| 매핑 안 된 번호 | 안에서 65534 (`nobody`/`nogroup`)로 보임 | 표에 없는 바깥 UID |

### 커널은 어느 UID로 판단하나

커널 내부에는 UID가 하나뿐이에요. **바깥쪽 값(kuid)** 이에요. 번역은 **경계를 넘을 때만** 일어나요.

1. 컨테이너 안 프로세스가 `open("/etc/shadow")`를 호출해요. 이 프로세스의 kuid는 100000이에요.
2. 파일의 디스크상 소유자도 kuid로 저장돼 있어요. 컨테이너 rootfs의 `/etc/shadow`는 디스크에 **소유자 100000**으로 기록돼 있어요.
3. 커널은 100000 대 100000을 비교해요. 소유자가 같으니 허용해요.
4. 컨테이너 안에서 `ls -l`을 하면, 커널이 100000을 표에 따라 **0으로 번역**해서 `root`로 보여 줘요.

같은 프로세스가 어떤 경로로 호스트의 `/etc/shadow`(소유자 0)에 닿는다면, 100000 ≠ 0이라 **일반 사용자처럼 거부**돼요. 호스트의 UID 0은 컨테이너 표에 없으니 안에서는 `nobody`로 보여요.

### capability는 "자기 namespace 안에서만"

여기서 의문이 생겨요. 컨테이너 root가 일반 사용자라면, 어떻게 안에서 네트워크 설정을 바꾸고 `mount`를 하고 서비스를 띄울까요?

비밀은 **capability가 user namespace에 상대적**이라는 점이에요. user namespace를 만든 프로세스는 **그 namespace 안에서** 모든 capability를 가져요. 그리고 다른 namespace(network, mount, UTS 등)는 각각 **어느 user namespace 소속인지**가 기록돼요. 커널은 capability를 검사할 때 이렇게 물어요.

> "이 프로세스가 **이 자원을 소유한 user namespace**에서 그 capability를 가졌는가?"

| 하려는 일 | 대상 자원의 소유 user ns | 결과 |
|---|---|---|
| 컨테이너 `eth0`에 IP 설정 (`CAP_NET_ADMIN`) | 컨테이너 net ns → 컨테이너 user ns 소유 | **허용** |
| 컨테이너 호스트 이름 변경 (`CAP_SYS_ADMIN`) | 컨테이너 UTS ns → 컨테이너 user ns 소유 | **허용** |
| 호스트 시계 변경 (`CAP_SYS_TIME`) | 시계는 초기(호스트) user ns 소유 | **거부** |
| 커널 모듈 로드 (`CAP_SYS_MODULE`) | 커널 전체 → 초기 user ns | **거부** |
| 장치 노드 생성 (`mknod`, `CAP_MKNOD`) | 커널이 user ns 안에서는 허용하지 않음 | **거부** |

그래서 컨테이너 root는 **자기 방 안에서는 왕이지만 방 밖 물건엔 손을 못 대요.** 금지 목록이 아니라 **소유권 모델**로 막는 거예요. 새로 추가되는 커널 기능도 기본적으로 초기 user namespace의 capability를 요구하니, 목록을 갱신하지 않아도 막혀요. privileged 방식과의 근본적인 차이예요.

### 번호 대역은 누가 정하나: /etc/subuid

아무 프로세스나 마음대로 UID 0을 바깥 0에 대응시키면 안 되겠죠. 권한 없는 사용자가 자기 UID가 아닌 대역을 매핑하려면 허가가 필요해요. 그 허가 목록이 `/etc/subuid`, `/etc/subgid`예요.

```
# /etc/subuid
root:100000:65536
```

"root 사용자는 100000부터 65536개를 하위 UID로 쓸 수 있다"는 뜻이에요. Proxmox가 unprivileged 컨테이너를 만들 때 이 대역을 써서 `0 100000 65536` 매핑을 걸어요. 그래서 모든 unprivileged 컨테이너가 기본으로 **같은 100000 대역**을 공유해요.

> 💡 같은 대역을 공유한다는 건, 컨테이너 A의 root(100000)와 컨테이너 B의 root(100000)가 **호스트 관점에선 같은 사용자**라는 뜻이에요. 두 컨테이너 모두 탈출하는 시나리오에서는 서로의 파일에 접근할 수 있어요. 컨테이너마다 다른 대역을 주면 더 강하게 분리할 수 있지만, 그만큼 idmap 관리가 늘어요.

## 원리 2: 대가, 파일 소유권과 바인드 마운트

신분을 바꾼 대가는 **디스크 위의 숫자**에서 드러나요.

### rootfs의 소유자

unprivileged 컨테이너의 rootfs 파일은 디스크에 **100000 이상의 UID**로 저장돼 있어요. 호스트에서 rootfs를 열어 보면 `root` 대신 `100000`이 보여요. 이게 `unprivileged` 플래그를 **나중에 손으로 바꾸면 안 되는** 이유예요. 공식 문서도 이 키를 직접 수정하지 말라고 해요. 플래그만 바꾸면 디스크의 숫자는 그대로라, privileged → unprivileged로 바꾼 컨테이너에서는 모든 파일이 `nobody` 소유로 보여 부팅조차 안 돼요.

전환은 **백업 후 복원**으로 해요. 복원할 때 vzdump 아카이브를 풀면서 새 매핑에 맞게 소유자를 다시 써요. 이때 `--unprivileged` 옵션을 생략하면 **백업에 기록된 원래 값**을 따르므로, privileged 백업을 unprivileged로 바꾸려면 반드시 `--unprivileged 1`을 명시해야 해요.

```bash
pct restore 1234 /var/lib/vz/dump/vzdump-lxc-1234-....tar.zst --unprivileged 1
```

### 바인드 마운트가 nobody로 보이는 이유

호스트의 `/srv/share`(소유자 UID 1000)를 컨테이너에 마운트했다고 해 볼게요.

```
mp0: /srv/share,mp=/share
```

컨테이너 안에서 보면 `/share`의 소유자가 **`nobody`** 예요. 바깥 UID 1000은 매핑 표(100000~165535)에 없기 때문이에요. 안쪽의 UID 1000 사용자는 kuid 101000이라 이 파일의 주인이 아니에요.

해결 방법은 두 가지예요.

| 방법 | 하는 일 | 대가 |
|---|---|---|
| **호스트 쪽 소유자를 매핑 대역으로 바꾸기** | `chown -R 101000:101000 /srv/share` | 이제 호스트의 UID 1000은 이 폴더 주인이 아님. 호스트와 컨테이너가 같은 파일을 같은 사용자로 함께 쓰기 어려움 |
| **커스텀 idmap으로 구멍 뚫기** | 안쪽 UID 1000만 바깥 1000에 직접 대응 | 매핑 설정이 복잡해짐. 그 UID는 컨테이너와 호스트가 같은 신분이 됨 |

### 커스텀 idmap

두 번째 방법은 매핑 표를 **세 구간**으로 쪼개는 거예요. 아래는 공식 위키 예시 구조를 이 글의 숫자(UID 1000)로 바꾼 거예요.

![커스텀 idmap: 한 UID만 그대로 통과시키기](assets/25-privileged-vs-unprivileged-lxc/custom-idmap.png)

```
# /etc/pve/lxc/<CTID>.conf
lxc.idmap: u 0 100000 1000      # 안 0..999      → 밖 100000..100999
lxc.idmap: g 0 100000 1000
lxc.idmap: u 1000 1000 1        # 안 1000        → 밖 1000 (그대로)
lxc.idmap: g 1000 1000 1
lxc.idmap: u 1001 101001 64535  # 안 1001..65535 → 밖 101001..165535
lxc.idmap: g 1001 101001 64535
```

그리고 root가 바깥 UID 1000을 하위 UID로 쓸 수 있게 허가를 추가해요.

```
# /etc/subuid 와 /etc/subgid 에 각각
root:1000:1
```

세 구간의 개수 합이 1000 + 1 + 64535 = 65536으로, 안쪽 0~65535 전체를 빈틈없이 덮어야 해요. 구간이 겹치거나 비면 컨테이너가 시작되지 않아요. 문제가 생기면 `lxc-start -F -n <CTID>`로 포그라운드 시작해서 오류 메시지를 보는 게 공식 위키가 안내하는 방법이에요.

이 설정의 보안 의미도 짚어야 해요. 안쪽 UID 1000은 이제 **호스트의 UID 1000과 같은 신분**이에요. 컨테이너를 탈출한 공격자가 UID 1000 권한을 얻으면 호스트의 그 사용자 파일을 모두 만질 수 있어요. 구멍은 꼭 필요한 UID에만, 되도록 서비스 전용 계정에만 뚫어요.

## 원리 3: user namespace가 막지 못하는 것들과 나머지 겹

unprivileged에서도 **나머지 보안 장치는 그대로** 씌워져요. 겹마다 막는 대상이 달라요.

![privileged와 unprivileged의 방어 겹](assets/25-privileged-vs-unprivileged-lxc/defense-layers.png)

### capability 제거

LXC 기본 설정은 컨테이너 root에게서 `sys_module`(모듈 로드), `sys_time`(시계 변경), `sys_rawio`(I/O 포트 직접 접근), `mac_admin`·`mac_override`(AppArmor 같은 강제 접근 제어 정책의 변경·우회. 여기서 MAC은 MAC 주소가 아니라 Mandatory Access Control이에요) 같은 capability를 빼요. privileged 컨테이너에서는 이게 **주요 방어선**이에요. unprivileged에서는 이 capability들이 어차피 초기 user namespace에서만 의미가 있어 **이중 잠금**이 돼요.

### seccomp

seccomp는 프로세스가 호출할 수 있는 시스템 콜을 커널 진입 지점에서 걸러요. LXC 기본 정책은 예를 들어 `kexec_load`(새 커널로 갈아타기), `init_module`·`finit_module`·`delete_module`(모듈 조작), `open_by_handle_at` 같은 호출을 막아요. 마지막 것은 파일 핸들로 마운트 경계 밖 파일을 여는 데 악용된 적이 있는 호출이에요. **아예 커널 코드에 닿지 못하게** 하니, 해당 시스템 콜 뒤에 버그가 있어도 안전해요.

### AppArmor

AppArmor는 경로와 동작 단위로 접근을 막는 강제 접근 제어(Mandatory Access Control, MAC. 네트워크의 MAC 주소와는 무관해요)예요. 파일 주인이나 root라도 관리자가 정한 정책을 스스로 풀 수 없다는 점에서 "강제"예요. Proxmox는 컨테이너마다 AppArmor 프로필을 걸어서, 예를 들어 이런 것을 막아요.

- `/proc/sysrq-trigger`, `/proc/sys`의 민감한 항목, `/sys`의 커널 설정 쓰기
- 위험한 파일시스템 마운트나 마운트 옵션

privileged 컨테이너에서는 AppArmor가 "root인데도 못 하는 일"을 만드는 핵심 장치예요. 그래서 공식 문서는 `lxc.apparmor.profile: unconfined`(AppArmor 끄기)를 운영 환경에서 쓰지 말라고 해요. **privileged + unconfined**는 사실상 namespace만 남은 상태예요.

### cgroup의 장치 제어

컨테이너가 열 수 있는 장치 노드는 cgroup의 장치 정책으로 제한돼요. cgroup v2에서는 이게 장치 파일 대신 eBPF 프로그램으로 구현돼요(eBPF는 커널 안의 정해진 지점에 붙여 실행하는, 커널이 안전성을 검사한 작은 프로그램이에요. 여기서는 "이 장치를 열어도 되나"를 판정해요). `/dev/null`, `/dev/zero`, `/dev/tty` 같은 무해한 장치만 기본 허용이에요. 호스트 디스크(`/dev/sda`)는 열 수 없어요.

### 그래서 보안 경계는 어디인가

| 탈출 시나리오 | privileged | unprivileged |
|---|---|---|
| 설정 실수로 호스트 경로가 보임 | root라서 읽고 씀 | kuid 100000이라 일반 사용자 권한만 |
| `/proc`, `/sys`의 전역 설정 쓰기 | AppArmor가 막아야 함 | 소유권 모델로 기본 거부 + AppArmor |
| 커널 버그로 namespace 탈출 | **호스트 root** | 호스트의 **권한 없는 UID 100000** (거기서 다시 권한 상승 필요) |
| 새 커널 기능을 통한 우회 | 금지 목록이 갱신될 때까지 노출 | 대부분 초기 user ns capability 요구로 막힘 |

여기서 균형 잡힌 관점이 필요해요. **user namespace 자체도 공격 표면**이에요. user namespace 안에서는 일반 사용자가 "자기 namespace의 root"로서 평소엔 못 쓰던 커널 코드(네트워크 설정, 일부 파일시스템 마운트 등)를 건드릴 수 있어요. 실제로 이 경로로 닿는 커널 취약점이 여러 번 나왔고, 그래서 일부 배포판은 권한 없는 사용자의 user namespace 생성을 제한하기도 해요. 결론은 이래요.

- unprivileged는 privileged보다 **확실히 안전해요.** 탈출 후 결과가 root냐 일반 사용자냐는 큰 차이예요.
- 하지만 **커널을 공유한다는 사실은 그대로**예요. 서로 모르는 사람에게 셸을 주는 수준의 격리가 필요하면 VM이 맞아요. 공식 문서도 최대 격리가 필요하면 VM 안에서 컨테이너를 돌리라고 권해요.

## 분류 기준: 무엇이 갈리나

| 축 | privileged | unprivileged |
|---|---|---|
| user namespace | 없음 (호스트 user ns 공유) | 있음, 기본 `0 100000 65536` |
| 안의 root = 밖의 | UID 0 | UID 100000 |
| 방어 방식 | 금지 목록 (capability 제거, seccomp, AppArmor) | 소유권 모델 + 같은 금지 목록 |
| rootfs 파일 소유자 | 0, 1, … 그대로 | 100000 이상 |
| 바인드 마운트 | 호스트 UID 그대로 보임 | 매핑 밖 UID는 `nobody`, idmap이나 chown 필요 |
| NFS/CIFS 마운트 (컨테이너 안에서) | `features: mount=nfs` 등으로 가능 | 커널이 user ns 안에서 허용하지 않음 → 호스트에서 마운트 후 바인드 |
| 장치 노드 | 장치 정책만 열면 접근 | 장치 정책 + 노드 소유자 매핑까지 맞춰야 함 |
| Proxmox 생성 기본값 | 아님 | **기본값** (`unprivileged: 1`) |

## Proxmox에서는

### 관련 설정 키

| 키 | 의미 |
|---|---|
| `unprivileged: 1` | user namespace 사용. 생성 시 기본 1. 직접 수정 금지 |
| `features: nesting=1` | 컨테이너 안에서 다시 컨테이너(또는 systemd의 격리 기능)를 쓰도록 `/proc`, `/sys`를 더 노출. 공식 문서는 호스트의 procfs·sysfs 내용이 노출된다고 경고해요 |
| `features: keyctl=1` | unprivileged 전용. `keyctl()` 시스템 콜 허용. 컨테이너 안에서 Docker를 돌릴 때 필요할 수 있어요 |
| `features: mount=nfs;cifs` | 컨테이너 안에서 해당 파일시스템 마운트 허용. 보안에 부정적 영향이 있다고 문서가 경고해요 |
| `mp0: <호스트경로>,mp=<안쪽경로>` | 바인드 마운트. 소스 경로에 심볼릭 링크가 있으면 안 돼요 |
| `lxc.idmap: u/g ...` | 커스텀 UID/GID 매핑 (위 예시) |

### 왜 unprivileged가 기본값인가

웹 서버, DNS, 모니터링 같은 일반 서비스는 **호스트의 실제 root 권한이 필요 없어요.** 컨테이너 안에서 root처럼 동작하기만 하면 돼요. 그러면 비용(바인드 마운트 권한 조정, NFS 직접 마운트 불가)은 가끔 생기는 불편이고, 이득(탈출 시 결과가 root가 아님)은 항상 유효해요. 그래서 기본값은 unprivileged이고, privileged는 "꼭 필요한 이유가 있고, 컨테이너 안을 완전히 믿을 때"만 고르는 선택지예요.

## 직접 확인해 보기

CT 101(unprivileged)과 CT 102(privileged)가 실행 중이라고 할게요.

```bash
# 1) 매핑 표 비교
cat /proc/$(lxc-info -n 101 -p -H)/uid_map
#   → "0 100000 65536" 형태. 안 0번부터 65536개가 밖 100000번부터에 대응돼요.
cat /proc/$(lxc-info -n 102 -p -H)/uid_map
#   → "0 0 4294967295" 형태. 매핑이 없는(전체를 그대로 통과시키는) 초기 user namespace예요.

# 2) 호스트에서 본 프로세스 소유자
ps -eo user:10,pid,cmd | grep -E '^ *100000 ' | head
#   → CT 101 안의 root 프로세스가 호스트에선 사용자 100000으로 보여요.

# 3) 하위 UID 허가 목록
cat /etc/subuid /etc/subgid
#   → "root:100000:65536" 같은 줄을 보세요. 커스텀 idmap을 썼다면 "root:1000:1"도 있어야 해요.

# 4) 디스크에 저장된 소유자 (CT를 멈춘 상태에서)
#    pct mount는 공식 문서가 "긴급 유지보수용"으로 소개하는 명령이에요. 마운트해 둔 동안 CT에 lock이 걸려
#    시작 등 다른 작업이 막히니, 확인이 끝나면 바로 unmount 하세요.
pct mount 101
#   → rootfs가 호스트의 /var/lib/lxc/101/rootfs 에 마운트돼요.
ls -ln /var/lib/lxc/101/rootfs/etc/ | head -5
#   → 소유자 열에 0 대신 100000이 보여요. -n 옵션은 이름 대신 숫자를 보여 줘요.
pct unmount 101

# 5) 보안 장치가 걸려 있는지
CTPID=$(lxc-info -n 101 -p -H)
cat /proc/$CTPID/attr/current
#   → AppArmor 프로필 이름과 "(enforce)"가 보여요. "unconfined"면 AppArmor가 꺼진 거예요.
grep -E 'Seccomp|CapEff|CapBnd' /proc/$CTPID/status
#   → Seccomp: 2 는 필터 모드라는 뜻이에요.
#     CapBnd(경계 집합)는 16진수 비트마스크예요. capsh --decode=<값> 으로 풀면 빠진 capability가 보여요.
grep cap.drop /usr/share/lxc/config/common.conf
#   → LXC 기본 설정이 빼는 capability 목록이 보여요.

# 6) unprivileged 안에서 막히는 일 체험
pct exec 101 -- mknod /tmp/sda b 8 0
#   → "Operation not permitted". 안에선 root인데도 장치 노드를 못 만들어요.
pct exec 101 -- cat /proc/self/uid_map
#   → 컨테이너 안에서 봐도 같은 매핑 표가 보여요.
```

**실험 추천: 바인드 마운트 소유권.** 호스트에 `mkdir /srv/t && touch /srv/t/a && chown 1000:1000 /srv/t/a`를 만들고 CT 101에 `mp0: /srv/t,mp=/t`로 붙여 보세요. 안에서 `ls -ln /t`를 하면 소유자가 65534(`nobody`)로 보여요. 이어서 호스트에서 `chown 101000:101000 /srv/t/a`로 바꾸면 안에서 1000으로 보이는 걸 확인할 수 있어요. 매핑 표의 덧셈이 그대로 눈에 보여요.

## 정리

- privileged 컨테이너의 root는 **호스트 UID 0**이에요. namespace는 시야만 가리고, 방어는 capability 제거·seccomp·AppArmor라는 **금지 목록**에 기대요.
- unprivileged 컨테이너는 **user namespace**로 안 0번을 밖 100000번에 대응시켜요. 커널은 언제나 바깥 UID로 권한을 판단하고, capability는 **자기 user namespace가 소유한 자원**에만 통해요.
- 대가는 디스크 위 숫자예요. rootfs는 100000대 소유자로 저장되고, 바인드 마운트는 매핑 밖이면 `nobody`로 보여요. chown이나 **커스텀 idmap**(세 구간 + `/etc/subuid`)으로 풀어요.
- unprivileged가 훨씬 안전하지만 **커널 공유는 그대로**예요. user namespace 자체도 공격 표면이에요. 서로 믿지 않는 워크로드는 VM으로 나눠요.

## 더 읽을거리

- Linux man-pages: `user_namespaces(7)`, `capabilities(7)`, `subuid(5)`, `seccomp(2)`
- LXC 프로젝트 문서, *Security* (linuxcontainers.org)
- Proxmox VE Administration Guide, *Proxmox Container Toolkit* 장 (pve.proxmox.com/pve-docs/chapter-pct.html)
- Proxmox VE 위키, *Unprivileged LXC containers* (pve.proxmox.com/wiki/Unprivileged_LXC_containers)

## 관련 글

- 선수 지식: [B19] 리눅스 권한 모델: UID, capability, LSM, seccomp / [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [24] 컨테이너는 가벼운 VM이 아니다
- [22] Proxmox 방화벽은 어디서 패킷을 거를까
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
