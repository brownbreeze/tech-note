# 가상화 02: Proxmox — 스토리지·네트워크·컨테이너·백업·클러스터

- 기간: 2026-12 ~
- 학습 목적: Proxmox VE가 KVM/QEMU·LXC·ZFS·리눅스 브리지·corosync를 어떻게 엮는지, 설정 한 줄이 실제로 무엇을 바꾸는지 이해한다.
- 범위: 022 ~ 060 (39편)
- 순서: 본편 앞에 그 본편이 처음 필요로 하는 기초 지식 글을 끼워 넣었어요. 번호 순서대로 읽거나 들으면 돼요.
- 글 안의 `[05]`, `[B07]` 같은 표기는 티스토리 연재 번호예요. 아래 표의 "연재 번호"로 찾으면 돼요.

| 번호 | 연재 번호 | 구분 | 제목 |
|---|---|---|---|
| [022](022-systemd-cgroup-scheduler.md) | B17 | 기초 지식 | systemd, cgroup, 스케줄러 기초 |
| [023](023-proxmox-architecture.md) | 10 | 본편 | Proxmox 해부: 클릭 한 번이 QEMU 명령이 되기까지 |
| [024](024-lvm-device-mapper.md) | B21 | 기초 지식 | LVM과 device-mapper: PV, VG, LV, thin pool |
| [025](025-pc-boot-process.md) | B22 | 기초 지식 | PC 부팅 과정: BIOS/UEFI, GPT, 부트로더, initramfs |
| [026](026-proxmox-install-first-vm.md) | 11 | 본편 | Proxmox 설치와 첫 VM: 설정 파일 한 장 해부하기 |
| [027](027-numa-cpu-topology.md) | B11 | 기초 지식 | NUMA와 CPU 토폴로지 |
| [028](028-side-channel-attacks.md) | B26 | 기초 지식 | 부채널 공격 기초: Spectre, 타이밍, Rowhammer |
| [029](029-vcpu-cpu-type.md) | 12 | 본편 | vCPU와 CPU 타입: host를 고르면 안 되는 순간 |
| [030](030-hash-and-crypto.md) | B20 | 기초 지식 | 해시와 암호 기초: 해시, HMAC, 암호화, 서명·인증서, TPM |
| [031](031-windows-vm.md) | 13 | 본편 | Windows VM 제대로 만들기: UEFI, vTPM, virtio |
| [032](032-block-filesystem-mount-cow.md) | B08 | 기초 지식 | 블록 장치, 파일시스템, 마운트, Copy-on-Write |
| [033](033-guest-agent-balloon-ksm.md) | 14 | 본편 | 게스트와 대화하는 법: Guest Agent, Ballooning, KSM |
| [034](034-cloud-init-template-clone.md) | 15 | 본편 | VM 100대를 1분 만에: cloud-init 템플릿과 클론의 원리 |
| [035](035-ssd-thin-provisioning.md) | B24 | 기초 지식 | SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭 |
| [036](036-network-storage-protocols.md) | B25 | 기초 지식 | 네트워크 스토리지 프로토콜: NFS, SMB, iSCSI, NVMe-oF |
| [037](037-proxmox-storage-model.md) | 16 | 본편 | Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID |
| [038](038-raid-and-erasure-coding.md) | B07 | 기초 지식 | RAID와 이레이저 코딩 |
| [039](039-lvm-thin-vs-zfs.md) | 17 | 본편 | LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학 |
| [040](040-disk-io-path.md) | 18 | 본편 | VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부 |
| [041](041-snapshots-internals.md) | 19 | 본편 | 스냅샷은 복사가 아니다 |
| [042](042-linux-packet-filter.md) | B14 | 기초 지식 | 리눅스 패킷 필터: netfilter, iptables, nftables |
| [043](043-linux-bridge-and-tap.md) | 20 | 본편 | vmbr0의 정체: 커널 안의 스위치와 tap 장치 |
| [044](044-vlan-and-bond.md) | 21 | 본편 | VLAN과 bond: 랜선 하나로 여럿, 둘로 하나 |
| [045](045-proxmox-firewall.md) | 22 | 본편 | Proxmox 방화벽은 어디서 패킷을 거를까 |
| [046](046-bgp-basics.md) | B18 | 기초 지식 | BGP 기초: ASN, 피어, 경로 광고 |
| [047](047-sdn-vxlan-evpn.md) | 23 | 본편 | VXLAN과 EVPN, 노드를 넘는 가상 스위치 |
| [048](048-linux-permission-model.md) | B19 | 기초 지식 | 리눅스 권한 모델: UID, capability, LSM, seccomp |
| [049](049-container-principles.md) | 24 | 본편 | 컨테이너는 가벼운 VM이 아니다 |
| [050](050-privileged-vs-unprivileged-lxc.md) | 25 | 본편 | 컨테이너 안의 root는 진짜 root일까 |
| [051](051-vzdump-backup.md) | 26 | 본편 | VM을 끄지 않고 백업하는 원리: vzdump 해부 |
| [052](052-proxmox-backup-server.md) | 27 | 본편 | 매일 풀백업인데 용량은 그대로? PBS의 비밀 |
| [053](053-distributed-systems-basics.md) | B09 | 기초 지식 | 분산 시스템 기초: 장애 감지, 과반수, 리스, 펜싱, Paxos/Raft |
| [054](054-corosync-quorum.md) | 28 | 본편 | 과반수가 아니면 아무것도 못 한다: Corosync와 quorum |
| [055](055-pmxcfs.md) | 29 | 본편 | /etc/pve는 진짜 디렉터리가 아니다: pmxcfs의 정체 |
| [056](056-live-migration.md) | 30 | 본편 | 라이브 마이그레이션: 달리는 VM을 옮기는 법 |
| [057](057-ha-manager.md) | 31 | 본편 | Proxmox HA: 죽은 노드를 확실히 죽이는 법 |
| [058](058-ceph-basics.md) | 32 | 본편 | Ceph: 데이터 위치를 찾지 않고 계산하는 스토리지 |
| [059](059-pci-passthrough-sriov.md) | 33 | 본편 | PCI 패스스루와 SR-IOV: 진짜 장치를 VM에 넘겨주는 법 |
| [060](060-performance-tuning.md) | 34 | 본편 | Proxmox 성능 튜닝: 원리로 고르는 체크리스트 |

## 음성으로 듣기 (Gemini Notebook / NotebookLM)

- 이 폴더를 노트북 하나로 만들고, 하루 하나씩 해당 번호 파일만 골라 Audio Overview를 만들어요.
- 예: "008-interrupt-basics 내용으로 한국어 대화형 오디오를 만들어 줘. 표와 명령어는 말로 풀어서."
- 그림(PNG)은 오디오에 반영되지 않을 수 있어요. 그림 내용은 본문 설명을 참고하세요.
