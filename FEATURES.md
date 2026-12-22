# Galaxy A52 4G · Linux feature status

**Samsung SM-A525F · a52q · SM7125**

[Device guide](README.md) · [Stock comparison](STOCK.md) · [Camera tests](#cameras) · [SoC tests](#processor-and-buses)

On 22 December 2026, `7.4.0-sm7125-a52q-review8` (Linux 7.4) became the default. It started Phosh and captured 40 frames across five sensors. The test counted buffers. It did not grade photographs or measure long sessions.

**review8** refers to that installed default. **review6** (`7.4.0-sm7125-a52q-review6`) was the default from 21 December, and **n10** (`7.3.0-rc5-sm7125-n10`) before it. Both remain as fallbacks. Passes not repeated on review8 are marked Worked earlier. The n9 and n10 checks date to 13 December. [October results](BRINGUP-2026-10.md) describe an earlier system. The A52 5G and A52s are outside this list.

[How to read the results](#stage-definitions) · **Working** means the operation passed on the installed setup.

[Boot and storage](#boot-and-storage) · [Screen and controls](#screen-and-controls) · [Graphics and codecs](#graphics-and-codecs) · [Cameras](#cameras) · [Sound and cellular](#sound-and-cellular) · [Wireless and USB](#wireless-and-usb) · [Sensors and power](#sensors-and-power) · [Processor and buses](#processor-and-buses)

## Boot and storage

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Boot chain | ![Working] | review8 | Samsung loader → U-Boot → systemd-boot → unified kernel image. Normal userspace reached Phosh. |
| CPU cores | ![Worked earlier] | review6 | All eight cores came online during the default boot. |
| Module integrity | ![Worked earlier] | review6 | All 815 module hashes matched the installed set. The check covered file integrity only. |
| BengalOS upgrade | ![Partial] | n10 → review8 | Phosh starts on review8 with the 0.26.0925.2 base plus extensions. A newer userspace has no confirmed deployment. |
| Download Mode | ![Worked earlier] | 20 Dec | Volume keys and a direct cable reached Download Mode. Odin read the partition table and restarted the handset. Full restore remains open. |
| Kernel rollback | ![Partial] | review8 / trial | review6 and n10 remain selectable in systemd-boot. On an earlier trial, one diagnostic return reset unexpectedly before the next n10 start succeeded. Automatic recovery after permanent failure remains open. |
| UFS read and write | ![Worked earlier] | review6 | After an 8 MiB write and sync, a direct read returned the same digest. |
| microSD | ![Blocked] | No card | Card insertion, mounting, reads, writes and removal need a physical card. |
| Inline encryption | ![Worked earlier] | n10 | The UFS inline crypto engine was exercised separately from the general crypto engine. |
| System integrity | ![Fault] | review6 | The read-only system image matched the recorded hash over 570,104 blocks. A conflicting boot policy leaves ongoing dm-verity checks inactive. Extensions were outside the comparison. |
| Kernel panic recovery | ![Offline only] | QEMU | The simulated machine returned to n10. Automatic fallback from a panic on the handset remains unverified. |

## Screen and controls

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Physical panel | ![Partial] | n10 / review8 | The display connector came up and Phosh ran on review8. Nobody graded the visible image or touch response on this build. |
| 60 Hz output | ![Worked earlier] | n10 | The DSI panel ran at 1080 × 2400. Switching between refresh modes was not run on review8. |
| 90 Hz mode | ![Working] | review8 | The panel ran at 89.99–90.04 Hz over twelve 5-second windows at 1080 × 2400. Mode switching and long sessions were not tested. |
| Backlight | ![Worked earlier] | n10 | Brightness control responded. Persistence across a cold start remains open. |
| Touch input | ![Worked earlier] | Earlier | The STMFTS controller delivered input. Touch accuracy after a 7.4 wake remains open. |
| Side keys | ![Worked earlier] | Earlier / 20 Dec | Power and volume events worked. The volume keys also entered the bootloader recovery path on 20 December. |
| Cover switch | ![Detected] | n10 | The Hall sensor appeared as a lid input. Physical cover events, automatic locking and wake remain unverified. |
| Haptics | ![Detected] | n10 | Linux registered a vibration input device. Physical feedback was not confirmed in the latest checks. |
| Fingerprint | ![Unavailable] | review8 | The kernel side is present: the GW9558 power driver probes and the secure environment interface appears. No trusted application is loaded. Enrollment and verification do not work. |

## Graphics and codecs

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Adreno 618 rendering | ![Worked earlier] | review6 | OpenGL ES 3.2 rendered exact flat colors and gradients offscreen before and after one wake. The pixel check was not repeated on review8. |
| Turnip Vulkan | ![Detected] | review6 | Vulkan 1.3 enumerated. The pixel comparison used OpenGL ES. |
| GPU after wake | ![Worked earlier] | review6 | No faults in 24 load slots after three suspend-to-idle cycles. The earlier post-wake fault was a test-harness artifact: it followed a debugfs GPU state read during load, with or without sleep. Suspends were 18–20 s. Not rerun on review8. |
| Venus encoding | ![Worked earlier] | review6 | H.264 and HEVC encoded at 1080p30. This was a codec test independent of the camera. |
| Venus decoding | ![Worked earlier] | review6 | All 60 decoded frames per codec matched software output for H.264 and HEVC. |
| Video across sleep | ![Worked earlier] | n9 | With a session open, 1,800 frame checks matched across 20 seconds of suspend-to-idle. |

## Cameras

### Sensor modes

The 22 December review8 test requested 640 × 480 from each sensor twice. Every run returned four nonempty buffers. Higher resolutions below come from separate experiments. No comparison of live scenes was made during the 7.4 tests.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Rear main · S5KGW1P | ![Fault] | review8 | Full-resolution 4624 × 3468 color bars started correctly in 10 of 32 tries. All cameras then stopped responding until a reboot. An earlier build ran raw near 30 fps and passed a processed still. The dark scene could not be graded. |
| Main wide crop | ![Trial only] | 7 Nov | Eight raw 4624 × 2604 frames ran at about 30 fps. This checked transport at 16:9. |
| Main full resolution | ![Offline only] | December | A 9248 × 6936 candidate was prepared. There is no confirmed 64 MP Linux capture. |
| Rear ultrawide · S5K3L6 | ![Trial only] | 1 Dec | At 4000 × 3000 all 84 measured edges were within one pixel of reference geometry. |
| Ultrawide viewfinder | ![Trial only] | 1 Dec | The 2000 × 1500 viewfinder passed 49 of 49 edge checks. The uncorrected control missed by up to 34 pixels. The 1080p crop still needs measurement. |
| Rear depth · GC5035 | ![Worked earlier] | 27 Nov | 2592 × 1944 processed and 2600 × 1944 raw. The last 9,000 of 9,600 frames averaged 30.022 fps with zero gaps. Portrait separation remains untested. |
| Rear macro · GC5035 | ![Partial] | 5 Dec | Processed 2592 × 1944 test edges passed. The torch exposure step failed. Focus and color at about 4 cm still need a lit subject. |
| Front · IMX616 | ![Trial only] | 10–12 Dec | The candidate returned a 6528 × 4896 Bayer mosaic and 3264 × 2448 raw frames. Processing the test pattern produced 6520 × 4896 and 3256 × 2448 images. |
| Front preview endurance | ![Partial] | 12 Dec trial | 4,500 frames without gaps in 299.3 seconds. Long exposures in darkness held preview to about 15 fps. Daylight 30 fps remains open. |
| Front restart fault | ![Fault] | 12 Dec trial | Switching from two libcamera sizes to direct raw capture caused empty frames and a memory fault in three of six boot cycles. Recovery required rebooting. That sequence has not been rerun on review8. |

### Focus and lighting

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Lens drive · AK7374 | ![Partial] | 4 Dec / review8 | The lens moved one coarse step every 33.3–33.4 ms in the December trial. review8 accepted focus positions through the AK7375 driver and read them back. Movement was not observed on review8. |
| Autofocus accuracy | ![Blocked] | Flat scene | The scene had insufficient contrast to verify repeatable focus at 10 cm and 2 m. Lens movement alone cannot confirm sharpness. |
| Optical stabilization | ![Partial] | Earlier / review8 | An earlier trial observed controller modes and a response to motion. review8 binds the OIS controller. No controlled blur comparison. |
| Torch control | ![Partial] | 4 Dec / review8 | The torch control accepted a setting on review8. Light was not observed. Optical output did not pass the brightness check in three December runs. |
| Synchronized flash | ![Fault] | 4 Dec | None of three synchronization runs produced a lit frame. The timing and illumination still need separate checks. |

### Image processing

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Short frame capture | ![Working] | review8 | All five sensors delivered short captures through libcamera. Only buffer delivery was checked on this build. |
| Software ISP | ![Working] | review8 | libcamera streamed all five sensors at 640 × 480 through raw capture and the GPU software ISP. Only buffer delivery was checked, not color or sharpness. |
| Hardware preview | ![Trial only] | 23 Oct | A development path produced 2000 × 1128 NV12. This covers one crop, with no established long-session reliability. |
| Bayer and image processing | ![Trial only] | 7 Nov | Hardware BPS and IPE stages ran on a 16 MP still path. This trial did not cover full-size 64 MP capture. |
| Image front end comparison | ![Trial only] | 28–29 Oct | In one stable-light comparison against Android, luma differed by 1.1%. Two other attempts had changing light. Lens position and motion were not fully controlled. |
| Image processor replay | ![Trial only] | 28 Oct | Two 1440 × 1080 reference inputs produced byte-identical visible output on the experimental hardware path. This isolated processing from sensor and exposure differences. |
| Automatic image controls | ![Partial] | Earlier trials | Preview ran with automatic control experiments. Repeatable exposure, white balance and focus against the same Android scene remain open. |
| Hardware ISP on default | ![Unavailable] | review8 | The default does not use the hardware image front end or processors. Frames go through the software ISP. |
| Camera video with audio | ![Unverified] | review6 | The 1080p30 Venus checks used codec inputs. They did not demonstrate a synchronized camera and microphone recording. |

## Sound and cellular

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Loudspeaker | ![Partial] | October / review6 | October playback worked. Silent playback completed on review6 despite routing and SoundWire warnings. Audible output on review6 still needs a listening check. |
| Earpiece | ![Worked earlier] | October | Local playback worked. Automatic call routing needs a live call. |
| Mic2 capture | ![Worked earlier] | review6 | PipeWire returned 48,000 varying samples. Speech clarity and the other input paths remain open. |
| Headset jack | ![Detected] | Earlier | Jack support was present. A four-pole headset recording and automatic route switching remain open. |
| Modem processor | ![Working] | review8 | The processor was running after wake on review8. ModemManager saw the modem on review6. No SIM was present. |
| Mobile data | ![Blocked] | No SIM | Registration, IP assignment and sustained transfer require a SIM. |
| SMS | ![Blocked] | No SIM | Sending and receiving messages remain unverified. |
| Voice calls | ![Blocked] | No SIM | n9 exposed a voice PCM endpoint. Call setup and two-way audio remain unverified. Do not rely on emergency calling. |
| Voice audio endpoint | ![Detected] | n9 | Linux exposed the voice PCM interface. No live call established automatic audio routing. |
| GNSS position fix | ![Partial] | 1 Dec / review6 | GeoClue obtained an indoor fix in 6.2 seconds on 1 December. The review6 test saw satellites without a confirmed position fix. |
| Satellite reception | ![Worked earlier] | review6 | The receiver delivered 280 checksum-valid sentences and saw up to 16 satellites. |

## Wireless and USB

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Wi-Fi | ![Working] | review8 | Wi-Fi came back after suspend-to-idle on review8. Earlier ath10k tests associated on 5 GHz. Peak throughput remains open. |
| 5 GHz association | ![Worked earlier] | Earlier | The ath10k driver associated on 5 GHz. Throughput on a sufficiently fast network remains unmeasured. |
| Bluetooth controller | ![Detected] | review6 | The controller powered up. Pairing, data transfer and reconnection remain unverified. |
| Bluetooth pairing | ![Unverified] | — | No confirmed pairing and reconnection with a peripheral. |
| Bluetooth LE advertising | ![Fault] | n10 | On 17 December the beacon worked while awake. Suspend disabled all advertising sets. No packets were observed during sleep. |
| Stereo Bluetooth | ![Blocked] | No headset | Music playback and reconnection need a paired sink. |
| Hands-free Bluetooth | ![Blocked] | No headset | Duplex headset audio and call switching need a live route. |
| NFC reader | ![Detected] | review6 | The NFC interface appeared on review6. No tag transaction or card emulation was demonstrated. |
| USB networking | ![Working] | review8 | The development host reached Linux over USB following wake. |
| USB host | ![Fault] | Earlier / review8 | OTG could lose the xHCI controller. review8 includes a fix that disables AutoRetry in host mode. Keyboard and storage transfers with an OTG device are still untested. |
| USB-C roles | ![Unverified] | — | Both plug orientations, host-to-device transitions and repeated role changes remain unverified. |

## Sensors and power

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Accelerometer | ![Partial] | review6 | Acceleration was reported on review6. A mount matrix warning leaves orientation mapping uncertain. |
| Gyroscope | ![Partial] | n9 / review6 | The gyro appeared on review6. Earlier patched sensor software sampled around 100 Hz. A known-angle rotation remains open. |
| Compass | ![Partial] | review6 | Field readings were available. Heading accuracy remains unverified. |
| Ambient light | ![Partial] | review6 / review8 | The sensor streams, reading 4 raw counts and 0 lux in the dark. It has not been checked under a controlled light. Earlier builds reported nonzero light. |
| Proximity | ![Detected] | n9 / review6 | n9 exposed touchscreen ear detection through the sensor proxy. review6 exposed the interface. A physical near/far transition remains open. |
| Grip sensor | ![Partial] | n9 / review6 | SX9360 exposed raw channels on n9 and appeared on review6. Grip thresholds remain unverified. |
| USB charging | ![Worked earlier] | Earlier | The SM5714 buck path and battery temperature input worked. The 7.4 check found a full battery. |
| USB PD and PPS | ![Worked earlier] | November | 9 V negotiation and PCA9468 direct charging reached a measured peak of 15.7 W. Sustained power on review6 remains open. |
| Battery level | ![Working] | review8 | The gauge reported full across a suspend cycle. A complete discharge curve remains unmeasured. |
| Suspend-to-idle | ![Partial] | review8 | One 29.6-second cycle returned with USB networking and Wi-Fi. Repeated cycles and deep sleep remain unverified on review8. |
| Timed wake | ![Worked earlier] | review6 | The RTC woke the phone after 14.79 seconds. The sensor services were paused for this test. |
| Sensor streaming across sleep | ![Worked earlier] | n10 | Streaming survived three suspend cycles on n10. The review6 test paused the services instead. |
| Deep sleep | ![Unverified] | — | Full collapse of the CX power domain remains unconfirmed. |
| Real-time clock | ![Partial] | review6 | Timed wake worked. Network time and a userspace offset service compensate for the raw clock epoch. |
| Watchdog | ![Partial] | review6 | Active during the hardware checks. Recovery from a stalled kernel still needs physical evidence. |
| SoC temperature | ![Worked earlier] | n10 | TSENS reported temperatures. Throttling limits on 7.4 remain open. |
| Board thermistors | ![Partial] | Earlier | Battery temperature was available. Other board channels and their trip points remain unverified. |

## Processor and buses

### CPU and memory

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Efficiency cluster | ![Worked earlier] | n10 | CPUs 0–5 shared ten frequency points from 300 to 1804.8 MHz under schedutil. The stock energy model lists the same set. |
| Performance cluster | ![Worked earlier] | n10 | CPUs 6–7 exposed thirteen points from 652.8 to 2323.2 MHz. The extra 2400 MHz entry in the vendor model is not a measured operating point on this phone. |
| Idle residency | ![Worked earlier] | n10 | CPU0 counted 42,102 WFI entries and 28,701 entries in a deeper CPU state at the snapshot. Entry counts cannot establish power consumption. |
| Core and memory rails | ![Detected] | n10 | CX and MX were on in the awake snapshot. No confirmed CX collapse during system sleep. |
| Memory bandwidth | ![Partial] | n10 | The interconnect driver ran. Stock links CPU frequency to cache bandwidth. No matched Linux bandwidth and power comparison exists. |
| UFS clock scaling | ![Detected] | n10 | The controller offered 50 and 200 MHz and reported 50 MHz at inspection. The review6 checksum test covered data integrity. |
| UFS inline encryption | ![Worked earlier] | n10 | The storage path exercised ICE. The separate QCE accelerator was unavailable on n10. |

### Graphics and video engines

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| GPU frequency table | ![Worked earlier] | n10 | The seven levels were 180, 267, 355, 430, 565, 650 and 750 MHz. Sustained clocks on review6 remain unmeasured. |
| GPU management unit | ![Detected] | n10 | The kernel loaded command processor and GMU firmware. The post-wake faults recorded on n10 were later traced to the test harness on review6. |
| GPU power domains | ![Detected] | n10 | GX and CX graphics domains were off at inspection. This is a snapshot, not an idle power measurement. |
| Display controller | ![Partial] | review8 | The DPU drove the panel at 90 Hz. Refresh was measured. The visible scanout was not graded. |
| Camera power islands | ![Detected] | n10 | Titan top, both front ends, BPS and IPE appeared as separate idle domains. Registration alone cannot prove hardware image processing. |
| Video power islands | ![Detected] | n10 | The codec and Venus domains were off at inspection. An earlier open-session wake test is recorded under graphics and codecs. |
| H.264 round trip | ![Worked earlier] | review6 | Hardware encode and decode at 1080p30. All 60 output frames matched software decoding. |
| HEVC round trip | ![Worked earlier] | review6 | All 60 hardware-decoded frames matched software at 1080p30. Camera recording was outside this test. |
| HEVC high resolution | ![Trial only] | December | A separate test build completed a 30-minute 2160p30 hardware decode. The system playback stack was unchanged. |

### DSP and peripherals

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| ADSP sensor continuity | ![Worked earlier] | n10 | Three RTC wakes produced 405, 407 and 406 gyro samples in their four-second checks. All three remote processors were running each time. |
| Remote processors after wake | ![Working] | review8 | The modem, audio DSP and compute DSP were running after suspend-to-idle. |
| Audio startup | ![Fault] | review6 / review8 | SoundWire port warnings and a clock locking warning still appear on review8. The review6 audio route error was not rechecked. Mic2 delivered data on review6. |
| USB controller | ![Partial] | review6 / earlier | USB networking works in device mode. The separate host controller could disappear under OTG. The review8 fix awaits an OTG device test. |
| USB-C current selection | ![Offline only] | Source review | The TCPM implementation updates the entire selection field. A vendor-derived path can retain a previous bit. See the [driver comparison](STOCK.md#soc-and-board). |

### Other SoC functions

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU frequency scaling | ![Partial] | n10 / review6 | All eight cores came online on review6. Hardware frequency scaling worked on n10 and needs a separate review6 check. |
| Peripheral DMA | ![Unverified] | — | No isolated transfer and error recovery result for the GPI engine. |
| Audio DSP | ![Partial] | review8 | The audio processor was running after wake. A PM clock locking warning persists. |
| Compute DSP | ![Working] | review8 | The compute processor was running after wake and passed the FastRPC test. |
| FastRPC | ![Working] | review8 | The compute DSP passed fastrpc_test 3 of 3 with the fixes carried to 7.4. The sample still logs a handled memory-map error. Audio DSP sessions were not retested. |
| Hardware random source | ![Worked earlier] | review6 | The kernel returned 32 bytes from the hardware source. Statistical quality was outside the check. |
| General crypto engine | ![Unavailable] | n10 | n10 lacked a working QCE path. Storage encryption uses a separate engine. No review6 QCE result. |
| Neural accelerator | ![Unavailable] | n10 | n10 exposed no NPU device. No model execution confirmed on review6. |

## Stage definitions

- **Trial only** — A temporary kernel or experimental component passed on hardware.
- **Working** — The named operation passed on the default setup. Broader reliability and related functions need their own evidence.
- **Partial** — Part of the feature works, or it requires special conditions.
- **Detected** — Linux sees a device or interface. Its intended use still needs confirmation.
- **Worked earlier** — An earlier configuration passed. The current default has no equivalent result.
- **Fault** — A test reproduced a problem on the listed build. The result column describes any later evidence.
- **Blocked** — A specific missing prerequisite prevented the test.
- **Unavailable** — The listed setup lacks a usable driver, device or service.
- **Offline only** — Only a build, simulation or off-device check is available.
- **Unverified** — The records do not establish whether the feature works. A dash means no relevant build was identified.

Results from one device through 22 December 2026. Compiled with AI assistance from test records. [Source and recovery notes](README.md#installation-and-recovery)

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Detected]: assets/status/detected.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Trial only]: assets/status/trial-only.svg
[Fault]: assets/status/fault.svg
[Blocked]: assets/status/blocked.svg
[Unavailable]: assets/status/unavailable.svg
[Offline only]: assets/status/offline-only.svg
[Unverified]: assets/status/unverified.svg
