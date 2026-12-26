# Samsung Galaxy Note 10.1 Wi-Fi — GT-N8010 / GT-N8013

[December 25 experimental ROM, checksums and sources](https://github.com/html6405/android_device_samsung_n8010/releases/tag/lineage-23.2-20261225) · [Changelog](CHANGELOG.md)

Unofficial LineageOS 23.2 / Android 16 for the Galaxy Note 10.1 Wi-Fi. GT-N8010 and GT-N8013 share one ZIP. Only the GT-N8010 was physically tested. GT-N8000 and GT-N8020 require their own builds.

## December 25 update

This build fixes [rooted USB debugging](https://github.com/html6405/android_device_samsung_n8010/issues/5) and restores a short vibration when adjusting volume. To use root from an authorized computer, enable **Rooted debugging** in Developer options, run `adb root`, then use `adb unroot` and turn the option off when finished. The toggle controls ADB independently of KernelSU.

The update from build `1797809899` preserved the existing microG and Play Store system files on the test tablet. Back up your data before flashing. Verify the SHA-256, check the partition layout below, install the matching ZIP in TWRP and reboot into Android.

## Boot logo

After boot, the logo service checks the model and PARAM layout. If a change is required, it saves the original slot in `/data/vendor/param-logo/snapshot/` and verifies the updated image. Keep the backup before wiping data. From an authorized root shell, use `/vendor/bin/param.sh disable` to opt out or `/vendor/bin/param.sh restore` to restore the saved slot and disable future automatic writes.

## Build

Use the matching local platform forks, `n80xx-common`, `smdk4412-common`,
`kernel/samsung/smdk4412` and proprietary files in `vendor/samsung/n80xx` and
`vendor/samsung/smdk4412-common`. A separate `vendor/samsung/n8010` tree is optional;
the current configuration uses the shared vendor trees.

```sh
source build/envsetup.sh
lunch lineage_n8010-bp4a-userdebug
make -j8 bacon
```

`lineage.dependencies` supplies the dependency filename expected by roomservice.
The older `lineageos.dependencies` is retained for existing tooling.

## Differences from N8000

- Own `lineageos_n8010_defconfig`, based on the current N8000 config with the
  Samsung/XMM6262 modem, HSIC modem link, modem IRQ distribution and Phonet disabled.
  Broadcom GPS, Wi-Fi, Bluetooth and the common Android kernel options remain enabled.
- Wi-Fi-only product, no radio HAL declarations, no RIL packages or cpboot service.
  The common vendor compatibility rules exclude the modem blob for Wi-Fi products.
- Current HAL declarations, display and memory properties follow N8000;
  GPS keeps its service-local preload and receives GPS reset GPIO permissions.
- Existing N8010/N8013 identity and Wi-Fi overlays are retained.

## Partition layout

**A prepared 2 GiB SYSTEM partition is required before installing this ROM.**
For the separate partitioning step, see
[Exynos4 repartition releases](https://github.com/html6405/exynos4-repartition/releases)
and its [model-specific device support](https://github.com/html6405/exynos4-repartition#device-support).
Use only the checked N8010 profile; the project currently marks that profile
experimental. Do not apply N8000 partition boundaries to N8010. If the device
already has the required layout, do not repartition it again. Repartitioning
creates a fresh System and requires the project's verified backups; the ROM ZIP
itself never changes partition boundaries.

This configuration expects 2 GiB SYSTEM and 739241984 bytes CACHE
(about 705 MiB), preserving the previously inspected N8010 layout. It is different
from the current N8000 CACHE layout. The ROM does not repartition the device.
Verify the actual target partition layout and compatible recovery before flashing.
N8013 is included in the shared ROM aliases. Check the actual partition layout on either model; the physical test unit was N8010.

## November 22 validation archive

The November 22 candidate passed ZIP/payload integrity, merged VINTF compatibility,
Wi-Fi-only package checks and packed-kernel/config verification. It contains an
Enforcing boot configuration, HEVC-off codec configuration and the original dock
keyboard driver; failed experimental keyboard changes are excluded.

First boot/setup completed with SELinux Enforcing. Wi-Fi returned two external
ping replies. Both cameras produced real frames and new photos; a 28.034-second
1080p AVC/AAC recording was saved. Reference video visibly played after seek
inputs, with Samsung hardware AVC and Codec2 AAC confirmed. Bluetooth enabled
without a captured crash and was restored off; paired audio is untested.

After unplugged sleep, the same boot returned with Wi-Fi connected and 93% battery.
About 1 h 56 min of suspend was accounted for within a 2 h 27 min window that also
included streaming; this is not a standby battery benchmark. The user reported
Prime opening without an observed crash. Independently captured logs contain an
auto-restarted ueventd crash at ReadUevent+156, also previously observed on N8000.
It is unresolved. Listening tests, detailed playback quality, own-recording display
confirmation, GPS, physical S Pen/sensor checks, USB/MTP, overnight sleep and full
Enforcing validation remain pending. Automatic dock/software-keyboard switching remains unresolved.
KernelSU full UID checks remain disabled; this is not a hardened security release.

Release package: `lineage-23.2-20261122-HTML6405-n8010-otafix.zip`, 668733483 bytes,
incremental `1795348601`.
SHA-256: `c7a87b5f955eaefa933cc3c70de16875f251993e8cd65f9723041d66c4cc8ed7`.
See [CHANGELOG.md](CHANGELOG.md) for candidate status. Preserve the existing
LineageOS 21 TWRP backup; candidate installation does not authorize deleting it.

Copyright (C) 2012 The CyanogenMod Project. Licensed under Apache-2.0.

## Optional app stores

For new LineageOS 23.2 builds, Aurora Store is installed separately. Download [Aurora Store from F-Droid](https://f-droid.org/packages/com.aurora.store/) if you want to use it on Vanilla or with microG Companion. If you prefer the original Google Play Store, use the matching [Exynos4 microG add-on](https://github.com/html6405/exynos4-microg-installer/releases) listed for your device and ROM.

## Optional KernelSU Manager

KernelSU support is included in the kernel.

The manager is optional and linked separately; it is not bundled or uploaded with this ROM. Use [KernelSU v3.3.1 Manager32680 (original upstream APK)](https://github.com/backslashxx/KernelSU/releases/download/v3.3.1/KernelSU_v3.3.1_32680-release.apk), ARM32/armeabi-v7a, UAPI5,12138194bytes. SHA-256: `d3a813af25045ad745bec812bf76005b301e26b85f6b627c9e05c61482c3bc39`. Do not substitute “latest”32736/UAPI6. Existing KernelSU security configuration remains unchanged.

N8010 manager recognition, normal-app root grant and grant persistence have not yet been tested. N8000 results do not validate these on N8010.

## November 22 OTA installer correction

The final package retains exactly the installed firmware images and incremental
`1795348601`. Only the OTA backup script was corrected, then the package was
regenerated and signed through the standard metadata/signing flow. Original and
final payloads are byte-identical. Vanilla includes neither GApps nor microG. The separately published
[optional microG Recovery installer](https://github.com/html6405/exynos4-microg-installer/releases/tag/v0.1.0-rc1)
passed clean installation and two TWRP installations of this same Vanilla ROM
on GT-N8010. The microG payload and checked permissions persisted in both
cycles. GT-N8013, cross-version updates and Minimal-GApps remain untested.

## Installing microG

For a fresh installation, boot Vanilla fully once, then return to TWRP to install one compatible add-on. Check the [combined Exynos4 installer releases](https://github.com/html6405/exynos4-microg-installer/releases) for model and ROM support, free space and update instructions. Companion and the original Play Store are separate choices. The December 25 upgrade test covers the existing Play Store installation on one GT-N8010.
