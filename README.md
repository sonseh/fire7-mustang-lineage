# LineageOS 24.0 for the Fire 7 (2019, 9th gen, mustang)

**English** | [한국어](README.ko.md)

**Unofficial LineageOS 24.0 (Android 17)** for the Amazon Fire 7 2019 (9th generation, codename mustang). The builds are in the **Releases** of this repository.

**Release builds** are the ones marked **Latest** in the Releases: 24.0-20261210 was the first, and 24.0-20261213 is the newest. The test builds m2 to m6 and 24.0-20261211 are pre-releases. Test builds m5 and m6 booted fully on a tester's Fire 7, and most of the hardware works (see Status). Install a build only if you can go back with a TWRP backup.

This port is based on the [LineageOS 24.0 port for the Fire HD 8 2018 (karnak)](https://github.com/sonseh/fire-hd8-karnak-lineage), which has the same chip (MediaTek MT8163), the same kernel base and the same generation of Fire OS blobs. The mustang hardware parts (panel, touch, cameras, thermal table, device trees) come from GuestyMC's LineageOS 18.1 port and Amazon's Fire 7 source release.

## Status

TNTMusic5757 tested the test builds m5 and m6 on a Fire 7 and reported the results in the XDA thread (posts #23, #24 and #27). The 24.0-20261211 pre-release also boots on the tester's Fire 7, and charging control and battery information work (post #4 in the Fire 7 thread). On 24.0-20261212, Bluetooth, file transfer (MTP), adb and 2.4 GHz Wi-Fi work, and videos and scrolling show no flashes (post #6).

- **Works:** boot and setup, display and touch, audio playback, video playback up to 720p, microphone, camera, Wi-Fi, Bluetooth and Bluetooth audio, USB data and charging, and the accelerometer. The system animations were mostly smooth, which points to working graphics acceleration.
- **Fixed in m6:** on m5, apps that need more than about 300 MB of RAM were closed, because of a low memory killer setting copied from the karnak port. On m6, apps stay open as long as there is memory for them. The release builds have the same fix.
- **Fixed in 24.0-20261213:** the Updater could download and check an update but not install it (SELinux label of `/cache/recovery`). The first upload of 24.0-20261213 (morning of 13 December) did not fix this; it was replaced the same evening by an upload that does. Updates also removed Google apps such as MindTheGapps, because TWRP 3.2.3 has no `/product`; installing the replacement upload already keeps them. Wi-Fi networks that offer the PSK-SHA256 key type, as some routers do with PMF or in WPA2/WPA3 mixed mode, were refused, because the Fire OS Wi-Fi driver connects only with plain PSK or IEEE 802.1X. None of these fixes has been tried on a Fire 7 yet. The Updater and Google apps fixes passed a test on the Fire HD 8 build with the same TWRP.
- **Not tested yet:** Bluetooth keyboard and mouse, and updates through the Updater. Anything not listed here is unknown.

Other things to know:

- The Fire 7 has only **1 GB of RAM**, so Android 17 is slow on it. The first boot took 3 to 4 minutes; later boots are faster.
- The vendor blobs come from Fire OS 7.3.2.9 for the Fire 7, including the Wi-Fi and Bluetooth kernel modules. Six display and video libraries are the karnak ones, because they have to match the kernel's drivers. See the release notes.
- Google Play services are not included. Since 24.0-20261212 the kernel has EROFS, which Google apps packages such as MindTheGapps 17 need. Google apps have not been tried on a Fire 7, which has only 1 GB of RAM.

## Before you install

- You need an **unlocked bootloader and TWRP** (amonet for mustang, see the Fire 7 2019 unlock thread on XDA). This repository has no unlock tools and no TWRP.
- **Make a TWRP backup first** (Boot, System, Vendor and Data), and copy it to a PC. That is the way back if a build does not boot.
- Coming from Fire OS or another ROM, you **must wipe your data**. Copy important files to a PC first. Coming from Fire OS, use **Wipe → Format Data**: Fire OS encrypts the data partition, and LineageOS cannot mount it otherwise. Format Data also erases internal storage.
- These are unofficial builds signed with the AOSP test-keys. Use them at your own risk.

## Install

1. Boot into TWRP and make the backup above.
2. In **Wipe → Advanced Wipe**, wipe Dalvik/ART Cache, Cache and Data. Coming from Fire OS, use **Wipe → Format Data** instead (see above).
3. Copy the ROM zip to the tablet and install it with **Install**. Or turn on **Advanced → ADB Sideload** and run `adb sideload lineage-24.0-<date>-UNOFFICIAL-mustang.zip` on the PC.
4. **Reboot → System**. The first boot can take 5 to 10 minutes.

The ROM zip writes only the boot, system and vendor partitions. TWRP (recovery) stays.

To go from one build to a newer one, install the newer zip in TWRP the same way, but without the wipe: all builds are signed with the same keys, so your data stays. The release notes say when a wipe is needed.

**Updates:** release builds from 24.0-20261210 on check this repository's OTA list, so later releases will appear in **Settings → System → Updater**. In 24.0-20261212 and older, and in the first upload of 24.0-20261213, the Updater can fail at the install step, so install 24.0-20261213 in TWRP, or clear the cache partition in TWRP first (Wipe → Advanced Wipe, tick only Cache). Installing through the Updater has not been tried on a Fire 7 yet. Test builds are not in the OTA list. If you use **Install local update** instead, keep the screen on and stay in the Updater until “Update imported” appears: the import stops when the screen turns off or you leave the app.

## adb

- **Release builds:** USB debugging is off by default. If you need it, turn it on in **Settings → System → Developer options** (tap **Build number** in **About tablet** 7 times first). Each computer has to be allowed on the tablet. Rooted debugging (`adb root`) is off as well; it can be turned on in Developer options, as on official LineageOS builds.
- **Test builds** are debug builds, so problems can be read out even when the screen stays black: adb is on from the start and **accepts any computer without asking**, and `adb root` works. Do not use a test build as your daily tablet, and do not connect it to computers you do not trust.

## Sending logs

If the tablet boots (or keeps restarting) and the PC sees it in `adb devices` (on a release build, turn on USB debugging first):

```
adb logcat -b all -d > logcat.txt
adb logcat -b kernel -d > kernel.txt
adb shell getprop > props.txt
```

If adb never sees it, wait 5 minutes, then get into TWRP. If you can, go there from a restart, not from a full power-off: a power-off clears the logs below. In TWRP, run:

```
adb pull /sys/fs/pstore pstore
adb shell cat /proc/last_kmsg > last_kmsg.txt
```

One of the two may be empty; that is fine.

Send the files (zipped) together with what you saw on the screen: boot logo only, boot animation, setup screen, and so on.

## Source code

Each release comes with its GPL sources.

- `sources-*-mustang.zip`: the source changes in that build, as `git format-patch` patches for each project. `PROJECTS.tsv` lists the original repository and base commit of each one, and `HOW-TO-APPLY.txt` explains how the vendor blobs were made.
- `kernel-amazon-mustang-*.tar.xz`: the full kernel source used for the build.
- The Amazon/MediaTek blobs and prebuilt kernel modules in the vendor image are not built from these sources. Their GPL source is on Amazon's Fire tablet source code page (Fire 7, 9th generation).

## Credits

- The LineageOS project.
- The [mt8163](https://github.com/mt8163) team and contributors (488315, bengris32, R0rt1z2 and others) for the karnak device, kernel, vendor and hardware trees this port is based on.
- GuestyMC for the LineageOS 18.1 mustang port, where the mustang kernel and device parts come from.
- k4y0z and xyz\` for amonet.
- The testers on XDA.
