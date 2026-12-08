# LineageOS 24.0 for the Fire 7 (2019, 9th gen, mustang)

**English** | [한국어](README.ko.md)

**Unofficial LineageOS 24.0 (Android 17)** for the Amazon Fire 7 2019 (9th generation, codename mustang). The builds are in the **Releases** of this repository.

**These are test builds. They have not been run on a Fire 7 yet.** The first ones may not boot. Install them only if you can go back with a TWRP backup.

This port is based on the [LineageOS 24.0 port for the Fire HD 8 2018 (karnak)](https://github.com/sonseh/fire-hd8-karnak-lineage), which has the same chip (MediaTek MT8163), the same kernel base and the same generation of Fire OS blobs. The mustang hardware parts (panel, touch, cameras, thermal table, device trees) come from GuestyMC's LineageOS 18.1 port and Amazon's Fire 7 source release.

## Status

Nothing is confirmed on a device yet. Things to watch:

- The Fire 7 has only **1 GB of RAM**. Android 17 may be slow, and apps may be closed often.
- The **microphone** does not work in the 18.1 port either. The karnak build fixed a related audio routing problem, so it may work here, but it is not known.
- The vendor blobs come from Fire OS 7.3.2.9 for the Fire 7. Twelve of them (Wi-Fi and Bluetooth kernel modules, display composer, video codecs) are the karnak ones, because they have to match the kernel. See the release notes.
- Google Play services are not included.

## Before you install

- You need an **unlocked bootloader and TWRP** (amonet for mustang, see the Fire 7 2019 unlock thread on XDA). This repository has no unlock tools and no TWRP.
- **Make a TWRP backup first** (Boot, System, Vendor and Data), and copy it to a PC. That is the way back if a test build does not boot.
- Coming from Fire OS or another ROM, you **must wipe your data**. Copy important files to a PC first.
- These are unofficial builds signed with the AOSP test-keys. Use them at your own risk.

## Install

1. Boot into TWRP and make the backup above.
2. In **Wipe → Advanced Wipe**, wipe Dalvik/ART Cache, Cache and Data.
3. Copy the ROM zip to the tablet and install it with **Install**. Or turn on **Advanced → ADB Sideload** and run `adb sideload lineage-24.0-<date>-UNOFFICIAL-mustang.zip` on the PC.
4. **Reboot → System**. The first boot can take 5 to 10 minutes.

The ROM zip writes only the boot, system and vendor partitions. TWRP (recovery) stays.

Test builds have no OTA updates. Install a newer test build in TWRP the same way. Going from one test build to the next usually keeps your data; the release notes say when a wipe is needed.

## Test builds and adb

The test builds are debug builds, so problems can be read out even when the screen stays black:

- adb is on from the start and **accepts any computer without asking**, and `adb root` works. Do not use a test build as your daily tablet, and do not connect it to computers you do not trust.
- Later builds for daily use will have adb off by default, like the karnak releases.

## Sending logs

If the tablet boots (or keeps restarting) and the PC sees it in `adb devices`:

```
adb root
adb logcat -b all -d > logcat.txt
adb shell dmesg > dmesg.txt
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
