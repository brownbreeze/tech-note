# 048. 리눅스 권한 모델: UID, capability, LSM, seccomp

> 분류: 가상화 · 기초 지식 B19 · 원문(티스토리): https://nyam-dh.tistory.com/69

> **한 줄 요약**: 리눅스 커널은 시스템 콜이 들어올 때마다 "이 프로세스가 이 일을 해도 되나"를 여러 겹으로 물어요. **seccomp**가 입구에서 시스템 콜 자체를 거르고, 안에서는 **UID/GID와 파일 권한 비트**(재량 접근 제어), root의 힘을 조각낸 **capability**, 관리자 정책을 강제하는 **LSM**(AppArmor, SELinux)이 차례로 검사해요. 컨테이너 보안은 이 겹들을 어떻게 조합하느냐의 문제예요.

## 이 글에서 답할 질문

- 커널은 "누가" 요청했는지를 무엇으로 알고, root는 왜 특별할까요?
- root의 힘을 왜 capability라는 조각으로 나눴을까요? setuid는 무엇이 문제였을까요?
- 파일 권한이 있는데 AppArmor나 SELinux 같은 LSM은 왜 또 필요할까요?
- seccomp는 다른 겹과 무엇이 다르고, eBPF는 여기에 어떻게 엮일까요?

## 💡 비유로 먼저 잡기

**호텔**을 떠올려 보세요.

- 손님마다 **객실 번호가 적힌 카드키(UID)** 를 받아요. 객실 문은 카드 번호가 맞아야 열려요. 객실 주인은 친구에게 문을 열어 줄지 스스로 정할 수 있어요. 이게 **재량 접근 제어**(DAC)예요.
- 지배인은 **마스터키(root)** 를 가져요. 어느 문이든 열려요. 너무 강해서, 요즘은 마스터키 대신 "청소용 키", "보일러실 키"처럼 **용도별 키(capability)** 로 나눠 줘요.
- 객실 주인이 허락해도 **소방 규정상 못 들어가는 곳**이 있어요. 손님도 지배인도 이 규정은 못 바꿔요. 이게 **강제 접근 제어**(MAC), 리눅스에서는 **LSM**이에요.
- 아예 로비 입구에서 **"이 손님은 엘리베이터, 식당만 이용 가능"** 이라고 이용 목록을 정해 둘 수도 있어요. 방에 가 보기도 전에 걸러요. 이게 **seccomp**예요.

비유가 깨지는 곳도 있어요. 호텔 키는 사람에게 주지만, 리눅스에서 권한은 **프로세스**가 들고 다녀요. 같은 사람이 띄운 프로세스라도 각자 다른 권한을 가질 수 있고, 자식 프로세스는 부모의 권한을 물려받아요.

## 1. 신분: UID와 GID

커널은 사람 이름을 몰라요. 프로세스마다 붙은 **숫자**만 봐요.

| 개념 | 뜻 |
|---|---|
| **UID** (User ID) | 사용자 번호. `/etc/passwd`가 이름 ↔ 번호를 대응시키지만, 커널은 번호만 써요 |
| **GID** (Group ID) | 그룹 번호. 프로세스는 주 그룹 하나와 보조 그룹 여러 개를 가져요 |
| **UID 0** | **root**. 이름이 아니라 번호 0이 특별해요. 이름을 바꿔도 0이면 root예요 |

프로세스는 사실 UID를 여러 개 들고 있어요.

| 이름 | 쓰임 |
|---|---|
| real UID | "원래 누가 띄웠나". 신호 보내기 권한 등에 써요 |
| **effective UID** | **권한 검사에 쓰는 UID**. 보통 real과 같아요 |
| saved UID | 권한을 잠깐 내렸다가 다시 올릴 때 쓰는 보관용 |

(파일 접근에는 정확히는 effective UID를 따라가는 filesystem UID를 쓰지만, 보통은 같은 값이라 effective UID로 생각해도 돼요.)

### 파일 권한 비트: 재량 접근 제어(DAC)

파일마다 **소유자 UID, 소유 그룹 GID, 권한 비트 9개**가 디스크에 기록돼 있어요.

```
-rw-r----- 1 root shadow 1234 /etc/shadow
 └┬┘└┬┘└┬┘
 소유자 그룹 나머지   (r=읽기 w=쓰기 x=실행)
```

커널이 파일을 열 때 하는 검사는 단순해요. 내 effective UID가 소유자면 첫 세 비트를, 아니고 내 그룹 중에 소유 그룹이 있으면 가운데 세 비트를, 둘 다 아니면 마지막 세 비트를 봐요. 소유자가 권한 비트를 마음대로 바꿀 수 있어서 **재량**(Discretionary) 접근 제어라고 불러요.

그리고 **UID 0은 이 검사를 대부분 건너뛰어요.** 이게 전통적인 root의 의미예요.

### setuid: 일반 사용자가 root 일을 잠깐 하는 방법

일반 사용자가 자기 비밀번호를 바꾸려면 root만 쓸 수 있는 `/etc/shadow`를 고쳐야 해요. 그래서 실행 파일에 **setuid 비트**가 있어요.

```
-rwsr-xr-x 1 root root ... /usr/bin/passwd
    ^ s = setuid
```

setuid 파일을 실행하면 프로세스의 **effective UID가 파일 소유자(root)로** 바뀌어요. `passwd`는 root 권한으로 돌면서 "자기 비밀번호만 바꾼다"는 규칙을 스스로 지켜요.

문제는 **전부 아니면 전무**라는 점이에요. 비밀번호 파일 하나 고치자고 root 전체를 줘요. setuid 프로그램에 버그가 하나만 있어도 공격자는 root를 얻어요. 실제로 setuid 프로그램은 오랫동안 권한 상승 공격의 단골 표적이었어요.

## 2. capability: root의 힘을 조각내기

그래서 리눅스는 2.2 커널(1999년 무렵)부터 root의 특권을 **용도별 조각**으로 나눴어요. 이게 **capability**예요. 지금은 40여 개가 있어요.

| capability | 허용하는 일 |
|---|---|
| `CAP_NET_BIND_SERVICE` | 1024 미만 포트에 bind |
| `CAP_NET_ADMIN` | 네트워크 설정 (IP, 라우팅, 방화벽 규칙) |
| `CAP_NET_RAW` | raw 소켓 (ping, 패킷 캡처) |
| `CAP_DAC_OVERRIDE` | 파일 권한 비트 검사 무시 |
| `CAP_CHOWN` | 파일 소유자 바꾸기 |
| `CAP_SYS_MODULE` | 커널 모듈 로드/제거 |
| `CAP_SYS_TIME` | 시스템 시계 변경 |
| `CAP_SYS_RAWIO` | I/O 포트, `/dev/mem` 같은 날것 접근 |
| `CAP_MKNOD` | 장치 노드 만들기 |
| `CAP_SYS_ADMIN` | mount, 이름 공간 조작 등 **잡다한 관리 작업 모음** |

> 💡 `CAP_SYS_ADMIN`은 너무 많은 일을 묶어 둬서 "새로운 root"라고 불릴 정도예요. 이걸 주면 사실상 많은 걸 준 셈이라, 컨테이너에서 가장 조심하는 조각이에요.

이제 커널의 검사는 "UID가 0인가?"가 아니라 **"이 프로세스가 이 capability를 가졌나?"** 로 바뀌었어요. root 프로세스는 기본으로 모든 조각을 갖고, 일반 프로세스는 하나도 없어요. 그 사이를 자유롭게 고를 수 있게 된 거예요.

### 프로세스가 가진 capability 집합

프로세스마다 capability를 여러 **집합**(set)으로 들고 있어요. `/proc/<PID>/status`에 16진수 비트마스크로 보여요.

| 집합 | `/proc` 표시 | 뜻 |
|---|---|---|
| effective | `CapEff` | **지금 실제로 검사에 쓰이는** 것 |
| permitted | `CapPrm` | effective로 켤 수 있는 최대치 |
| inheritable | `CapInh` | exec 후에 넘겨줄 수 있는 것 |
| **bounding** | `CapBnd` | **이 프로세스와 자손이 영영 얻을 수 없는 것을 빼 둔 상한**. 한 번 빼면 되돌릴 수 없어요 |
| ambient | `CapAmb` | root가 아닌 프로그램을 exec해도 유지되는 것 |

컨테이너에서 중요한 건 **bounding 집합**이에요. LXC가 컨테이너 init을 띄우기 전에 `CAP_SYS_MODULE` 같은 조각을 bounding에서 빼면, 그 안의 어떤 프로세스도(setuid root 프로그램을 실행해도) 그 조각을 다시 얻지 못해요. [25]의 "capability 제거"가 이거예요.

실행 파일에 capability를 붙일 수도 있어요(**file capability**). setuid root 대신 "이 프로그램엔 `CAP_NET_BIND_SERVICE`만"처럼 필요한 조각만 줘서 setuid의 위험을 줄여요.

## 3. user namespace: 신분 번역표 (개요)

[24]의 namespace는 프로세스가 **무엇을 보는지**를 나눠요. 그중 **user namespace**는 특별히 **신분 자체**를 나눠요.

- user namespace는 **UID/GID 번역표**를 가져요. 예: "안쪽 0~65535 = 바깥 100000~165535".
- 커널 내부에는 바깥쪽 UID(kuid)만 있고, 번역은 **경계를 넘을 때만** 일어나요. 그래서 안에서 root로 보이는 프로세스가 커널 눈에는 일반 사용자 100000이에요.
- capability도 **user namespace에 상대적**이에요. 안쪽 root는 **자기 namespace가 소유한 자원**(자기 network namespace의 인터페이스 등)에 대해서만 capability를 가져요. 시계, 커널 모듈처럼 호스트 전체의 자원은 **최초(호스트) user namespace**의 capability를 요구하니 손댈 수 없어요.

이 번역표가 바인드 마운트, rootfs 소유자에 어떻게 드러나는지는 [25]에서 자세히 다뤄요. 여기서 기억할 건 하나예요. **"root인가?"라는 질문은 이제 "어느 user namespace에서 root인가?"로 바뀌었다**는 거예요.

## 4. LSM: 주인도 못 푸는 강제 규칙

DAC와 capability는 결국 **신분**으로 판단해요. root(또는 해당 capability를 가진 프로세스)라면 통과해요. 하지만 이런 요구가 있어요.

- "웹 서버 프로세스는 root로 돌더라도 `/var/www` 밖에는 쓰지 못해야 한다"
- "컨테이너 안의 root는 `/proc/sysrq-trigger`에 쓰지 못해야 한다"

신분과 무관하게 **관리자가 정한 정책을 강제**하는 방식을 **강제 접근 제어**(Mandatory Access Control, **MAC**)라고 해요. 네트워크의 MAC 주소와는 관계없는 말이에요. 프로세스가 스스로 정책을 풀 수 없다는 점이 "강제"예요.

리눅스는 MAC 구현을 하나로 정하지 않고, 커널 곳곳에 **훅**(hook)을 뚫어 두고 보안 모듈이 거기에 붙게 했어요. 이 틀이 **LSM**(Linux Security Modules)이에요.

- 커널은 파일 열기, 실행, 마운트, 소켓 생성 같은 지점에서 먼저 DAC·capability 검사를 하고, 이어서 **LSM 훅을 불러 "이것도 괜찮나?"** 물어요.
- LSM은 **거부만** 할 수 있어요. DAC가 거부한 걸 LSM이 허용해 주지는 못해요. 겹이 늘수록 제한이 더해질 뿐이에요.

| | AppArmor | SELinux |
|---|---|---|
| 정책 단위 | **경로** 기반 프로필. "이 프로그램은 `/etc/foo/**` 읽기만" | **라벨** 기반. 모든 파일·프로세스에 보안 문맥(라벨)을 붙이고 라벨끼리의 규칙으로 판단 |
| 장점 | 읽고 쓰기 쉬움. 프로필을 프로그램별로 점진 적용 | 표현력이 큼. 파일이 이동·하드링크돼도 라벨이 따라감 |
| 주로 쓰는 곳 | Debian, Ubuntu, SUSE, **Proxmox** | RHEL, Fedora 계열, Android |
| 모드 | enforce(막음) / complain(기록만) | enforcing / permissive |

Proxmox는 Debian 기반이라 AppArmor를 써요. LXC 컨테이너마다 프로필을 걸어 `/proc`, `/sys`의 민감한 곳에 쓰기나 위험한 마운트를 막아요. 프로세스에 걸린 프로필은 `/proc/<PID>/attr/current`에서 보여요. (최근 커널은 여러 LSM을 동시에 쌓을 수 있어서, 이 파일 경로는 LSM 구성에 따라 다를 수 있어요.)

## 5. seccomp: 입구에서 시스템 콜 자체를 거르기

지금까지의 겹은 전부 **시스템 콜 안쪽**에서 일어나요. 커널 코드가 이미 돌기 시작한 뒤에 "이 파일 열어도 돼?"를 물어요. 그런데 커널 코드 자체에 버그가 있다면, 검사에 닿기도 전에 뚫릴 수 있어요.

**seccomp**(secure computing)는 **시스템 콜 입구**에서 걸러요([B06] 시스템 콜과 사용자/커널 공간). 커널은 시스템 콜 번호와 인자를 보고, 미리 붙여 둔 필터의 판정에 따라 처리해요.

| 모드 | `/proc/<PID>/status`의 `Seccomp:` | 동작 |
|---|---|---|
| 꺼짐 | 0 | 제한 없음 |
| strict | 1 | `read`, `write`, `exit`, `sigreturn`만 허용. 초기 방식 |
| **filter** | 2 | 프로세스가 붙인 **BPF 필터 프로그램**이 호출마다 판정 |

필터의 판정은 "허용", "에러 코드 돌려주기", "프로세스 죽이기", "기록만 하기" 등이에요. 성질 몇 가지가 중요해요.

- 필터는 **자식에게 상속**되고, **떼어 낼 수 없어요.** 더 엄격한 필터를 추가할 수만 있어요.
- 권한 없는 프로세스가 필터를 걸려면 먼저 `no_new_privs` 플래그를 켜야 해요. 이 플래그가 켜지면 이후 setuid 실행으로도 권한이 올라가지 않아요. setuid 프로그램을 이상한 필터 아래서 실행시켜 속이는 공격을 막기 위해서예요.
- 필터는 시스템 콜 **번호와 인자 값**만 봐요. 포인터가 가리키는 내용(예: 파일 경로 문자열)은 못 봐요. 경로 단위 제어는 LSM 몫이에요.

seccomp의 힘은 **공격 표면 축소**예요. 컨테이너에 필요 없는 `kexec_load`나 모듈 관련 호출을 막아 두면, 그 시스템 콜 뒤에 버그가 있어도 컨테이너에서는 닿을 수 없어요. QEMU에도 `-sandbox` 옵션으로 자기 자신에게 seccomp 필터를 거는 기능이 있어요.

### eBPF: 커널 안에서 도는 검증된 작은 프로그램

seccomp 필터는 고전 **BPF**(cBPF)로 써요. BPF는 원래 패킷 필터(`tcpdump`)용으로 만든 작은 가상 기계 명령어 집합이에요. 이걸 크게 확장한 게 **eBPF**예요.

- 사용자 공간에서 작은 프로그램을 커널에 올리면, 커널의 **검증기**(verifier)가 "무한 루프 없음, 허용된 메모리만 접근" 등을 검사한 뒤에만 실행을 허락해요.
- 정해진 **훅 지점**(네트워크 패킷 경로, 추적 지점, cgroup, LSM 훅 등)에 붙여 실행돼요.
- 보안 쪽에서는 **cgroup v2의 장치 접근 제어**가 eBPF로 구현돼요. "이 cgroup이 이 장치(major/minor)를 열어도 되나"를 eBPF 프로그램이 판정해요. [25]의 "cgroup의 장치 제어"가 이거예요.

seccomp는 cBPF, cgroup 장치 제어는 eBPF처럼 **같은 BPF 계열이지만 다른 것**이라는 점만 구분해 두면 돼요.

## 6. 겹을 한 장으로: 시스템 콜 하나가 지나는 검사

![시스템 콜 하나가 통과하는 권한 검사의 겹](assets/B19-linux-permission-model/permission-layers.png)

컨테이너 안 프로세스가 `open("/proc/sys/kernel/foo", O_WRONLY)`를 부르면 대략 이 순서예요.

1. **seccomp**: `openat` 호출 자체가 허용 목록에 있나? (보통 허용)
2. **DAC**: kuid가 파일 소유자와 맞나, 권한 비트가 허용하나? root라면 `CAP_DAC_OVERRIDE`로 넘을 수 있나?
3. **capability와 user namespace**: 그 capability가 **이 자원을 소유한 user namespace**에서 유효한가?
4. **LSM(AppArmor)**: 프로필이 이 경로에 쓰기를 허용하나?

하나라도 거부하면 `EPERM`이나 `EACCES`가 돌아와요.

## 대가: 겹마다 막는 것과 비용이 달라요

| 겹 | 판단 기준 | 잘 막는 것 | 한계 / 비용 |
|---|---|---|---|
| UID/DAC | 신분과 권한 비트 | 사용자끼리의 파일 접근 | root에겐 거의 무력. 주인이 실수로 열어 둘 수 있음 |
| capability | 프로세스가 가진 조각 | root의 일부 능력만 필요할 때 과잉 권한 | `CAP_SYS_ADMIN`처럼 뭉친 조각. 어느 조각이 필요한지 알기 어려움 |
| user namespace | 번역된 신분 | 탈출 후에도 호스트 root가 아님 | 파일 소유자 숫자가 달라짐. 그 자체가 새 공격 표면 |
| LSM | 관리자 정책 (경로/라벨) | root라도 넘으면 안 되는 선 | 정책 작성·유지 부담. 너무 빡빡하면 앱이 깨짐 |
| seccomp | 시스템 콜 번호·인자 | 쓰지 않는 커널 코드에 아예 못 닿게 | 포인터 내용은 못 봄. 필요한 호출을 막으면 앱이 이상하게 실패 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| capability, seccomp, LSM 세 겹 | [24] 원리 4: 컨테이너는 호스트 커널에 직접 시스템 콜을 하니, 공격 표면을 좁히는 세 번째 겹이 꼭 필요해요. VM은 이 대신 VM exit와 가상 장치라는 좁은 창구를 가져요 |
| UID 0, kuid, user namespace | [25] 원리 1: privileged 컨테이너의 root는 호스트 UID 0 그대로, unprivileged는 번역표로 100000이에요. 커널은 항상 바깥 UID로 판단해요 |
| capability가 user namespace에 상대적 | [25] "capability는 자기 namespace 안에서만"의 표: `CAP_NET_ADMIN`은 허용, `CAP_SYS_TIME`·`CAP_SYS_MODULE`은 거부 |
| bounding 집합, `CapBnd` | [25] LXC가 `sys_module`, `sys_time`, `mac_admin` 등을 빼는 것, 직접 확인의 `capsh --decode` |
| MAC = Mandatory Access Control | [25] `mac_admin`·`mac_override`, AppArmor `unconfined` 경고 |
| seccomp filter 모드 | [25] `Seccomp: 2`, `kexec_load`·`open_by_handle_at` 차단 |
| eBPF | [25] cgroup v2 장치 제어. 호스트 `/dev/sda`를 컨테이너가 열 수 없는 이유 |

## 직접 확인해 보기

평범한 리눅스 머신에서 해 볼 수 있어요. `capsh`는 `libcap2-bin`, `getcap`도 같은 패키지예요.

```bash
# 1) 내 신분
id
#   → uid=1000(...) gid=1000(...) groups=... 처럼 번호와 이름, 보조 그룹이 보여요.

# 2) setuid 비트
ls -l /usr/bin/passwd
#   → 소유자 권한 자리에 x 대신 s 가 보여요 (-rwsr-xr-x).

# 3) 내 셸의 capability 집합
grep Cap /proc/$$/status
#   → 일반 사용자 셸은 CapEff가 0000000000000000 이에요.
sudo grep Cap /proc/self/status
#   → root로 실행한 grep은 CapEff에 비트가 가득 차 있어요.
capsh --decode=$(grep CapBnd /proc/$$/status | awk '{print $2}')
#   → 16진수를 cap_chown,cap_dac_override,... 같은 이름 목록으로 풀어 줘요.

# 4) file capability가 붙은 실행 파일 찾기
getcap -r /usr/bin /usr/sbin 2>/dev/null
#   → 배포판에 따라 비어 있거나, 몇몇 프로그램에 cap_net_raw 같은 게 붙어 있어요.

# 5) user namespace 맛보기: 일반 사용자로 "안쪽 root" 되기
unshare --user --map-root-user id
#   → uid=0(root) 로 나와요. 하지만
unshare --user --map-root-user cat /proc/self/uid_map
#   → "0 1000 1" 형태. 안쪽 0이 바깥 내 UID 하나에만 대응돼요.
#     (배포판 설정에 따라 일반 사용자의 user namespace 생성이 막혀 있을 수 있어요)

# 6) seccomp 상태
grep Seccomp /proc/$$/status
#   → 보통 셸은 0. systemd 서비스 중 일부는 2가 보여요:
grep -l 'Seccomp:.*2' /proc/[0-9]*/status 2>/dev/null | head

# 7) AppArmor (Debian/Ubuntu/Proxmox)
sudo aa-status
#   → 로드된 프로필 수, enforce/complain 모드별 목록, 프로필이 걸린 프로세스가 보여요.
cat /proc/$$/attr/current
#   → 셸은 보통 "unconfined"예요.
```

Proxmox 노드라면 실행 중인 LXC 컨테이너의 init 프로세스로 같은 걸 보면, 셸과 비교해 겹이 씌워진 게 보여요. `101`은 컨테이너 ID예요.

```bash
P=$(lxc-info -n 101 -p -H)
grep -E 'Cap(Eff|Bnd)|Seccomp|NoNewPrivs' /proc/$P/status
cat /proc/$P/attr/current      # → lxc- 로 시작하는 프로필 이름과 (enforce)
cat /proc/$P/uid_map           # → unprivileged면 "0 100000 65536" 형태
```

## 정리

- 커널은 이름이 아니라 **UID/GID 숫자**로 판단하고, **UID 0**이 전통적인 root예요. 파일 권한 비트는 주인이 정하는 **재량 접근 제어**(DAC)예요.
- setuid의 "전부 아니면 전무"를 고치려고 root의 힘을 **capability** 40여 조각으로 나눴어요. **bounding 집합**에서 뺀 조각은 자손도 영영 못 얻어요.
- **user namespace**는 신분을 번역해서, 안쪽 root를 바깥 일반 사용자로 만들어요. capability도 namespace에 상대적이에요.
- **LSM**(AppArmor/SELinux)은 신분과 무관한 **강제 접근 제어**이고, 거부만 더할 수 있어요. **seccomp**는 시스템 콜 입구에서 호출 자체를 걸러 공격 표면을 줄여요. cgroup v2 장치 제어는 **eBPF**로 돌아요.

## 더 읽을거리

- Linux man-pages: `credentials(7)`, `capabilities(7)`, `user_namespaces(7)`, `seccomp(2)`, `prctl(2)`(PR_SET_NO_NEW_PRIVS)
- 리눅스 커널 문서 *Documentation/admin-guide/LSM/*, *Documentation/userspace-api/seccomp_filter.rst*, *Documentation/bpf/*
- AppArmor 프로젝트 문서 (apparmor.net), SELinux 프로젝트 (selinuxproject.org)
- M. Kerrisk, *The Linux Programming Interface*, No Starch Press, 2010 (9장, 38~39장)

## 관련 글

- [24] 컨테이너는 가벼운 VM이 아니다
- [25] 컨테이너 안의 root는 진짜 root일까
- [B01] CPU 권한 수준: 링, 커널 모드, trap
- [B06] 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd
- [B17] systemd, cgroup, 스케줄러 기초
