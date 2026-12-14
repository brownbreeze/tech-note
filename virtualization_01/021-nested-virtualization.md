# 021. VM 안에서 VM을 돌리면 생기는 일

> 분류: 가상화 · 본편 09 · 원문(티스토리): https://nyam-dh.tistory.com/80

> **한 줄 요약**: x86 하드웨어 가상화는 **한 층**만 지원해요. 그래서 VM 안의 하이퍼바이저(L1)가 실행하는 VMX 명령은 전부 바깥 하이퍼바이저(L0)가 가로채서 흉내 내요. L0은 L1이 원하는 설정과 자기 설정을 **합친 VMCS**로 L2를 직접 돌리고, L2의 exit를 L1에게 "되돌려 주는" 일을 해요. 이 되돌려 주기가 exit를 **몇 배로 불리기** 때문에, VMCS shadowing과 EPT 같은 하드웨어 지원이 성능을 좌우해요.

## 이 글에서 답할 질문

- CPU에는 VMX root/non-root 두 층밖에 없는데, 세 번째 층(L2)은 어디서 돌까요?
- L2에서 일어난 VM exit는 누구에게 먼저 가고, 어떻게 L1까지 전달될까요?
- 중첩 가상화가 느린 이유는 정확히 무엇이고, VMCS shadowing은 그중 무엇을 줄일까요?
- Proxmox 안에 Proxmox를 설치해 클러스터를 연습하려면 무엇을 켜고, 무엇을 조심해야 할까요?

## 💡 비유로 먼저 잡기

**연극 속 연극**을 떠올려 보세요. 진짜 연출가(L0)가 무대를 통제하고, 극 중 인물 하나가 "연출가" 역할(L1)을 맡아 극 중 극(L2)을 연출해요.

- 극 중 연출가가 "조명 꺼!"라고 외쳐도 진짜 조명은 **진짜 연출가만** 끌 수 있어요. 그래서 진짜 연출가가 그 대사를 듣고 대신 조명을 꺼 줘요(VMX 명령 에뮬레이션).
- 극 중 극의 배우가 실수하면(L2의 exit) 먼저 **진짜 연출가**가 알아채요. 극 중 연출가가 처리하기로 한 일이면, 진짜 연출가가 극 중 연출가에게 "네 배우가 실수했어"라고 **전해 줘요**(reflect).
- 극 중 연출가가 대본을 한 줄 고칠 때마다 진짜 연출가를 불러야 한다면 공연이 끝나지 않아요. 그래서 극 중 연출가 전용 **복사본 대본**(shadow VMCS)을 줘서 직접 고치게 해요.

비유가 깨지는 곳: 연극에서는 극 중 극이 극 중 연출가의 무대 위에서 공연하지만, 실제로 L2는 **진짜 CPU에서 L0이 직접** 실행해요. L1은 L2를 돌리고 있다고 믿을 뿐이에요.

## 왜 필요한가

중첩 가상화(nested virtualization)는 "VM 안에서 하이퍼바이저를 돌리는 것"이에요. 쓰임새는 생각보다 많아요.

- **학습과 테스트**: Proxmox 3대 클러스터, Ceph, HA를 물리 서버 한 대에서 연습해요.
- **CI와 개발**: 하이퍼바이저나 커널 가상화 코드를 VM 안에서 테스트해요.
- **클라우드 위의 가상화**: 클라우드 VM 안에서 다시 VM이나 마이크로VM(예: 샌드박스용)을 돌려요.
- **OS 기능**: Windows의 WSL2, Credential Guard 같은 VBS 기능은 내부적으로 Hyper-V를 써요. 그 Windows가 VM이라면 중첩 가상화가 필요해요.

용어부터 정리할게요.

| 층 | 이름 | 예 |
|---|---|---|
| **L0** | 물리 하드웨어 위의 하이퍼바이저 | 물리 서버의 Proxmox(KVM) |
| **L1** | L0의 게스트이면서 하이퍼바이저 | Proxmox VM 안에 설치한 Proxmox |
| **L2** | L1의 게스트 | 안쪽 Proxmox가 만든 VM |

## 문제: 하드웨어는 한 층만 안다

[04] VT-x와 메모리 가상화에서 본 것처럼 VT-x에는 **VMX root**(하이퍼바이저)와 **VMX non-root**(게스트) 두 모드뿐이에요. VMCS도 "호스트 상태 하나 + 게스트 상태 하나"를 담아요. 세 번째 층은 하드웨어에 없어요.

L1은 VM이니까 non-root에서 돌아요. 그런데 L1 안의 KVM은 VMX 명령을 써요. 이 글에 나오는 것만 정리하면 이래요.

| 명령 | 하는 일 |
|---|---|
| `VMXON` / `VMXOFF` | CPU를 VMX 모드로 켜고 끄기 |
| `VMPTRLD` | "앞으로 이 VMCS를 쓰겠다"고 현재 VMCS를 지정 |
| `VMREAD` / `VMWRITE` | 현재 VMCS의 필드 하나를 읽고 쓰기 |
| `VMLAUNCH` / `VMRESUME` | 그 VMCS로 게스트를 처음 시작 / 다시 실행 |
| `INVEPT` | EPT 변환을 캐시한 TLB 항목을 버리기 (EPT 표를 바꾼 뒤) |

non-root에서 이 명령들은 **무조건 VM exit**를 일으켜요. 그러니까 L0이 할 일은 [03] 전가상화 vs 반가상화의 trap-and-emulate를 **VMX 자체에** 적용하는 거예요. "L1이 VMX를 쓰려 하면 가로채서, 진짜 VMX가 있는 것처럼 흉내 낸다."

이 방식을 설계하고 KVM에 구현한 대표 연구가 IBM의 **Turtles 프로젝트**예요(Ben-Yehuda 외, OSDI 2010). 핵심 아이디어는 **다중 층을 하드웨어의 한 층으로 "눌러 담는다(multiplexing)"** 는 거예요.

## 원리 1: VMCS 세 개 — vmcs01, vmcs12, vmcs02

![L0/L1/L2 구조와 VMCS 병합](assets/09-nested-virtualization/layers-vmcs.png)

중첩 가상화에는 VMCS가 세 개 등장해요. 이름은 "누가 → 누구를" 돌리는지로 읽어요.

| VMCS | 누가 만드나 | 누구를 돌리나 | 하드웨어가 쓰나? |
|---|---|---|---|
| **vmcs01** | L0 | L1 | 예 |
| **vmcs12** | **L1** (L1 메모리 안) | L2 (L1의 생각) | **아니요**. L1이 믿는 가짜 VMCS |
| **vmcs02** | L0 | L2 (실제로) | 예 |

### L1이 L2를 시작할 때

1. L1의 KVM이 vmcs12를 만들고 `VMWRITE`로 L2의 상태와 제어 비트를 채워요. ("L2가 `HLT`하면 나에게 exit 줘", "L2의 이 I/O 포트는 exit 줘" 등)
2. L1이 `VMLAUNCH`를 실행해요 → non-root니까 **L0으로 exit**.
3. L0은 vmcs12를 읽어서 **vmcs02를 만들어요**.
   - **게스트 상태**: vmcs12에 L1이 써 둔 L2의 레지스터들
   - **호스트 상태**: L1이 아니라 **L0 자신**(exit가 나면 하드웨어가 L0으로 돌아와야 하니까)
   - **제어 비트**: vmcs12(L1이 원하는 exit)와 vmcs01(L0이 원하는 exit)의 **합집합**. 둘 중 누구라도 가로채고 싶은 건 가로채요.
   - **주소 변환**: L1이 준 주소는 L1의 "물리" 주소라서, L0이 진짜 호스트 주소로 바꿔 넣어요. (원리 3)
4. L0이 vmcs02로 진짜 `VMLAUNCH` → **L2가 진짜 CPU에서 직접** 돌아요.

L2의 평범한 명령(덧셈, 메모리 접근)은 L1처럼 그대로 하드웨어에서 실행돼요. 그래서 CPU 연산 위주의 L2는 생각보다 빨라요.

## 원리 2: exit 되돌려 주기(reflection)와 exit 증폭

L2에서 VM exit가 나면 하드웨어는 vmcs02의 호스트 상태, 즉 **L0**으로 돌아가요. L1이 아니에요. L0은 판단해요.

- **L1이 이 exit를 원했나?** (vmcs12의 제어 비트 확인)
  - **아니요** → L0만의 사정이에요(예: L0의 호스트 인터럽트, L0이 관리하는 메모리의 EPT 위반). L0이 처리하고 바로 L2로 돌아가요. L1은 모르고 지나가요.
  - **예** → L0이 **exit를 L1에게 되돌려 줘요**(reflect).

되돌려 주기는 이렇게 해요.

1. L0이 exit 정보(이유, 주소 등)와 L2의 현재 상태를 **vmcs12에 기록**해요.
2. vmcs01로 전환해서 L1을 재개해요. 단, L1의 상태를 "방금 L2에서 exit를 받은 직후"처럼 만들어서요. L1의 KVM 입장에서는 `VMLAUNCH`/`VMRESUME` 다음 줄로 정상 복귀한 것처럼 보여요.
3. L1의 KVM이 exit를 처리해요. 이때 `VMREAD`로 exit 이유를 읽고, `VMWRITE`로 상태를 고치고, 마지막에 `VMRESUME`을 해요.
4. 그 VMX 명령 **하나하나가 L0으로 exit**예요. L0이 흉내 내고 L1으로 돌아가길 반복해요.
5. `VMRESUME`에서 L0은 바뀐 vmcs12를 다시 vmcs02에 반영하고 L2를 재개해요.

![L2의 exit 하나가 몇 번의 exit가 되는가](assets/09-nested-virtualization/exit-reflection.png)

그래서 **L2의 exit 하나가 L0 입장에서는 exit 여러 번**이 돼요. L1의 exit 처리 코드가 `VMREAD`/`VMWRITE`를 열 번 쓰면 L0 exit도 열 번 이상 늘어요. 이게 중첩 가상화가 느린 핵심 이유이고, **exit 증폭**(exit multiplication)이라고 불러요.

### VMCS shadowing: VMREAD/VMWRITE exit 없애기

Intel은 이 문제를 하드웨어로 줄이는 **VMCS shadowing**을 넣었어요. L0이 L1에게 **shadow VMCS**를 하나 만들어 연결해 두면, L1의 `VMREAD`/`VMWRITE`가 exit 없이 그 shadow VMCS를 직접 읽고 써요. 어떤 필드를 직접 허용할지는 L0이 VMCS에 연결한 **VMREAD bitmap**과 **VMWRITE bitmap**(필드마다 1비트, 켜져 있으면 exit)으로 정해요.

- 없어지는 것: exit 처리 중의 수많은 `VMREAD`/`VMWRITE` exit
- 남는 것: `VMLAUNCH`/`VMRESUME`, `INVEPT` 같은 명령의 exit, 그리고 되돌려 주기 자체의 비용

L0의 KVM은 shadow VMCS 내용을 vmcs12와 동기화하면서 써요. KVM에서는 `kvm_intel` 모듈 파라미터 `enable_shadow_vmcs`로 쓰는지 볼 수 있어요.

AMD도 같은 구조를 가져요. VMCS 대신 **VMCB**를 쓰고(vmcb01/vmcb12/vmcb02), L1의 `VMRUN`을 L0이 가로채요. AMD는 VMCB가 평범한 메모리 구조라서 VMREAD/VMWRITE 문제는 없지만, 하이퍼바이저가 자주 쓰는 다른 명령들이 exit를 일으켜요.

| AMD 명령 | 하는 일 | exit를 줄이는 기능 |
|---|---|---|
| `VMRUN` | VMCB로 게스트 실행 (Intel의 VMLAUNCH/VMRESUME) | 없음. 항상 L0이 가로챔 |
| `VMLOAD` / `VMSAVE` | VMRUN이 자동으로 바꾸지 않는 나머지 레지스터(세그먼트 일부, 몇몇 MSR)를 VMCB에서 불러오기 / 저장 | virtual VMLOAD/VMSAVE |
| `STGI` / `CLGI` | **GIF**(Global Interrupt Flag) 켜기/끄기. GIF가 꺼져 있으면 모든 인터럽트를 막아요. 하이퍼바이저가 world switch 중에 써요 | vGIF |

### I/O는 왜 특히 느린가

L2가 virtio 디스크에 요청을 보내는 경우를 따라가 볼게요. L2의 장치는 **L1의 QEMU**가 흉내 내요.

1. L2가 notify 레지스터에 쓰기 → L0으로 exit
2. L0: "L1이 원한 exit" → L1의 KVM으로 되돌려 주기 (VMX 명령 exit 여러 번)
3. L1의 KVM → **L1 안의 QEMU**(L1의 사용자 공간)로 전달
4. L1의 QEMU가 디스크 파일에 쓰기 → 그런데 그 디스크는 **L1의 virtio 디스크** → L1이 notify 쓰기 → 다시 L0으로 exit
5. L0의 QEMU(또는 vhost)가 진짜 디스크에 쓰기
6. 완료 인터럽트가 L0 → L1 → L2로 거꾸로 전달

![중첩 환경의 virtio I/O 한 번: L2 → L1 → L0 왕복](assets/09-nested-virtualization/nested-io.png)

한 번의 I/O가 두 하이퍼바이저의 I/O 경로를 **차례로** 지나요. CPU 연산은 거의 네이티브에 가깝지만 I/O가 많은 L2는 체감이 크게 느려요. 그래서 중첩 환경에서는 L1에 패스스루를 주거나, L2를 가볍게(CLI 위주, 작은 디스크) 두는 게 일반적이에요.

## 원리 3: 메모리 — EPT 위의 EPT

주소 변환도 층이 하나 늘어요.

| 주소 | 의미 | 누가 변환표를 관리하나 |
|---|---|---|
| L2 가상 주소 → **L2 물리** | L2 OS의 페이지 테이블 | L2 |
| L2 물리 → **L1 물리** | EPT12 | L1의 KVM |
| L1 물리 → **호스트 물리** | EPT01 | L0의 KVM |

하드웨어의 EPT는 **한 단계**(게스트 물리 → 호스트 물리)만 지원해요. 그래서 L0은 EPT12와 EPT01을 합친 **EPT02**(L2 물리 → 호스트 물리)를 만들어 vmcs02에 넣어요. [04] VT-x와 메모리 가상화의 **shadow page table**과 같은 방식을 EPT 층에 적용한 거예요.

![중첩 EPT: L0이 두 변환표를 합쳐 EPT02를 만든다](assets/09-nested-virtualization/nested-ept.png)

- L2가 EPT02에 아직 없는 주소에 접근하면 → L0으로 EPT violation exit
- L0이 L1의 EPT12를 직접 읽어서(L1 메모리에 있으니까) L2 물리 → L1 물리를 찾고, EPT01로 L1 물리 → 호스트 물리를 찾아서 EPT02에 채워요.
- EPT12에도 매핑이 없으면 그건 L1이 처리할 일이니 L1에게 EPT violation을 **되돌려 줘요**.
- L1이 EPT12를 바꾸면 `INVEPT`를 실행해요 → L0이 가로채서 EPT02의 해당 부분을 버려요.

이걸 **nested EPT**라고 불러요. L0의 KVM이 L1에게 EPT 기능을 보여줄 수 있는 것도 이 덕분이에요. 만약 L1이 EPT 없이 shadow paging을 써야 한다면, L2의 페이지 테이블 변경마다 exit가 L1과 L0에서 겹쳐 나서 매우 느려져요. 그래서 중첩 가상화 성능은 **L0 CPU의 EPT 지원, L0이 L1에게 EPT를 노출하는지**에 크게 달려 있어요.

## 분류 기준: 무엇이 중첩 가상화를 "가능하게" 하고, 무엇이 "빠르게" 하나

| 구분 | 기술 | 없으면? |
|---|---|---|
| **가능하게** | L0의 VMX 명령 에뮬레이션, vmcs12→vmcs02 병합, exit 되돌려 주기 (소프트웨어, KVM의 nested 기능) | 중첩 자체가 불가 |
| **가능하게** | L1에게 `vmx`/`svm` CPU 플래그 노출 | L1의 KVM이 "하드웨어 가상화 없음"으로 판단 |
| **빠르게** | nested EPT / NPT | L1이 shadow paging → 매우 느림 |
| **빠르게** | VMCS shadowing | exit 처리마다 VMREAD/VMWRITE exit 폭증 |
| **빠르게** | APICv, posted interrupt의 중첩 지원 | 인터럽트 전달마다 되돌려 주기 증가 ([06] 인터럽트와 타이머 가상화) |
| **빠르게** | L1에 virtio, 가능하면 패스스루 | I/O가 두 겹의 에뮬레이션 |

중첩 가상화도 결국 [01] 가상화란? VM의 조건과 분류 지도의 세 조건 문제예요. **동등성**(L1이 진짜 VMX가 있다고 믿게 하기)은 소프트웨어로 해결했고, **효율성**(exit를 줄이기)은 하드웨어 기능이 하나씩 메워 가고 있어요.

## 대가

- **성능**: CPU 연산 위주는 L1에 가깝지만, exit가 많은 워크로드(I/O, 잦은 인터럽트, 페이지 테이블 변경)는 크게 느려요. 정도는 CPU 세대와 워크로드에 따라 크게 달라요.
- **라이브 마이그레이션**: L1이 L2를 돌리는 중이면 L0이 옮겨야 할 상태에 vmcs12, shadow 구조 같은 **중첩 상태**가 더해져요. KVM에는 이 상태를 꺼내고 넣는 API(`KVM_GET/SET_NESTED_STATE`)가 있지만, Proxmox 위키의 *Nested Virtualization* 문서는 중첩을 켠(vmx/svm 플래그를 노출한) VM의 라이브 마이그레이션은 지원되지 않는다고 안내해요. 커널·QEMU 버전에 따라 상황이 바뀔 수 있으니, 실제로 쓰기 전에 현재 문서를 확인하세요.
- **CPU 타입 고정**: L1에 `vmx`를 노출하려면 보통 CPU 타입을 `host`로 해야 해요. 그러면 CPU가 다른 노드로의 마이그레이션 호환성도 잃어요([12] vCPU와 CPU 타입).
- **보안 면적**: L0의 KVM이 VMX 에뮬레이션이라는 복잡한 코드를 게스트에게 노출해요. 중첩 관련 코드는 과거에 여러 보안 취약점이 나온 영역이에요. 신뢰하지 않는 게스트에게는 끄는 편이 안전해요.

## Proxmox에서는

### 1. L0(물리 Proxmox)에서 중첩 기능 확인

```bash
cat /sys/module/kvm_intel/parameters/nested     # Intel
cat /sys/module/kvm_amd/parameters/nested       # AMD
#   → Y 또는 1이면 켜져 있어요. 최근 커널에서는 기본으로 켜져 있는 경우가 많아요.
```

꺼져 있다면 모듈 옵션으로 켜요. (Proxmox 위키의 방법이에요. `kvm-intel`과 `kvm_intel`처럼 하이픈과 밑줄이 섞여 보이지만, modprobe는 모듈 이름에서 둘을 같은 것으로 취급해요.)

```bash
# Intel
echo "options kvm-intel nested=Y" > /etc/modprobe.d/kvm-intel.conf
# AMD
echo "options kvm-amd nested=1" > /etc/modprobe.d/kvm-amd.conf

# 실행 중인 VM을 모두 끈 뒤 모듈을 다시 올리거나, 재부팅
modprobe -r kvm_intel && modprobe kvm_intel
```

### 2. L1 VM의 CPU 타입을 host로

```bash
qm set VMID --cpu host
```

설정 파일에는 `cpu: host`로 들어가요. 이렇게 해야 L1이 `vmx`(또는 `svm`) 플래그를 봐요. 기본 CPU 모델(`x86-64-v2-AES` 등)은 이 플래그를 넘기지 않아요.

### 3. 홈랩: Proxmox 안의 Proxmox 클러스터

물리 서버 한 대로 [28] Corosync와 quorum, [31] HA Manager, [32] Ceph 기초를 실습하는 흔한 구성이에요.

| 항목 | 권장 | 이유 |
|---|---|---|
| L1 수 | 3대 | quorum 실습에는 3노드가 기본 ([28]) |
| L1 CPU | `cpu: host`, 2~4 vCPU | vmx 노출 |
| L1 메모리 | 노드당 넉넉히 (Ceph까지 하면 더) | L1 자체 + L2 + Ceph OSD |
| L1 디스크 | virtio-scsi + 시스템 디스크, Ceph용 추가 디스크 | I/O 두 겹 비용을 줄이기 |
| L1 네트워크 | virtio, 관리용 + 클러스터/스토리지용 브리지 분리 | 실제 구성과 비슷하게 연습 |
| L2 | 작은 리눅스 VM이나 컨테이너(LXC) | 위키도 GUI나 Windows 같은 무거운 L2는 권하지 않아요 |

> 💡 **LXC는 중첩 비용이 거의 없어요.** 컨테이너는 하드웨어 가상화를 쓰지 않으니까요([24] 컨테이너의 원리). 안쪽 Proxmox에서 HA나 마이그레이션 동작만 보고 싶다면 L2를 LXC로 두면 훨씬 가벼워요.

네트워크에서 하나 조심할 점이 있어요. L2 VM이 L1의 브리지를 통해 나가면, L0의 브리지에는 **L1 VM의 포트에서 여러 개의 MAC 주소**가 나타나요. L0의 Linux bridge는 이걸 그대로 학습하니 보통 문제없지만, L0 쪽에서 VM NIC에 MAC 필터링 같은 방화벽 기능을 켜 두었다면 L2의 트래픽이 막힐 수 있어요([22] Proxmox 방화벽).

## 직접 확인해 보기

```bash
# [L0] 중첩과 관련 하드웨어 기능이 켜져 있는가
cat /sys/module/kvm_intel/parameters/nested
cat /sys/module/kvm_intel/parameters/enable_shadow_vmcs   # VMCS shadowing
cat /sys/module/kvm_intel/parameters/ept                  # EPT
#   → 셋 다 Y면 이 글의 "빠르게" 기능이 갖춰진 거예요.

# [L1] 하드웨어 가상화 플래그가 보이는가
grep -E -c '(vmx|svm)' /proc/cpuinfo      # 0이면 CPU 타입이 host가 아니거나 L0에서 nested가 꺼져 있어요
ls -l /dev/kvm                            # 있으면 L1의 KVM이 동작할 수 있어요
lscpu | grep -i -E 'hypervisor|virtualization'
#   → L1은 "Hypervisor vendor: KVM"이면서 동시에 "Virtualization: VT-x"도 보여요.
#     자신이 VM이면서 하이퍼바이저인 상태예요.

# [L2] 이 VM은 몇 층 안에 있나? (L2 안에서는 그냥 KVM 게스트로 보여요)
systemd-detect-virt
```

```bash
# [L0] L2를 돌리는 동안 exit 분포 보기
perf kvm stat live
#   → L1이 L2를 돌릴 때 VMREAD, VMWRITE, VMRESUME 같은 이름의 exit가 보이면
#     원리 2의 "VMX 명령 에뮬레이션"이 일어나는 거예요.
#     enable_shadow_vmcs가 Y인 호스트에서는 VMREAD/VMWRITE가 거의 보이지 않아야 해요.
```

**실험 추천**: L1 안에서 같은 벤치마크를 L1 자신과 L2에서 각각 돌려 보세요. 예를 들어 `openssl speed`(CPU 위주)와 `fio`(I/O 위주)를 비교하면, CPU 위주는 차이가 작고 I/O 위주는 차이가 크게 나는 걸 볼 수 있어요. 원리 2의 "I/O는 두 겹"이 숫자로 드러나요.

## 정리

- x86 하드웨어 가상화는 한 층뿐이라, L0이 L1의 **VMX 명령을 가로채 흉내 내요**. L2는 L0이 만든 **vmcs02**(vmcs01 + vmcs12 병합)로 진짜 CPU에서 돌아요.
- L2의 exit는 항상 **L0으로 먼저** 가고, L1이 원한 것만 **되돌려 줘요**. 이 과정에서 exit가 여러 배로 늘어요(exit 증폭).
- **VMCS shadowing**은 VMREAD/VMWRITE exit를, **nested EPT**는 메모리 변환의 소프트웨어 개입을 줄여요.
- Proxmox에서는 L0에서 `nested`를 켜고 L1을 `cpu: host`로 두면 돼요. 대신 그 VM은 **라이브 마이그레이션이 지원되지 않고**, I/O가 많은 L2는 느려요.

## 더 읽을거리

- M. Ben-Yehuda 외, *The Turtles Project: Design and Implementation of Nested Virtualization*, USENIX OSDI 2010
- Linux 커널 문서: `Documentation/virt/kvm/x86/running-nested-guests.rst`, `Documentation/virt/kvm/x86/nested-vmx.rst`
- Proxmox VE 위키: *Nested Virtualization*
- Intel® 64 and IA-32 Architectures Software Developer's Manual, Vol. 3C: VMCS shadowing 관련 절

## 관련 글

- 선수 지식: [B01] CPU 권한 수준: 링, 커널 모드, trap / [B03] 가상 메모리: 페이지 테이블과 TLB
- [03] 전가상화 vs 반가상화, 왜 또 나눌까?
- [04] VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [24] 컨테이너는 가벼운 VM이 아니다
- [28] 과반수가 아니면 아무것도 못 한다: Corosync와 quorum
- [32] Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지
