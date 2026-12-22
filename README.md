# Samsung Galaxy A52 4G on Linux

The **SM-A525F** (`a52q`, Snapdragon 720G / SM7125) boots BengalOS into Phosh. All five cameras deliver frames to libcamera. Switching capture modes hung the front camera in a December test.

**No flashable release yet.** The old partition scripts can erase your data. The A52 5G and A52s use different hardware.

## Hardware support · 22 December 2026

The phone boots `7.4.0-sm7125-a52q-review8` (Linux 7.4) by default. The previous default, `7.4.0-sm7125-a52q-review6`, and the older `7.3.0-rc5-sm7125-n10` are still in the systemd-boot menu.

[All hardware tests](FEATURES.md) · [Five cameras](#cameras) · [SM7125](FEATURES.md#processor-and-buses) · [Stock Android](STOCK.md) · [Status key](FEATURES.md#stage-definitions)

| Feature | Support&nbsp;on&nbsp;Linux | What happened on the phone |
| --- | --- | --- |
| Short frame capture | ![Working] | At a requested 640 × 480, each of the five sensors returned four frames twice. The test counted buffers. |
| Front camera restart | ![Fault] | Switching from libcamera to raw capture failed in three of six trials on 12 December. The phone needed a reboot. Not rerun on review8. |
| Display and touch | ![Worked earlier] | review8 drove the panel at 1080 × 2400. Touch and brightness were checked on earlier builds. |
| Main camera 4624 × 3468 | ![Fault] | Raw 4624 × 3468 started correctly in 10 of 32 tries on review8. All cameras then needed a reboot. |
| 90 Hz display | ![Working] | review8 measured 89.99–90.04 Hz. Mode switching was not tested. |
| Adreno 618 | ![Worked earlier] | Rendered pixels matched before and after one wake on review6. |
| Repeated GPU wakes | ![Worked earlier] | review6 had no faults after three wakes. The old fault was caused by the test harness. |
| H.264 and HEVC | ![Worked earlier] | On review6, Venus encoded and decoded 1080p30. All 60 frames per codec matched software decoding. |
| Wi-Fi and USB networking | ![Working] | Both connections worked after wake. |
| USB host | ![Fault] | The host controller disappeared in earlier OTG tests. review8 includes a fix that still needs a device test. |
| Calls, SMS and data | ![Blocked] | ModemManager found the modem. There was no SIM in the phone. |
| Audio | ![Partial] | Mic2 recorded 48,000 samples on review6. The last audible speaker and earpiece tests were in October. |
| GPS | ![Partial] | An earlier build got a fix in 6.2 seconds. review6 saw up to 16 satellites without a fix. |
| Fast charging | ![Worked earlier] | An earlier USB PD test peaked at 15.7 W. Samsung rates the phone for up to 25 W. |
| Suspend-to-idle | ![Partial] | One 29.6-second cycle on review8 returned with Wi-Fi and USB. |
| Ambient light | ![Partial] | The sensor streams but reads zero in the dark. Not checked under light. |
| Fingerprint reader | ![Unavailable] | The kernel side loads. Enrollment and verification do not work yet. |
| System integrity | ![Fault] | The base image passed a one-time hash check. dm-verity is inactive during use. |

## Cameras

**All five sensors returned frames. Stock camera coverage is about 20%** (4 of 20 points). The depth camera illustrates the gap. It streamed 9,600 frames in one test, but there’s still no portrait photo showing that Linux can separate a person from the background.

The 22 December test on review8 requested 640 × 480 twice per sensor and counted 40 nonempty buffers. The high-resolution results below come from [separate builds and tests](FEATURES.md#sensor-modes).

| Sensor | Stock use | Best Linux result so far |
| --- | --- | --- |
| Samsung S5KGW1P | 64 MP main, optical stabilization | 4624 × 3468 raw near 30 fps on an earlier build. On review8 only 10 of 32 full-resolution starts were good. The real scene was too dark to grade. |
| Samsung S5K3L6 | 12 MP ultrawide | At 4000 × 3000 all 84 measured edges were within a pixel of the reference. The 2000 × 1500 preview passed all 49 checks. |
| GalaxyCore GC5035, depth | 5 MP portrait depth | 2600 × 1944 raw and 2592 × 1944 processed. The final 9,000 frames averaged 30.022 fps with no gaps. |
| GalaxyCore GC5035, macro | 5 MP close-ups | The 2592 × 1944 test pattern passed. The torch test failed, leaving sharpness at 4 cm unknown. |
| Sony IMX616 | 32 MP front | 6528 × 4896 raw. The processed pattern lost eight columns. Preview ran for 4,500 frames without gaps at about 15 fps in the dark. |

### Stock camera checklist

Each row counts once. One point requires the full function on review8. A partial phone result or an earlier success earns half. Failed, untested and offline-only functions score zero. **Eight half points, no full points.** The checklist measures shooting functions. It gives no extra credit for individual processing blocks or raw access.

[Samsung’s SM-A525F specifications](https://www.samsung.com/sa_en/business/smartphones/galaxy-a/galaxy-a52-sm-a525fzkhmea/) and [FoneArena’s camera tests](https://www.fonearena.com/blog/337315/samsung-galaxy-a52-review-good-mid-range-samsung-phone.html) describe the stock modes.

| Stock function | Points | What’s missing on Linux |
| --- | ---: | --- |
| Main photo | 0.5 | A correctly exposed still of a real subject at the normal resolution. |
| 64 MP photo | 0 | A captured 9248 × 6936 image. Only a candidate mode exists. |
| Ultrawide photo | 0.5 | Scene color and exposure after the geometry test. |
| Macro photo | 0.5 | A lit close-up with fine detail in focus. |
| Front photo | 0.5 | A full-width, processed selfie without the test-pattern crop. |
| Live preview | 0.5 | Repeated starts after switching sizes and a sustained daylight run. |
| Autofocus | 0.5 | An earlier trial moved the lens. review8 reads focus positions back, without observed movement or a sharpness result. |
| Optical stabilization | 0.5 | The controller responded. No measured reduction in blur. |
| Automatic exposure and white balance | 0.5 | Earlier preview controls ran. Repeatable convergence after changing the lighting is untested. |
| Portrait mode | 0 | A depth mask and a finished blurred-background photo. |
| Flash | 0 | None of three synchronization attempts lit the frame. |
| HDR | 0 | No demonstrated merge with retained highlight and shadow detail. |
| Night mode | 0 | No handheld low-light sequence or motion rejection result. |
| Panorama | 0 | No stitched sweep. |
| Single Take | 0 | No multi-output capture from one recording. |
| Rear 1080p with sound | 0 | No synchronized camera and microphone file. |
| 4K30 video | 0 | No camera-to-file test at 3840 × 2160. |
| Super Steady | 0 | No stabilized ultrawide recording. |
| Slow motion | 0 | No high-frame-rate capture and slowed playback. |
| Hyperlapse | 0 | No stabilized time-lapse output. |

### Image processing

| Stage | Linux result |
| --- | --- |
| Sensor readout | libcamera received frames from each module on review8. Direct raw access worked on the main, front, depth and macro sensors in earlier tests. |
| Software ISP | review8 processes its libcamera streams in software on the GPU. The buffer count says nothing about color accuracy. |
| Hardware front end (IFE) | Not used by the default. In an earlier experiment a preview reached 2000 × 1128 NV12. In one stable-light comparison, brightness differed from Android by 1.1%. Lighting drifted in two other runs. |
| Bayer processor and image processing engine (BPS, IPE) | Both ran in a 16 MP still experiment. Two 1440 × 1080 replays matched Android’s visible output byte for byte with identical inputs. Live focus and metering were outside that test. |
| Noise reduction, sharpening and tone mapping | No isolated comparison of moving detail, shadow noise or highlight clipping. |
| Video codec | Venus passed H.264 and HEVC at 1080p30 using test data. A separate 4K decode trial says nothing about recording at 4K. |

The [stock comparison](STOCK.md#cameras) covers two reported limits of Samsung’s app. The reviewed Pro mode lacked RAW export, and backlit pictures lost detail. Linux offers direct raw access. Whether it handles that backlit scene better is still unknown.

## Source and builds

The Samsung bootloader starts U-Boot, which hands off to systemd-boot. The public kernel tree below matches the n10 fallback, not the review8 default. Automatic recovery after a kernel panic has only run in QEMU.

- [Linux n10](https://github.com/miromraz/linux/tree/3fd252ea85cc9fdb126367d64ae740c40f4e0c78) corresponds to the recorded kernel `7.3.0-rc5-sm7125-n10`. The phone ran BengalOS `0.26.0925.2` with additional kernel modules, audio, camera and sensor support.
- The [public U-Boot review build](https://github.com/miromraz/u-boot/tree/3f7d88c0085df7bd1a81b0f8d4a8047f06d08798) cross-compiles with the [Qualcomm instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#qualcomm). The handset test used a later development build.
- [OBS package history](https://github.com/miromraz/bengalos-device-packaging) identifies two older packages. `linux-sm7125` is based on 6.14.7. `linux-sm7125-mainline` predates the n10 fixes.

## Installation and recovery

On 20 December the phone entered Samsung Download Mode using the volume buttons and a direct USB cable. Odin read the partition table and restarted the phone. A separate boot-only update preserved the existing DTBO and n10 kernel. The USB device number changed several times before the transfer. Check the connection again if that happens. Restoring a damaged installation from backup remains untested.

Installing on another phone requires a matching system image, modules and extensions, firmware from the device, a verified partition map and tested restore instructions. The historical scripts assume a custom partition layout. Never run them against an unidentified disk or flash the raw review binary.

The development phone retains review6, n10 and n9 unified kernel images in the EFI system partition. Keep a known-working boot entry when testing a kernel. Each fallback depends on reaching the EFI menu and cannot repair a damaged bootloader or partition table.

## Upstream work and credits

Compare local patches with the [initial A52/A72 support series](https://patchew.org/linux/20260807-sm7125-samsung-v3-0-ac0139e5c612%40gmail.com/) and [Erikas Bitovtas’s remote processor series](https://lore.kernel.org/all/20261211-sm7125-samsung-remoteprocs-v4-0-6373edc3cf60@gmail.com/) before proposing overlapping changes. Review threads do not establish inclusion in a release.

This project builds on work by the Linux, U-Boot, Qualcomm mainlining, BengalOS and libcamera communities. Development includes AI-assisted integration. See the source histories for individual contributions.

[October lab notebook and repository map](BRINGUP-2026-10.md) · [License and third-party material](BRINGUP-2026-10.md#license) · [Other devices](https://github.com/miromraz/mobile-linux)

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Fault]: assets/status/fault.svg
[Blocked]: assets/status/blocked.svg
[Unavailable]: assets/status/unavailable.svg
