# Galaxy A52 4G · stock Android compared with Linux

**SM-A525F · 22 December 2026** · [Linux results by feature](FEATURES.md) · [Device guide](README.md)

Linux can read raw frames from four sensors. Samsung’s app takes 64 MP photos, a mode the Linux driver has yet to deliver. Image quality and power consumption still need matched tests.

## Cameras

[Five sensors and the 20-function checklist](README.md#cameras)

The stock column uses [Samsung’s A52 specifications](https://news.samsung.com/in/samsung-launches-galaxy-a52-and-galaxy-a72-in-india-makes-exciting-innovations-accessible-to-all) and the cited app review. The [Linux camera log summary](FEATURES.md#cameras) separates the installed review8 kernel from experiments.

| Function | Stock Android | Linux | Comparison |
| --- | --- | --- | --- |
| Raw access | [Hartlauer’s A52 4G review](https://www.hartlauer.at/blog/samsung-galaxy-a52-4g-im-test/) found no RAW option in Pro mode. | Earlier tests read raw buffers from the main, front, depth and macro sensors. | **Linux exposes more to developers** than that version of Pro mode. Third-party Android apps and one-tap DNG export were outside the comparison. |
| Main sensor | 64 MP with optical stabilization. | 4624 × 3468 raw delivered in development tests. On review8, 10 of 32 full-resolution starts were good. The 9248 × 6936 mode still needs a successful capture. | **Stock leads in demonstrated resolution.** No matched detail or noise test. |
| Ultrawide | 12 MP with a corrected field of view. | Trial output reached 4000 × 3000. All 84 measured test edges landed within one pixel of the reference. | **Geometry matched** for that test pattern. Exposure and color remain open. |
| Macro | Dedicated 5 MP camera. | A 2592 × 1944 pattern passed. The lit subject test remains incomplete. | The transport works. Close-focus sharpness is undecided. |
| Depth | 5 MP sensor used for portrait separation. | Separate stream tested for 9,600 frames. | Direct access is useful for development. Portrait separation has no Linux result. |
| Front | 32 MP stills. | A development build returned 6528 × 4896 Bayer data. | **Nominal sensor resolution reached** in a trial. The processed color-bar image had a small crop. Daylight quality remains open. |
| Stabilization | Samsung lists OIS on the main camera. | The controller responded in a trial. No measured blur reduction. | Functional stabilization is established only on the stock side. |
| Video | Samsung advertises 4K Video Snap. | Venus encoded 1080p30 using test inputs. | No equivalent end-to-end camera recording result. Codec output alone cannot establish 4K capture. |
| Same scene, front-end output | Android preview used as the reference on 28–29 October. | In the one stable-light run, luma differed by 1.1%. Two other runs had light drift of up to 5%. | **Close on one scene.** The gap cannot be attributed to either system. Lens position and the slight image shift were not fully controlled. |
| Processing identical inputs | Two Android preview outputs at 1440 × 1080. | The experimental hardware replay matched every visible output byte in both cases. | **Exact for those inputs.** This bypassed live exposure and focusing. |
| Backlit scenes | The same review reported weak backlit results and loss of detail when cropping. | The main still test was too dark to grade. | **Reported stock weakness.** A paired backlit scene is needed before claiming an improvement. |

## SoC and board

| Function | Stock reference | Linux evidence | Comparison |
| --- | --- | --- | --- |
| FastRPC audio heap | Samsung A525FXXSCFYF1 base boot tree specifies a reusable 8 MiB pool. The vendor init configuration defines an audio listener. | The review6 FastRPC audio node has no such pool. | Base tree comparison on 21 Dec 2026. Stock overlays could not be merged. The effect on audio is unknown. |
| Efficiency CPUs | The stock energy model lists ten frequencies from 300 to 1804.8 MHz. | n10 exposed the same ten values for CPUs 0–5. | **Matching table.** No throughput or energy comparison. |
| Performance CPUs | Fourteen modeled points up to 2400 MHz. | n10 exposed thirteen from 652.8 to 2323.2 MHz. | A model entry does not prove stock actually ran this unit at 2400 MHz. |
| Memory bandwidth | Vendor tables link CPU frequency and cache bandwidth requests. | The earlier Linux review found no equivalent per-frequency request. | Implementation gap. The real workload cost is unknown. |
| Display | Samsung offers 90 Hz. | review8 measured 89.99–90.04 Hz. | **Refresh rate matched** in a short measurement. Mode switching, long sessions and power were not compared. |
| Charging | Samsung rates the phone for up to 25 W. | An earlier direct-charging run peaked at 15.7 W. | A rating and a session peak are different measurements. Compare the same adapter, battery range, temperature and meter. |
| USB-C source advertisement | The [Samsung-derived driver](https://github.com/LineageOS/android_kernel_samsung_sm7125/blob/927608463640a9867c95bc05d44cfab3f24e4fe1/drivers/usb/typec/sm/sm5714/sm5714_typec.c#L1518-L1546) can preserve the previous setting’s high bit when selecting an intermediate current. | The port’s TCPM driver updates both selection bits together. | **Linux avoids that code path.** This is a source comparison. No erroneous advertisement was measured on retail firmware. |
| Wake with graphics | No matching stock stress run. | No faults in 24 load slots after three wakes on review6. Earlier faults followed a debugging read by the test harness. | No Linux wake fault reproduced. Relative reliability remains unknown. |

The CPU comparison uses the board configuration and Linux frequency inventory reviewed on 4 December. The USB-C comparison uses the vendor-derived tree linked above. The running retail kernel may differ. These notes summarize development evidence with AI assistance.
