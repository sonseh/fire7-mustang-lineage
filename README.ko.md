# Fire 7 (2019, 9세대, mustang)용 LineageOS 24.0

[English](README.md) | **한국어**

Amazon Fire 7 2019(9세대, 코드명 mustang)용 **비공식 LineageOS 24.0(Android 17)** 입니다. 빌드는 이 저장소의 **Releases**에 있습니다.

**정식 빌드**는 Releases에서 **Latest** 표시가 붙은 것입니다. 첫 정식 빌드는 24.0-20261210이고, 최신 정식 빌드는 24.0-20261213입니다. 시험 빌드 m2~m6과 24.0-20261211은 사전 출시(pre-release)입니다. 시험 빌드 m5와 m6는 테스터의 Fire 7에서 끝까지 부팅됐고, 하드웨어 대부분이 동작합니다(아래 상태 참고). TWRP 백업으로 되돌릴 수 있을 때만 설치해 주세요.

이 포트는 [Fire HD 8 2018(karnak)용 LineageOS 24.0 포트](https://github.com/sonseh/fire-hd8-karnak-lineage)를 바탕으로 합니다. 두 기기는 칩(MediaTek MT8163), 커널 기반, Fire OS 블롭 세대가 같습니다. mustang 고유 부분(화면 패널, 터치, 카메라, 발열 표, 디바이스 트리)은 GuestyMC의 LineageOS 18.1 포트와 Amazon의 Fire 7 소스 공개본에서 가져왔습니다.

## 상태

TNTMusic5757님이 시험 빌드 m5와 m6를 Fire 7에서 시험하고 XDA 스레드(23번, 24번, 27번 글)에 결과를 올려 주셨습니다. 24.0-20261211 사전 출시 빌드도 테스터의 Fire 7에서 부팅됐고, 충전 제어와 배터리 정보가 동작합니다(Fire 7 스레드 4번 글). 24.0-20261212에서는 블루투스, 파일 전송(MTP), adb, 2.4 GHz Wi-Fi가 동작하고, 동영상과 스크롤에서 화면 번쩍임이 없습니다(6번 글).

- **동작:** 부팅과 초기 설정, 화면과 터치, 소리 재생, 720p까지의 동영상 재생, 마이크, 카메라, Wi-Fi, 블루투스와 블루투스 오디오, USB 데이터와 충전, 가속도 센서. 시스템 애니메이션이 대체로 부드러워서 그래픽 가속도 동작하는 것으로 보입니다.
- **m6에서 고침:** m5에서는 램을 약 300MB 넘게 쓰는 앱이 종료됐습니다. 원인은 karnak 포트에서 가져온 저메모리 킬러 설정이었습니다. m6에서는 메모리가 남아 있는 동안 앱이 계속 열려 있습니다. 정식 빌드에도 같은 수정이 들어 있습니다.
- **24.0-20261213에서 고침:** 업데이터가 업데이트를 내려받고 검사까지 했지만 설치하지 못했습니다(`/cache/recovery`의 SELinux 라벨 문제). 또 PSK-SHA256 키 방식을 알리는 Wi-Fi 네트워크에 연결이 거부됐습니다. 일부 공유기는 PMF를 켜거나 WPA2/WPA3 혼합 모드를 쓰면 이 방식을 알리는데, Fire OS Wi-Fi 드라이버는 일반 PSK나 IEEE 802.1X로만 연결합니다. 업데이터 문제는 24.0-20261213의 첫 업로드(12월 13일 오전)로는 고쳐지지 않았고, 같은 날 저녁 이를 고친 업로드로 대체했습니다. 또 TWRP 3.2.3에 `/product`가 없어서 업데이트할 때마다 MindTheGapps 같은 Google 앱이 지워졌는데, 대체 업로드를 설치할 때부터 유지됩니다. 이 수정들은 아직 Fire 7에서 시험하지 않았습니다. 업데이터와 Google 앱 수정은 같은 TWRP를 쓰는 Fire HD 8 빌드에서 시험을 통과했습니다.
- **아직 시험하지 않음:** 블루투스 키보드와 마우스, 업데이터를 통한 업데이트. 여기에 없는 것은 아직 모릅니다.

그 밖에 알아 둘 점:

- Fire 7은 **RAM이 1 GB**뿐이라 Android 17이 느립니다. 첫 부팅은 3~4분 걸렸고, 그다음 부팅은 더 빠릅니다.
- vendor 블롭은 Wi-Fi와 블루투스 커널 모듈을 포함해 Fire 7용 Fire OS 7.3.2.9에서 가져왔습니다. 디스플레이·동영상 라이브러리 6개는 커널의 드라이버와 맞아야 해서 karnak 것을 씁니다. 자세한 내용은 릴리스 노트에 있습니다.
- Google Play 서비스는 들어 있지 않습니다. 24.0-20261212부터 커널에 EROFS가 들어 있어, MindTheGapps 17 같은 Google 앱 패키지에 필요한 조건은 갖췄습니다. 다만 Fire 7에서 Google 앱을 써 본 적은 없고, 이 기기는 램이 1GB뿐입니다.

## 설치 전에

- **부트로더 잠금 해제와 TWRP**가 필요합니다(mustang용 amonet, XDA의 Fire 7 2019 잠금 해제 글 참고). 이 저장소에는 잠금 해제 도구와 TWRP가 없습니다.
- **먼저 TWRP 백업을 만드세요**(Boot, System, Vendor, Data). 그리고 PC에 복사해 두세요. 빌드가 부팅하지 않을 때 되돌리는 방법입니다.
- Fire OS나 다른 ROM에서 넘어올 때는 **데이터를 반드시 지워야** 합니다. 중요한 파일은 먼저 PC에 복사해 두세요. Fire OS에서 넘어올 때는 **Wipe → Format Data**를 하세요. Fire OS는 데이터 파티션을 암호화하므로 이렇게 하지 않으면 LineageOS가 마운트하지 못합니다. Format Data를 하면 내부 저장소도 지워집니다.
- AOSP test-keys로 서명한 비공식 빌드입니다. 사용 책임은 본인에게 있습니다.

## 설치

1. TWRP로 부팅해서 위의 백업을 만듭니다.
2. **Wipe → Advanced Wipe**에서 Dalvik/ART Cache, Cache, Data를 지웁니다. Fire OS에서 넘어올 때는 대신 **Wipe → Format Data**를 합니다(위 참고).
3. ROM zip을 태블릿에 복사해 **Install**로 설치합니다. 또는 **Advanced → ADB Sideload**를 켜고 PC에서 `adb sideload lineage-24.0-<날짜>-UNOFFICIAL-mustang.zip`을 실행합니다.
4. **Reboot → System**. 첫 부팅은 5~10분 걸릴 수 있습니다.

ROM zip은 boot, system, vendor 파티션만 씁니다. TWRP(리커버리)는 그대로 남습니다.

새 빌드로 올릴 때는 새 zip을 같은 방법으로 TWRP에서 설치하되, 지우기는 하지 않습니다. 모든 빌드가 같은 키로 서명돼 있어서 데이터가 남습니다. 지워야 할 때는 릴리스 노트에 적습니다.

**업데이트:** 24.0-20261210부터의 정식 빌드는 이 저장소의 OTA 목록을 확인하므로, 이후 정식 빌드가 **설정 → 시스템 → 업데이터**에 나타납니다. 24.0-20261212 이하와 24.0-20261213 첫 업로드의 업데이터는 설치 단계에서 실패할 수 있으니, 24.0-20261213은 TWRP로 설치하거나 먼저 TWRP에서 캐시 파티션을 지워 주세요(Wipe → Advanced Wipe에서 Cache만 체크). 업데이터를 통한 설치는 아직 Fire 7에서 시험하지 않았습니다. 시험 빌드는 OTA 목록에 올리지 않습니다. 대신 **Install local update**(로컬 업데이트 설치)를 쓸 때는 ‘Update imported’가 뜰 때까지 화면을 켜 둔 채 업데이터에 머물러 주세요. 화면이 꺼지거나 앱을 벗어나면 가져오기가 멈춥니다.

## adb

- **정식 빌드:** USB 디버깅이 기본으로 꺼져 있습니다. 필요하면 **설정 → 시스템 → 개발자 옵션**에서 켜세요(먼저 **태블릿 정보**에서 **빌드 번호**를 7번 누릅니다). 컴퓨터마다 태블릿에서 허용해야 합니다. 루팅된 디버깅(`adb root`)도 꺼져 있으며, 공식 LineageOS 빌드처럼 개발자 옵션에서 켤 수 있습니다.
- **시험 빌드**는 디버그 빌드라서, 화면이 검게 남아 있어도 문제를 읽어 낼 수 있습니다. adb가 처음부터 켜져 있고 **어느 컴퓨터든 묻지 않고 받아들이며**, `adb root`도 됩니다. 시험 빌드를 일상용 태블릿으로 쓰지 말고, 믿을 수 없는 컴퓨터에 연결하지 마세요.

## 로그 보내기

태블릿이 부팅되거나(또는 계속 다시 시작되거나) PC의 `adb devices`에 보이면(정식 빌드에서는 먼저 USB 디버깅을 켜세요):

```
adb logcat -b all -d > logcat.txt
adb logcat -b kernel -d > kernel.txt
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
