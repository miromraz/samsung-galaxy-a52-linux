# Galaxy A52 4G · stock Android compared with Linux

**SM-A525F · 26 December 2026** · [Linux results by feature](FEATURES.md) · [Device guide](README.md)

Linux can read raw frames from four sensors. Samsung’s app takes 64 MP photos, a mode the Linux driver has yet to deliver. Image quality and power consumption still need matched tests.

## Cameras

[Five sensors and the 20-function checklist](README.md#cameras)

The stock column uses [Samsung’s A52 specifications](https://news.samsung.com/in/samsung-launches-galaxy-a52-and-galaxy-a72-in-india-makes-exciting-innovations-accessible-to-all) and the cited app review. The [Linux camera log summary](FEATURES.md#cameras) separates the installed review27 kernel from experiments.

| Function | Stock Android | Linux | Comparison |
| --- | --- | --- | --- |
| Raw access | [Hartlauer’s A52 4G review](https://www.hartlauer.at/blog/samsung-galaxy-a52-4g-im-test/) found no RAW option in Pro mode. | Earlier tests read raw buffers from the main, front, depth and macro sensors. | **Linux exposes more to developers** than that version of Pro mode. Third-party Android apps and one-tap DNG export were outside the comparison. |
| Main sensor | 64 MP with optical stabilization. | 4624 × 3468 raw delivered in development tests. On review8, 10 of 32 full-resolution starts were good. The 9248 × 6936 mode still needs a successful capture. | **Stock leads in demonstrated resolution.** No matched detail or noise test. |
| Ultrawide | 12 MP with a corrected field of view. | Trial output reached 4000 × 3000. All 84 measured test edges landed within one pixel of the reference. | **Geometry matched** for that test pattern. Exposure and color remain open. |
| Macro | Dedicated 5 MP camera. | A 2592 × 1944 pattern passed. The lit subject test remains incomplete. | The transport works. Close-focus sharpness is undecided. |
| Depth | 5 MP sensor used for portrait separation. | Separate stream tested for 9,600 frames. | Direct access is useful for development. Portrait separation has no Linux result. |
| Front | 32 MP stills. | A development build returned 6528 × 4896 Bayer data. | **Nominal sensor resolution reached** in a trial. The processed color-bar image had a small crop. Daylight quality remains open. |
| Optical stabilization | Samsung lists OIS on the main camera. | The controller responded in a trial. On 26 December the updated review27 driver resumed without power errors. No measured blur reduction. | Functional stabilization is established only on the stock side. |
| Photo from video | Samsung [advertises 4K Video Snap on the A52](https://news.samsung.com/pe/crea-comunica-y-haz-mas-con-las-camaras-de-los-galaxy-a52-y-a72). Its [Gallery guide](https://www.samsung.com/au/support/mobile-devices/capture-frames-on-samsung-device/) describes choosing a frame and saving a full-resolution photo. | On 25 December UTC, A52 Video on review27 saved a 2160 × 3840 JPEG from the selected 4K frame. | **Full-size extraction demonstrated.** The photo matched an independent decode of the Linux clip. A matched Android picture and the normal gallery workflow remain untested. |
| Video stabilization | Samsung’s A52 stabilization library supplied four reference frames through its CPU fallback with simulated motion. | On 26 December the review27 GPU reproduced all four 1080p frames byte for byte with the supplied motion maps. A separate on-device replay used Samsung’s library with synthetic motion and Linux rendering. The brightness and color checksums matched the host for 20 crops and 33 corrected frames. A separate live trial on 26 December used real gyro data. All 72 outputs were center crops. | Handheld comparison with Android is still missing. Super Steady remains untested. |
| Video | Samsung advertises 4K recording. | On 25 December a command-line recorder on review27 saved five-second H.264 clips with microphone audio at 1080p and 3840 × 2160. The 4K file decoded at 29.99 fps. A separate GTK recorder saved short clips at both resolutions under headless Phoc and kept manual white balance through a 1080p clip. In a separate 45-frame stream, a52q13wb3 applied white balance on the requested frames. With a52q13wb3 the app saved 1080p clips with audio on the front, ultrawide and macro cameras. It also recovered a main-camera 1080p clip after a filename collision and restart. On 26 December the installed recorder fix saved all 72 video frames of a short 1080p trial after an earlier conversion skipped 30. A review28 trial captured front 1080p at 60.06 fps and main raw at 240.59 fps. The ultrawide delivered 1080p at 30.02 fps in a separate review28 trial. Main 1080p60 processing failed. | Manual color accuracy, physical lip sync and finished slow-motion video remain unverified. |
| Same scene, front-end output | Android preview used as the reference on 28–29 October. | In the one stable-light run, luma differed by 1.1%. Two other runs had light drift of up to 5%. | **Close on one scene.** The gap cannot be attributed to either system. Lens position and the slight image shift were not fully controlled. |
| Low-light stills | On 26 December the Android camera stack used 250 ms exposures and five frames in two flash-free captures. In the Android test environment the camera provider could not read available memory. Night requests fell back to five frames. | The installed stack used 100 ms. One review27 trial reached 250 ms. A later trial selected five frames at 150 ms with HDR off and twelve at 140 ms in Night mode. In a darker scene both reached 250 ms and recorded little shadow detail. Lighting differed between trials. | No direct comparison with Samsung Night mode yet. |
| Processing identical inputs | Android reference pictures and processing settings. | review27 matched the ultrawide output and all ten stages of a multi-frame photo byte for byte. | Confirms processing on the same inputs. Live image quality is still ungraded. |
| Backlit scenes | The same review reported weak backlit results and loss of detail when cropping. | The main still test was too dark to grade. | **Reported stock weakness.** A paired backlit scene is needed before claiming an improvement. |

## SoC and board

| Function | Stock reference | Linux evidence | Comparison |
| --- | --- | --- | --- |
| FastRPC audio heap | Samsung A525FXXSCFYF1 base boot tree specifies a reusable 8 MiB pool. The vendor init configuration defines an audio listener. | The review6 FastRPC audio node has no such pool. | Base tree comparison on 21 Dec 2026. Stock overlays could not be merged. The effect on audio is unknown. |
| Efficiency CPUs | The stock energy model lists ten frequencies from 300 to 1804.8 MHz. | n10 exposed the same ten values for CPUs 0–5. | **Matching table.** No throughput or energy comparison. |
| Performance CPUs | Fourteen modeled points up to 2400 MHz. | n10 exposed thirteen from 652.8 to 2323.2 MHz. | A model entry does not prove stock actually ran this unit at 2400 MHz. |
| Memory bandwidth | Vendor tables link CPU frequency and cache bandwidth requests. | The earlier Linux review found no equivalent per-frequency request. | Implementation gap. The real workload cost is unknown. |
| Display | Samsung offers 90 Hz. | review27 measured 90 Hz. | Short measurement only. Switching modes and prolonged use remain open. |
| Charging | Samsung rates the phone for up to 25 W. | An earlier direct-charging run peaked at 15.7 W. | A rating and a session peak are different measurements. Compare the same adapter, battery range, temperature and meter. |
| USB-C source advertisement | The [Samsung-derived driver](https://github.com/LineageOS/android_kernel_samsung_sm7125/blob/927608463640a9867c95bc05d44cfab3f24e4fe1/drivers/usb/typec/sm/sm5714/sm5714_typec.c#L1518-L1546) can preserve the previous setting’s high bit when selecting an intermediate current. | The port’s TCPM driver updates both selection bits together. | **Linux avoids that code path.** This is a source comparison. No erroneous advertisement was measured on retail firmware. |
| Wake with graphics | No matching stock stress run. | No faults in 24 load slots after three wakes on review6. Earlier faults followed a debugging read by the test harness. | No Linux wake fault reproduced. Relative reliability remains unknown. |

The CPU comparison uses the board configuration and Linux frequency inventory reviewed on 4 December. The USB-C comparison uses the vendor-derived tree linked above. The running retail kernel may differ. These notes summarize development evidence with AI assistance.
