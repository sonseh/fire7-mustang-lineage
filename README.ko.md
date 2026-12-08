# Fire 7 (2019, 9세대, mustang)용 LineageOS 24.0

[English](README.md) | **한국어**

Amazon Fire 7 2019(9세대, 코드명 mustang)용 **비공식 LineageOS 24.0(Android 17)** 입니다. 빌드는 이 저장소의 **Releases**에 있습니다.

**시험용 빌드이며, 아직 Fire 7 실기기에서 실행해 보지 않았습니다.** 처음 빌드들은 부팅하지 않을 수도 있습니다. TWRP 백업으로 되돌릴 수 있을 때만 설치해 주세요.

이 포트는 [Fire HD 8 2018(karnak)용 LineageOS 24.0 포트](https://github.com/sonseh/fire-hd8-karnak-lineage)를 바탕으로 합니다. 두 기기는 칩(MediaTek MT8163), 커널 기반, Fire OS 블롭 세대가 같습니다. mustang 고유 부분(화면 패널, 터치, 카메라, 발열 표, 디바이스 트리)은 GuestyMC의 LineageOS 18.1 포트와 Amazon의 Fire 7 소스 공개본에서 가져왔습니다.

## 상태

아직 실기기에서 확인한 것은 없습니다. 지켜볼 점:

- Fire 7은 **RAM이 1 GB**뿐입니다. Android 17이 느릴 수 있고, 앱이 자주 종료될 수 있습니다.
- **마이크**는 18.1 포트에서도 동작하지 않습니다. karnak 빌드에서 관련된 소리 경로 문제를 고쳤으므로 여기서는 될 수도 있지만, 아직 모릅니다.
- vendor 블롭은 Fire 7용 Fire OS 7.3.2.9에서 가져왔습니다. 그중 12개(Wi-Fi와 블루투스 커널 모듈, 화면 합성기, 동영상 코덱)는 커널과 맞아야 해서 karnak 것을 씁니다. 자세한 내용은 릴리스 노트에 있습니다.
- Google Play 서비스는 들어 있지 않습니다.

## 설치 전에

- **부트로더 잠금 해제와 TWRP**가 필요합니다(mustang용 amonet, XDA의 Fire 7 2019 잠금 해제 글 참고). 이 저장소에는 잠금 해제 도구와 TWRP가 없습니다.
- **먼저 TWRP 백업을 만드세요**(Boot, System, Vendor, Data). 그리고 PC에 복사해 두세요. 시험 빌드가 부팅하지 않을 때 되돌리는 방법입니다.
- Fire OS나 다른 ROM에서 넘어올 때는 **데이터를 반드시 지워야** 합니다. 중요한 파일은 먼저 PC에 복사해 두세요.
- AOSP test-keys로 서명한 비공식 빌드입니다. 사용 책임은 본인에게 있습니다.

## 설치

1. TWRP로 부팅해서 위의 백업을 만듭니다.
2. **Wipe → Advanced Wipe**에서 Dalvik/ART Cache, Cache, Data를 지웁니다.
3. ROM zip을 태블릿에 복사해 **Install**로 설치합니다. 또는 **Advanced → ADB Sideload**를 켜고 PC에서 `adb sideload lineage-24.0-<날짜>-UNOFFICIAL-mustang.zip`을 실행합니다.
4. **Reboot → System**. 첫 부팅은 5~10분 걸릴 수 있습니다.

ROM zip은 boot, system, vendor 파티션만 씁니다. TWRP(리커버리)는 그대로 남습니다.

시험 빌드에는 OTA 업데이트가 없습니다. 새 시험 빌드도 같은 방법으로 TWRP에서 설치합니다. 시험 빌드끼리 넘어갈 때는 보통 데이터가 남고, 지워야 할 때는 릴리스 노트에 적습니다.

## 시험 빌드와 adb

시험 빌드는 디버그 빌드라서, 화면이 검게 남아 있어도 문제를 읽어 낼 수 있습니다.

- adb가 처음부터 켜져 있고 **어느 컴퓨터든 묻지 않고 받아들이며**, `adb root`도 됩니다. 시험 빌드를 일상용 태블릿으로 쓰지 말고, 믿을 수 없는 컴퓨터에 연결하지 마세요.
- 나중에 나올 일상용 빌드는 karnak 릴리스처럼 adb가 기본으로 꺼져 있습니다.

## 로그 보내기

태블릿이 부팅되거나(또는 계속 다시 시작되거나) PC의 `adb devices`에 보이면:

```
adb root
adb logcat -b all -d > logcat.txt
adb shell dmesg > dmesg.txt
adb shell getprop > props.txt
```

adb에 전혀 보이지 않으면 5분 기다린 뒤 TWRP로 들어갑니다. 할 수 있다면 완전히 끄지 말고 다시 시작하면서 들어가세요. 전원을 완전히 끄면 아래 로그가 지워집니다. TWRP에서 실행합니다:

```
adb pull /sys/fs/pstore pstore
adb shell cat /proc/last_kmsg > last_kmsg.txt
```

둘 중 하나는 비어 있을 수 있습니다. 괜찮습니다.

파일을 zip으로 묶어서, 화면에서 본 것(부팅 로고만, 부팅 애니메이션, 설정 화면 등)과 함께 보내 주세요.

## 소스 코드

릴리스마다 GPL 소스가 함께 있습니다.

- `sources-*-mustang.zip`: 그 빌드에서 바꾼 소스입니다. 프로젝트별 `git format-patch` 패치이고, `PROJECTS.tsv`에 원본 저장소와 기준 커밋이 있습니다. `HOW-TO-APPLY.txt`에 vendor 블롭을 만든 방법이 있습니다.
- `kernel-amazon-mustang-*.tar.xz`: 빌드에 쓴 커널 전체 소스입니다.
- vendor 이미지의 Amazon/MediaTek 블롭과 미리 빌드된 커널 모듈은 이 소스로 빌드한 것이 아닙니다. 그 GPL 소스는 Amazon의 Fire 태블릿 소스 코드 페이지(Fire 7, 9세대)에 있습니다.

## 감사

- LineageOS 프로젝트.
- 이 포트의 바탕인 karnak 기기, 커널, vendor, hardware 트리를 만든 [mt8163](https://github.com/mt8163) 팀과 기여자들(488315, bengris32, R0rt1z2 등).
- mustang 커널과 기기 부분을 가져온 LineageOS 18.1 mustang 포트의 GuestyMC.
- amonet을 만든 k4y0z와 xyz\`.
- XDA의 테스터들.
