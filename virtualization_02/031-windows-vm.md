# 031. Windows VM 제대로 만들기: UEFI, vTPM, virtio

> 분류: 가상화 · 본편 13 · 원문(티스토리): https://nyam-dh.tistory.com/84

> **한 줄 요약**: Windows VM이 리눅스 VM보다 까다로운 이유는 세 가지예요. **부팅 신뢰 사슬**(UEFI·Secure Boot·TPM)을 요구하고, **virtio 드라이버가 내장되어 있지 않고**, **자기가 Hyper-V 위에 있을 때만 쓰는 최적화 경로**가 있어요. Proxmox는 각각을 OVMF + EFI 디스크, swtpm 기반 vTPM, virtio-win 드라이버 ISO, 그리고 `ostype`에 따른 **Hyper-V enlightenment 자동 추가**로 풀어요.

## 이 글에서 답할 질문

- Windows 11은 왜 UEFI, Secure Boot, TPM 2.0을 요구하고, VM에서는 이걸 어떻게 흉내 내나요?
- 설치 화면에서 디스크가 안 보이는 이유는 정확히 무엇인가요?
- KVM은 Hyper-V가 아닌데, 왜 Windows VM에 Hyper-V 기능을 켜나요?
- `ostype: win11` 한 줄은 실제로 무엇을 바꾸나요?

## 💡 비유로 먼저 잡기

Windows는 **까다로운 외국인 손님**이에요.

- **입국 심사가 엄격해요(Secure Boot + TPM).** 여권(서명)이 없으면 들어오지 못하고, 입국 기록(측정값)이 금고(TPM)에 남아요. 기록이 달라지면 금고가 안 열려요(BitLocker 복구 키 요구).
- **자기 나라 말(드라이버)만 알아요.** 호텔(QEMU)이 virtio라는 효율적인 언어로 안내해도 못 알아들어요. 통역사(virtio-win 드라이버)를 붙여 줘야 해요.
- **자기 나라 호텔 체인(Hyper-V)의 VIP 서비스를 알아요.** 호텔이 "저희는 Hyper-V 체인 가맹점입니다"라고 간판을 걸면, 손님은 VIP 전용 빠른 통로(enlightenment)를 써요. KVM은 진짜 Hyper-V가 아니지만, 그 통로 몇 개를 똑같이 만들어 둔 거예요.

비유가 깨지는 지점은 TPM이에요. 진짜 금고는 물리적으로 따로 있지만, vTPM의 금고는 **호스트 디스크의 파일 하나**예요. 이 차이가 보안 의미를 바꿔요. 아래에서 다시 봐요.

## 1. 부팅 신뢰 사슬: OVMF, Secure Boot, vTPM

### 문제: "부팅한 코드가 진짜인가"를 어떻게 아나

OS 커널이 뜨기 전에 실행되는 코드(펌웨어, 부트로더)는 OS가 감시할 수 없어요. 여기에 악성 코드(부트킷)가 끼어들면 OS가 아무리 튼튼해도 소용없어요. 이 문제에 대한 답이 두 가지예요.

| 장치 | 방식 | 답하는 질문 |
|---|---|---|
| **Secure Boot** | **검증(verify)**: 다음 단계 코드의 서명을 확인하고, 신뢰 목록에 없으면 **실행을 거부** | "이 코드를 실행해도 되나?" |
| **TPM (측정 부팅)** | **측정(measure)**: 다음 단계 코드의 해시를 TPM의 PCR 레지스터에 **누적 기록**. 실행은 막지 않음 | "지금까지 실제로 무엇이 실행됐나?" |

둘은 경쟁 관계가 아니라 **짝**이에요. Secure Boot는 문을 지키고, TPM은 출입 기록을 남겨요.

TPM이 기록을 남기는 방식은 **extend**라는 연산 하나예요. PCR(Platform Configuration Register)은 직접 값을 쓸 수 없고, 이렇게만 바꿀 수 있어요.

```
PCR_new = Hash(PCR_old || 이번에_측정한_코드의_해시)
```

PCR은 부팅할 때 0으로 시작하고, 펌웨어 → 부트로더 → 커널 순서로 extend가 이어져요. 해시를 이어 붙여 다시 해시하니, **같은 코드가 같은 순서로 실행됐을 때만** 같은 최종값이 나와요. 중간에 한 바이트만 달라도, 순서만 바뀌어도 값이 완전히 달라지고, 원하는 값으로 되돌릴 방법도 없어요.

**봉인(seal)** 은 이 값을 자물쇠로 쓰는 기능이에요. BitLocker는 디스크 암호화 키를 TPM에 맡기면서 **"PCR 값이 지금과 같을 때만 풀어 줘"** 라는 조건을 붙여요. 다음 부팅 때 TPM은 현재 PCR 값이 조건과 맞는지 보고, 맞을 때만 키를 돌려줘요(unseal). 부팅 경로가 바뀌면 PCR 값이 달라져서 키가 안 풀리고, 복구 키를 물어봐요.

Windows 11이 TPM 2.0과 Secure Boot 가능한 UEFI를 요구하는 이유가 이 사슬을 전제로 보안 기능을 설계했기 때문이에요.

### VM에서는: 펌웨어도 TPM도 소프트웨어

![Windows VM의 부팅 신뢰 사슬](assets/13-windows-vm/boot-trust-chain.png)

**OVMF**(Open Virtual Machine Firmware)는 TianoCore EDK II 프로젝트의 UEFI 구현을 QEMU 가상 머신용으로 빌드한 펌웨어예요. Proxmox에서 `bios: ovmf`로 고르면 SeaBIOS 대신 OVMF가 게스트 메모리에 올라가요. ([11] Proxmox 설치와 첫 VM의 부팅 과정에서 2단계가 바뀌는 거예요.)

UEFI는 SeaBIOS와 달리 **상태를 저장**해요. 부팅 항목 목록과 Secure Boot 키가 NVRAM 변수에 들어가요. Secure Boot 키는 네 가지예요.

| 이름 | 무엇인가 | 역할 |
|---|---|---|
| **PK** (Platform Key) | 플랫폼 주인의 키 하나 | KEK를 바꿀 권한. 사슬의 꼭대기 |
| **KEK** (Key Exchange Key) | db/dbx를 고칠 수 있는 키 목록 | db·dbx 갱신에 서명 |
| **db** (허용 목록) | 믿는 인증서·해시 | 여기 있는 인증서로 서명된 코드만 실행 |
| **dbx** (금지 목록) | 폐기된 인증서·해시 | db에 있어도 여기 있으면 거부 (취약한 옛 부트로더 차단) |

실제 PC에서는 이 변수들이 메인보드의 플래시 칩에 있지만, VM에서는 저장할 곳이 따로 있어야 해요. 그게 **EFI 디스크**예요.

![OVMF와 vTPM의 연결](assets/13-windows-vm/firmware-wiring.png)

QEMU는 게스트에 **플래시 칩 두 개(pflash)** 를 보여 줘요. 하나는 펌웨어 코드가 든 **읽기 전용** 칩이고, 호스트의 공용 OVMF 파일을 그대로 붙여요. 다른 하나는 **쓰기 가능한** 변수 칩이고, VM마다 있는 EFI 디스크 볼륨을 붙여요. 그래서 펌웨어 패키지를 업데이트하면 모든 VM이 다음 시동부터 새 코드를 쓰고, Secure Boot 키와 부팅 항목은 VM마다 그대로 남아요.

```
bios: ovmf
efidisk0: local-lvm:vm-100-disk-1,efitype=4m,pre-enrolled-keys=1,size=4M
```

| 하위 옵션 | 의미 |
|---|---|
| `efitype=4m` | 4MB 크기 변수 저장소. Secure Boot를 지원하고 공간이 넉넉해서 새 VM에 권장되는 형식이에요. 옛 `2m` 형식은 Secure Boot를 쓰려면 EFI 디스크를 지우고 다시 만들어야 해요 |
| `pre-enrolled-keys=1` | 배포판과 Microsoft의 표준 Secure Boot 키를 미리 넣고 Secure Boot를 켠 상태로 시작해요. 끄고 싶으면 OVMF 설정 메뉴에서 끌 수 있어요 |

### Secure Boot 키와 2026년 인증서 만료

Secure Boot의 신뢰 목록(db)에는 보통 Microsoft 인증서 두 종류가 들어 있어요. 하나는 **Windows 부트 관리자**를 서명하는 인증서이고, 다른 하나는 리눅스 shim 같은 **서드파티 부트로더와 옵션 ROM**을 서명하는 인증서예요. 그 위에 db를 갱신할 권한을 가진 KEK가 있어요.

> 📌 **옵션 ROM**: 네트워크 카드나 GPU 같은 확장 카드에 들어 있는 작은 펌웨어 코드예요. 펌웨어가 부팅 중에 실행해서 그 장치를 초기화해요(예: PXE 네트워크 부팅). 펌웨어 단계에서 돌기 때문에 Secure Boot 검증 대상이에요.

여기서 시기적인 문제가 하나 있어요. Proxmox 공식 문서에 따르면 Microsoft의 **2011년 인증서들이 2026년 6월부터 만료**되고, 새 부트 구성 요소는 2023년 인증서로 서명돼요. UEFI 펌웨어는 부팅할 때 인증서 유효기간을 보지 않아서 기존에 서명된 부트로더가 갑자기 안 뜨지는 않아요. 하지만 **새 인증서가 db에 없으면 2023년 인증서로만 서명된 새 부트로더나 업데이트를 신뢰하지 못해요.**

Proxmox는 EFI 디스크에 어떤 인증서가 들어 있는지 `ms-cert=` 표시로 기록해요. 공식 문서 기준으로 `ms-cert=2023k`는 새 인증서가 모두 들어간 상태이고(`2023`, `2023w`는 일부만 들어갔을 수 있다는 표시예요), 최신 `pve-edk2-firmware`로 만든 EFI 디스크는 처음부터 이렇게 만들어져요. 옛 EFI 디스크는 웹 UI의 디스크 동작 메뉴나 `qm enroll-efi-keys <VMID>`(VM이 꺼진 상태에서)로 새 인증서를 넣을 수 있어요. BitLocker를 쓰는 VM이라면 Secure Boot 키가 바뀌면서 측정값이 달라지니, 먼저 BitLocker 보호기를 일시 중단해야 복구 키 요구를 피할 수 있어요.

### vTPM: swtpm과 tpmstate0

```
tpmstate0: local-lvm:vm-100-disk-2,size=4M,version=v2.0
```

Proxmox의 가상 TPM은 **swtpm**이라는 소프트웨어 TPM 에뮬레이터 프로세스예요. VM이 시작될 때 swtpm이 함께 뜨고, QEMU는 TPM 장치를 게스트에 보여 주면서 명령을 swtpm에 전달해요. (TIS와 CRB는 게스트가 TPM과 명령을 주고받는 **레지스터 규격** 두 가지예요. TIS는 옛 방식, CRB는 TPM 2.0용으로 더 단순한 방식이에요. 어느 쪽이든 명령 내용은 같아요.) TPM의 영속 상태(키 계층, NV 인덱스 등)는 `tpmstate0` 볼륨에 저장돼요.

- `version`은 `v1.2`와 `v2.0` 중 고르고, 공식 문서는 특별한 이유가 없으면 `v2.0`을 권해요. Windows 11은 2.0이 필요해요.
- `efidisk0`처럼 `tpmstate0`도 한 번 만들면 **바꿀 수는 없고 지웠다가 다시 만들 수만** 있어요. 다시 만들면 TPM 안의 키는 사라져요. BitLocker가 켜져 있었다면 복구 키가 필요해져요.

### 대가: vTPM은 무엇을 보장하고 무엇을 못 하나

물리 TPM은 키를 **칩 밖으로 내보내지 않는 것**이 핵심이에요. 그런데 vTPM의 상태는 호스트의 일반 볼륨에 있어요. 공식 문서도 에뮬레이션 TPM은 **실질적인 보안 이득이 없다**고 분명히 적어요. 호스트 root 권한이 있거나 스토리지를 읽을 수 있는 사람은 tpmstate 볼륨을 가져갈 수 있으니까요.

| vTPM이 해 주는 것 | vTPM이 못 하는 것 |
|---|---|
| Windows 11 설치 요구 조건 충족 | 호스트 관리자나 스토리지 접근자로부터 키 보호 |
| 게스트 안에서 측정 부팅, BitLocker, Windows Hello 같은 기능이 동작 | 물리 TPM 수준의 하드웨어 격리 |
| 게스트 내부 공격자(부트킷)에 대한 측정 부팅 방어 | 백업에서 tpmstate가 빠지면 BitLocker 키 복구 불가 |

그래서 vTPM을 쓰는 VM은 **EFI 디스크와 TPM 상태 볼륨까지 함께 백업**하고, **BitLocker 복구 키를 VM 밖에 따로 보관**하는 게 중요해요. vzdump는 VM 디스크와 함께 이 볼륨들도 백업 대상에 넣어요. (26편)

## 2. 드라이버: Windows는 virtio를 모른다

### 문제: 설치 화면에서 디스크가 안 보인다

[05] KVM과 QEMU, I/O 가상화에서 봤듯이, virtio는 가상화를 위해 설계한 **반가상화 장치**예요. 실제 하드웨어를 흉내 내지 않으니 게스트에 **전용 드라이버**가 있어야 해요.

리눅스 커널에는 virtio 드라이버가 기본으로 들어 있어요. 그래서 [11] Proxmox 설치와 첫 VM에서 리눅스는 그냥 됐어요. **Windows 설치 미디어에는 virtio 드라이버가 없어요.** Windows가 기본으로 아는 건 IDE, AHCI(SATA), Intel e1000 같은 실제 하드웨어예요.

![Windows는 virtio를 모른다](assets/13-windows-vm/driver-gap.png)

그래서 디스크를 `scsi0`(virtio-scsi)로 만들면, Windows 설치 프로그램이 "드라이브를 찾을 수 없습니다"라고 해요. 디스크가 없는 게 아니라 **컨트롤러를 다룰 드라이버가 없는** 거예요.

### 답: virtio-win 드라이버 ISO

Fedora 프로젝트가 배포하는 **virtio-win ISO**에 Windows용 virtio 드라이버가 모여 있어요. 주요 드라이버는 이래요.

| 드라이버 | 대상 장치 | Proxmox 설정 |
|---|---|---|
| `vioscsi` | virtio-scsi 컨트롤러 | `scsihw: virtio-scsi-single` (또는 `virtio-scsi-pci`) + `scsi0` |
| `viostor` | virtio-blk | `virtio0` |
| `NetKVM` | virtio-net | `net0: virtio=...` |
| `Balloon` | virtio-balloon | `balloon` (14편) |
| `vioserial` | virtio-serial | 게스트 에이전트 채널 (`agent: 1`, 14편) |
| `viorng` | virtio-rng | `rng0` |
| 게스트 에이전트 (qemu-ga) | - | 같은 ISO에 설치 프로그램 포함 (14편) |

설치 흐름은 이래요.

1. VM에 CD 드라이브를 하나 더 붙여 virtio-win ISO를 연결해요. (Windows ISO와 virtio-win ISO, 두 개)
2. Windows 설치 프로그램의 디스크 선택 화면에서 **"드라이버 로드"** 를 누르고, virtio-win CD의 `vioscsi` 폴더에서 해당 Windows 버전과 `amd64` 폴더를 골라요.
3. 디스크가 보이면 설치를 계속해요.
4. 설치가 끝나면 virtio-win CD의 통합 설치 프로그램(게스트 도구)으로 NetKVM, Balloon, 게스트 에이전트 등을 한 번에 설치해요.

> 💡 Windows 64비트는 **서명된 커널 드라이버만** 로드해요. Secure Boot가 켜져 있으면 더 엄격해요. 아무 데서나 받은 드라이버가 아니라 서명된 공식 배포본(virtio-win ISO)을 써야 하는 이유예요.

### 함정: 설치 후 컨트롤러를 바꾸면 부팅이 안 된다

"일단 SATA로 설치하고 나중에 virtio-scsi로 바꾸면 되지 않나?" 바꾸는 순간 Windows는 **INACCESSIBLE_BOOT_DEVICE** 블루스크린으로 멈춰요.

원리는 이래요. Windows는 부팅 초기에 **부팅 시작(boot-start)으로 표시된 드라이버만** 메모리에 올려요. 디스크 컨트롤러 드라이버가 이 목록에 없으면, 커널이 시스템 디스크를 읽을 방법이 없어요. 드라이버 파일이 디스크에 있어도 그 디스크를 읽을 드라이버가 없으니 닭과 달걀 문제예요.

그래서 컨트롤러를 바꿔야 한다면 순서가 중요해요.

1. 기존 컨트롤러로 부팅한 상태에서, **작은 임시 디스크를 virtio-scsi로 추가**해요.
2. Windows가 새 장치를 발견하면 virtio-win에서 `vioscsi` 드라이버를 설치해요. 이제 드라이버가 "이 시스템에서 쓰는 드라이버"로 등록돼요.
3. 종료하고, 부팅 디스크를 virtio-scsi로 옮기고, 임시 디스크를 지워요.

처음부터 설치 단계에서 `vioscsi`를 로드하는 게 가장 깔끔해요.

### 왜 이 고생을 하나: virtio를 쓰는 이유

| | 에뮬레이션 (SATA/AHCI, e1000) | virtio (vioscsi, NetKVM) |
|---|---|---|
| 드라이버 | Windows 내장 | 별도 설치 필요 |
| 동작 | 실제 하드웨어 레지스터를 흉내. 레지스터 접근마다 VM exit | 공유 메모리 링(virtqueue)으로 요청을 모아 전달 (07편) |
| 성능 | 낮음, CPU 사용 많음 | 높음 |
| 기능 | 제한적 | discard/TRIM, 멀티큐, iothread 등 (18편) |

설치 편의 대신 성능과 기능을 고르는 trade-off예요. 운영할 Windows VM이라면 virtio가 맞아요.

## 3. Hyper-V enlightenment: KVM이 Hyper-V인 척하는 이유

### 문제: Windows는 "진짜 하드웨어"를 가정하면 느리다

전가상화에서 게스트는 자기가 진짜 하드웨어 위에 있다고 가정해요. 그 가정 때문에 생기는 비효율이 있어요.

- **타이머와 시간 읽기**: Windows가 시간을 읽거나 타이머를 걸 때마다 가상 하드웨어(APIC 타이머, HPET 등)에 접근하면 VM exit가 나요.
- **APIC 접근**: 인터럽트 처리 끝(EOI)을 알릴 때마다 APIC 레지스터를 써야 하고, 이것도 exit예요. (06편)
- **스핀락**: 락을 잡은 vCPU가 호스트에서 밀려나 있으면 다른 vCPU는 하염없이 돌아요. ([12] vCPU와 CPU 타입의 락 보유자 선점)
- **감시 타이머(watchdog)**: Windows는 "CPU가 일정 시간 응답하지 않으면 문제"라고 판단해요. 그런데 VM에서는 vCPU가 호스트 스케줄러 때문에 잠깐 멈추는 게 정상이에요. 이걸 하드웨어 고장으로 오해하면 블루스크린이 날 수 있어요.

Microsoft는 자기 하이퍼바이저인 Hyper-V 위에서 이런 비효율을 없애려고, **Windows가 Hyper-V를 감지하면 쓰는 반가상화 인터페이스**를 만들었어요. 이 인터페이스를 Microsoft는 **enlightenment**라고 부르고, 명세(Hyper-V TLFS, Top Level Functional Specification)로 공개했어요.

### 원리: CPUID 서명 하나로 Windows의 코드 경로가 바뀐다

[12] vCPU와 CPU 타입에서 본 CPUID 표의 `0x40000000`번대 리프가 여기서 쓰여요.

1. Windows는 부팅할 때 CPUID로 하이퍼바이저 비트를 보고, `0x40000000` 리프에서 **하이퍼바이저 서명**을 읽어요.
2. QEMU는 Hyper-V enlightenment가 하나라도 켜지면 이 리프에 **"Microsoft Hv"** 서명과 Hyper-V 기능 목록을 넣어요. KVM 자신의 서명은 `0x40000100`번대로 옮겨요.
3. Windows는 "Hyper-V 위에 있구나" 하고 **기능 목록에 있는 enlightenment만** 골라 써요. 합성 MSR(Synthetic MSR)을 쓰거나 하이퍼콜을 불러요.

> 📌 **합성 MSR**: 실제 CPU에는 없고 Hyper-V 명세가 정의한 MSR 번호예요. 게스트가 여기에 읽고 쓰면 VM exit가 나고, 하이퍼바이저가 명세대로 처리해요.
>
> 📌 **하이퍼콜(hypercall)**: 게스트가 하이퍼바이저에 일부러 거는 "함수 호출"이에요. 시스템 콜이 앱→커널이라면, 하이퍼콜은 게스트 커널→하이퍼바이저예요. exit 한 번에 여러 일을 한꺼번에 부탁할 수 있어요.

4. KVM은 그 MSR과 하이퍼콜을 **Hyper-V 명세대로 구현**해 두었어요. Windows 입장에서는 Hyper-V와 구별할 필요가 없어요.

이건 [03] 전가상화 vs 반가상화에서 말한 반가상화예요. 다만 게스트 OS를 고치는 대신, **게스트 OS에 이미 들어 있는 반가상화 경로**를 하이퍼바이저가 맞춰 주는 방식이에요.

![Hyper-V enlightenment의 동작](assets/13-windows-vm/hyperv-enlightenments.png)

### 각 enlightenment가 줄이는 것

QEMU 문서 기준으로 Proxmox가 자동으로 켜는 것들의 역할을 정리하면 이래요.

| 플래그 | 무엇을 하나 | 줄이는 비용 / 막는 문제 |
|---|---|---|
| `hv_relaxed` | "하이퍼바이저 위에 있으니 감시 타이머 시간 초과를 끄라"고 알림 | vCPU가 잠깐 밀려났을 때의 오탐 블루스크린 |
| `hv_vapic` | VP Assist 페이지(vCPU마다 게스트와 하이퍼바이저가 함께 보는 메모리 한 페이지)로 APIC를 효율적으로 사용 (exit 없는 EOI 등) | 인터럽트마다의 APIC 접근 exit |
| `hv_spinlocks=0x1fff` | 스핀을 이 횟수만큼 시도한 뒤 하이퍼바이저에 알림 | 밀려난 락 보유자를 기다리며 헛도는 시간 |
| `hv_time` | 참조 TSC 페이지(TSC 값을 시간으로 바꾸는 배율·오프셋을 하이퍼바이저가 적어 두는 공유 페이지) 제공. TSC와 이 페이지만 읽어 시간 계산 | 시간 읽기마다의 exit |
| `hv_vpindex` | 각 vCPU의 번호를 MSR로 제공 | 다른 enlightenment(synic, stimer, ipi)의 전제 조건 |
| `hv_runtime` | vCPU가 실제로 돈 시간을 MSR로 제공 | 게스트가 "도둑맞은 시간"을 알 수 있게 함 |
| `hv_synic`, `hv_stimer` | 합성 인터럽트 컨트롤러와 vCPU당 합성 타이머 | 타이머 관련 exit, 유휴 상태 CPU 사용량 |
| `hv_ipi` | 하이퍼콜 한 번으로 여러 vCPU에 IPI 전송 | vCPU마다 APIC에 쓰는 exit |
| `hv_reset` | MSR로 게스트 리셋 | (보조 기능) |
| `hv_evmcs` | Enlightened VMCS. Windows 안에서 Hyper-V(중첩 가상화)를 돌릴 때 사용 | 중첩 가상화의 L2 exit 비용 (09편) |

의존 관계도 있어요. `hv_synic`과 `hv_ipi`는 `hv_vpindex`가 필요하고, `hv_stimer`는 `hv_vpindex`, `hv_synic`, `hv_time`이 모두 필요해요. (`hv_ipi`의 하이퍼콜은 "몇 번 vCPU들에 보내라"고 번호로 대상을 지정하니, 번호 체계인 `hv_vpindex`가 먼저 있어야 해요.) 하나하나 켜기보다 Proxmox가 알아서 묶어 켜 주는 게 편한 이유예요.

### `ostype`이 하는 일

Proxmox는 이 플래그를 사용자가 직접 고르게 하지 않아요. qemu-server 코드를 보면, `ostype`에서 Windows 버전을 읽고 그 버전과 **머신 타입 버전**에 따라 enlightenment 목록을 정해요.

> 📌 **머신 타입 버전**: `pc-q35-9.0`처럼 칩셋 종류(q35) 뒤에 QEMU 버전을 붙인 이름이에요. "QEMU 9.0 시절의 가상 하드웨어 구성 그대로"라는 약속이라, QEMU가 업그레이드돼도 같은 이름을 쓰면 게스트가 보는 장치 구성이 바뀌지 않아요.

- Vista 미만(`wxp`, `w2k` 등)이면 **아무 플래그도 붙지 않아요.** 또 `bios: ovmf`인데 Windows 8 미만이면 역시 전부 빠져요.
- Vista 이상 Windows 계열 `ostype`(`win11`, `win10`, `win8`, `win7`, `wvista` 등)이면 `hv_spinlocks`, `hv_vapic`, `hv_time`, `hv_reset`, `hv_vpindex`, `hv_runtime`이 붙어요.
- Windows 7 이상이면 `hv_relaxed`, `hv_synic`, `hv_stimer`, `hv_ipi`가 추가돼요.
- Windows 11이고 호스트가 Intel이면 `hv_evmcs`도 붙어요.
- GPU 패스스루를 하면 NVIDIA 드라이버 문제를 피하려고 `hv_vendor_id`를 설정해요. (33편)

그래서 **Windows VM의 `ostype`을 `l26`(리눅스)이나 `other`로 두면 이 최적화가 전부 빠져요.** Windows가 느리거나 유휴 상태에서도 CPU를 많이 쓴다면 가장 먼저 확인할 곳이에요. 실제로 붙은 플래그는 `qm showcmd`의 `-cpu` 줄에서 볼 수 있어요.

`ostype`은 이것 말고도 Windows용 기본값 몇 가지를 정해요. 예를 들어 Windows는 하드웨어 변화에 민감해서, **Windows VM의 머신 타입 버전은 만든 시점의 버전으로 고정**돼요. (리눅스 VM은 기본적으로 최신 버전을 써요.) Proxmox 업그레이드 후에도 Windows가 보는 칩셋이 그대로 유지되도록 하는 장치예요.

### 대가

| 얻는 것 | 잃는 것 |
|---|---|
| 타이머·APIC·IPI 관련 VM exit 감소, 유휴 CPU 사용량 감소 | Hyper-V 서명 때문에 일부 소프트웨어가 "Hyper-V 위"라고 인식 |
| 감시 타이머 오탐 방지 | 플래그 조합이 QEMU·머신 버전에 묶여 있어 수동 조정이 까다로움 |
| Windows가 이미 가진 경로를 써서 게스트 수정이 필요 없음 | 리눅스 게스트에는 해당 없음 (리눅스는 KVM 자체의 반가상화 인터페이스를 씀) |

## 종합: Windows 11 VM 설정 한 장

위 내용을 모으면, Windows 11 VM의 설정은 대략 이런 모양이에요. (값과 볼륨 이름은 예시예요.)

```
agent: 1
bios: ovmf
boot: order=scsi0;ide2
cores: 4
cpu: x86-64-v2-AES
efidisk0: local-lvm:vm-100-disk-0,efitype=4m,pre-enrolled-keys=1,size=4M
ide0: local:iso/virtio-win.iso,media=cdrom
ide2: local:iso/Win11.iso,media=cdrom
machine: pc-q35-...
memory: 8192
net0: virtio=BC:24:11:xx:xx:xx,bridge=vmbr0
ostype: win11
scsi0: local-lvm:vm-100-disk-1,discard=on,iothread=1,size=64G
scsihw: virtio-scsi-single
sockets: 1
tpmstate0: local-lvm:vm-100-disk-2,size=4M,version=v2.0
```

| 줄 | 이 글의 어느 부분 |
|---|---|
| `bios: ovmf`, `efidisk0` | 1. UEFI와 Secure Boot 키 저장소 |
| `tpmstate0` | 1. vTPM 상태 |
| `machine: pc-q35-...` | Windows는 만든 시점의 머신 버전으로 고정 |
| `ide0: virtio-win.iso` | 2. 설치 중 드라이버 로드 |
| `scsihw`, `scsi0`, `net0: virtio` | 2. virtio 장치 (vioscsi, NetKVM 필요) |
| `ostype: win11` | 3. Hyper-V enlightenment 자동 추가 |
| `cpu: x86-64-v2-AES` | Windows 11 24H2의 SSE4.2·POPCNT 요구 충족 ([12] vCPU와 CPU 타입) |
| `agent: 1` | 게스트 에이전트 채널 (14편) |
| `sockets: 1`, `cores: 4` | Windows 클라이언트 에디션의 소켓 수 제한 회피 ([12] vCPU와 CPU 타입) |

## Proxmox에서는

웹 UI의 Create VM 마법사에서 OS 종류를 Windows 11로 고르면, 이 글의 설정 상당수가 자동으로 맞춰져요. System 탭에서 OVMF, EFI 디스크, TPM을 추가하는 칸이 나오고, 최근 버전에서는 OS 탭에서 virtio 드라이버 ISO를 두 번째 CD로 붙이는 옵션도 있어요. 마법사가 무엇을 해 주는지 알고 쓰면, 문제가 생겼을 때 어느 줄을 봐야 할지 알 수 있어요.

CLI로 하나씩 붙인다면 이런 형태예요.

```bash
qm set 100 --bios ovmf --machine q35
qm set 100 --efidisk0 local-lvm:1,efitype=4m,pre-enrolled-keys=1
qm set 100 --tpmstate0 local-lvm:1,version=v2.0
qm set 100 --ostype win11
qm set 100 --ide0 local:iso/virtio-win.iso,media=cdrom
```

`local-lvm:1`처럼 `스토리지:크기`를 주면 새 볼륨을 만들어요. EFI 디스크와 TPM 상태는 크기가 정해져 있어서 숫자는 형식상 값이에요.

## 직접 확인해 보기

```bash
### 호스트에서 ###

# 1) ostype이 -cpu 옵션을 어떻게 바꾸나
qm showcmd 100 --pretty | grep -- '-cpu'
#   → win11 VM이면 hv_relaxed, hv_vapic, hv_spinlocks=0x1fff, hv_time, hv_synic,
#     hv_stimer, hv_ipi 같은 항목이 쉼표로 이어져 보여요.
#   → 테스트용 VM에서 ostype을 l26으로 바꾸고 다시 실행하면 hv_ 항목이 사라지는 걸 볼 수 있어요.

# 2) OVMF 펌웨어와 EFI 디스크가 어떻게 연결되나
qm showcmd 100 --pretty | grep -i -E 'pflash|ovmf|efidisk'
#   → 읽기 전용 펌웨어 코드와, EFI 디스크 볼륨을 쓰기 가능한 변수 저장소로 붙이는
#     두 개의 플래시 장치가 보여요. "코드는 공용, 변수는 VM마다"라는 구조예요.

# 3) vTPM 프로세스
ps aux | grep [s]wtpm
#   → TPM을 붙인 VM이 켜져 있으면 VM마다 swtpm 프로세스가 하나씩 보여요.

# 4) EFI 디스크의 인증서 상태
qm config 100 | grep efidisk0
#   → ms-cert=2023k 같은 표시가 있는지 보세요. 없거나 다른 값이면 공식 문서의
#     인증서 갱신 절차를 확인하세요.

### Windows 게스트에서 ###

# 5) Secure Boot와 TPM 상태
#   - Win+R → msinfo32 → "보안 부팅 상태"가 "켜짐", "BIOS 모드"가 "UEFI"인지
#   - Win+R → tpm.msc → TPM 제조업체 정보와 "사양 버전 2.0"이 보이는지

# 6) Windows는 자기가 하이퍼바이저 위에 있다고 아는가
#   - 작업 관리자 → 성능 → CPU 화면에 "가상 머신: 예"가 보이면
#     Windows가 CPUID의 하이퍼바이저 정보를 읽은 거예요.

# 7) virtio 드라이버
#   - 장치 관리자 → 저장소 컨트롤러에 "Red Hat VirtIO SCSI pass-through controller",
#     네트워크 어댑터에 "Red Hat VirtIO Ethernet Adapter"가 보이는지
#   - 노란 느낌표가 있는 "PCI 장치"나 "기타 장치"가 있으면 아직 드라이버가 없는
#     virtio 장치예요 (balloon, serial 등).
```

**실험 추천: enlightenment의 효과 보기.** 테스트용 Windows VM을 유휴 상태로 두고, 호스트에서 `top -p $(cat /var/run/qemu-server/100.pid)`로 QEMU 프로세스의 CPU 사용률을 지켜보세요. 그다음 `ostype`을 `other`로 바꿔 재부팅하고 같은 걸 보세요. 유휴 상태 CPU 사용률이 달라지는지 비교하면, 타이머 관련 enlightenment가 줄여 주는 비용을 체감할 수 있어요. (차이의 크기는 Windows 버전과 호스트에 따라 달라요.)

## 정리

- Windows 11의 부팅 신뢰 사슬은 **Secure Boot(검증)** 와 **TPM(측정)** 이 짝이에요. Proxmox는 OVMF + `efidisk0`(키와 변수 저장), swtpm + `tpmstate0`(TPM 상태)으로 이걸 소프트웨어로 만들어요. vTPM은 호환성을 주지만 물리 TPM 수준의 보호는 아니에요.
- Microsoft 2011년 Secure Boot 인증서가 2026년에 만료되면서, EFI 디스크에 **2023년 인증서**가 들어 있는지(`ms-cert=2023k`) 확인해야 해요.
- Windows는 virtio 드라이버가 없어서, **virtio-win ISO**의 `vioscsi`를 설치 중에 로드해야 해요. 설치 후 컨트롤러를 바꿀 땐 boot-start 드라이버 문제를 피하는 순서가 필요해요.
- **Hyper-V enlightenment**는 Windows가 이미 가진 반가상화 경로를 KVM이 Hyper-V 명세대로 맞춰 주는 거예요. `ostype`을 Windows로 두면 qemu-server가 버전에 맞게 자동으로 켜요.

## 더 읽을거리

- Proxmox VE Administration Guide, "QEMU/KVM Virtual Machines" → BIOS and UEFI, Trusted Platform Module (TPM), OS Type 절
- Proxmox VE Wiki: "Windows 11 guest best practices", "Windows VirtIO Drivers"
- QEMU 문서: "Hyper-V Enlightenments" (qemu.org/docs/master/system/i386/hyperv.html), "TPM Device Emulation"
- Microsoft: Hypervisor Top Level Functional Specification (TLFS)
- virtio-win 프로젝트 (github.com/virtio-win/kvm-guest-drivers-windows)
- TianoCore EDK II / OVMF 문서, swtpm 프로젝트 (github.com/stefanberger/swtpm)

## 관련 글

- 선수 지식: [B22] PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs / [B20] 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM
- [03] 전가상화 vs 반가상화, 왜 또 나눌까?
- [05] KVM과 QEMU, I/O 가상화까지 한 번에
- [06] VM은 인터럽트와 시간을 어떻게 받을까
- [07] virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O
- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [12] vCPU와 CPU 타입: host를 고르면 안 되는 순간
- [14] 게스트와 대화하는 법: Guest Agent, Ballooning, KSM
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
