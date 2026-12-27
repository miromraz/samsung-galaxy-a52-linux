# Galaxy A52 4G · Linux feature status

**Samsung SM-A525F · a52q · SM7125**

[Device guide](README.md) · [Stock comparison](STOCK.md) · [Camera tests](#cameras) · [SoC tests](#processor-and-buses)

On 27 December 2026 the Galaxy A52 4G switched to BengalOS `0.26.1225.2` on `7.4.0-sm7125-a52q-review27` with libcamera a52q13wb3. The 26 camera files matched the installed manifest, the depth driver loaded and all five cameras delivered frames.

September (`0.26.0925.2` on review27) is the automatic fallback. The menu also retains **review26**, review6 and n10. [October results](BRINGUP-2026-10.md) describe an earlier system. The A52 5G and A52s use different hardware.

[How to read the results](#stage-definitions) · **Working** means the operation passed on the installed setup. **Worked earlier** includes results on September with the same review27 kernel.

[Boot and storage](#boot-and-storage) · [Screen and controls](#screen-and-controls) · [Graphics and codecs](#graphics-and-codecs) · [Cameras](#cameras) · [Sound and cellular](#sound-and-cellular) · [Wireless and USB](#wireless-and-usb) · [Sensors and power](#sensors-and-power) · [Processor and buses](#processor-and-buses)

## Boot and storage

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Boot chain | ![Working] | review27 · 27 Dec | Samsung loader → U-Boot → systemd-boot → Linux → Phosh. Both December and the September fallback started Phosh on 27 December. |
| Boot loader update | ![Partial] | systemd-boot 262.2 · 27 Dec | December installed its signed boot loader and kept the previous loader as a fallback. Both active copies matched the image. September booted through the update. QEMU selected the trial once and returned to the default on restart. Cancellation and missing files selected the default. The older loader has yet to be selected on hardware. |
| Desktop login | ![Working] | review27 · 27 Dec | After two returns from December, a duplicate local account blocked Phosh on September. The camera setup rule could create that account while the encrypted home was unavailable. After correcting the rule and account conflict, a normal boot started Phosh with the expected home and camera group. December also started Phosh with the mounted home and video group. |
| CPU cores | ![Working] | review27 · 27 Dec | All eight cores were online on the December desktop. |
| Module integrity | ![Worked earlier] | review27 · 25 Dec | All 819 installed modules matched the December image by SHA-256 on 25 December. The active system has since received new image processor and GC5035 modules. The initial comparison predates these overrides. |
| BengalOS upgrade | ![Working] | review27 · 27 Dec | After two failed early trials and repairs to partition discovery, the locally built December release became the default. The phone started Phosh and renewed the boot attempt without host intervention. |
| Automatic fallback | ![Working] | review27 · 27 Dec | With renewal withheld, the next start reached the September desktop automatically. The first check rejected the extra automount entry for the boot partition. The corrected check also verifies the device number. On a normal December restart the phone renewed after 47 seconds. Recovery from a hang remains unverified. |
| Update slot protection | ![Offline only] | systemd 262.2 · 27 Dec | On a disposable disk, one space-separated list failed to protect both releases. Separate directives prevented eviction. The phone has the corrected rules. No live update attempted. |
| Automatic system updates | ![Fault] | review27 · 27 Dec | The configured A52 update feed returned HTTP 403 when the phone requested the release manifest. The new default uses a locally built image. |
| Spare slot recovery | ![Worked earlier] | September · review27 · 27 Dec | The phone restored 0.26.1210.2 and reinstalled 0.26.1225.2 on 25 December. The release files matched both times. On 27 December the full signature partition check caught nonzero data after the release file. Clearing that space preserved the signed bytes. |
| Partition read-only flags | ![Worked earlier] | September · review27 · 25 Dec | The first installation left GPT bit 60 clear. With explicit local transfer settings, the phone set it on all three spare partitions in both partition tables during restore and reinstallation. This flag does not verify system contents at boot. |
| One-time system selection | ![Trial only] | review27 · 27 Dec | The first return needed a manual mount. The second reached the September greeter automatically. The third restored the September desktop. The return timer cannot wake a sleeping phone. Loss of contact remains untested on hardware. |
| December boot preparation | ![Working] | review27 · 27 Dec | Nonzero signature padding blocked partition discovery. After that repair the partition IDs still differed from those derived from the image hash. Applying the hash option only during early startup restored both mounts and retained verification. |
| Download Mode | ![Worked earlier] | 20 Dec | Volume keys and a direct cable reached Download Mode. Odin read the partition table and restarted the handset. Full restore remains open. |
| Kernel rollback | ![Partial] | review27 | After one-time review28 boots on 25 December the phone returned to review27 with both updated sensor drivers. review26 remains selectable. Recovery from a kernel hang remains unverified. |
| UFS read and write | ![Worked earlier] | review6 | After an 8 MiB write and sync, a direct read returned the same digest. |
| microSD | ![Blocked] | No card | Card insertion, mounting, reads, writes and removal need a physical card. |
| Inline encryption | ![Worked earlier] | n10 | The UFS inline crypto engine was exercised separately from the general crypto engine. |
| System integrity | ![Partial] | review27 · 27 Dec | December verifies the read-only base. The combined boot image is unsigned. Writable files and extensions are outside the check. September still permits a plain mount. |
| December image verification | ![Working] | review27 · 27 Dec | The handset previously verified all 611,298 data blocks in a temporary mapping. On 27 December it booted with the December base mounted read-only through dm-verity. The live mapping matched the expected hash and reported no corruption. |
| Release signature check | ![Offline only] | 0.26.1225.2 · 25 Dec | The original offline checker accepted a missing root signature. The corrected checker verified the release and rejected missing or malformed signatures, a different root and the wrong signer. |
| December startup verification | ![Partial] | review27 · 27 Dec | The default image checks the December root signature before mounting the system. QEMU rejected a different signer. The phone has only booted the valid case. |
| Kernel panic recovery | ![Offline only] | QEMU | The simulated machine returned to n10. Automatic fallback from a panic on the handset remains unverified. |

## Screen and controls

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Physical panel | ![Partial] | review27 | Phosh started and the panel ran at 90 Hz. No visual inspection on this boot. |
| 60 Hz output | ![Worked earlier] | n10 | The DSI panel ran at 1080 × 2400. Switching between refresh modes was not run on review8. |
| 90 Hz mode | ![Working] | review27 · 27 Dec | The active display mode on December was 1080 × 2400 at 90 Hz. Earlier review8 measurements ranged from 89.99 to 90.04 Hz. |
| Backlight | ![Worked earlier] | n10 | Brightness control responded. Persistence across a cold start remains open. |
| Touch input | ![Worked earlier] | Earlier | The STMFTS controller delivered input. Touch accuracy after a 7.4 wake remains open. |
| Side keys | ![Worked earlier] | Earlier / 20 Dec | Power and volume events worked. The volume keys also entered the bootloader recovery path on 20 December. |
| Cover switch | ![Detected] | n10 | The Hall sensor appeared as a lid input. Physical cover events, automatic locking and wake remain unverified. |
| Haptics | ![Detected] | n10 | Linux registered a vibration input device. Physical feedback was not confirmed in the latest checks. |
| Fingerprint | ![Partial] | review16 trial | Enrollment tools passed preliminary checks. Enrollment, verification and unlock with a real finger remain open. |

## Graphics and codecs

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Adreno 618 rendering | ![Worked earlier] | review6 | OpenGL ES 3.2 rendered exact flat colors and gradients offscreen before and after one wake. The pixel check was not repeated on review8. |
| Turnip Vulkan | ![Worked earlier] | 7.3.0-rc5-sm7125 #7 · 4 Dec | Two frames each passed comparison with software rendering under Phosh and directly on the 1080 × 2400 panel at 90 Hz. The later review6 check only enumerated Vulkan 1.3. |
| GPU after wake | ![Worked earlier] | review6 · 22 Dec | No faults in 24 load intervals after three short suspends. Reading GPU state under load triggered faults in all five intervals without sleep. The 27 December test script skips that read. Only the script was checked offline. |
| Venus H.264 encoding | ![Working] | December · review27 · 27 Dec | Main camera input, 219 frames at 1080p and 29.99 fps with sound in Snapshot. The earlier synthetic bitrate miss remains open. |
| Venus synthetic encoding | ![Worked earlier] | September · review27 · 25 Dec | GStreamer encoded all 600 frames in each of eight synthetic 1080p30 clips using H.264 or HEVC. |
| Encoder rate control | ![Partial] | review27 · 25 Dec | Seven of eight clips settled within 15% of target after five seconds. H.264 at a constant 2 Mbit/s delivered 1.55 Mbit/s. A client limit of 49 on the quantizer raised that clip to 1.83 Mbit/s. The default still falls short. |
| Venus H.264 and HEVC output comparison | ![Worked earlier] | review6 | All 60 decoded frames per codec matched software output for H.264 and HEVC. |
| Video across sleep | ![Worked earlier] | n9 | With a session open, 1,800 frame checks matched across 20 seconds of suspend-to-idle. |

## Cameras

### Sensor modes

One of ten a52q13 boots lost the entire camera graph after a macro sensor timeout. The 25 December drivers retry one timeout on GC5035 and S5K3L6XX. On 26 December both the original and updated pairs registered all five sensors in 20 of 20 paired reloads each. All five cameras also appeared on five consecutive boots with the updated drivers. Only simulated bus replies exercised the new retries.

Two other starts on review27 on 26 December had different outcomes on the camera buses. On the shared bus the front camera appeared 1.24 ms after a timeout, too soon to identify which sensor timed out. On a separate bus the main camera (S5KGW1P) logged a timeout reading its chip ID. Its existing retry succeeded 39 ms later. All five cameras appeared on both starts.

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Rear main · S5KGW1P | ![Partial] | review27 · 26 Dec | Processed stills and 1080p video work. On review8 only 10 of 32 starts with 4624 × 3468 color bars succeeded before the cameras stopped responding. No equivalent startup test on review27. |
| Low-light enlargement · main and front | ![Offline only] | 26 Dec · libcamera 97f1d55 | ARM64 simulation exercised three- and five-frame merges, single-frame fallback, front size changes and rejection of short frames. On the phone, review27 offered only 4624 × 3468 and 3264 × 2448 for these inputs. The trial correctly hid both larger sizes. |
| Main wide crop | ![Trial only] | 7 Nov | Eight raw 4624 × 2604 frames ran at about 30 fps. This checked transport at 16:9. |
| A52 Photo | ![Partial] | review27 / 8bd7283 · 27 Dec | The installed GTK app showed 360 × 480 previews from Main and Front and saved a 6528 × 4896 front JPEG. After the update it saved a 4624 × 3468 Night JPEG. Both used temporary storage. The headless compositor gave no window focus, so the test simulated it. Touch, locking, gallery access and the normal Pictures folder remain untested. |
| Exposure compensation | ![Partial] | December · review27 · [a80029b](https://github.com/miromraz/bengalos-device-packaging/commit/a80029b7cb7c8ffb746afdadba4ad1b7081660be) · 27 Dec | Main Photo and Pro with automatic shutter and ISO both brightened the preview and saved JPEG at +1 EV compared with −1 EV. All four 4624 × 3468 files decoded with the requested signed EXIF bias. The test used automated controls on a private display. Exact stop accuracy and the rest of the range need measurement. |
| Main Pro photo | ![Partial] | December · review27 · [aa44120](https://github.com/miromraz/bengalos-device-packaging/commit/aa44120bd071d292d011bf2ed8e4aef3a573787d) · 27 Dec | Changing from 1/1000 s to 1/100 s brightened the preview. The installed app saved a 4624 × 3468 JPEG at ISO 400 and 9.997 ms. The processor used the requested 6500 K preset gains. A separate command saved ISO 800 at 24.998 ms. Both files decoded. Touch, color accuracy and the full stock exposure range remain open. |
| Pro tone controls | ![Partial] | December · review27 · [8612eb5](https://github.com/miromraz/bengalos-device-packaging/commit/8612eb5cb4b9b5847db961124e66483f0f6c1e11) · 27 Dec | Changed contrast, highlights, shadows, saturation and tint without restarting preview. Two 16 MP JPEGs had the expected tint values with scene color removed. Reset cleared all five settings. The test used automated controls. Physical touch and comparison with Android remain open. |
| Rear lens switching and save | ![Working] | December · review27 · [1157e19](https://github.com/miromraz/bengalos-device-packaging/commit/1157e195646dd1203d841f17d228d2ae1500bb3c) · 27 Dec | A52 Photo switched from Macro to Ultra-wide in one run and from Ultra-wide to Macro in another. Each preview updated five times before the automated shutter. Both JPEGs decoded with exposure and orientation tags in temporary storage. The test used a private display. |
| Main panorama | ![Partial] | December · review27 · [47dee52](https://github.com/miromraz/bengalos-device-packaging/commit/47dee52057c66ef123433a131475a19fda525eb8) · 27 Dec | The first build (`8338a7a4`) joined five generated views into a 2572 × 1708 JPEG but failed to open the real 1920 × 1080 preview. Build `a2bc4084` cropped eight rows from 1920 × 1088. On a stationary phone, 14 preview updates yielded one view and no false panorama. Handheld stitching, seams and touch remain unverified. |
| Main full resolution | ![Partial] | review27 · 27 Dec | After reboot, `a52-photo` with library 8bd7283 and the updated ICP driver saved a native 9248 × 6936 JPEG at 100.127 ms. It decoded. `a52-dng` with 09669f8 saved a metered 10-bit raw file at the same size. Detail and noise need a matched scene. |
| Rear ultrawide · S5K3L6 | ![Partial] | December · review27 · 1157e19 · 27 Dec | A52 Photo saved a 4000 × 3000 JPEG at 29.988 ms. An earlier trial put all 84 measured edges within one pixel of reference geometry. Color and exposure still need a scene comparison. |
| Ultrawide viewfinder | ![Partial] | December · review27 · 1157e19 · 27 Dec | The app displayed a 360 × 480 portrait preview. In an earlier trial the 2000 × 1500 viewfinder passed 49 of 49 edge checks. The uncorrected control missed by up to 34 pixels. The app preview and 1080p crop still need geometry checks. |
| Rear depth stream · GC5035 | ![Working] | 27 Dec · review27 | The December default returned two depth frames. On September the 48× gain limit caused 52 mismatches in 55 exposure decisions. With driver `008ead9e5`, all 307 decisions matched the reported settings across 300 frames at 1440 × 1080. Earlier tests reached 2592 × 1944 processed and 2600 × 1944 raw. Portrait separation remains untested. |
| Simultaneous main and depth streams | ![Worked earlier] | 27 Dec · review27 | Direct capture delivered 1,000 main and 1,003 depth frames in raw mode. In a separate run both cameras produced 1440 × 1080 previews with statistics at about 30 fps. No sequence gaps or frame errors. |
| Paired portrait previews | ![Trial only] | 27 Dec · review27, libcamera `51d82ae` | Starting the main sensor first and allowing time for replies cleared the earlier gaps and shutdown errors in one capture. All 61 main and 94 depth exposure decisions matched the reported settings. Estimated first-row exposure midpoints differed by 4.403 ms. Full-size pairing and blur remain untested. |
| Rear macro · GC5035 | ![Partial] | December · review27 · 1157e19 · 27 Dec | A52 Photo saved a 2576 × 1932 JPEG at 30.117 ms. The earlier 2592 × 1944 pattern passed but the torch exposure test failed. Focus and color at about 4 cm still need a lit subject. |
| Front · IMX616 | ![Partial] | review27 · 27 Dec | After reboot, `a52-photo` with 8bd7283 and the updated ICP driver saved a native 6528 × 4896 JPEG at 79.986 ms. It decoded. `a52-dng` with 09669f8 saved a metered 10-bit raw file at that size. An earlier pattern lost eight columns. Edge content and orientation remain unchecked. |
| Front preview endurance | ![Partial] | 12 Dec trial | 4,500 frames without gaps in 299.3 seconds. Long exposures in darkness held preview to about 15 fps. Daylight 30 fps remains open. |
| Front restart fault | ![Fault] | 12 Dec trial | Switching from two libcamera sizes to direct raw capture caused empty frames and a memory fault in three of six boot cycles. Recovery required rebooting. That sequence has not been rerun on review8. |

### Focus and lighting

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Lens drive · AK7374 | ![Partial] | 4 Dec / review8 | The lens moved one coarse step every 33.3–33.4 ms in the December trial. review8 accepted focus positions through the AK7375 driver and read them back. Movement was not observed on review8. |
| Manual focus | ![Partial] | December · review27 · aa44120 · 27 Dec | The last lens write before capture matched the requested 1 dioptre in the app and 10 dioptres on the command line. The test did not measure optical position or sharpness. |
| Autofocus accuracy | ![Blocked] | Flat scene | The scene had insufficient contrast to verify repeatable focus at 10 cm and 2 m. Lens movement alone cannot confirm sharpness. |
| Optical stabilization | ![Partial] | review27 · 26 Dec | Earlier trials showed a response to motion. The updated driver kept power balanced across a 15-second sleep. The rear camera then delivered 40 frames. Blur reduction is unmeasured. |
| Torch control | ![Partial] | 4 Dec / review8 | The torch control accepted a setting on review8. Light was not observed. Optical output did not pass the brightness check in three December runs. |
| Synchronized flash | ![Fault] | 4 Dec | None of three synchronization runs produced a lit frame. The timing and illumination still need separate checks. |

### Image processing

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Short frame capture | ![Working] | review27 / a52q13wb3 · 27 Dec | Each of five cameras delivered two nonempty viewfinder frames on the December default. No pictures saved. |
| Software ISP | ![Worked earlier] | review8 | libcamera streamed all five sensors at 640 × 480 through raw capture and the GPU software ISP. Only buffer delivery was checked, not color or sharpness. |
| Desktop camera stream | ![Working] | review27 / a52q13wb3 · 27 Dec | The December desktop exposed all five cameras to PipeWire. The main camera delivered 12 of 12 requested 1440 × 1080 NV12 frames to a user process. It returned to idle afterwards. The main camera did not offer 1280 × 720. Snapshot later saw the desktop camera portal report a camera. The permission dialog and physical shutter remain untested. |
| Snapshot main photo | ![Partial] | December · review27 · Snapshot 3f28c947 · 27 Dec | The earlier trial required a temporary camera policy. With the installed policy and desktop services, switching from Video to Photo restored the larger picture size. A 4624 × 3468 JPEG decoded and preview resumed. The test used simulated keys on a virtual display. Touch and a visible permission prompt remain untested. |
| Snapshot main zoom and focus | ![Partial] | December · review27 · Snapshot 3f28c947 · 27 Dec | A 1.95× request measured 1.97× in preview and 1.94× in a 4624 × 3468 JPEG. After the focus shortcut, the camera reported scanning and then focused. Continuous autofocus was active. Touch focus and sharpness at known distances remain open. |
| Snapshot rear lens changes | ![Partial] | December · review27 · Snapshot 3f28c947 · 27 Dec | Simulated keys cycled from Main through Macro and Ultra-wide and back. Zooming out switched to Ultra-wide. Zooming in returned to Main. Both secondary lenses saved photos and resumed preview. Lens changes during recording remain unavailable. |
| Snapshot selfie angles | ![Partial] | December · review27 · Snapshot 3f28c947 · 27 Dec | The two settings originally gave the same view. With the [front camera fix](https://github.com/miromraz/bengalos-device-packaging/commit/d084c09d3f83abc400963bdc0b1b8e39190e4507) active after reboot, the narrow view magnified the center by 1.239× in preview and 1.231× in saved photos. Both JPEGs decoded at 3264 × 2448. Simulated keys only. Touch, orientation and a matched Android comparison remain open. |
| Hardware preview | ![Partial] | review27 / a52q13 | 600 frames at 1920 × 1088 and 150 at 3840 × 2176 ran at 29.99 fps. These were streams, not recordings. |
| Bayer and image processing | ![Worked earlier] | September · review27 · 27 Dec | Hardware BPS and IPE processed single full-resolution frames from Main and Front with the updated ICP module. The earlier ultrawide output matched the reference with the same input. |
| Image front end comparison | ![Trial only] | 28–29 Oct | In one stable-light comparison against Android, luma differed by 1.1%. Two other attempts had changing light. Lens position and motion were not fully controlled. |
| Image processor replay | ![Worked earlier] | September · review27 / a52q13 | Ten multi-frame processing steps and the final picture matched the Android reference byte for byte in 863 ms. |
| Manual white balance | ![Partial] | review27 / a52q13 · 25 Dec | A52 Video supplies the missing main-camera gain curve privately. All five presets reached frame metadata. The 6500 K setting carried through preview and a 98-frame 1080p recording. The temperatures are approximate. On 27 December A52 Photo aa44120 used the same private profile for its 6500 K preset. |
| Rear white balance timing | ![Worked earlier] | September · review27 / a52q13wb3 · 25 Dec | On a52q13 the image and metadata changed two frames early. After installation, all 45 frames matched the requested settings in the image, ISP acknowledgements and metadata. In a separate 98-frame stream, metadata showed 14 frames per preset and 28 on Auto. |
| Consecutive single-frame changes | ![Trial only] | review27 / a52q13wb3 · 25 Dec | A previous trial merged adjacent requests. In an isolated session the revised pipeline delivered all ten alternating single-frame settings within a 45-frame stream. |
| Automatic image controls | ![Partial] | review27 / a52q13 | Focus used phase data in 595 of 596 decisions. Real-scene sharpness, color and exposure need a lit subject. |
| Hardware ISP on default | ![Partial] | review27 / a52q13 | Hardware still processing works. Optional IPE preview loses statistics after several starts and can block capture until reboot. It stays off. |
| Rear HDR | ![Partial] | review27 / [A52 Photo 24ad746](https://github.com/miromraz/bengalos-device-packaging/blob/24ad7465fca75dd7f2855d4b03317f6260982f27/a52q/photos/a52-photo) · 27 Dec | On December, the installed HDR shutter saved a six-frame 4624 × 3468 JPEG. The decoded brightness median was 84 of 255. The test simulated window focus. Touch, motion and a matched Android comparison remain open. |
| HDR exposure timing | ![Trial only] | review27 / 8bd7283 · 27 Dec | In an isolated trial, the intended bright frame measured 0.22 times the reference and the merge failed. With three frames of sensor delay it measured 1.93 times the reference and the merge took 769 ms. The short exposure was too close to black to check precisely. The app now uses that delay only in HDR mode. |
| Low-light HDR | ![Fault] | review27 / 8bd7283 · 27 Dec | Both dark-room HDR attempts fell back to photos without HDR. The three low-light inputs averaged 2, 0 and 2 out of 255. A synthetic low-light merge passed. A52 Photo accepts only ordinary HDR. |
| Night and noise reduction | ![Partial] | review27 / A52 Photo b1be8cc · 27 Dec | September combined five frames in Photo and twelve in Night. The shadows were very dark. In a brighter scene on December, Photo combined three frames and Night twelve at 20.023 ms per frame. Saving each JPEG preserved its median brightness, 62 and 60 respectively. The cause of the earlier dark shadows remains open. |
| Low-light exposure | ![Partial] | review27 / A52 Photo with 8bd7283 · 27 Dec | On September the installed 16 MP Photo and Night modes used 250.33 ms per frame in place of the earlier 100 ms preview setting. Night recorded that shutter time in the JPEG. Neither shot establishes exposure accuracy. |
| Multi-frame tuning cache | ![Trial only] | review27 / a52q13wb3night2 · 26 Dec | With older tables present, the packaged camera created separate tables and reused them on the second capture. The old files were unchanged. |
| Low-light mode selection | ![Partial] | review27 / A52 Photo with 8bd7283 · 27 Dec | With HDR off, Photo selected five frames. Night selected twelve. Median brightness was 1 and 0 out of 255 in separate dark captures. The 26 December brightness gap (2 versus 50) remains unexplained. On December in brighter light, Photo combined three frames. The single-frame Photo and six-frame Night cases have synthetic command tests only. |
| Low-light processing | ![Trial only] | review27 / a52q13wb3night2 · 26 Dec | On the phone, single-frame, five-frame and Night processing agreed within one brightness level on twelve synthetic gray patches. This test excludes the sensor, real noise and motion. |
| Dark-scene sensor readings | ![Trial only] | review27 / night2 diagnostic · 26 Dec | With both modes at 250 ms, the median green value was 65–66 on a 10-bit scale before merging. The Night helper uses 64 as black. Its output stayed dark. |
| Front 1080p60 | ![Trial only] | review28 · 25 Dec | The 3264 × 1836 sensor mode produced 240 frames at 1920 × 1080 and 60.06 fps. All 240 statistics buffers arrived. |
| Main high-speed raw | ![Trial only] | review28 · 25 Dec | 1,920 frames at 2000 × 1128 and 240.59 fps. No missing or flagged frames. Single-interface processing was correctly refused at this rate. |
| Main 1080p60 | ![Fault] | review28 · 25 Dec | The 3328 × 1872 sensor mode hit a VFE0 fault during processing. After queue cleanup the 4624 × 3468 mode delivered 120 frames at 29.99 fps. |
| Ultrawide 16:9 | ![Trial only] | review28 · 25 Dec | The test initially bypassed the camera switch. Selecting its ultrawide input produced 120 frames at 1920 × 1080 from the 4000 × 2256 mode at 30.02 fps. All 120 statistics buffers arrived. |
| Single Take | ![Partial] | December · review27 · [c69f58e](https://github.com/miromraz/bengalos-device-packaging/commit/c69f58e353c672be3a8ea9b340cf4fa86cba78d7) · 27 Dec | On Main, automatic stop triggered 10.071 seconds after the first recording preview. The MP4 decoded with 305 video frames and 476 AAC packets. The app picked one frame and saved color and monochrome 1080 × 1920 JPEGs. The phone was stationary and the test drove GTK controls. Touch and selection during motion remain untested. |
| Single Take replay | ![Partial] | December · review27 · [e78afde](https://github.com/miromraz/bengalos-device-packaging/commit/e78afde7531830a20bdf447f39ac6b1d7a7663d4) · 27 Dec | The test requested Stop and save 4.002 seconds after the first recording preview. The app saved the original with sound, two JPEGs and a silent 1080 × 1920 edit. All 135 replay frames decoded in three matching groups of 45. The phone was stationary. The replay button appeared, but the test did not open the player. Touch and automatic selection of a moving subject remain unverified. |
| 4× Hyperlapse | ![Partial] | December · review27 · [80c7eaa](https://github.com/miromraz/bengalos-device-packaging/commit/80c7eaa332ef0598809d2dfeee0123a8ebb845b3) · 27 Dec | Eight seconds on Main produced 60 frames in two seconds. Stop and save in headless GTK produced 64 frames in 2.133 seconds. Both silent 1080p MP4s decoded with portrait rotation. The phone stayed still. Motion correction and touch are untested. |
| Automatic Hyperlapse | ![Partial] | December · review27 · [5b5badd](https://github.com/miromraz/bengalos-device-packaging/commit/5b5baddaae0d8b1eced447d800e9ef2a5a9658da) · 27 Dec | **Main → Auto TL** selected 26 of 253 frames at 4×, 8× and 16×. The silent portrait 1080p MP4 decoded. A one-second command-line capture saved eight frames. The phone stayed still. Changes in subject motion and recovery after an interrupted save were tested only with generated footage. |
| Night Hyperlapse | ![Partial] | December · review27 · [49579af](https://github.com/miromraz/bengalos-device-packaging/commit/49579af0f9b754b2489ceb6ab30c3f0bfc5cf0a1) · 27 Dec | **Main → Night TL** combined frames at 4× and saved a 63-frame silent 1080p MP4. The stationary scene was bright enough to skip the shadow lift. A temporary client requesting 3.5 ms exposures confirmed the lift survived encoding. That deliberately underexposed clip remained very dark. Quality in natural low light and with moving subjects is unverified. |
| A52 Video brightness | ![Partial] | December · review27 · [a266115](https://github.com/miromraz/bengalos-device-packaging/commit/a26611520f0d1858848f715ffeca54fc4c72b152) · 27 Dec | Older MP4 and live JPEG exports lost four dark steps to black and four light steps to white. A JPEG trial retained all 12 levels. So did the installed recorder through 1080p hardware encoding and decoding. The 4K chart with audio ran only on the host. Real scenes and panel color remain unverified. |
| A52 Video app | ![Partial] | December · review27 · 27 Dec UTC | In headless Phoc the installed app showed a live Gyro viewfinder. Stop and save produced a 1920 × 1080 MP4 with portrait rotation and stereo AAC. Both tracks decoded. Earlier September trials saved 98 frames on close at 1080p and 98 on hide at 4K. Touch, physical orientation and screen locking during capture remain open. |
| View photo and Play last clip | ![Partial] | December · review27 · [6579c91](https://github.com/miromraz/bengalos-device-packaging/commit/6579c9161d26ef35af283d7416f5934a187a96de) · 27 Dec | The installed apps opened a test JPEG in Loupe and a silent MP4 in Livi. The private display showed the expected still and both video colors. The test simulated saving. Touch and opening a fresh capture from the usual folders remain untested. |
| Camera app switching | ![Partial] | December · review27 · Video 208ac9a and Photo 24ad746 · 27 Dec | Opening Photo took focus from Video. Video automatically saved a 1080p MP4. All 112 H.264 and 174 stereo AAC frames decoded. Photo opened a preview after the save. Another window took focus and the preview stopped. The microphone suspended. The test used separate GTK processes on a private display. The physical app switcher remains untested. |
| Camera startup cancellation | ![Partial] | December · review27 · [5aa5884](https://github.com/miromraz/bengalos-device-packaging/commit/5aa58847df11adee6011e7ef6d6f497a28de78d0) · 27 Dec | An earlier helper started streaming despite a pending stop in host tests. On the phone, a deliberate delay allowed focus to change during startup. The installed Video recorder and Photo preview both cancelled before streaming. This covers the delay before startup. |
| Interrupted recording | ![Partial] | review27 / a52q13wb3 / 3eee981 · 25 Dec UTC | The old recorder deleted the capture on a save error in host tests. On the A52 a late filename collision left a private copy. After restarting, the app recovered 65 frames at 1080p and 100 AAC packets. Both tracks decoded. The occupied file survived. Power loss, physical storage faults and touch controls remain untested. |
| A52 Video shutter | ![Partial] | December · review27 · [f9f6fdb](https://github.com/miromraz/bengalos-device-packaging/commit/f9f6fdb2d9038c27f03bd1d80f8622ada764ca82) and [a740ab6](https://github.com/miromraz/bengalos-device-packaging/commit/a740ab6776a7abedc6c913c7c4ff899b7ec73f6a) · 27 Dec | Main saved a 2160 × 3840 JPEG before recording stopped. Front, Ultra-wide and Macro saved 1080 × 1920 JPEGs. The update saved three photos during Main 1080p, including the last request at Stop. All five MP4s decoded with stereo AAC. The front photo matched the clip more closely than a mirrored copy. Simulated presses and temporary storage. Touch, physical sync and Samsung’s larger still remain open. |
| Photo from a 4K clip | ![Worked earlier] | September · review27 / a52q13wb3 / 006fcea · 25 Dec UTC | Under headless Phoc the installed app selected frame 66 of 98 at 2.151 s. The 2160 × 3840 JPEG matched a sequential decode byte for byte. The test used the last clip and temporary storage. Touch, the normal file chooser and gallery visibility remain open. |
| Lens switching in A52 Video | ![Worked earlier] | September · review27 / a52q13wb3 · 25 Dec UTC | The simple pipeline initially refused the front video format. With the hardware path enabled inside the app, the selected sensor matched at preview and recording after each switch from Main. GTK ran under headless Phoc. |
| Front 1080p with audio | ![Partial] | December · review27 · Snapshot 26b42c2e · 27 Dec | Snapshot originally recorded at 14.16 fps. After the update, all 220 frames decoded at 30.00 fps with mono MP3 audio. The longest interval was 33.33 ms. Audio started 3.33 ms after video and ended 7.08 ms later than video. Earlier A52 Video and command-line clips used AAC. Orientation, color and physical sync need checks. |
| Ultrawide 1080p with audio | ![Partial] | December · review27 · Snapshot 4bef0eb0 · 27 Dec | After switching from Main, Venus encoded 224 frames at 30.01 fps. All decoded. The longest interval was 33.33 ms. The mono MP3 track ended 6.69 ms after video. Shift+T saved a 1080p still and Photo mode finalized the clip. Distortion correction, stabilization and physical sync remain open. |
| Macro 1080p with audio | ![Partial] | December · review27 · Snapshot 172a1d2f · 27 Dec | A 66.67 ms gap on 4bef0eb0 disappeared after isolating preview timing feedback. All 228 frames decoded at 30.02 fps. The longest interval was 33.33 ms. The mono MP3 track ended 6.97 ms after video. Close focus, color and physical sync need a lit target and a timing reference. |
| Snapshot main video and stills | ![Partial] | December · review27 · Snapshot 3f28c947 · 27 Dec | Shift+T saved a 1920 × 1080 JPEG while the main camera and microphone were recording. The still and all 219 video frames decoded. Samsung’s larger 4624 × 2604 still during video remains unavailable. |
| Snapshot main microphone recording | ![Partial] | December · review27 · Snapshot 3f28c947 · 27 Dec | An earlier clip ended audio 218 ms early. Both tracks now use a shared timing reference. The installed app recorded 280 mono MP3 frames with the desktop microphone. Audio started 0.66 ms after video and ended 11.62 ms later than video. Both devices returned to idle. Physical lip sync remains untested. |
| Snapshot hardware encoding on Main | ![Working] | December · review27 · Snapshot 3f28c947 · 27 Dec | The original setting produced an empty file. After reboot, the installed app used the Qualcomm Venus encoder for Main 16∶9 H.264. The 7.30 s clip with sound decoded all 219 frames at 29.99 fps. The longest interval was 33.67 ms, down from 67 ms with software encoding. The app ran on a virtual display. Color accuracy, sustained recording and power use remain unverified. |
| Snapshot hardware encoding on Front | ![Working] | December · review27 · Snapshot 26b42c2e · 27 Dec | With the installed camera plugin 118cc568 and the normal desktop services, Snapshot used Venus for 1080p H.264. Shift+T saved a 1920 × 1080 JPEG before stop. Switching to Photo completed the 7.33 s file and restored front preview. The test used simulated keys on a virtual display. |
| Snapshot hardware encoding on Ultra-wide and Macro | ![Working] | December · review27 · 27 Dec | Snapshot 4bef0eb0 on Ultra-wide and 172a1d2f on Macro used Venus for 1080p H.264 with camera plugin e792f3c8. On each lens, Shift+T saved a 1080p JPEG while the microphone was active. Switching to Photo closed the clip and resumed preview. Both tests used simulated keys on a virtual display. |
| Rear 1080p with audio | ![Partial] | review27 / a52q13 · 25 Dec | The installed command-line recorder saved 151 H.264 frames at 30.13 fps and 235 AAC packets. The five-second MP4 decoded. The tracks ended 1 ms apart. Physical lip sync remains open. |
| Video stabilization on Adreno 618 | ![Trial only] | review27 · 26 Dec UTC | The OpenGL ES warp matched Samsung’s CPU output for four synthetic 1080p frames and a C reference for two more. All 12 timed draws finished within 33.33 ms (mean 10.31 ms, longest 23.30 ms). These timings exclude motion estimation, capture and encoding. Live motion correction remains open. |
| Image measurements for stabilization | ![Trial only] | review27 · 26 Dec UTC | The CPU and Adreno 618 agreed on all 109,752 row and column sums across 17 synthetic frames. The test reused a shared image buffer. The GPU sums still need comparison with Android on live video. |
| Stabilizer and GPU together | ![Trial only] | review27 · 26 Dec UTC | With synthetic images and gyro samples, the phone returned 53 matching frame checksums with an eight-frame delay. The 33 corrected frames averaged 26.67 ms after submission, down from 38.94 ms in the serial test. Including input delivery, 3 of 33 exceeded 33.33 ms. The camera and encoder were idle. |
| Stabilizer startup | ![Trial only] | review27 · 26 Dec UTC | Four of 20 center crops exceeded 33.33 ms after submission. A separate direct-copy trial matched all 20 crops within that budget. Including input delivery, 7 of 20 missed the deadline. The separate live trial below used only center crops. |
| Live stabilizer input | ![Partial] | December · review27 / a52q13-vdis · 27 Dec UTC | Main with Gyro received 112 camera frames and produced 103 center crops. A five-second command used 161 inputs and produced 152 crops before trimming. Before MP4 conversion, encoded timestamps differed from exposure starts by at most 0.492 ms in the app and 0.500 ms on the command line. The phone stayed still. The earlier trial found no usable mounting matrix. Axis alignment and motion correction remain open. |
| MP4 start and end | ![Partial] | review27 / a52q13-vdis / c9d56ec · 26 Dec UTC | Conversion skipped 30 of 72 frames with a late microphone start. The installed fix preserved all 72 frames and 113 AAC packets in a new 1080p clip. The tracks began 6 ms apart and ended 16 ms apart. Both decoded. Physical sync still needs a moving and audible reference. |
| Recording after sleep | ![Partial] | review27 / a52q13wb3 + clock fix · 26 Dec | Before the fix, frames were dated 14.5 seconds in the future. After reboot and sleep, 20 frames arrived 89–131 ms after their timestamps. A three-second clip had 91 video frames and 141 AAC packets. Both tracks decoded and ended 7 ms apart. The file had increasing timestamps. Output rounding reproduced a warning in a separate simulation. Physical sync remains open. |
| Camera and gyro timing | ![Offline only] | 1080p30 simulation · 26 Dec UTC | With synthetic motion, moving the frame timestamp one frame earlier reduced residual vertical motion from 4.76 to 0.30 pixels RMS. Changing only when gyro samples arrived left 4.78 pixels. The live trial used unshifted timestamps. A moving target is needed to check the offset. |
| Rear 4K with audio | ![Partial] | review27 / a52q13 · 25–27 Dec | The recorder saved 150 frames at 3840 × 2160 and 29.99 fps with 234 AAC packets. On 27 Dec all 116 video frames and 180 audio frames decoded from a December app recording with a simultaneous JPEG. Longer recordings, stabilization and picture quality need testing. |

## Sound and cellular

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Loudspeaker | ![Partial] | October / review6 | October playback worked. Silent playback completed on review6 despite routing and SoundWire warnings. Audible output on review6 still needs a listening check. |
| Earpiece | ![Partial] | review27 | Call mode selected the earpiece and muted the lower amplifier. No live speech test. |
| Mic2 capture | ![Worked earlier] | review6 | PipeWire returned 48,000 varying samples. Speech clarity and the other input paths remain open. |
| Headset jack | ![Detected] | Earlier hardware · December profile · 27 Dec | A virtual ALSA card exposed a startup order problem. The [updated profile](https://github.com/miromraz/bengalos-device-packaging/commit/781786942eb5aa3ec32a73d475820e514a34b14a) now enables the headset microphone before opening the voice path. Recording with a four-pole headset and automatic route switching remain untested. |
| Modem processor | ![Working] | review27 · 27 Dec | On December, ModemManager detected one modem and reported the SIM missing. |
| Mobile data | ![Blocked] | No SIM | Registration, IP assignment and sustained transfer require a SIM. |
| SMS | ![Blocked] | No SIM | Sending and receiving messages remain unverified. |
| Voice calls | ![Blocked] | review27 | No SIM. Call setup and two-way audio remain unverified. Do not rely on emergency calls. |
| Voice audio endpoint | ![Partial] | December · review27 · 27 Dec | One voice session started and stopped. The new audio profile opens the session after microphone setup. Both the initial fix (`5a3dbfdf`) and the later mute fix (`e82f198b`) loaded automatically after their respective reboots. Two-way speech remains untested. |
| Speakerphone | ![Partial] | December · review27 · 27 Dec | The original service reported success but left the lower amplifier muted. With `e0587e45` both amplifiers switched on and returning to the earpiece muted the lower one. The [updated service](https://github.com/miromraz/bengalos-device-packaging/tree/18fd13e9b8fa99a6bf384ef6c7b8d093378abce0/a52q/calls) (`6f87d9fc`) cleared its speaker status in a simulated hang-up with HiFi restored first. No listening test. |
| GNOME Calls buttons | ![Partial] | December · review27 · 27 Dec | Calls `71ccdb39` handled refusals from a simulated service. A separate dummy call relayed button requests to the real microphone and amplifier controls. Installed [Calls and Phosh changes](https://github.com/miromraz/bengalos-device-packaging/tree/19fb601325fcb195ad9e0c6f1a7b1b17fbcf69f0/a52q/calls) after the two screens disagreed about mute and speaker status. |
| Call proximity | ![Partial] | December · review27 · Phosh `3987065d` · 27 Dec | A quick hangup left a sensor request active in the previous shell. The [updated shell](https://github.com/miromraz/bengalos-device-packaging/commit/22fcedbe20e6725134ca3fa4e68bed9a2509e65f) released it before the reply and recovered after a simulated sensor service restart. Three simulated near events produced three screen covers on a private display. The shell started at boot. Physical screen blanking and an actual call across sleep remain open. |
| Deferred alerts and surviving calls | ![Partial] | December · review27 · Phosh `6a079e8f` · 27 Dec | Phosh `3987065d` displayed an incoming call before the dialler allowed it. Ending a waiting call also released proximity while another call was active. A trial fixed both. After reboot, the installed shell respected the delay, handled an early answer, restored a held call and released the simulated sensor when the call service stopped. Private display. Physical proximity and carrier call waiting remain open. |
| Selecting a caller on the lock screen | ![Partial] | December · review27 · [Phosh `6a079e8f`](https://github.com/miromraz/bengalos-device-packaging/commit/e32dcdd2449eab417cb1b2487da61803eff39e17) · 27 Dec | With Phosh `3987065d`, selecting the first of two call rows and pressing Hang up targeted the second caller. The updated shell targeted the first caller. Tested before installation on the A52 with a virtual pointer, accessibility controls and simulated callers. The phone then booted the same binary. No physical touch or modem call. |
| Lock-screen calls | ![Partial] | December · review27 · 27 Dec | Phosh `7cef4633` answered and ended a dummy call through accessibility controls. With simulated audio replies, Phosh `0b3647fc` and Calls `6633f4a8` reflected each other’s Mute and Speaker changes. Both started at boot. Phosh `3987065d` later fixed a [shutdown error](https://github.com/miromraz/bengalos-device-packaging/commit/0119eff55be1bbb90a63c29ea189f15c6460dd1e) after a simulated call. With the installed audio service on an isolated display, unmuting a second dummy call in Phosh cleared Mute in Calls and restored microphone gain. Touch, ringing and calls on the live lock screen remain untested. |
| Audio after hang-up | ![Partial] | December · review27 · 27 Dec | After a simulated call, the phone selected Mic1 instead of Mic2. Service `b82bad16` fixed that. Service `65215917` restored Mic2, the speaker, volume and mute settings after paired requests. Two duplicate service requests preserved the existing desktop mute setting. When another client entered voice mode first, the wrong microphone still returned. [Service `9394cd7b`](https://github.com/miromraz/bengalos-device-packaging/commit/339e0a2a32e6a2719ced7bbccf1c601e917586cd) restored Mic2 and respected a separate client’s later choice of Mic1. The modem event was simulated. |
| Call list and declined calls | ![Partial] | December · review27 · [Calls `37dd44cf`](https://github.com/miromraz/bengalos-device-packaging/commit/b2369048c5baa1df505fccc842f9d57537bcc4ef) · 27 Dec | Calls `78f6149b` sent two missed-call alerts after two local declines. The candidate sent none. Show calls identified a dummy number and a withheld caller. After reboot, activating Hang up on an incoming dummy call produced no missed-call alert. Private display and notification receiver. Real callers, delayed caller ID and touch remain untested. |
| Rapid answers and call removal | ![Offline only] | Calls `78f6149b` and `37dd44cf` · 27 Dec | ARM simulation checked state labels, quick answers and cancellation during the 100 ms incoming alert delay. In the later build, removing an incoming call before the timer expired stopped the alert. Late state changes could no longer reopen it. The modem and lock screen still need checks. |
| Overlapping calls | ![Partial] | December · review27 · [Calls `78f6149b`](https://github.com/miromraz/bengalos-device-packaging/commit/e61e1163f73af8385e14ea39667b6ca41451c041) · 27 Dec | Calls `6633f4a8` requested desktop audio while a second simulated call was active. After the update and reboot, ending the first call kept the voice path open. Microphone gain measured zero on both sides of that hang-up and returned to 84 on unmute. Ending the second call restored desktop audio. The reverse order and declining a second call used simulated audio replies. Carrier call waiting and switching between callers remain untested. |
| Mute across voice sessions | ![Partial] | December · review27 · `b369ea91` · [profile `e82f198b`](https://github.com/miromraz/bengalos-device-packaging/commit/781786942eb5aa3ec32a73d475820e514a34b14a) · 27 Dec | The service stopped requesting unmute on failed switches. Four readings still showed nonzero gain at the start of a muted session. With the revised profile, all 302 readings taken with the voice streams prepared before unmute showed zero. Calls `6633f4a8` and Phosh `3987065d` agreed on both dummy calls. Explicit unmute restored gain to 84. Sampling gaps reached 30.55 ms. Brief changes and speech at the remote end remain unverified. |
| External microphone changes | ![Partial] | December · review27 · [`cb9113de`](https://github.com/miromraz/bengalos-device-packaging/commit/34635916647feb94d30e41bda0921787085c30d6) · 27 Dec | The service previously reported mute while the microphone was on. With the update, Calls and Phosh on a private display followed a second client’s changes during a dummy call. Muting from Calls and unmuting from Phosh also matched the source state and transmit gain. Rejected requests and late replies were tested in simulation. No remote speech test. |
| Call microphone and mute | ![Partial] | December · review27 · 27 Dec | The unmuted bottom mic initially returned silence. After the startup fix, 33,035 of 36,000 local samples were nonzero, zero while muted and 32,931 after unmuting. What reaches the other caller remains unknown. |
| GNSS data access | ![Worked earlier] | September · review27 · 25 Dec | The raw GPS socket now permits root and GeoClue. Permission checks allowed GeoClue and denied an unrelated local account. |
| GPS sharing and shutdown | ![Working] | December · review27 · bridge e312e073 · 27 Dec | Two readers shared one GPS session. A quick reconnect kept it alive. After the last reader left, the modem acknowledged shutdown and the service exited in 5.18 s. Reopening the socket returned data in 1.55 s. A position fix can take longer. Battery savings are unknown. |
| GNSS position fix | ![Partial] | review27 · 26 Dec | In alternating indoor cold starts the old helper timed out three times. The candidate got fixes in 69, 108 and 22 seconds with better reception. After installation and reboot the revised helper got a fix in 48.8 seconds. Outdoor accuracy is unmeasured. |
| GPS delivery to apps | ![Partial] | December · review27 · Phosh 0b3647fc · bridge 759fd447 · 27 Dec | In a private offline session with the phone’s receiver, Phosh allowed location access when enabled. Maps received 11 updates, none before a fix. Turning Location off left Maps open, hid its marker and disconnected GeoClue from the GPS feed. GeoClue refused a new request. The regular desktop stayed off. |
| Location off in Phosh | ![Working] | December · review27 · GeoClue 2.8.2 · 27 Dec | Two agents ran at login. Clocks was an active location client even with Location off. After [disabling the demo agent at login](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#location-in-phosh), Phosh and Clocks started normally. GeoClue explicitly refused a new request, reported no active use and left GPS idle. This checks startup with Location off. |
| GNOME Maps | ![Partial] | December · review27 · Maps 51.2 · 27 Dec | With the [GeoClue client fix](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#gnome-maps), two offline sessions each delivered eleven updates with none before a fix. The first run saw two marker matches, below the required three. The first indoor fix took 50.3 s with assistance retained. After the service restarted with a recent fix, it took 3.6 s. The revised observer counted eight matches. A later private test with the installed Phosh agent saw nine matches from eleven updates. Walking and outdoor accuracy remain untested. |
| Satellite reception | ![Worked earlier] | review6 | The receiver delivered 280 checksum-valid sentences and saw up to 16 satellites. |

## Wireless and USB

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Wi-Fi | ![Working] | review27 | Connected after the December reboot. The gateway reboot service is disabled. The replacement keeps Bluetooth powered during Wi-Fi recovery. Empty-scan recovery was simulated only. |
| 5 GHz association | ![Worked earlier] | Earlier | The ath10k driver associated on 5 GHz. Throughput on a sufficiently fast network remains unmeasured. |
| Bluetooth controller | ![Worked earlier] | September · review27 | 30 power cycles completed with 30 setups and no download errors. A headset remains untested. |
| Bluetooth pairing | ![Unverified] | — | No confirmed pairing and reconnection with a peripheral. |
| Bluetooth LE advertising | ![Partial] | review13 trial · 22 Dec | On n10 the beacon stopped during sleep. With the new opt-in flag, a receiver counted 16 packets during suspend on review13. In a separate run it counted none from the unflagged set. Behavior on the default system remains unverified. |
| Stereo Bluetooth | ![Blocked] | No headset | Music playback and reconnection need a paired sink. |
| Hands-free Bluetooth | ![Blocked] | No headset | Duplex headset audio and call switching need a live route. |
| NFC reader | ![Detected] | review6 | The NFC interface appeared on review6. No tag transaction or card emulation was demonstrated. |
| USB networking | ![Working] | review27 · 27 Dec | December left the USB interface down. A local extension restored the missing service. After reboot, SSH reached the phone over the cable while Wi-Fi remained connected. USB host mode is separate. |
| USB host | ![Fault] | Earlier / review8 | OTG could lose the xHCI controller. review8 includes a fix that disables AutoRetry in host mode. Keyboard and storage transfers with an OTG device are still untested. |
| USB-C roles | ![Unverified] | — | Both plug orientations, host-to-device transitions and repeated role changes remain unverified. |

## Sensors and power

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| Sensor discovery | ![Partial] | review27 / [56cf3cc](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#sensor-discovery) · 27 Dec | The original service initially exposed only proximity. At boot the updated service reported all four capabilities on the first query without a restart. All four returned after the wake test restarted the proxy. The December default also reported all four at startup. Physical response and uninterrupted resume need separate checks. |
| Accelerometer | ![Partial] | review27 · 25 Dec UTC | After requesting readings, the client received normal orientation and vertical tilt. The firmware still reports a zero matrix. The A52 keeps a separate board correction. Physical turns and automatic rotation in Phosh remain unverified. |
| Gyroscope | ![Partial] | December review27 · 27 Dec | The awake phone delivered 77 fresh samples in 2.96 seconds with the compass, light and proximity active. Earlier builds reached about 100 Hz. A known-angle turn remains open. |
| Compass | ![Partial] | December review27 · 27 Dec | A client received 15 heading changes over 2.74 seconds while the gyro was active. Heading accuracy and calibration remain unverified. |
| Ambient light | ![Partial] | December review27 · 27 Dec | A client received two light notifications while proximity was active. Earlier tests read 4 raw counts and 0 lux in the dark. Response under controlled lighting remains open. |
| Proximity | ![Partial] | December review27 / [eb512df](https://github.com/miromraz/bengalos-device-packaging/commit/eb512df6748c4d52d51eb4f7d7d78a2f57ef4211) · 27 Dec | The previous service left touchscreen ear detection open. The fix kept it open for the second desktop client and closed it after the last release or disconnect. A real near/far transition and screen blanking during calls remain unverified. |
| Grip sensor | ![Partial] | n9 / review6 | SX9360 exposed raw channels on n9 and appeared on review6. Grip thresholds remain unverified. |
| USB charging | ![Worked earlier] | Earlier | The SM5714 buck path and battery temperature input worked. The 7.4 check found a full battery. |
| USB PD and PPS | ![Worked earlier] | November | 9 V negotiation and PCA9468 direct charging reached a measured peak of 15.7 W. Sustained power on review6 remains open. |
| Battery level | ![Partial] | review27 | Gauge reads 100% on the charger. Discharge and standby endurance remain unmeasured. |
| Suspend-to-idle | ![Partial] | review27 · 26 Dec | The phone resumed after 14.6 seconds in suspend. The updated optical stabilization driver avoided both regulator warnings. Automatic suspend remains off. |
| Timed wake | ![Worked earlier] | review6 | The RTC woke the phone after 14.79 seconds. The sensor services were paused for this test. |
| Sensor streaming across sleep | ![Worked earlier] | n10 | Streaming survived three suspend cycles on n10. The review6 test paused the services instead. |
| Deep sleep | ![Worked earlier] | September · review27 | 95% deep sleep during one timed suspend with the charger connected. This does not predict overnight drain. |
| Real-time clock | ![Partial] | review6 | Timed wake worked. Network time and a userspace offset service compensate for the raw clock epoch. |
| Watchdog | ![Partial] | review27 · 25 Dec | The system manager held the hardware watchdog open with a 30-second timeout during the slot update. Recovery from a deliberate hardware hang remains untested. |
| SoC temperature | ![Worked earlier] | n10 | TSENS reported temperatures. Throttling limits on 7.4 remain open. |
| Board thermistors | ![Worked earlier] | September · review27 | The board reported AP 29.3 °C, PA 28.6 °C, Wi-Fi 31.3 °C and battery 25.0 °C. Trip thresholds were not exercised. |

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
| GPU frequency table | ![Detected] | December · review27 · 27 Dec | The Adreno driver listed 180, 267, 355, 430, 565, 650 and 750 MHz, as on n10. Sustained clocks and live voltage requests remain unmeasured. |
| GPU management unit | ![Detected] | n10 | The kernel loaded command processor and GMU firmware. The post-wake faults recorded on n10 were later traced to the test harness on review6. |
| GPU power domains | ![Detected] | n10 | GX and CX graphics domains were off at inspection. This is a snapshot, not an idle power measurement. |
| Display controller | ![Partial] | review8 | The DPU drove the panel at 90 Hz. Refresh was measured. The visible scanout was not graded. |
| Camera power islands | ![Detected] | n10 | Titan top, both front ends, BPS and IPE appeared as separate idle domains. Registration alone cannot prove hardware image processing. |
| Video power islands | ![Detected] | n10 | The codec and Venus domains were off at inspection. An earlier open-session wake test is recorded under graphics and codecs. |
| H.264 playback in Livi | ![Partial] | December · review27 · Livi 0.6.1 · 27 Dec | Livi used the Venus decoder and correctly rotated a 1920 × 1080 test clip with the rear camera’s rotation setting. The test sampled a private display. Playback smoothness and audible sync remain open. |
| H.264 round trip | ![Worked earlier] | review6 | Hardware encode and decode at 1080p30. All 60 output frames matched software decoding. |
| HEVC round trip | ![Worked earlier] | review6 | All 60 hardware-decoded frames matched software at 1080p30. Camera recording was outside this test. |
| HEVC high resolution | ![Trial only] | December | A separate test build completed a 30-minute 2160p30 hardware decode. The system playback stack was unchanged. |

### DSP and peripherals

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| ADSP sensor continuity | ![Worked earlier] | n10 | Three RTC wakes produced 405, 407 and 406 gyro samples in their four-second checks. All three remote processors were running each time. |
| Remote processors after wake | ![Worked earlier] | review8 | The modem, audio DSP and compute DSP were running after suspend-to-idle. |
| Audio startup | ![Fault] | review6 / review8 | SoundWire port warnings and a clock locking warning still appear on review8. The review6 audio route error was not rechecked. Mic2 delivered data on review6. |
| USB controller | ![Partial] | review6 / earlier | USB networking works in device mode. The separate host controller could disappear under OTG. The review8 fix awaits an OTG device test. |
| USB-C current selection | ![Offline only] | Source review | The TCPM implementation updates the entire selection field. A vendor-derived path can retain a previous bit. See the [driver comparison](STOCK.md#soc-and-board). |

### Other SoC functions

| Feature | Support&nbsp;on&nbsp;Linux | Build or test | Result and limits |
| --- | --- | --- | --- |
| CPU frequency scaling | ![Partial] | n10 / review6 | All eight cores came online on review6. Hardware frequency scaling worked on n10 and needs a separate review6 check. |
| Peripheral DMA | ![Unverified] | — | No isolated transfer and error recovery result for the GPI engine. |
| Audio DSP | ![Partial] | review8 | The audio processor was running after wake. A PM clock locking warning persists. |
| Compute DSP | ![Fault] | review26 / review27 | Repeated short processes can hang the DSP. Stopping a hung DSP reset the phone on review26. A proposed domain mapping compiled separately on 25 Dec. Recovery remains untested with that change. |
| FastRPC | ![Partial] | 25 Dec | Basic calls passed earlier. Repeated process creation and recovery remain under investigation. |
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

Results from one device through 27 December 2026. Compiled with AI assistance from test records. [Source and recovery notes](README.md#installation-and-recovery)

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
