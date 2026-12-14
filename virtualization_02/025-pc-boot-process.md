# 025. PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs

> 분류: 가상화 · 기초 지식 B22 · 원문(티스토리): https://nyam-dh.tistory.com/72

> **한 줄 요약**: 전원이 들어오면 CPU는 **리셋 벡터**에서 펌웨어(**BIOS** 또는 **UEFI**)를 실행하고, 펌웨어는 디스크의 파티션 표(**MBR** 또는 **GPT**)를 보고 **부트로더**를 찾아요. 부트로더가 **커널과 initramfs**를 메모리에 올리면, 커널은 initramfs 안의 도구로 진짜 루트 파일시스템을 찾아 마운트하고 **systemd**에게 넘겨요. VM도 이 순서를 똑같이 밟아요. 다만 펌웨어와 디스크가 소프트웨어일 뿐이에요.

## 이 글에서 답할 질문

- 전원 버튼을 누른 직후 CPU는 무엇을 실행할까요? BIOS와 UEFI는 무엇이 다를까요?
- MBR과 GPT는 무엇이고, Proxmox 설치 디스크에 BIOS boot 파티션과 ESP가 왜 같이 생길까요?
- 부트로더와 initramfs는 왜 필요할까요? 커널이 바로 디스크를 읽으면 안 될까요?
- systemd는 부팅 순서를 어떻게 정하고, generator는 무엇일까요?

## 💡 비유로 먼저 잡기

**릴레이 경주**를 떠올려 보세요. 주자마다 아는 것이 조금씩 더 많아요.

1. 첫 주자(**펌웨어**)는 경기장 지도도 모르고, "출발선(리셋 벡터)에 서 있다가 뛰라"는 것만 알아요. 그래도 신발 끈 묶기(하드웨어 초기화)와 "다음 주자가 어느 레인에 있는지(부팅 순서)"는 알아요.
2. 두 번째 주자(**부트로더**)는 지도를 읽을 줄 알아요(파일시스템). 커널이 어디 있는지 찾아 바통을 넘겨요.
3. 세 번째 주자(**커널**)는 힘이 세지만, 진짜 결승선(루트 디스크)으로 가는 길에 필요한 장비(RAID, LVM, 암호 해제 드라이버)를 다 들고 오진 않았어요. 그래서 **장비 가방(initramfs)** 을 함께 받아요.
4. 마지막 주자(**systemd**)는 여러 일을 동시에 처리하는 감독이에요. 서비스들을 순서와 의존 관계에 맞춰 띄워요.

비유가 깨지는 곳도 있어요. 릴레이 주자는 각자 계속 뛰지만, 부팅에서는 앞 주자가 **메모리에서 사라지기도** 해요. UEFI 펌웨어는 대부분 퇴장하고 일부 "런타임 서비스"만 남고, initramfs는 진짜 루트로 갈아탄 뒤 메모리에서 비워져요.

## 1. 리셋 벡터: 맨 처음 실행되는 주소

전원이 들어오거나 리셋되면 CPU는 레지스터를 정해진 초깃값으로 놓고, **정해진 주소**에서 명령을 가져와 실행해요. 이 주소가 **리셋 벡터**(reset vector)예요.

- x86에서는 **4GiB 바로 아래, 0xFFFFFFF0**이에요.
- 메인보드는 이 주소 근처에 **펌웨어가 든 플래시 칩**이 보이도록 회로를 짜 둬요. 그래서 CPU가 처음 가져오는 명령이 곧 펌웨어 코드예요.
- 이때 CPU는 16비트 **리얼 모드**예요. 페이지 테이블도 없고([B03] 가상 메모리), 메모리 컨트롤러도 아직 초기화 전이에요. 펌웨어는 CPU 캐시를 임시 메모리처럼 쓰면서 RAM을 먼저 깨워요.

## 2. 펌웨어: BIOS와 UEFI

펌웨어가 하는 일은 공통이에요. **메모리와 장치를 초기화하고**(POST, Power-On Self Test), **부팅할 장치를 골라**, 다음 단계 코드를 메모리에 올려 실행해요. 방식이 크게 두 갈래예요.

| | BIOS (전통 방식, Legacy) | UEFI |
|---|---|---|
| 역사 | 1980년대 IBM PC부터 | 2000년대 Intel EFI → UEFI 포럼 표준 |
| 실행 모드 | 16비트 리얼 모드 | 32/64비트 보호 모드 |
| 디스크 이해 | **파일시스템을 모름.** 첫 섹터 512바이트만 읽음 | **FAT 파일시스템과 GPT를 이해함.** 파일 이름으로 부트로더를 찾음 |
| 부트로더 형식 | 첫 섹터의 기계어 조각 | `.efi` 실행 파일 (PE 형식) |
| 부팅 순서 저장 | 펌웨어 설정(CMOS)의 장치 순서 | **NVRAM 변수** `Boot0000`, `Boot0001`…와 `BootOrder` |
| OS에 주는 서비스 | `INT 13h`(디스크) 같은 소프트웨어 인터럽트 | 부트 서비스(부팅 중에만) + 런타임 서비스(OS가 계속 사용, 예: 변수 읽기/쓰기) |
| 서명 검증 | 없음 | **Secure Boot** 가능 |

UEFI 펌웨어 중에는 옛 OS를 위해 BIOS 흉내를 내는 **CSM**(Compatibility Support Module)을 가진 것도 있어요. 요즘 PC와 서버는 UEFI가 기본이고 CSM은 점점 빠지는 추세예요.

### 옵션 ROM

네트워크 카드, RAID 카드, GPU 같은 확장 카드에는 자기 초기화 코드가 담긴 작은 펌웨어, **옵션 ROM**이 있어요. 펌웨어는 PCI 장치를 훑다가([B10] PCI/PCIe 기초) 옵션 ROM을 찾아 실행해요. 네트워크 부팅(PXE)이나 RAID 카드 디스크 인식이 이 코드 덕분이에요. 펌웨어 단계에서 실행되는 코드라서 Secure Boot의 검증 대상이에요.

## 3. 파티션 표: MBR과 GPT

펌웨어가 디스크에서 부트로더를 찾으려면 디스크가 어떻게 나뉘었는지 알아야 해요.

![BIOS와 UEFI 부팅 경로, 그리고 디스크 배치](assets/B22-pc-boot-process/boot-chain.png)

### MBR

**MBR**(Master Boot Record)은 디스크 **첫 섹터(512바이트)** 하나에 모든 걸 담아요.

| 위치 | 크기 | 내용 |
|---|---|---|
| 0~445 | 446바이트 | **부트 코드** (BIOS가 실행) |
| 446~509 | 64바이트 | 파티션 항목 4개 (16바이트씩) |
| 510~511 | 2바이트 | 서명 `0x55 0xAA` |

한계가 뚜렷해요. **주 파티션은 4개**뿐이고(확장 파티션이라는 우회책이 있지만), 섹터 번호가 32비트라 512바이트 섹터 기준 **약 2TiB**까지만 다뤄요. 446바이트 부트 코드로는 파일시스템을 읽을 수 없으니, 실제 부트로더 본체는 다른 곳에 숨겨 두고 그걸 불러오는 역할만 해요.

### GPT

**GPT**(GUID Partition Table)는 UEFI 규격의 일부로 나온 파티션 표예요.

- **LBA 0**: 보호용 MBR(protective MBR). GPT를 모르는 옛 도구가 "빈 디스크"로 오해해 덮어쓰지 않도록, 디스크 전체를 하나의 GPT 파티션으로 표시해 둬요.
- **LBA 1**: GPT 헤더. 디스크 GUID, 파티션 항목 위치, 그리고 **CRC32 체크섬**([B20] 해시와 암호 기초)이 있어요.
- 그 뒤: 파티션 항목 배열(보통 128개). 항목마다 **파티션 종류 GUID**, 고유 GUID, 시작·끝 LBA, 이름이 있어요.
- **디스크 맨 끝**: 헤더와 항목의 **백업 사본**. 앞쪽이 깨져도 복구할 수 있어요.

섹터 번호가 64비트라 크기 한계가 사실상 없어요.

### ESP와 BIOS boot 파티션

| 파티션 | 누가 쓰나 | 무엇 |
|---|---|---|
| **ESP** (EFI System Partition) | UEFI 펌웨어 | FAT(보통 FAT32) 파티션. `\EFI\<배포판>\grubx64.efi` 같은 부트로더 파일이 들어 있어요. 기본 탐색 경로 `\EFI\BOOT\BOOTX64.EFI`도 있어요 |
| **BIOS boot 파티션** | BIOS + GRUB | **GPT 디스크를 BIOS로 부팅**할 때, MBR의 446바이트로 못 담는 GRUB 본체(core.img)를 넣어 두는 작은(보통 1MiB 정도) 파티션. 파일시스템 없음 |

MBR 디스크에서는 GRUB 본체를 첫 섹터와 첫 파티션 사이의 빈 공간에 넣었는데, GPT에는 그 자리에 파티션 항목이 있어서 전용 파티션이 생긴 거예요. Proxmox 설치 프로그램이 **둘 다** 만들어 두는 이유는, 같은 디스크를 BIOS로 부팅하든 UEFI로 부팅하든 뜨게 하려는 거예요.

## 4. 부트로더: 커널을 찾아 올리기

**부트로더**는 파일시스템을 읽어 커널과 initramfs 파일을 찾고, 메모리에 올리고, **커널 명령줄**(kernel command line)을 넘긴 뒤 커널로 점프해요.

| | GRUB | systemd-boot |
|---|---|---|
| 지원 | BIOS와 UEFI 모두 | UEFI 전용 |
| 파일시스템 | ext4, xfs, btrfs, ZFS(기능 제한), LVM, RAID 등 직접 읽음 | ESP(FAT)만. 커널을 ESP에 복사해 둬야 함 |
| 설정 | `grub.cfg`(보통 `update-grub`이 생성). 셸과 스크립트까지 있는 작은 OS 수준 | 항목마다 짧은 텍스트 파일 |
| 성격 | 기능이 많음 | 단순함 |

**커널 명령줄**은 커널에 주는 옵션 문자열이에요. `root=/dev/mapper/pve-root ro quiet` 같은 형태이고, 실행 중에는 `/proc/cmdline`으로 보여요. IOMMU를 켜는 `intel_iommu=on` 같은 옵션도 여기에 들어가요([33]).

> 💡 Proxmox는 설치 방식에 따라 부트로더가 달라요. 대부분 GRUB이고, 이때 명령줄은 `/etc/default/grub`에서 고치고 `update-grub`을 돌려요. ZFS 루트를 UEFI로 설치한 일부 구성에서는 `proxmox-boot-tool`이 관리하는 systemd-boot를 쓰고, 명령줄은 `/etc/kernel/cmdline`에 있어요. 어느 쪽인지는 `proxmox-boot-tool status`로 확인할 수 있어요. (버전과 Secure Boot 여부에 따라 달라질 수 있으니 공식 문서의 "Host Bootloader" 장을 함께 보세요.)

## 5. 커널과 initramfs: 진짜 루트를 찾기까지

커널은 메모리에 올라오면 자기 압축을 풀고, CPU·메모리·인터럽트를 초기화하고, 내장 드라이버로 장치를 찾아요. 그다음 **루트 파일시스템**을 마운트해야 하는데, 여기서 닭과 달걀 문제가 생겨요.

- 루트가 **LVM** 위에 있으면 LVM을 활성화해야 하고([B21] LVM과 device-mapper),
- **ZFS**면 풀을 import해야 하고, **소프트웨어 RAID**면 조립해야 하고, **LUKS**면 비밀번호를 물어야 해요.
- 디스크 컨트롤러 드라이버가 **모듈**이면 그 모듈 파일은… 아직 마운트 못 한 루트 디스크 안에 있어요.

이걸 모든 경우에 맞춰 커널 안에 다 넣을 수는 없어요. 그래서 **initramfs**(initial RAM filesystem)를 써요.

1. 부트로더가 커널과 함께 **initramfs 파일**(cpio 아카이브, 보통 압축)을 메모리에 올려요.
2. 커널은 이걸 메모리 위의 임시 루트 파일시스템으로 풀고, 그 안의 **`/init`** 을 실행해요.
3. `/init`(Debian은 `initramfs-tools`가 만든 셸 스크립트, 배포판에 따라 systemd)이 필요한 모듈을 올리고, LVM·RAID·ZFS·LUKS를 준비하고, 진짜 루트를 마운트해요.
4. **`switch_root`**: 진짜 루트를 `/`로 바꾸고 initramfs의 메모리를 비운 뒤, 진짜 루트의 `/sbin/init`(= systemd)을 실행해요. 이 프로세스가 **PID 1**이에요.

initramfs는 커널 업데이트나 관련 설정(모듈 옵션, 암호화 설정)이 바뀔 때 다시 만들어야 해요. Debian 계열은 `update-initramfs -u`예요. "드라이버 옵션을 바꿨는데 부팅 때 반영이 안 된다"면 대개 initramfs를 안 다시 만든 거예요.

## 6. systemd: 의존 관계로 부팅 순서 정하기

PID 1인 systemd는 부팅의 나머지를 맡아요. 옛 SysV init이 스크립트를 **번호 순서대로** 돌렸다면, systemd는 **유닛**(unit)들 사이의 **의존 관계**를 보고 가능한 건 **동시에** 띄워요.

| 개념 | 뜻 |
|---|---|
| unit | 관리 대상 하나. `.service`(데몬), `.mount`(마운트), `.target`(묶음 지점) 등 |
| `Wants=` / `Requires=` | "이것도 같이 띄워라" (약한 / 강한 의존) |
| `After=` / `Before=` | "순서만" 정함. 의존과 순서는 **별개**예요 |
| target | 여러 유닛을 묶은 도달 지점. `local-fs.target`(로컬 마운트 끝), `network-online.target`(네트워크 준비), `multi-user.target`(일반 서버의 최종 상태) |

부팅은 `default.target`(서버라면 보통 `multi-user.target`)에 도달하는 데 필요한 유닛들을 의존 그래프로 풀어서 실행하는 과정이에요.

### generator: 부팅 초기에 유닛을 만들어 내는 프로그램

**generator**는 systemd가 부팅 아주 초기에(그리고 `systemctl daemon-reload` 때마다) 실행하는 작은 프로그램이에요. 설정 파일이나 환경을 보고 **유닛 파일을 그 자리에서 만들어** `/run/systemd/generator*/` 아래에 넣어요.

- 대표 예: `systemd-fstab-generator`가 `/etc/fstab`의 각 줄을 `.mount` 유닛으로 바꿔요. 그래서 fstab이 systemd 의존 그래프에 들어가요.
- [15]의 cloud-init도 generator를 써요. `ds-identify`로 데이터소스가 있는지 빠르게 보고, 없으면 cloud-init 유닛을 **아예 켜지 않아요.** 일반 부팅을 느리게 만들지 않으려는 거예요.

generator는 다른 유닛이 실행되기 **전에** 돌기 때문에 빨라야 하고, 네트워크 같은 건 쓸 수 없어요. "부팅 그래프 자체를 조건에 따라 바꾸는" 장치예요.

## 7. 네트워크 부팅(PXE)과 Secure Boot

### PXE

**PXE**(Preboot eXecution Environment)는 디스크 대신 **네트워크에서** 부트로더를 받아 부팅하는 방식이에요.

1. NIC의 옵션 ROM(또는 UEFI 네트워크 스택)이 **DHCP**로 IP 주소와 함께 "부트 서버 주소와 파일 이름"을 받아요.
2. **TFTP**로 그 파일(작은 부트로더)을 내려받아 실행해요.
3. 부트로더가 다시 네트워크로 커널과 initramfs를 받아요.

대량 설치나 디스크 없는 서버에 써요. UEFI에는 TFTP 대신 HTTP로 받는 HTTP 부팅도 있어요.

### Secure Boot 개요

UEFI의 **Secure Boot**는 펌웨어가 `.efi` 파일을 실행하기 전에 **전자서명**을 확인하고, NVRAM의 허용 목록(db)에 있는 인증서로 서명된 것만 실행하는 기능이에요([B20] 해시와 암호 기초). 리눅스는 보통 이렇게 사슬을 이어요.

```
UEFI 펌웨어 ──(db의 Microsoft 서드파티 인증서로 확인)──▶ shim
shim ──(배포판 인증서로 확인)──▶ GRUB
GRUB/shim ──(배포판 인증서로 확인)──▶ 커널 ──(서명 확인)──▶ 커널 모듈
```

**shim**은 Microsoft가 서명해 준 작은 1단계 부트로더예요. 그 안에 배포판의 인증서가 들어 있어서, 펌웨어의 db를 건드리지 않고도 배포판이 자기 부트로더와 커널을 서명할 수 있어요. 사용자가 직접 키를 추가하는 MOK(Machine Owner Key)도 shim이 관리해요. 측정 부팅(TPM)과의 차이는 [B20]과 [13]에서 다뤄요.

## 대가: 단계마다 무엇을 얻고 잃나

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| BIOS | 단순함, 상태 없음, 옛 OS 호환 | 2TiB 한계(MBR), 파일시스템 모름, Secure Boot 없음 |
| UEFI | GPT, 파일 단위 부팅, NVRAM 부팅 항목, Secure Boot | **상태가 생김**(NVRAM 변수). 펌웨어가 커지고 복잡해짐 |
| initramfs | 어떤 루트 구성(LVM/ZFS/RAID/LUKS)이든 범용 커널로 부팅 | 한 단계 더. 설정을 바꾸면 다시 만들어야 함 |
| systemd 병렬 부팅 | 빠른 부팅, 명시적 의존 관계 | 순서와 의존을 잘못 적으면 "가끔만" 실패하는 문제 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| BIOS boot 파티션, ESP | [11] Proxmox 설치 프로그램이 부트용 파티션 두 개를 만들고 나머지를 LVM PV로 써요 |
| 리셋 벡터, 펌웨어, 장치 탐색, 부팅 순서, 부트로더, initramfs | [11] VM 부팅 6단계. QEMU는 펌웨어를 게스트 메모리에 넣기만 하고, 실행은 게스트 vCPU가 리셋 벡터에서 시작해요. 부팅 순서는 `boot: order=` → `bootindex` → fw_cfg로 펌웨어에 전달돼요 |
| BIOS vs UEFI | [11] SeaBIOS(`bios: seabios`, 상태 없음) vs OVMF(`bios: ovmf`, `efidisk0` 필요). "No bootable device"는 펌웨어가 부트로더를 못 찾은 단계예요 |
| NVRAM 변수, 옵션 ROM, Secure Boot | [13] §1: VM에는 플래시 칩이 없으니 EFI 디스크가 NVRAM 변수(부팅 항목, PK/KEK/db/dbx)를 저장해요. 옵션 ROM도 검증 대상이에요 |
| systemd 유닛·target·generator | [15] cloud-init의 generator + `ds-identify`, local(네트워크 전) → network → config → final 단계 |
| 커널 명령줄 | [33] IOMMU를 켜는 커널 옵션(`intel_iommu=on` 등)을 넣는 곳 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) 지금 UEFI로 부팅했나, BIOS로 부팅했나
ls /sys/firmware/efi 2>/dev/null && echo UEFI || echo BIOS
#   → 이 디렉터리가 있으면 UEFI로 부팅한 거예요.

# 2) UEFI 부팅 항목 (UEFI일 때)
efibootmgr -v
#   → BootOrder: 0003,0001,... 과 Boot0003* proxmox  HD(2,GPT,...)/File(\EFI\proxmox\grubx64.efi)
#     같은 줄이 보여요. 디스크의 몇 번째 파티션의 어떤 .efi인지 나와요.

# 3) 파티션 표 종류와 파티션
sudo fdisk -l /dev/sda
#   → "Disklabel type: gpt"(또는 dos=MBR), 그리고 "BIOS boot", "EFI System", "Linux LVM" 같은 Type이 보여요.
lsblk -o NAME,SIZE,FSTYPE,PARTTYPE,MOUNTPOINT
#   → ESP는 FSTYPE vfat, /boot/efi에 마운트돼 있는 경우가 많아요.

# 4) 커널 명령줄과 initramfs
cat /proc/cmdline
#   → BOOT_IMAGE=/boot/vmlinuz-... root=... ro quiet 형태
ls -lh /boot/
#   → vmlinuz-<버전>(커널)과 initrd.img-<버전>(initramfs)이 짝으로 있어요.
lsinitramfs /boot/initrd.img-$(uname -r) | grep -E 'lvm|zfs|virtio' | head
#   → initramfs 안에 LVM/ZFS 도구와 드라이버 모듈이 들어 있는 게 보여요. (Debian 계열)

# 5) systemd 부팅 시간과 순서
systemd-analyze
#   → Startup finished in 펌웨어 + 로더 + 커널 + 사용자 공간 시간이 나눠서 보여요.
#     (펌웨어·로더 시간은 UEFI에서만 보여요)
systemd-analyze critical-chain
#   → default.target까지 가장 오래 걸린 의존 사슬이 들여쓰기로 보여요.
systemctl get-default
#   → 보통 서버는 multi-user.target

# 6) generator가 만든 유닛
ls /run/systemd/generator/
#   → fstab에서 만들어진 -.mount, boot-efi.mount 같은 파일들이 보여요.

# 7) Secure Boot와 Proxmox 부트로더 관리
mokutil --sb-state
proxmox-boot-tool status        # Proxmox 노드에서
#   → 어떤 ESP를 관리하는지, grub인지 systemd-boot인지 나와요.
```

VM에서도 같은 명령이 그대로 통해요. `bios: ovmf`인 VM 안에서 `efibootmgr -v`를 치면 OVMF가 EFI 디스크에 저장해 둔 부팅 항목이 보이고, `seabios`인 VM에서는 `/sys/firmware/efi`가 없어요.

## 정리

- CPU는 **리셋 벡터**(x86은 0xFFFFFFF0)에서 펌웨어를 실행해요. **BIOS**는 첫 섹터만 읽고, **UEFI**는 GPT와 FAT를 이해해 ESP의 `.efi` 파일을 NVRAM 부팅 항목대로 실행해요.
- **MBR**은 512바이트 한 섹터에 부트 코드와 파티션 4개(약 2TiB 한계), **GPT**는 CRC가 붙은 헤더와 백업 사본을 가진 64비트 파티션 표예요. GPT+BIOS에는 **BIOS boot 파티션**, UEFI에는 **ESP**가 필요해요.
- **부트로더**(GRUB, systemd-boot)는 커널과 initramfs를 올리고 명령줄을 넘겨요. **initramfs**는 LVM/ZFS/RAID/LUKS 위의 진짜 루트를 마운트한 뒤 `switch_root`로 systemd에 넘겨요.
- **systemd**는 유닛 의존 관계로 병렬 부팅하고, **generator**는 부팅 초기에 유닛을 만들어 그래프를 바꿔요. **Secure Boot**는 펌웨어 → shim → GRUB → 커널로 서명 사슬을 이어요.

## 더 읽을거리

- UEFI Forum, *UEFI Specification* (GPT, 부팅 관리자, Secure Boot 장)
- 리눅스 커널 문서 *Documentation/admin-guide/initrd.rst*, *Documentation/filesystems/ramfs-rootfs-initramfs.rst*, *Documentation/admin-guide/kernel-parameters.rst*
- man 페이지: `bootup(7)`, `systemd.unit(5)`, `systemd.generator(7)`, `efibootmgr(8)`, `initramfs-tools(7)`
- GNU GRUB Manual (gnu.org/software/grub/manual)
- Proxmox VE Administration Guide, *Host Bootloader* 장

## 관련 글

- [11] Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기
- [13] Windows VM 제대로 만들기: UEFI, vTPM, virtio
- [15] VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리
- [33] PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법
- [B10] PCI/PCIe 기초: BDF, BAR, 설정 공간, 토폴로지
- [B20] 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM
- [B21] LVM과 device-mapper: PV, VG, LV, thin pool
