# 035. SSD와 씬 프로비저닝: TRIM/discard, sparse 파일, 쓰기 증폭

> 분류: 가상화 · 기초 지식 B24 · 원문(티스토리): https://nyam-dh.tistory.com/74

> **한 줄 요약**: SSD는 **제자리에 덮어쓸 수 없어서** 내부에 주소 번역표(FTL)를 두고 늘 새 자리에 써요. 그래서 "이 블록은 이제 안 써요"라는 정보(**TRIM/discard**)가 없으면 쓰레기를 계속 옮기느라 **쓰기 증폭**이 생겨요. 씬 프로비저닝 디스크(sparse 파일, LVM-thin, ZFS, qcow2)도 같은 구조라서, 같은 정보가 있어야 공간을 돌려받아요. 가상화에서는 이 한 줄짜리 정보가 게스트 파일시스템부터 물리 SSD까지 **여러 층을 뚫고** 내려가야 해요.

## 이 글에서 답할 질문

- SSD는 왜 덮어쓰기를 못 하고, 그게 왜 쓰기 증폭으로 이어질까요?
- TRIM/discard는 정확히 누구에게 무엇을 알려 주는 명령일까요?
- sparse 파일과 씬 프로비저닝은 무슨 관계일까요? 왜 "꽉 차면" 위험할까요?
- VM 안에서 파일을 지우면, 그 정보가 물리 디스크까지 어떻게 내려갈까요?

## 💡 비유로 먼저 잡기

**연필로 못 지우는 공책**을 떠올려 보세요.

- 공책(SSD)은 **볼펜으로만** 써요. 한 줄을 고치려면 그 줄에 줄을 긋고, 새 줄에 다시 써요. 그리고 앞쪽 **목차(FTL)** 에 "3번 항목은 이제 17쪽 5줄"이라고 고쳐요.
- 줄 그은 줄이 쌓이면 공책이 꽉 차요. 그러면 **한 장을 통째로** 새 공책에 옮겨 적고(아직 유효한 줄만), 옛 장은 찢어서 새 종이로 바꿔요. 이게 **가비지 컬렉션**(GC)이에요. 옮겨 적는 만큼 펜을 더 쓰니 **쓰기 증폭**이에요.
- 그런데 공책 주인(파일시스템)이 "이 항목은 이제 필요 없어"라고 말해 주지 않으면, 공책은 그 줄도 유효하다고 믿고 **계속 옮겨 적어요.** 그 말이 **TRIM**이에요.

비유가 깨지는 곳도 있어요. 진짜 SSD는 종이 한 장(erase block)이 수백 줄(page)로 되어 있고, 찢는 횟수(지우기 횟수)에 수명 한계가 있어요.

## 1. SSD 내부: 덮어쓸 수 없는 저장 장치

HDD는 같은 자리(섹터)에 자기를 다시 칠하면 덮어써져요. NAND 플래시는 달라요.

| 단위 | 대략 크기 | 할 수 있는 일 |
|---|---|---|
| **페이지** (page) | 수 KiB~십수 KiB | 읽기와 쓰기(program)의 단위. **빈 페이지에만** 쓸 수 있음 |
| **지우기 블록** (erase block) | 수백 페이지, 수 MiB 수준 | 지우기(erase)의 단위. 지워야 그 안의 페이지에 다시 쓸 수 있음 |

정확한 크기는 제품과 NAND 세대마다 달라요. 중요한 건 **쓰는 단위는 작고, 지우는 단위는 크다**는 점이에요. 그리고 지우기 횟수에는 수명 한계가 있어요.

그래서 SSD 컨트롤러는 **FTL**(Flash Translation Layer)이라는 펌웨어로 이렇게 해요.

1. OS가 "LBA 1000번에 써 줘"라고 하면, 그 자리를 덮어쓰지 않고 **빈 페이지 아무 데나** 써요.
2. FTL의 매핑표를 "LBA 1000 → 새 페이지"로 고치고, 옛 페이지는 **무효(invalid)** 로 표시해요.
3. 빈 페이지가 모자라면 **GC**가 무효 페이지가 많은 블록을 골라, 아직 유효한 페이지만 다른 곳으로 **옮겨 쓰고**, 블록을 지워 빈 블록으로 만들어요.
4. 모든 블록이 고르게 닳도록 쓰는 위치를 돌려요(**웨어 레벨링**, wear leveling).

이 구조는 [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write의 **CoW/Redirect-on-Write**와 같은 발상이에요. "제자리에 고치지 않고, 새 자리에 쓰고, 표를 고친다."

![SSD 내부: FTL, 무효 페이지, 가비지 컬렉션과 TRIM](assets/B24-ssd-thin-provisioning/ssd-ftl.png)

## 2. 쓰기 증폭: 쓴 것보다 더 많이 쓰인다

**쓰기 증폭**(write amplification)은 "호스트가 쓴 양" 대비 "NAND에 실제로 쓰인 양"의 비율이에요(WAF, Write Amplification Factor).

```
WAF = NAND에 실제로 쓴 바이트 / 호스트가 쓰라고 한 바이트
```

GC가 유효 페이지를 옮겨 쓸 때마다 WAF가 올라가요. WAF를 키우는 요인은 이래요.

| 요인 | 이유 |
|---|---|
| 디스크가 거의 꽉 참 | 빈 블록이 적어서 GC가 자주, 유효 페이지가 많은 블록을 골라야 함 |
| 작은 무작위 쓰기 | 무효 페이지가 여러 블록에 흩어짐 |
| **TRIM 없음** | 지운 파일의 페이지도 "유효"로 믿고 계속 옮김 |
| 작은 쓰기 단위 vs 큰 내부 단위 | 페이지보다 작은 쓰기도 페이지 하나를 다 씀 |

줄이는 방법도 같은 축이에요. 제조사는 사용자에게 보이지 않는 여분 공간(**오버프로비저닝**, over-provisioning)을 둬서 GC에 숨 쉴 틈을 줘요. 사용자는 TRIM을 보내고, 디스크를 끝까지 채우지 않아요.

WAF가 높으면 두 가지가 나빠져요. GC가 앞에서 일하는 동안 **쓰기 지연이 튀고**, NAND가 빨리 닳아 **수명**이 줄어요. SSD 사양의 TBW(총 기록 가능량)나 DWPD(하루에 전체 용량 몇 번 쓰기)는 이 수명 한계를 나타내요.

> 📌 "쓰기 증폭"이라는 말은 층마다 따로 있어요. SSD 내부(GC), 파일시스템이나 ZFS의 CoW([17] LVM-thin vs ZFS의 쓰기 증폭 절), RAID 패리티([B07] RAID와 이레이저 코딩), 씬 풀의 청크 할당이 모두 각자의 증폭을 만들고, **층마다 곱해져요.**

## 3. TRIM/discard: "이 범위는 이제 안 써요"

파일시스템에서 파일을 지우면, 파일시스템은 **자기 장부(비트맵 등)에서만** "빈 공간"이라고 표시해요. 블록 장치에는 아무 말도 안 해요. 옛날 HDD에는 알릴 필요가 없었거든요. 그 결과 SSD는 그 페이지를 여전히 유효하다고 믿어요.

**TRIM**은 이 간극을 메우는 명령이에요. 이름은 인터페이스마다 달라요.

| 인터페이스 | 명령 이름 |
|---|---|
| ATA (SATA) | TRIM (DATA SET MANAGEMENT) |
| SCSI (SAS, virtio-scsi) | UNMAP |
| NVMe | Deallocate (Dataset Management) |
| virtio-blk | DISCARD |
| 리눅스 블록 계층 | **discard** (`REQ_OP_DISCARD`), 사용자 공간에서는 `BLKDISCARD` ioctl |

리눅스에서는 이걸 통틀어 **discard**라고 불러요. 보내는 방법은 두 가지예요.

| 방식 | 어떻게 | 대가 |
|---|---|---|
| 온라인 discard | `mount -o discard`. 파일을 지울 때마다 바로 보냄 | 삭제마다 I/O가 늘어 지연이 생길 수 있음 |
| 주기적 discard | `fstrim`(대개 `fstrim.timer`로 주 1회 등). 빈 공간을 한꺼번에 알림 | 공간 반환이 늦음. 대신 부담이 몰려서 한 번에 |

discard 후에 그 범위를 읽으면 무엇이 나올지는 장치마다 달라요. 0이 나온다고 보장하는 장치도 있고, 아닌 장치도 있어요. 그래서 "0으로 만들어 줘"라는 별도 명령(**write zeroes**)이 따로 있어요. discard는 **"보관할 필요 없음"** 이라는 힌트이고, "지워라"가 아니에요.

## 4. sparse 파일과 hole punch: 파일 안의 구멍

파일시스템에도 같은 구조가 있어요. **sparse 파일**(희소 파일)은 크기는 크지만 **실제로 쓴 부분에만** 디스크 블록이 붙은 파일이에요. 안 쓴 부분은 **구멍**(hole)이고, 읽으면 0이 나와요.

```bash
truncate -s 10G disk.raw      # 10GB짜리 파일, 실제 블록은 거의 0
ls -lh disk.raw               # → 10G (논리 크기)
du -h disk.raw                # → 0 근처 (실제로 붙은 블록)
```

`ls`는 **논리 크기**, `du`는 **실제로 할당된 블록**을 보여 줘요. 둘의 차이가 구멍이에요.

이미 쓴 부분을 다시 구멍으로 만드는 것도 돼요. `fallocate(FALLOC_FL_PUNCH_HOLE)` 시스템 콜이 그 범위의 블록을 파일시스템에 돌려줘요(**hole punch**). 명령으로는 `fallocate --punch-hole`, 이미 0으로 채워진 범위를 찾아 구멍으로 바꾸는 `fallocate --dig-holes`가 있어요. ext4, XFS, Btrfs 같은 주요 파일시스템이 지원해요.

조심할 점이 있어요. sparse 파일을 `cp`나 `rsync`로 아무 옵션 없이 복사하면, 도구에 따라 구멍을 0으로 **꽉 채운** 파일이 될 수 있어요. 요즘 `cp`는 대개 구멍을 알아서 살리지만, 네트워크 복사나 오래된 도구에서는 `--sparse` 같은 옵션을 챙겨야 해요.

## 5. 씬 프로비저닝: 약속은 크게, 할당은 쓸 때

**씬 프로비저닝**(thin provisioning)은 볼륨에 **약속한 크기**(가상 크기)만큼 공간을 미리 잡지 않고, **실제로 쓸 때** 블록을 붙이는 방식이에요. 반대는 처음부터 다 잡는 **씩**(thick) 프로비저닝이에요.

| 구현 | 단위 | 장부 |
|---|---|---|
| sparse 파일 (raw 이미지) | 파일시스템 블록 (대개 4KiB) | 파일시스템의 extent 정보 |
| qcow2 | 클러스터 (기본 64KiB) | qcow2의 L1/L2 테이블과 refcount |
| LVM-thin | 청크 (64KiB~1GiB) | thin pool 메타데이터 B-트리 |
| ZFS zvol (`sparse`) | 레코드/블록 | ZFS 블록 포인터 트리 |
| Ceph RBD | 객체 (기본 4MiB) | 객체가 있나 없나 |

모두 본질은 SSD의 FTL과 같아요. **"가상 주소 → 실제 위치" 장부를 두고, 없으면 할당한다.** 그리고 모두 같은 약점이 있어요. **게스트가 지운 걸 모르면 공간을 돌려받지 못해요.** 그래서 씬 디스크는 시간이 지나면 최대 크기까지 부풀어요. 해결책도 똑같이 discard예요.

### 과할당(overcommit)의 위험

씬 프로비저닝의 진짜 이점은 **과할당**이에요. 1TB 풀에 100GB 디스크 20개(약속 2TB)를 만들 수 있어요. 다들 절반도 안 쓸 테니까요. 이건 [B23] 리눅스 메모리 관리의 메모리 overcommit과 똑같은 도박이에요.

| | 메모리 overcommit | 스토리지 과할당 |
|---|---|---|
| 약속 | `malloc` 성공 | 디스크 생성 성공 |
| 실제 할당 | 처음 건드릴 때 | 처음 쓸 때 |
| 바닥나면 | OOM killer가 프로세스 하나를 죽임 | 풀 전체의 **쓰기가 실패**. 그 풀을 쓰는 **모든** 볼륨이 I/O 에러 |

스토리지 쪽이 더 나빠요. 희생자를 하나 고르지 않고, 풀을 쓰는 모두가 동시에 쓰기 에러를 받아요. 게스트 파일시스템은 쓰기 도중 에러를 받으면 읽기 전용으로 바뀌거나 망가질 수 있어요. 그래서 과할당한 씬 풀은 **사용률 감시**가 필수예요.

## 6. discard가 가상 디스크를 뚫고 내려가는 길

가상화에서는 "이 범위는 안 써요"라는 정보가 **여러 층**을 지나야 해요. 한 층이라도 막히면 거기서 끝나요.

![discard가 게스트 파일시스템에서 물리 SSD까지 내려가는 경로](assets/B24-ssd-thin-provisioning/discard-path.png)

| 층 | 하는 일 | 막히는 경우 |
|---|---|---|
| 게스트 파일시스템 | `fstrim`이나 `discard` 마운트 옵션으로 빈 범위를 알림 | 게스트가 디스크를 discard 미지원으로 봄 |
| 게스트 드라이버 | virtio-scsi UNMAP / virtio-blk DISCARD로 virtqueue에 넣음 | |
| QEMU (가상 디스크 장치) | 요청을 받아 블록 계층으로 넘김 | **discard 옵션이 꺼져 있으면** 무시 |
| 이미지 형식 (qcow2) | 클러스터를 해제하고 refcount를 내림 | |
| 호스트 저장소 | 파일이면 **hole punch**, 블록 장치면 **BLKDISCARD** | 파일시스템·장치가 미지원 |
| 씬 계층 (LVM-thin, ZFS, RBD) | 장부에서 매핑을 지우고 공간 반환 | 단위(청크)보다 작은 조각은 반환 못 함 |
| 물리 SSD | FTL이 페이지를 무효로 표시 | 하드웨어 RAID 컨트롤러가 TRIM을 안 넘기는 경우 등 |

마지막 줄이 재미있어요. 씬 계층이 SSD 위에 있으면, 씬 계층도 공간을 돌려받으면서 **아래 SSD에도 discard를 다시 보낼 수 있어요.** 게스트의 한 번의 `fstrim`이 씬 풀 공간 반환과 SSD 쓰기 증폭 감소를 동시에 이뤄요.

반대 방향의 요령도 있어요. 게스트가 0으로 가득 찬 데이터를 쓰면(예: 전체 포맷), QEMU가 이를 알아채서 실제 쓰기 대신 "이 범위는 0" 요청으로 바꾸고, discard가 켜져 있으면 공간 반환으로까지 바꿀 수 있어요. 0을 쓰는 동작이 씬 디스크를 부풀리지 않게 하는 장치예요.

## 대가: 씬 프로비저닝과 discard의 손익

| 선택 | 얻는 것 | 잃는 것 |
|---|---|---|
| 씬 프로비저닝 | 공간 효율, 과할당, 스냅샷·클론과 같은 장부 | 처음 쓸 때 할당 비용, 꽉 차면 **모두가** 에러 |
| 씩 프로비저닝 | 공간이 보장됨, 할당 비용 없음 | 안 쓰는 공간도 묶임 |
| discard 켜기 | 공간 반환, SSD 쓰기 증폭과 수명 개선 | discard 자체도 I/O. 돌려받은 곳에 다시 쓰면 할당 비용을 또 치름 |
| 온라인 discard | 즉시 반환 | 삭제가 많은 워크로드에서 지연 |
| 주기적 fstrim | 부담을 한 번에 몰아서 처리 | 반환이 늦음 |

## 가상화와의 연결

| 이 글의 개념 | 본편에서 다시 나오는 곳 |
|---|---|
| 씬 프로비저닝 = 장부, 과할당 위험 | [16] 스냅샷을 지원하는 스토리지는 모두 씬 프로비저닝도 지원해요. 씬 스토리지가 꽉 차면 **모든 게스트가 I/O 에러**라는 경고가 바로 5절의 이야기예요 |
| 청크 단위 반환, 쓰기 증폭 | [17] LVM-thin은 discard가 **청크 전체**를 덮어야 반환해요. 청크 크기와 ZFS `volblocksize`가 각자의 쓰기 증폭을 좌우해요. 메타데이터 고갈은 데이터 고갈보다 나빠요 |
| sparse, 예약 | [17] ZFS `sparse` 속성은 zvol의 공간 예약(refreservation)을 끄는 것, 즉 씬 프로비저닝을 켜는 거예요 |
| discard 경로 전체 | [18] Proxmox 디스크 옵션 `discard=on`이 QEMU 층의 문을 열어요. 이미지 형식 층(qcow2 클러스터 해제), protocol 층(hole punch / BLKDISCARD)이 6절의 표 그대로예요 |
| 게스트에게 SSD라고 알리기 | [18] `ssd=1`은 게스트가 "회전하지 않는 디스크"로 보게 해서 TRIM을 보내도록 유도해요. 실제 저장소가 SSD일 필요는 없어요 |
| 0 쓰기 감지 | [18] `detect_zeroes`가 6절 끝의 요령이에요 |
| 씬 + discard가 필요한 임시 공간 | [26] fleecing 이미지는 백업 동안만 잠깐 쓰고 버려요. 그래서 문서가 **씬 프로비저닝과 discard를 지원하는 빠른 로컬 스토리지**를 권해요 |

## 직접 확인해 보기

평범한 리눅스 머신이나 Proxmox 노드에서 해 볼 수 있어요.

```bash
# 1) 내 디스크가 discard를 지원하나
lsblk --discard
#   → DISC-GRAN(discard 단위), DISC-MAX(한 번에 보낼 수 있는 최대)가 0이 아니면 지원해요.
#     VM 안에서 보면, Proxmox discard=on일 때만 0이 아니게 보여요.

# 2) 회전 디스크인가 (게스트 안에서 ssd=1 효과 확인)
cat /sys/block/sda/queue/rotational
#   → 0이면 SSD처럼(비회전), 1이면 HDD처럼 보이는 거예요.

# 3) 주기적 TRIM이 켜져 있나, 수동으로 돌려 보기
systemctl status fstrim.timer
sudo fstrim -av
#   → 마운트 지점마다 "/: 12.3 GiB (...) trimmed" 형태로 알린 양이 나와요.

# 4) sparse 파일 만들고 논리 크기와 실제 크기 비교
truncate -s 1G /tmp/sparse.img
ls -lh /tmp/sparse.img ; du -h /tmp/sparse.img
dd if=/dev/urandom of=/tmp/sparse.img bs=1M count=100 conv=notrunc
du -h /tmp/sparse.img      # → 약 100M로 늘어요
fallocate --punch-hole --offset 0 --length 50M /tmp/sparse.img
du -h /tmp/sparse.img      # → 약 50M로 줄어요 (구멍을 뚫었으니까)
rm /tmp/sparse.img
```

Proxmox 노드에서는 씬 풀이 실제로 돌려받는지 봐요.

```bash
# 5) LVM-thin 사용률 (Data%, Meta% 열)
lvs -o lv_name,lv_size,data_percent,metadata_percent pve

# 6) qcow2/raw 이미지의 논리 크기와 실제 크기
qemu-img info /var/lib/vz/images/100/vm-100-disk-0.qcow2
#   → virtual size(약속)와 disk size(실제 할당)가 따로 나와요.

# 7) SSD의 남은 수명 (smartmontools 필요)
smartctl -a /dev/nvme0n1 | grep -i -E 'percentage used|data units written'
#   → NVMe는 Percentage Used(수명 소모율), Data Units Written(누적 기록량)을 보여 줘요.
```

게스트 안에서 큰 파일을 지우고 `fstrim -av`를 돌린 뒤 5)를 다시 보면, `discard=on`인 디스크는 `Data%`가 줄어들어요.

## 정리

- NAND 플래시는 **쓰는 단위(페이지)가 작고 지우는 단위(블록)가 커서** 덮어쓰기를 못 해요. SSD의 FTL은 늘 새 자리에 쓰고 표를 고치며, GC가 유효 페이지를 옮기는 만큼 **쓰기 증폭**이 생겨요.
- **TRIM/discard**는 "이 범위는 보관할 필요 없음"이라는 힌트예요. 이게 없으면 지운 데이터도 유효하다고 믿고 계속 옮겨요.
- **sparse 파일**, qcow2, LVM-thin, ZFS, RBD는 모두 "쓸 때 할당하는 장부"를 가진 **씬 프로비저닝**이고, 같은 이유로 discard가 있어야 공간을 돌려받아요.
- 과할당한 씬 풀이 꽉 차면 희생자 하나가 아니라 **모든 볼륨이 쓰기 에러**를 받아요.
- 가상화에서 discard는 게스트 파일시스템 → virtio → QEMU → 이미지 형식 → 씬 계층 → SSD까지 **모든 층이 통과시켜야** 효과가 있어요.

## 더 읽을거리

- 리눅스 man 페이지: `fstrim(8)`, `fallocate(1)`, `fallocate(2)`, `lseek(2)`(SEEK_HOLE/SEEK_DATA)
- 리눅스 커널 문서 *Documentation/admin-guide/device-mapper/thin-provisioning.rst*
- QEMU 문서, 블록 장치 옵션의 `discard`, `detect-zeroes`
- X.-Y. Hu 외, *Write Amplification Analysis in Flash-Based Solid State Drives*, SYSTOR 2009
- NVM Express Base Specification, Dataset Management 명령 절

## 관련 글

- [16] Proxmox 스토리지의 사고방식: storage.cfg와 볼륨 ID
- [17] LVM-thin vs ZFS: 같은 씬 프로비저닝, 다른 철학
- [18] VM 디스크 I/O는 어디를 거쳐 갈까: cache, aio, iothread 해부
- [26] VM을 끄지 않고 백업하는 원리: vzdump 해부
- [B07] RAID와 이레이저 코딩
- [B08] 블록 장치, 파일시스템, 마운트, Copy-on-Write
- [B21] LVM과 device-mapper: PV, VG, LV, thin pool
- [B23] 리눅스 메모리 관리: 페이지 캐시, 스왑, OOM, MemAvailable
