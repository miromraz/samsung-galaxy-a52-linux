# Samsung Galaxy A52 4G on Linux

The **SM-A525F** (Galaxy A52 4G, `a52q`, Snapdragon 720G) boots BengalOS into Phosh. All five cameras return frames. Calls, SMS and mobile data still need a SIM test. Keep another phone for essential calls.

**No flashable release yet.** The old partition scripts can erase your data. The A52 5G and A52s use different hardware.

## Hardware support · 1 January 2027

Since 1 January 2027 the Galaxy A52 starts [BengalOS 0.27.0101.2](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q) with Phosh and Linux `7.4.0-sm7125-a52q-review34`. 22 states of the phone, five video modes and six kinds of photos were as on the December system, which stays installed as the fallback. Tests below that name December or an earlier kernel were not repeated. The December system had Linux review33 since 29 December. That kernel added speech over Bluetooth, slow motion on the front camera and noise reduction for 1080p video. A52 Photo no longer restarts the camera for a photo on any lens. Earlier that day, on review32, all five cameras saved or delivered a picture, a twelve-frame Night photo went through both hardware Bayer passes, and the phone slept and woke cleanly. Earlier on 27 December, the desktop opened with the encrypted home mounted, Wi-Fi connected and each camera delivered two frames.

January gets one boot attempt. Once the desktop is up, it grants another attempt for next time. When we withheld that step and restarted, the phone chose December by itself, with September behind it. December then stays the default until January is chosen again. A restart you ask for keeps the attempt once the desktop was there.

The default uses dm-verity to check the read-only `/usr` base, and the kernel refuses a base without our signature. Its driver modules are inside that check. The boot loader is signed, but the combined kernel and startup image is unsigned. The writable root and extensions remain outside this check. September boots without dm-verity.

The updater recognizes December and September and protects them from replacement. January runs from unused space behind September and has no slot of its own. **Automatic updates are unavailable.** The A52 server returned HTTP 403 for the release manifest on 27 December.

[All hardware tests](FEATURES.md) · [Five cameras](#cameras) · [SM7125](FEATURES.md#processor-and-buses) · [Stock Android](STOCK.md) · [Status key](FEATURES.md#stage-definitions)

| Feature | Support&nbsp;on&nbsp;Linux | What happened on the phone |
| --- | --- | --- |
| Short frame capture | ![Working] | Each camera delivered two nonempty viewfinder frames on the December default. |
| Camera detection at boot | ![Working] | Nine starts of the phone found all five cameras, and 64 of 64 camera starts from cold gave pictures (1 January 2027). |
| Front camera restart | ![Working] | A fault gave mostly old picture data after a restart. Since the fix, on 30 December, 12 of 12 restarts gave complete raw pictures. |
| Display and touch | ![Partial] | The display ran at 90 Hz. Since 1 January the kernel no longer drops a finished picture now and then. The touchscreen was used by hand on 31 December. Brightness was set and read back on 29 December. |
| Main camera 4624 × 3468 | ![Working] | A52 Photo saves these photos without a camera restart, on 30 December 1.6 to 2.9 s after the press. In one indoor scene they matched Samsung’s photo in brightness and fine detail. |
| 90 Hz display | ![Working] | The December desktop used 1080 × 2400 at 90 Hz. 60 Hz can be selected too, since 29 December. |
| Adreno 618 | ![Working] | On 29 December OpenGL ES and Vulkan drew the expected pixels on the current kernel. |
| Repeated GPU wakes | ![Working] | On 31 December it drew the same after a sleep, followed by 1000 power cycles without a fault. |
| A52 Photo | ![Partial] | All lenses now take photos without restarting the camera. In the installed app a photo was ready 1.4 to 3.8 s after the press and a Night photo after 4.4 s. Since 1 January the next photo does not wait for that: on Main the button is free again after 0.3 to 1.0 s. Night also saves in good light. On December the app saved 12 MP ultrawide and 5 MP macro photos. Both used their lens settings. Since 30 December every camera merges several pictures in room light, as Samsung’s app does. HDR works on every camera and Night on all but Macro, the same choice as in Samsung’s app. Main saved 16 MP portraits with a blurred background. **Front Portrait** does the same for selfies, so far tested with a portrait picture. Zoom works up to 10×. The viewfinder runs at 30 pictures per second. A driver update on 30 December ended a fault that could stop photos until the camera was opened again. Photo and Pro adjusted brightness. Pro also applied tone settings to live previews and 16 MP JPEGs. The menu also has four picture shapes, a self-timer, grid lines and a narrow or wide selfie angle. Pulling the shutter down takes ten photos a second. Samsung’s twelve color filters and its Food mode work live and in the saved photo. Most app tests used a private display. Since 1 January a test also uses the app with simulated fingers on the phone’s own screen. Earlier Night photos still had dark shadows. Panorama is experimental. |
| Snapshot photos and video | ![Working] | With simulated touches on the phone’s own screen, Snapshot saved upright photos from Main, Ultra-wide, Macro and both selfie views. It zoomed, focused where it was touched and recorded 1080p with sound. Its sound comes about 40 ms before the picture. |
| A52 Video | ![Partial] | Since 30 December the viewfinder shows the recorded pictures at 30 per second. Zoom goes to 10×, also while recording. Touch focus still needs a test in good light. Main saves a 4624 × 2604 photo while recording 1080p or 4K, without losing video pictures. All four cameras record exactly 1920 × 1080 at 30 fps. Main and Front also record it at 60 fps with Samsung’s exposure and noise reduction. Main, Ultra-wide and Front record 4K. **Pro** changes shutter, ISO, brightness, white balance and focus while recording at 30 fps, and the twelve color filters work in 1080p clips. Front saves 3264 × 1836 photos during 1080p video, Ultra-wide and Macro 1080p. All clips had stereo sound. Auto and Night Hyperlapse saved silent 1080p clips on a private display. Hardware decoding now preserves all 12 gray levels in a test clip. |
| Video stabilization | ![Partial] | Since 31 December ordinary 30 fps videos are steadied with Samsung’s method on Main, Ultra-wide and Front, in 1080p, 720p, square and full-screen format, as in the stock app. Super Steady on Ultra-wide and Gyro on Main are separate modes. With a made-up shake on the phone 0.2 of 12 pixels were left. Nobody has moved the phone in a test, so handheld correction is unverified. |
| Interrupted recording | ![Partial] | On September, after a filename collision, the app recovered a 1080p clip on restart. A damaged or incomplete file may fail recovery. |
| Photo from 4K video | ![Worked earlier] | On September the app saved a full-size portrait JPEG from a selected frame in temporary storage. |
| Video codecs | ![Partial] | The installed system decodes H.264, HEVC and VP9 at 4K30 and 1080p60 in hardware, with every picture equal to a software decode. Livi played these clips without dropping a picture. The cameras record in H.264 and HEVC. H.264 encoding at a constant 2 Mbit/s still delivers only 1.55 Mbit/s. |
| Wi-Fi and USB networking | ![Working] | Both connected on December after the missing USB network service was restored. Losing the Wi-Fi gateway no longer triggers a reboot. |
| Compute DSP | ![Partial] | Many short processes in a row can still crash its firmware. Since review32 the driver restarts the DSP without resetting the phone, and new work then succeeds. |
| USB host | ![Fault] | The host controller disappeared in earlier OTG tests. review8 includes a fix that still needs a device test. |
| Calls, SMS and data | ![Blocked] | No SIM installed. Call setup and two-way speech remain untested. The [updated dialler](https://github.com/miromraz/bengalos-device-packaging/commit/b2369048c5baa1df505fccc842f9d57537bcc4ef) dismissed a simulated incoming call without a false missed-call alert. |
| Call waiting | ![Partial] | In a private test on the A52, the [updated dialler](https://github.com/miromraz/bengalos-device-packaging/commit/46497d28c5c4470e543900c4129c2211a712c271) left call waiting enabled on a simulated modem. It handled a refused switch, then answered on retry. The [Resume fix](https://github.com/miromraz/bengalos-device-packaging/commit/6ba99420e1b0643145fe07c4c2b4473562d2fd3d) brought back the held caller after the second call ended. Real carrier switching and speech remain untested. |
| Caller ID | ![Partial] | In private sessions on the A52, the [updated dialler and lock screen](https://github.com/miromraz/bengalos-device-packaging/commit/a2abba468e1ce5b1fcddd9246dc25ba1fcd4cbee) showed a number that arrived after the simulated call appeared. Both screens cleared it when the simulated caller withheld it. Carrier delivery remains untested. |
| Lock-screen calls | ![Partial] | With two simulated calls, **Hang up** used to target the wrong call after selecting the first notification. The [updated shell](https://github.com/miromraz/bengalos-device-packaging/commit/e32dcdd2449eab417cb1b2487da61803eff39e17) targeted the selected caller on a private display. Physical touch and live calls remain untested. |
| Audio | ![Partial] | With [updated GNOME Calls](https://github.com/miromraz/bengalos-device-packaging/commit/e61e1163f73af8385e14ea39667b6ca41451c041), ending one of two simulated calls kept the other in voice mode. The microphone stayed muted at the checks before and after hang-up. The phone restored desktop audio when the last call ended. Both Calls and Phosh followed mute changes from another audio client. No SIM or two-way speech test. |
| Call audio recovery | ![Partial] | After the phone’s PulseAudio service restarted, the [call audio service](https://github.com/miromraz/bengalos-device-packaging/commit/779c053ee85c61c6ea3b411e36894ecb26c5077b) correctly reported speakerphone on and the microphone muted. Hang-up restored the original desktop microphone. This used the voice profile without a live call. |
| Call controls after a crash | ![Partial] | In a simulated call, [Calls and Phosh](https://github.com/miromraz/bengalos-device-packaging/commit/556c9ced3d1dfd19d0d0e71bf2c80942a6d14925) cleared and disabled Mute and Speaker when the audio service exited. The service restarted automatically on a private bus. In a separate voice profile test, replacing the real service preserved mute and hang-up restored Mic2. |
| Answer and hang-up recovery | ![Partial] | With a dummy call and an interrupted hang-up, the [dialler](https://github.com/miromraz/bengalos-device-packaging/commit/ef0ef1979392738b15401cba62ba49a527e58740) waited for the [replacement audio service](https://github.com/miromraz/bengalos-device-packaging/commit/a8dea1a651d990f9e1497ee0dada243c37da270a) to find the sound card. It then closed both voice paths and restored the desktop microphone. Carrier calls remain untested. |
| GPS | ![Partial] | On 29 December an app on the regular desktop got its first position indoors 35 seconds after Location was switched on. With Location off, apps are refused. Location is off by default. The GPS service stops about five seconds after the last reader leaves. Use while walking and outdoor accuracy remain unverified. |
| Fast charging | ![Worked earlier] | An earlier USB PD test peaked at 15.7 W. Samsung rates the phone for up to 25 W. |
| Suspend-to-idle | ![Working] | On 1 January 2027, 53 of 55 timed sleeps ended without an error, and an alarm about to ring prevented two. The motion sensor kept recording through one. Automatic suspend is off. |
| Sensors | ![Partial] | The December desktop received compass, light and gyro updates. The service closes ear detection after the last client leaves. Phosh released a pending request on a simulated hangup. Physical near/far response, rotation and continuous readings across sleep remain unverified. |
| Ambient light | ![Partial] | The sensor streams but reads zero in the dark. Not checked under light. |
| Fingerprint reader | ![Partial] | Since 29 December Samsung's recognition program starts with the phone. GNOME Settings can register a finger and the lock screen opens on a match, both tested with a simulated finger. No real finger has been tried yet. |
| System integrity | ![Partial] | The kernel verifies the base system and its modules. The boot image and extensions remain unprotected. The A52 update feed returned HTTP 403. |

## Cameras

The camera apps on the phone use [parfocal](https://github.com/miromraz/parfocal), our own camera service for phones on mainline Linux.

**Stock camera coverage is 16 of 20 points (80%).** This counts demonstrated shooting functions. It does not measure image quality.

One of ten boots on 25 December lost all five cameras when the macro sensor timed out. The [driver change](https://github.com/miromraz/bengalos-device-packaging/blob/main/a52q/kernel/probe.patch) retries a timed-out identification read once. The phone booted with both updated modules and found all five cameras. On 26 December the old and new drivers each registered all five sensors in 20 reloads. No timeout occurred, so the retry itself remains unproven on hardware.

| Sensor | Stock use | Best Linux result so far |
| --- | --- | --- |
| Samsung S5KGW1P | 64 MP main, optical stabilization | review27 saved a 9248 × 6936 JPEG and DNG. A 1920 × 1088 stream ran for 600 frames at 29.99 fps. |
| Samsung S5K3L6 | 12 MP ultrawide | A52 Photo saved a 4000 × 3000 JPEG. In a separate trial all 84 measured edges were within a pixel of the reference. The 2000 × 1500 preview passed all 49 checks. At 20 fps the installed preview now reaches 40 ms exposures. Streaming both Main and Ultra-wide together still requires an experimental build. |
| GalaxyCore GC5035, depth | 5 MP portrait depth | On 27 December both cameras streamed together at about 30 fps on review27. On 29 December A52 Photo used the depth picture to blur the background of a 16 MP photo. |
| GalaxyCore GC5035, macro | 5 MP close-ups | A52 Photo saved a 2576 × 1932 JPEG. The earlier torch test failed. Sharpness at 4 cm remains unknown. |
| Sony IMX616 | 32 MP front | review27 saved a 6528 × 4896 JPEG and DNG. Preview ran for 4,500 frames without gaps at about 15 fps in the dark. |

On 27 December, the test phone saved [full-resolution JPEGs](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#jpeg-photos) from Main and Front after a normal reboot. Both files decoded. Each shot used a single full-size sensor frame. The updated image processor driver and separate camera library are installed on the test phone. Snapshot still lacks this mode. For editing, [a52-dng](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#full-resolution-raw-photos) saves metered raw files.

For a single shot, open **A52 Photo** or press the power key twice. Choose a mode, tap **Take photo** and keep still until the button is free again, mostly under a second. The screen stays on, and the app closes after two minutes without a touch. Photos turn with the phone. The menu button sets the picture shape, a timer and grid lines. Tap the small picture beside the shutter to open the saved JPEG in Loupe. The round button on the other side changes between front and back. The destination is **Pictures → A52 Photo**. The [phone tests](FEATURES.md#cameras) used temporary storage and automated button presses.

Choose **Ultra-wide · 12 MP** to fit more into the frame or **Macro · 5 MP** for close-ups in good light. You can switch lenses while the preview is open. An older camera runtime can skip ultrawide processing. The [updated command](https://github.com/miromraz/bengalos-device-packaging/commit/677634b906efe0197b78a267978c1624160d4c30) refuses to save if that happens. On 27 December, Macro saved a 2576 × 1932 JPEG with the new camera library. Close-up sharpness still needs testing.

Zoom with two fingers or the buttons from **0.5×** to **10×**. **0.5×** switches to Ultra-wide. Touch the picture to focus and meter there, touch the same place again for automatic. It also returns to automatic by itself when the scene changes, after three seconds at the earliest, and after a photo. Hold your finger on a place to lock focus, exposure and white balance there. The padlock, or another touch, ends it. Portrait, 64 MP and 32 MP have no zoom.

For a brighter or darker picture, choose **Main Photo · 16 MP** and adjust **Brightness**. It goes from −2 to +2 EV in steps of 0.1. The same setting appears in **Main Pro · 16 MP** while **Shutter** or **ISO** is on **Auto**. Both modes share the setting. Choose **0 EV** to return to normal metering.

For manual settings, choose **Main Pro · 16 MP**. Set shutter speed (1/6000 to 10 s), ISO (50 to 3200), focus and white balance (2300 to 10000 K). Whatever stays on **Auto** is chosen by the camera, as in Samsung’s app. **Metering in Pro** in the menu says what it goes by: **Centre**, **Matrix** or **Spot**. A long press locks focus and exposure there too, and the circle with the sun can then be pulled to another place for the exposure. Changing shutter, ISO or white balance restarts the preview. Focus distances are approximate.

To change the look of a Pro photo, choose **Contrast**, **Highlights**, **Shadows**, **Saturation** or **Tint** and move the slider while the preview is open. Zero is neutral. **Reset** clears all five adjustments and returns everything to automatic.

For a panorama, choose **Main Panorama** and tap **Start sweep**. Turn slowly in one direction: left, right, up or down. A strip shows the panorama so far, and a frame shows where the next picture goes. It turns yellow when the phone leaves the way. Tap **Finish**, or go on until it stops at 330°. The stitching engine comes from Samsung’s app and is not included here. It joined drawn scenes on the phone in all four directions. A sweep by hand still needs testing.

For a still subject with bright parts, choose **HDR**. Main, Ultra-wide, Front and Macro each have it. Keep the phone steady for several seconds. If the merge fails, as it does in a dark room, the app saves the photo without HDR and says so.

For a dim scene, try **Main Photo · 16 MP** or **Night** on Main, Ultra-wide or Front. On the test phone Photo combined five frames and Night combined twelve. Both used 250.33 ms per frame without flash. Both images were very dark. In a separate test with generated noise, the two darkest nonblack patches had the same median brightness after Night processing. An experimental change brightened even the black patch, so the app still uses the original processing. In a dark room Photo now takes the same frames and exposure as Samsung’s software, and the result is as dark. The app starts in **Main Photo · 16 MP**.

On 25 December a one-time review28 boot captured 240 front camera frames at 60.06 fps and 1,920 raw main camera frames at 240.59 fps without gaps or errors. The main camera failed at 60 fps with processing enabled, which a trial on 29 December fixed. After correcting the test’s camera switch selection, the ultrawide delivered 120 frames at 30.02 fps from its 4000 × 2256 mode. The phone returned to review27.

On 29 December trial camera modules on review27 let two image processors share each main camera picture. 1080p ran at 60.06 fps for 20 seconds and at 240.32 fps for five seconds without gaps. The hardware encoder saved 1080p60 and 720p slow motion files without losing a picture. A daylight check later that day measured a brightness step of about 1 of 255 or less between the two halves at both rates. Both modes are now in the default kernel and in A52 Video, as **1080p60** with stereo sound and **Slow 8×** without sound. On the default setup the app’s recorder saved all 300 and 1,200 pictures of two five-second clips. After longer use, slow-motion clips lost about a quarter of their pictures, because the video encoder asked for too few buffers. Heavy file reading could also delay the camera so much that the recording failed, and the phone then restarted when the app stopped the sleeping video encoder. All three are fixed since the same day: 24 clips in a row were complete, the last eight while files were read. The front camera now records slow motion at 120 fps. 1080p video at 30 fps gets Samsung’s hardware noise reduction on all four cameras.

On 25 December the [command-line recorder](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#record-a-short-rear-camera-clip) saved five-second rear-camera MP4s on review27 at 1080p and 4K. Both decoded with microphone audio. The tracks ended within 3 ms of each other. Physical lip sync is unverified.

In **Snapshot** photo mode, press **L** to cycle through the rear lenses. With the front camera selected, **L** switches between narrow and wide selfies. The two settings originally produced the same view. After the [front camera fix](https://github.com/miromraz/bengalos-device-packaging/commit/d084c09d3f83abc400963bdc0b1b8e39190e4507), the narrow view magnified the center by about 1.24× in preview and 1.23× in saved photos.

On 27 December, Snapshot 3f28c947 on the December system recorded Main at 1080p in 16∶9 with hardware encoding and the microphone enabled. All 219 H.264 frames decoded at 29.99 fps. The longest interval was 33.67 ms. The audio track ended 12 ms after video. An earlier build’s audio ended 218 ms early.

Front initially recorded at 14.16 fps. Later on 27 December, Snapshot 26b42c2e used the hardware encoder for Front on the same system. The 1080p clip with sound decoded at 30.00 fps. Switching to Photo while recording finished the clip and restored the front preview.

Ultra-wide recorded at 30.01 fps with Snapshot 4bef0eb0. Macro skipped a frame. A simulation showed that a late preview could cause this, though the phone trace did not establish the cause. Snapshot 172a1d2f isolates the recording from preview timing feedback. With that change, all 228 Macro frames decoded at 30.02 fps. The longest interval on either lens was 33.33 ms.

In Snapshot, press **Shift+T** for a photo during recording. Each of the four cameras saved a 1920 × 1080 JPEG before recording stopped. In a separate test, switching from video preview back to Photo mode restored the larger size. Snapshot saved a 4624 × 3468 JPEG and resumed preview. These tests used desktop services on the phone with temporary settings and simulated keys on a virtual display. Hardware encoding is now enabled for the phone’s desktop account. Physical lip sync and touch controls still need testing.

The separate [A52 Video app](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#a52-video) is installed for the current user. Choose **Main**, **Front**, **Ultra-wide** or **Macro**, tap **Open camera**, then **Record**. On the test phone a newer version opens the viewfinder by itself. You can change cameras during preview. All four offer 1080p. Main, Ultra-wide and Front also offer 4K. Hold the phone upright and tap **Stop and save** before switching apps. In a private desktop session on 27 December, switching to A52 Photo automatically saved a 1080p clip with sound. The microphone returned to idle. After the save, Photo could open the camera. Both apps left the camera off when focus returned. That recording preceded a [startup fix](https://github.com/miromraz/bengalos-device-packaging/commit/5aa58847df11adee6011e7ef6d6f497a28de78d0). With startup deliberately delayed, both updated apps cancelled when another window took focus. Touch, physical orientation and screen locking during capture still need testing.

In **A52 Video**, tap the camera button beside **Stop and save** during ordinary recording. The app [saves a JPEG](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#take-a-photo-while-recording) in **Pictures → A52 Video**. On 27 December, Main saved three photos during one 1080p recording, including one requested just as recording stopped. At 4K it saved a 2160 × 3840 photo. Since 29 December Main saves Samsung’s size of 4624 × 2604 and Front 3264 × 1836. Ultra-wide and Macro save 1080 × 1920 photos.

Tap **Play last clip** to open the saved MP4 in Livi. These shortcuts remember the last successful save until you close the app. In a private display session on the phone, Loupe showed a test JPEG and Livi played a silent test clip. Livi also displayed a 1080p sample upright using the rear camera’s rotation setting.

Older A52 Video exports lost detail in the shadows and highlights. The [27 December update](https://github.com/miromraz/bengalos-device-packaging/commit/a26611520f0d1858848f715ffeca54fc4c72b152) corrects the brightness range in new MP4s and photos taken while recording. A generated 1080p clip retained all 12 gray levels through the phone’s hardware encoder and decoder. Color accuracy in real scenes still needs comparison with Samsung.

If an MP4 fails to save, reopen A52 Video, select the unfinished recording by time and lens, then tap [**Recover clip**](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#recover-an-interrupted-recording). The hidden source can include microphone audio from before the first frame. Successful recovery removes it. **Discard…** asks before deleting it.

For a video and photos together, turn on **Single Take** before recording. The app records for about ten seconds with sound, then picks photos from the video. Tap **View best shot** to open its first choice. The photos are in **Pictures → A52 Video**. Tap **Play silent replay** for a separate 4.5-second edit that repeats one section three times. **Play last clip** keeps the original with sound.

For a silent 1080p time-lapse, choose **Main → 4×** for a fixed speed or **Main → Auto TL** for automatic speed. Auto starts at 4× and can speed up to 8× and 16× when the image changes little. A stationary recording used all three speeds. Only generated scenes have tested the response to a moving subject.

For low light, choose **Main → Night TL**. It combines consecutive frames at 4× and lifts shadows when the image is dark. A stationary clip showed less frame-to-frame brightness variation. Image quality in a naturally dark scene remains unverified.

On 27 December, **Main → Gyro** recorded 1080p with sound on the December default. Choose it in the resolution menu before recording. This experimental mode uses automatic white balance. The app saved a clip after **Stop and save**. Since 29 December every picture is corrected with the gyro, and **Ultra-wide → Steady** records Super Steady. The live picture lags by 0.7 seconds in Super Steady, the saved clip does not. Handheld correction still needs testing.

An earlier trial on 26 December exposed a save error. Conversion skipped the first 30 of 72 frames when the microphone started late. With the [recorder fix](https://github.com/miromraz/bengalos-device-packaging/commit/c9d56ecfc96db82af77ae4d66a5c59172926ce0c) installed, the resulting 1080p MP4 decoded with all 72 video frames and 113 audio packets.

To save a full-size photo, tap **Frames from last clip** or **Open video** in [A52 Video](https://github.com/miromraz/bengalos-device-packaging/tree/main/a52q#save-a-photo-from-a-video). Drag the slider, use the arrows for single frames and tap **Save photo**. The normal destination is **Pictures → A52 Video**. On 25 December UTC the phone saved frame 66 of a 98-frame 4K recording. The 2160 × 3840 JPEG matched a second decode of that frame.

With a52q13wb3 on 25 December UTC, switching from Main to each of the other three cameras produced a short 1080p clip with microphone audio. All three decoded at about 30 fps. The front preview uses a mirror effect that the saved video omits. The updated command also saved a six-second front clip.

On Main, A52 Video offers Auto and five approximate white-balance presets on the tested phone. Choosing one restarts the preview. The main camera reported the selected gains in preview and during a short 1080p recording. The private sensor profile is required for these choices. On 25 December, a52q13wb3 corrected a two-frame timing error on the running system. Image color and metadata followed the requested settings across 45 frames. On 26 December all 26 installed files matched after a reboot.

### Stock camera checklist

Each row counts once. One point requires the full function on the default setup. A partial phone result or an earlier success earns half. Failed, untested and offline-only functions score zero. **Twelve full points and eight half points.**

[Samsung’s SM-A525F specifications](https://www.samsung.com/sa_en/business/smartphones/galaxy-a/galaxy-a52-sm-a525fzkhmea/) and [FoneArena’s camera tests](https://www.fonearena.com/blog/337315/samsung-galaxy-a52-review-good-mid-range-samsung-phone.html) describe the stock modes.

| Stock function | Points | What’s missing on Linux |
| --- | ---: | --- |
| Main photo | 1 | Compared with Samsung’s own photo on 30 December, the same scene indoors in daylight. Brightness was within 0.02 stops, fine detail at 101 to 106%, and the color difference under 1 unit. The app has zoom, touch focus and Pro controls. Other light and moving subjects have not been compared. |
| 64 MP photo | 1 | Verify exposure and fine detail against Android in the same scene. Since 30 December the app takes it in 2.6 to 4 s without closing the viewfinder. In less light it enlarges a normal photo, following the light limits read from Samsung’s software. |
| Ultrawide photo | 1 | Three pictures are merged in room light, as on Samsung. Compared with Samsung’s own photo on 30 December, indoors: color within 1%, fine detail at 90 to 100%, noise a fifth lower. The very finest detail is at 78 to 84%, because Linux also straightens the lens distortion. Other light has not been compared. |
| Macro photo | 1 | Three pictures are merged in room light, as on Samsung. Brightness, color, noise and detail matched Samsung’s photo closely on 30 December, on a distant scene. Check fine detail on a lit subject at about 4 cm. |
| Front photo | 1 | Five pictures are merged in room light, as on Samsung. Compared with Samsung’s own photos on 30 and 31 December, indoors in daylight: detail level, brightness within 0.08 stops, red and blue within 1% when the phone’s screen was dark. The screen’s own light had made earlier photos up to 6% bluer. Other light and a real face have not been compared. |
| Live preview | 1 | A52 Photo shows 1440 × 1080 at up to 30 fps with zoom to 10×. Preview switched from Main to Front, Ultra-wide and Macro. Snapshot resumed preview after saving on each lens. Simultaneous Main and Ultra-wide previews only ran in a trial. Repeated starts passed 30 of 30 with the hardware preview. |
| Autofocus | 0.5 | Main focuses by phase detection in photos and in 1080p, 4K and 60 fps video since 30 December. In one indoor scene the lens stopped within 3% of its range from the sharpest position. Near subjects and a touch in good light need checking. |
| Optical stabilization | 1 | The controller responded to motion. The driver now wakes without power warnings. Blur reduction still needs measurement. |
| Automatic exposure and white balance | 0.5 | Photos now wait until colors and tones stand still. In one daylight scene all four cameras matched Samsung’s brightness within 0.08 stops. The Ultra-wide preview follows exposure requests beyond 33 ms at 20 fps. All five manual presets and the return to Auto appeared on the requested frames. In a dark room the rear cameras use the same shutter time and gain as Samsung’s software. Front in the dark and other light have not been compared. |
| Portrait mode | 0.5 | A52 Photo saves 16 MP rear photos with the background blurred by depth. The blur strength and the sharp point can be chosen. Without a touch the largest face stays sharp. Front Portrait finds the person and blurs the rest in 8 MP selfies and live in the preview. Test pictures passed on the phone, also for the live blur in the rear preview. In a dark room the rear preview stayed plain. A real face, a daylight scene and a comparison with Samsung’s app are still missing. |
| Flash | 1 | On 31 December A52 Photo took its first flash photos in a dark room. The mean brightness of a Main photo rose from 5 to 135 of 255, without dark bands. Off, Auto and On work for Main, 64 MP and Pro, there also with shutter and ISO set by hand since 2 January. Selfies use the white screen, which made them three to four times brighter. Samsung’s camera on Android gave nearly the same color and brightness in the same room. A person in the picture is missing. |
| HDR | 0.5 | Every camera has it since 30 December. In a dim room it cut the clipped area to less than half on Main, Ultra-wide and Macro. In a dark room the merge fails and the photo is saved without HDR. Front HDR photos came out 15% darker than normal ones. Check motion, shadows and highlights against Android. |
| Night mode | 1 | Main, Ultra-wide and Front combine twelve frames. In a dim room that lowered the noise on all three. Two near-black test patches produced the same median brightness. A matched Android Night photo is still missing. |
| Panorama | 0.5 | Samsung’s own stitching engine joined drawn scenes on the phone in all four directions. No sweep by hand with the real camera yet. |
| Single Take | 0.5 | A52 Video saved a clip, color and monochrome photos and an automatic replay. Selection during real motion and comparison with Samsung’s results remain open. |
| Rear 1080p with sound | 1 | On the December system, Snapshot recorded all three rear lenses at about 30 fps with sound and saved stills. A52 Video saved three photos and a 1080p clip with stereo sound on Main. It also saved a clip when Photo took focus. Livi honored rotation on a silent test clip. Gyro mode also recorded with sound. Recovery passed on September. On 31 December clips on Main and Front matched Samsung’s in brightness within 0.09 stops and in color within 3%. Sound and picture belong together within about 20 ms. Handheld stabilization remains open. |
| 4K30 video | 1 | Main, Ultra-wide and Front record 4K with sound and with hardware noise reduction. A one-minute clip on Main and a 45-second clip on Front kept every picture, also while a photo was taken. Since 31 December recordings go on until you stop them. A 100-second clip kept every picture. On 31 December a clip on Main was compared with one from Samsung’s camera software in the same room: 0.15 stops brighter, colors within 2%, less than half the noise at the same bit rate. The sound is about 20 ms late, too little to notice. |
| Super Steady | 0.5 | A52 Video records it with **Ultra-wide → Steady**. A ten-second clip had 300 corrected pictures at 30 fps with sound while the phone lay still. A clip recorded while walking and a comparison with Samsung’s mode are missing. |
| Slow motion | 1 | A52 Video saves silent 720p clips captured at 240 fps on Main and 120 fps on Front. Super Slow motion makes three extra pictures for each real one since 31 December. 150 clips in a row kept all their pictures on 2 January, with driver fixes that are not published yet. The seam between the picture halves passed in daylight. Moving subjects and Samsung’s choice of slow sections remain open. |
| Hyperlapse | 0.5 | Since 31 December Samsung’s own stabilizer chooses the speed and steadies the picture on Main, Ultra-wide and Front, at 4× to 64× and in Auto. With a shaking picture and gyro fed in, 0.3 to 0.5 pixels of movement were left of about 15. No clip was recorded by hand yet. Moving subjects and night image quality remain open. |

### Image processing

| Stage | Linux result |
| --- | --- |
| Sensor readout | All five sensors returned frames with libcamera a52q13 on review27. |
| Software ISP | On 1 January 2027 all five cameras streamed 640 × 480 through the GPU on review33. |
| Hardware front end (IFE) | It handles the viewfinder. Since review32 the image processing engine finishes the main preview too. An earlier version lost metering statistics after several starts. The fix passed 30 of 30 starts in a trial. |
| Bayer processor and image processing engine (BPS, IPE) | The ultrawide output and all ten multi-frame processing steps matched Android byte for byte with identical inputs. Live scenes still need a comparison. |
| Noise reduction, sharpening and tone mapping | In video, hardware noise reduction cut color noise by about 90% with edges kept, on still scenes: at 1080p on all four cameras, at 4K on Main, Ultra-wide and Front, and at 1080p60 on Main and Front. No isolated comparison of moving detail, shadow noise or highlight clipping. |
| Video codec | Venus encoded H.264 at 1080p from four cameras and at 4K from Main, Ultra-wide and Front. Snapshot used Venus for 1080p with sound on Main, Front, Ultra-wide and Macro. The HEVC encoder test used synthetic input. |

The [stock comparison](STOCK.md#cameras) covers two reported limits of Samsung’s app. The reviewed Pro mode lacked RAW export, and backlit pictures lost detail. Linux offers direct raw access. Whether it handles that backlit scene better is still unknown.

## Source and builds

The Samsung bootloader starts U-Boot, which hands off to systemd-boot. The public kernel tree below matches the older n10 fallback. The full review34 source is still under review. After a deliberate kernel crash on 31 December the phone restarted by itself into the same system within a minute.

- [Linux n10](https://github.com/miromraz/linux/tree/3fd252ea85cc9fdb126367d64ae740c40f4e0c78) corresponds to the recorded kernel `7.3.0-rc5-sm7125-n10`. The phone ran BengalOS `0.26.0925.2` with additional kernel modules, audio, camera and sensor support.
- The [public U-Boot review build](https://github.com/miromraz/u-boot/tree/3f7d88c0085df7bd1a81b0f8d4a8047f06d08798) cross-compiles with the [Qualcomm instructions](https://github.com/miromraz/mobile-linux/blob/main/verification/README.md#qualcomm). The phone booted n10 with a later development build. A further change that times out an idle console and retries a failed automatic boot has only run in QEMU.
- [OBS package history](https://github.com/miromraz/bengalos-device-packaging) identifies two older packages. `linux-sm7125` is based on 6.14.7. `linux-sm7125-mainline` predates the n10 fixes.

## Installation and recovery

On 20 December the phone entered Samsung Download Mode using the volume buttons and a direct USB cable. Odin read the partition table and restarted the phone. A separate boot-only update preserved the existing DTBO and n10 kernel. The USB device number changed several times before the transfer. Check the connection again if that happens. Restoring a damaged installation from backup remains untested.

Installing on another phone requires a matching system image, modules and extensions, firmware from the device, a verified partition map and tested restore instructions. The historical scripts assume a custom partition layout. Never run them against an unidentified disk or flash the raw review binary.

If a start with January fails, the next one uses December `0.26.1225.2` on review33, then the same system on review32 and review27, and after that BengalOS `0.26.0925.2` on review27. The change from January to December and back was tested on 1 January 2027, the one from review33 to review32 on 29 December. The menu also offers review26, review6 and n10. These choices depend on reaching the EFI menu and cannot repair a damaged boot loader or partition table.

## Upstream work and credits

Linux now carries the [initial A52/A72 device tree](https://github.com/torvalds/linux/commit/e3738a846e67c27bb0ca0e0c5f0bff73e0a65d49) and the [grip sensor](https://github.com/torvalds/linux/commit/f3203edeeeb769f636fac890198e9538368e9723). The following discussions document earlier revisions and work on remote processors.

- Initial A52/A72 support, v3 · [Patchew](https://patchew.org/linux/20260807-sm7125-samsung-v3-0-ac0139e5c612%40gmail.com/) · [kernelthread](https://kernelthread.org/t/20260807-sm7125-samsung-v3-0-ac0139e5c612%40gmail.com)
- Remote processors, v4, from Erikas Bitovtas and Vitalii Skorkin · [lore](https://lore.kernel.org/all/20261211-sm7125-samsung-remoteprocs-v4-0-6373edc3cf60@gmail.com/) · [kernelthread](https://kernelthread.org/t/20261211-sm7125-samsung-remoteprocs-v4-0-6373edc3cf60%40gmail.com)

This project builds on work by the Linux, U-Boot, Qualcomm mainlining, BengalOS and libcamera communities. Development includes AI-assisted integration. See the source histories for individual contributions.

[October lab notebook and repository map](BRINGUP-2026-10.md) · [License and third-party material](BRINGUP-2026-10.md#license) · [Other devices](https://github.com/miromraz/mobile-linux)

[Working]: assets/status/working.svg
[Partial]: assets/status/partial.svg
[Worked earlier]: assets/status/worked-earlier.svg
[Fault]: assets/status/fault.svg
[Trial only]: assets/status/trial-only.svg
[Blocked]: assets/status/blocked.svg
[Unavailable]: assets/status/unavailable.svg
