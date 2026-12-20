# Linux on the Samsung Galaxy A52 4G

**SM-A525F · a52q · Snapdragon 720G (SM7125)**

BengalOS boots into Phosh through the Samsung bootloader, U-Boot and systemd-boot. This port targets the A52 4G. The A52 5G and A52s use different hardware. **No ready-to-flash release is available.** The historical partition scripts can erase user data.

## Hardware support · 20 December 2026

The development phone booted n10 twice through U-Boot 2027.01-rc4, including an unattended restart. The n10 kernel logged a FastRPC locking warning both before and after the U-Boot update. Earlier tests below used several builds. Some features require downstream patches, firmware or system extensions.

| Component | Status | Evidence and limitations |
| --- | --- | --- |
| Boot and storage | Working | The new U-Boot build started n10 from UFS. Earlier tests covered Phosh and inline encryption. microSD still needs a card test. |
| Display and touch | Working | 1080 × 2400 at 60 Hz, backlight control and touch. 90 Hz remains experimental. |
| GPU | Partial | Adreno 618 acceleration. Recoverable GPU faults followed resume in 6 of 10 n10 stress runs. |
| Wi-Fi, Bluetooth and NFC | Partial | 5 GHz Wi-Fi associated. Bluetooth controller and NFC reader detected. Headset testing remains open. |
| Audio | Partial | Speaker, microphone and earpiece tested in October. Call audio still needs an end-to-end SIM test. |
| Cellular and GNSS | Partial | Modem starts and GNSS works via GeoClue. Calls, SMS and data need validation on n10. |
| Cameras | Experimental | Five sensors enumerate in libcamera. Stream starts are unreliable. Raw capture with software processing lacks the full hardware ISP pipeline. |
| Video | Working | H.264 and HEVC encode tested at 1080p30. Decoder output checked against reference frames. |
| Battery and charging | Working | Fuel gauge, USB PD at 9 V and PPS charging demonstrated. |
| USB host | Unreliable | OTG can lose the host controller. Recovery fix still needs testing. |
| Suspend | Partial | Suspend-to-idle works with sensor streaming on n10. Deep sleep remains unresolved. |
| Sensors and keys | Working | Accelerometer, light, compass, gyro, proximity events, hall switch, power and volume keys. |
| Fingerprint | Unavailable | No working driver in this build. |

## Source and builds

- [Linux n10](https://github.com/miromraz/linux/tree/3fd252ea85cc9fdb126367d64ae740c40f4e0c78) corresponds to the recorded kernel `7.3.0-rc5-sm7125-n10`. The phone ran BengalOS `0.26.0925.2` with additional kernel modules, audio, camera and sensor support.
- The [public U-Boot review build](https://github.com/miromraz/u-boot/tree/3f7d88c0085df7bd1a81b0f8d4a8047f06d08798) cross-compiles with the [Qualcomm instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#qualcomm). The handset test used a later development build.
- [OBS package history](https://github.com/miromraz/bengalos-device-packaging) identifies two older packages. `linux-sm7125` is based on 6.14.7. `linux-sm7125-mainline` predates the n10 fixes.

## Installation and recovery

On 20 December the phone entered Samsung Download Mode using the volume buttons and a direct USB cable. Odin read the partition table and restarted the phone. A separate boot-only update preserved the existing DTBO and n10 kernel. The USB device number changed several times before the transfer. Check the connection again if that happens. Restoring a damaged installation from backup remains untested.

For now, use this repository for source review and development. A reproducible installation needs a matching system image, modules and extensions, firmware from the device, a verified partition map and tested restore instructions. The historical scripts assume a custom partition layout. Never run them against an unidentified disk or flash the raw review binary.

The development phone retains an earlier n9 unified kernel image in the EFI system partition. Keep a known-working boot entry when testing a kernel. This fallback depends on reaching the EFI menu and cannot repair a damaged bootloader or partition table.

## Upstream work and credits

Compare local patches with the [initial A52/A72 support series](https://patchew.org/linux/20260807-sm7125-samsung-v3-0-ac0139e5c612%40gmail.com/) and [Erikas Bitovtas’s remote processor series](https://lore.kernel.org/all/20261211-sm7125-samsung-remoteprocs-v4-0-6373edc3cf60@gmail.com/) before proposing overlapping changes. Review threads do not establish inclusion in a release.

This project builds on work by the Linux, U-Boot, Qualcomm mainlining, BengalOS and libcamera communities. Development includes AI-assisted integration. See the source histories for individual contributions.

[October lab notebook and repository map](BRINGUP-2026-10.md) · [License and third-party material](BRINGUP-2026-10.md#license) · [Other devices](https://github.com/miromraz/mobile-linux)
