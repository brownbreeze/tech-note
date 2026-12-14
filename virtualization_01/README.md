# 가상화 01: 원리 — CPU·메모리·I/O 가상화

- 기간: 2026-12 ~
- 학습 목적: 하이퍼바이저가 CPU·메모리·장치를 어떻게 속이고 나눠 주는지, KVM/QEMU 구조와 virtio까지 원리로 이해한다.
- 범위: 001 ~ 021 (21편)
- 순서: 본편 앞에 그 본편이 처음 필요로 하는 기초 지식 글을 끼워 넣었어요. 번호 순서대로 읽거나 들으면 돼요.
- 글 안의 `[05]`, `[B07]` 같은 표기는 티스토리 연재 번호예요. 아래 표의 "연재 번호"로 찾으면 돼요.

| 번호 | 연재 번호 | 구분 | 제목 |
|---|---|---|---|
| [001](001-cpu-privilege-levels.md) | B01 | 기초 지식 | CPU 권한 수준: 링, 커널 모드, trap |
| [002](002-syscall-user-kernel.md) | B06 | 기초 지식 | 시스템 콜과 사용자/커널 공간: fd, ioctl, mmap, eventfd |
| [003](003-what-is-virtualization.md) | 01 | 본편 | 가상화란? VM의 조건과 분류 지도 |
| [004](004-linux-memory-management.md) | B23 | 기초 지식 | 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable |
| [005](005-hypervisor-type1-type2.md) | 02 | 본편 | 하이퍼바이저 Type 1 vs Type 2, 진짜 기준은? |
| [006](006-x86-registers.md) | B02 | 기초 지식 | x86 레지스터 기초: RIP부터 CR3·MSR까지 |
| [007](007-virtual-memory.md) | B03 | 기초 지식 | 가상 메모리: 페이지 테이블과 TLB |
| [008](008-interrupt-basics.md) | B04 | 기초 지식 | 인터럽트 기초: IRQ부터 APIC까지 |
| [009](009-concurrency-basics.md) | B16 | 기초 지식 | 동시성 기초: 원자 연산, 메모리 배리어, 락 |
| [010](010-full-vs-para-virtualization.md) | 03 | 본편 | 전가상화 vs 반가상화, 왜 또 나눌까? |
| [011](011-device-io-basics.md) | B05 | 기초 지식 | 장치 I/O 기초: 포트 I/O, MMIO, DMA |
| [012](012-vt-x-and-memory.md) | 04 | 본편 | VT-x와 메모리 가상화, 하드웨어는 어떻게 풀었나 |
| [013](013-kvm-qemu-io.md) | 05 | 본편 | KVM과 QEMU, I/O 가상화까지 한 번에 |
| [014](014-time-and-timers.md) | B15 | 기초 지식 | 시간과 타이머 기초: TSC, clocksource, NTP |
| [015](015-interrupt-timer-virtualization.md) | 06 | 본편 | VM은 인터럽트와 시간을 어떻게 받을까 |
| [016](016-pci-pcie-basics.md) | B10 | 기초 지식 | PCI/PCIe 기초: BDF, BAR, 설정 공간, 토폴로지 |
| [017](017-virtio-deep-dive.md) | 07 | 본편 | virtio 해부: 링 버퍼 하나로 빨라지는 가상 I/O |
| [018](018-disk-io-event-loop.md) | B12 | 기초 지식 | 디스크 I/O와 이벤트 루프: 페이지 캐시, O_DIRECT, fsync, epoll, io_uring |
| [019](019-qemu-internals.md) | 08 | 본편 | QEMU 프로세스 속을 열어 보면 |
| [020](020-network-basics.md) | B13 | 기초 지식 | 네트워크 기초: 이더넷·ARP·VLAN 태그, IP 라우팅·MTU, TCP/UDP |
| [021](021-nested-virtualization.md) | 09 | 본편 | VM 안에서 VM을 돌리면 생기는 일 |

## 음성으로 듣기 (Gemini Notebook / NotebookLM)

- 이 폴더를 노트북 하나로 만들고, 하루 하나씩 해당 번호 파일만 골라 Audio Overview를 만들어요.
- 예: "008-interrupt-basics 내용으로 한국어 대화형 오디오를 만들어 줘. 표와 명령어는 말로 풀어서."
- 그림(PNG)은 오디오에 반영되지 않을 수 있어요. 그림 내용은 본문 설명을 참고하세요.
