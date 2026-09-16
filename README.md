# GAPD-7500 OpenWrt

LG U+ GAPD-7500용 OpenWrt 포팅 저장소입니다.
공식 OpenWrt 소스에 GAPD-7500 지원 패치를 적용해 빌드하며, 실제 기기에서
initramfs RAM 부팅과 NAND 설치까지 확인했습니다.

현재 확인한 기기는 Davolink GAPD-7500, 순정 펌웨어 1.06.08입니다.
보드 리비전이나 파티션 구성이 다를 수 있으므로 **UART와 원본 MTD 백업 없이
factory 이미지를 쓰지 마세요.**

## 현재 상태

| 항목 | 상태 |
|---|---|
| 부팅/루트 파일시스템 | NAND 자동 부팅, SquashFS + UBIFS overlay 확인 |
| LAN1 / LuCI / SSH | 정상 통신 확인 |
| 방화벽 | firewall4/nftables 규칙 로드 확인 |
| 2.4/5 GHz Wi-Fi | ath11k, 두 PHY와 AP 인터페이스 생성 확인. 외부 클라이언트 연결은 미확인 |
| LED | sysfs 제어 확인 |
| USB / LAN2 / WAN / 버튼 | 컨트롤러·PHY·드라이버 인식까지만 확인, 실제 사용 시험은 일부 미완료 |
| sysupgrade | 의도적으로 차단 |
| 순정 복귀 | 원본 슬롯 보존 및 복귀 스크립트 준비, 실제 복귀 부팅은 미확인 |

부팅 초기에 `nss_crypto_clk_src` 관련 커널 경고가 한 번 발생합니다. 현재까지
확인한 기능에는 영향을 주지 않았지만 해결된 문제는 아닙니다.
전체 시험 결과는 [기능 시험표](docs/14-custom-build-test-report.md)를 참고하세요.

## 이미지

사용하는 이미지는 두 종류입니다.

- `...initramfs-uImage.itb`: NAND에 쓰기 전에 RAM에서 시험 부팅하는 이미지
- `...squashfs-factory.ubi`: RAM 부팅과 파티션 구성을 확인한 뒤 비활성 rootfs 슬롯에 쓰는 이미지

`sysupgrade.bin`은 현재 지원하지 않습니다. factory UBI는 순정 웹 업그레이드
화면에 넣는 파일도 아닙니다.

배포된 파일을 사용할 때는 함께 제공되는 `SHA256SUMS`와 해시를 먼저 비교하세요.

## 준비물

- 3.3 V TTL USB-UART 어댑터
- PC와 공유기를 직접 연결할 유선 LAN
- TFTP를 실행할 Windows 또는 Linux PC
- 기기에서 읽어 낸 원본 MTD 백업을 보관할 별도 저장 공간

UART는 GND, TX, RX 세 선만 연결합니다. 어댑터 TX는 공유기 RX로, 어댑터 RX는
공유기 TX로 교차 연결하고 VCC는 연결하지 않습니다. 콘솔 설정은 `115200 8N1`입니다.

## 설치 흐름

1. 순정 상태에서 모델, 펌웨어 버전, MTD/UBI 구성을 기록합니다.
2. 최소 `mtd0`부터 `mtd18`까지 PC로 백업하고 기기/PC 양쪽 SHA-256을 비교합니다.
3. UART에서 U-Boot 복구 진입이 되는지 확인합니다.
4. initramfs를 `0x44000000`에 TFTP로 올리고 `bootm 0x44000000#config@cp03-c1`로 RAM 부팅합니다.
5. 기본 주소 `192.168.1.1`에서 LAN, SSH, ART/caldata, 두 rootfs 슬롯을 다시 확인합니다.
6. factory UBI는 현재 사용하지 않는 슬롯에만 씁니다.
7. 새 슬롯을 수동 부팅해 확인한 다음에만 BOOTCONFIG를 전환합니다.

실제 기기에서 사용한 명령과 검증 과정은 아래 문서에 정리돼 있습니다.

- [RAM 부팅 기록](docs/12-official-openwrt-ram-boot.md)
- [영구 설치 기록](docs/13-persistent-openwrt-install.md)
- [백업/복구 조건](docs/08-backup-and-recovery.md)

`scripts/device`의 쓰기 스크립트에는 시험 기기 기준의 안전장치가 들어 있습니다.
다른 GAPD-7500에서 해시 오류로 멈추면 우회하지 말고 백업과 파티션 배치를 먼저
확인하세요. 현재는 RAM 부팅까지를 공통 절차로 보고, NAND 설치는 기기별 검증이
필요한 단계로 봅니다.

## 직접 빌드하기

WSL2에서는 Linux 파일시스템에서 빌드하는 것을 권합니다.

```bash
./scripts/build/build-openwrt-gapd-7500.sh
```

결과는 `artifacts/openwrt-gapd-7500-release`에 생성됩니다. 스크립트는 FIT/BDF와
파티션 크기를 검사하고 이미지 크기와 SHA-256을 출력합니다. GitHub Actions에서도
같은 빌드 스크립트를 사용합니다.

자세한 빌드 기준은 [docs/06-openwrt-build.md](docs/06-openwrt-build.md)를 참고하세요.

## 추가 문서

Windows에서 기존 네트워크와 주소가 겹치는 특수한 경우의 도구와 사용법은
[`scripts/windows/README.md`](scripts/windows/README.md)에 따로 정리돼 있습니다.
숨겨진 순정 웹 경로와 보안 점검 기록은
[`docs/11-hidden-web-and-security-audit.md`](docs/11-hidden-web-and-security-audit.md)에 있습니다.

초기 포팅 때 LiBwrt의 IPQ60xx 작업을 참고했습니다. 현재 이미지는 공식 OpenWrt
트리의 고정 커밋에 이 저장소의 GAPD-7500 패치를 적용해 빌드합니다.
