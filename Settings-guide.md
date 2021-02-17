# Settings guide

This guide lists all settings supported by ALVR and explain what they are, how they work and when to set them.

The user interface divides the settings into basic and advanced settings. To enable advanced settings you have to click `Show advanced options` in the top right corner in the Settings tab. Usually you should not touch advanced settings unless you perfectly know what you are doing. Under the hood, basic settings work by modifying some advanced settings.  
In this document, settings tagged with [Basic] describe settings that are visible in basic mode, [Advanced] describe settings that are visible only in advanced mode. Some basic settings are also visible in advanced mode.

**Note: this document is updated for ALVR v15.0.0 that has not been released yet. Some settings differ from the latest stable version v14.1.1.**

## Video / GPU index [Advanced]

Zero-based index of the GPU. For correct compatibility with SteamVR, this must always be set to 0. If you want to change the primary GPU used by SteamVR you have to use the control panel provided by your GPU vendor.

## Video / Video resolution [Basic]

Percentage of the native resolution of the headset to be used for encoding the video to be transmitted to the headset. Setting anything higher than 100% can slightly improve visual quality but at the cost of severely worse network performance. Setting anything lower the 100% can improve latency, stutters and remove encoder errors (especially with the Quest 2), at the cost of worse visual quality.

## Video / Video encoding resolution base [Advanced]

This corresponds to `Video resolution`, but it gives the choice of specifying the resolution by relative scale or absolute value. Absolute width and height values could not respect the native aspect ratio of the headset screen.

## Video / Preferred game rendering resolution [Advanced]

This is reported by ALVR to SteamVR as the screen resolution of the virtual headset. SteamVR usually automatically chooses the game rendering resolution based on the available GPU resources, so most of the time only the aspect ratio matters.

## Video / Refresh rate [Basic]

Choice between frame rates supported by the Quest headsets screen. If a refresh rate is not supported on the headset (like 90Hz on the Quest 1), the closest supported refresh rate is picked and a warning will appear if this is the case.

## Video / Custom refresh rate [Advanced]

Same as `Refresh rate` but the value can be directly typed.

## Video / Video codec [Basic]

Algorithm used to encode the video stream to be transmitted to the headset, where it is decoded. h264 (AVC) and h265 (HEVC) are two codecs that are generally supported by recent GPUs. Sometimes some older GPUs don't support either h264 or HEVC and you get an error message (and a SteamVR crash). In this case try switching the codec or try lowering the video resolution.

## Video / Request real-time decoder priority [Advanced]

Flag used by the android decoder.

## Video / Video Bitrate [Basic]

Bitrate used for the video streaming. Higher bitrate can increase image quality, it your network setup supports it. If you experience glitches and freezes of the image you should lower this.

## Video / Seconds from V-Sync to photons [Advanced]

This is a timing variable needed by SteamVR drivers. It is not actually correlated to any real display v-sync.

## Video / Foveated encoding [Basic]

This is an algorithm used to reduce network usage without sacrificing the image quality too much. You can read more at [this page](How-ALVR-works#foveated-encoding).

## Video / Foveated encoding / Strength [Basic]

Higher value means the foveation effect is more pronounced, but also more flickering artifacts.

## Video / Foveated encoding / Shape [Advanced]

Aspect ratio of the central high resolution rectangle. A value greater than 1 produces a rectangle wider than tall.

## Video / Foveated encoding / Vertical offset [Basic]

Move the central high resolution rectangle higher or lower.

## Video / Color correction [Basic]

Color correction can help to get a more clear image.

## Video / Color correction / Brightness [Basic]

This setting produces a shift in the pixel color values. 1 means the image is completely white, -1 means completely black.

## Video / Color correction / Contrast [Basic]

Contrast regulates the distance of color channels from gray. -1 means completely gray.

## Video / Color correction / Saturation [Basic]

Saturation regulates the vividness of the image. -1 means the image is black and white.

## Video / Color correction / Gamma [Basic]

Gamma is a parameter to regulate the density distribution of brightness levels. You can use this parameter to get deeper blacks.

## Video / Color correction / Sharpening [Basic]

Values greater than 0 crates an embossing effect around elements on screen. This can make text easier to read. Values lower than 0 makes the image more fuzzy.

## Audio / Stream game audio [Basic]

Play sounds from the PC on the headset.

## Audio / Stream game audio / Audio device [Basic]

Audio device used to record the output audio to be sent to the headset. You should keep this to "Default". "Default" uses the currently default output audio device on Windows. You can change the default audio device by going in the system tray in the bottom right, click on the speaker icon then click on the audio device name.

The device selected by ALVR is reported as the virtual headset speaker on SteamVR, so please set "Audio output device" to "Headset" in the SteamVR settings.

If your speakers don't work with ALVR, try selecting another device. If none works, install the Oculus Runtime, then select `Headphones (Oculus Virtual Audio Device)`.

## Audio / Stream game audio / Audio device [Advanced]

Output audio device. It can be selected as default, by name and by index. It's preferred to use the basic setting.

## Audio / Stream game audio / Mute when streaming [Basic]

Mute the selected audio device on the PC. Only the physical device connected to the PC is muted. The streamed audio in unaffected

## Audio / Stream game audio / Configuration / Fade duration ms [Advanced]
This is a setting used for audio clicking reduction. Clicking usually happens on packet loss. A higher value is more effective at removing clicks, at the cost of the same value as added latency.

## Audio / Stream game audio / Configuration / Latency [Advanced]

This setting controls the audio streaming latency. The value specified or calculated does not correspond to the total latency, but only the "queuing" latency, that is the average time interval between when the audio is ready to be played and the when it is actually played. This added latency is needed to compensate for network jitter (packets are not always sent at a constant pace due to interference) that can cause packets to arrive too late and then discarded.

This latency can be set to `Manual` or `Automatic`. Automatic is generally preferred. In automatic mode, `expected_misses_per_hour` is the number of accepted late packets per hour. The system tries to keep this value fixed and then regulate the latency accordingly. In manual mode, the queue latency must be explicitly fixed from the start. This may be preferred if you don't want any kind of latency jitter and you already know the best latency value that doesn't cause too much late packets.

You can read more about [EventTiming](How-ALVR-works#event-timing) and [Audio](How-ALVR-works#audio).

## Audio / Stream headset microphone [Basic]

Enable microphone on the headset and sends the audio to the PC. You need to install [VB-CABLE Virtual Audio Device](https://vb-audio.com/Cable/) to be able to stream the microphone.

## Audio / Stream headset microphone / Virtual microphone input [Basic]

This is the output audio device used to replay the microphone input captured on the headset. If this is set the same as the audio device for game audio you will hear your voice back. When set to "Default", ALVR automatically searches for `Cable Input`. If it is not found, the default device is selected (and this is the most likely cause why you could hear your voice back).

What VB-cable does is capturing audio from `Cable Input` and sends it to the virtual microphone device `Cable Output`. ALVR sets this device as the virtual headset microphone is SteamVR, so please set "Audio input device" to "Headset" in the SteamVR settings

## Audio / Stream headset microphone / Audio device [Advanced]

Output audio device. It can be selected as default, by name and by index. It's preferred to use the basic setting.

## Audio / Stream headset microphone / Configuration [Advanced]

Analog to `Audio / Stream game audio / Configuration`.

## Headset / Headset emulation mode [Basic]

SteamVR needs some information about the hardware connected to the PC to stream to. Using ALVR, you don't directly connect the headset to the PC, so we can choose to emulate a headset different than the real one. You can choose between `Oculus Rift S`, `HTC Vive` and `Oculus Quest 2` (via Oculus Link). Some SteamVR games don't support the Rift S or the Quest, so if you encounter any problem you should try switching to `HTC Vive`.

## Headset / Universe ID [Advanced]

This is a parameter needed by SteamVR to decide how to store the Chaperone boundary settings.

## Headset / { mode Idx | Serial Number | ... | Registered device type } [Advanced]

These are settings needed by SteamVR to correctly set the headset emulation mode. You should use `Headset emulation mode` instead.

## Headset / Tracking frame offset [Advanced]

This is a signed integer used as offset when choosing the head tracking data to assign to a certain frame returned by SteamVR.

## Headset / Head position offset [Advanced]

This should be used as last resort if you can't fix the floor height or Chaperone boundary centering by other means.

## Headset / Force 3DOF [Basic]

Discard positional tracking data from the headset. In the game, the head will be stuck in place even if you move it in real life.

## Headset / Controllers [Basic]

Enable controllers. This currently has effect only for the Quest headset.

## Headset / Controllers / Controller emulation mode [Basic]

This is similar to `Headset emulation mode` but for the controllers. Usually they should match.

`"No handtracking pinch"` means that pinch gestures are not registered. A "pinch" is the gesture of touching the tip of the thumb with the tip of any other finger in the same hand. Each pinch gesture is mapped to a different controller button in-game. Handtracking is enabled automatically when the controllers are disabled, so if you don't want to accidentally make button presses you should select no handtracking pinch.

Currently handtracking does not support the thumbstick for movement.

## Headset / Controllers / { Mode Idx | Tracking system name | ... | Input profile path } [Advanced]

These are settings needed by SteamVR to correctly set the controller emulation mode. You should use `Controller emulation mode` instead.

## Headset / Controllers / Tracking speed [Basic]

Regulates the strength of controller pose prediction. `Normal` means that the controllers will lag behind but the movement will be smooth, `Medium` and `Fast` makes the controller more reactive but also more jittery. `Oculus prediction` uses another prediction algorithm and corresponds to `Fast`.

Why ALVR needs to predict the controller pose? ALVR needs to deal with many sources of latency (Wifi, video encoding, decoding, rendering, etc). Latency causes everything to lag behind. Controller pose is one of the things affected the worst by latency. We cannot predict the future but we can use an algorithm to estimate the controller pose. This algorithm tries looks back at how the controller moved a few instants ago and then tries to continue the movement. This can work decently for low latency and slow movements, since the controller velocity remains almost constant. But fast movements (where the controllers are accelerated back and forth) cause the controllers to jitter, because the acceleration was not taken into account (because acceleration is fundamentally unpredictable).

## Headset / Controllers / Pose time offset [Advanced]

This is the latency offset value used by `Tracking speed`. You can set this value manually to have more control over the controller tracking prediction.

## Headset / Controllers / Client-side prediction [Advanced]

This corresponds to `Oculus prediction`.

## Headset / Controllers / Position offset [Advanced]

Position offset used to match the virtual controller position with the real controller position. This is needed because of a long standing bug of SteamVR.

## Headset / Controllers / Position rotation [Advanced]

Rotation offset used to match the virtual controller position with the real controller position. This is needed because of a long standing bug of SteamVR.

## Headset / Controllers / Haptics intensity [Basic]

Regulate the haptics (vibration) intensity. 0 means the haptics are disabled.

## Headset / Tracking space [Basic]

The tracking space is the type of anchor used to make the virtual and real world match. `Local` means that the anchor between the virtual and real worlds is movable: if you press and hold the Oculus button the world will rotate and translate depending on your position and heading at that moment. `Stage` means that the real and virtual worlds are permanently anchored: if you press and hold the Oculus button nothing will happen. If you close the game and reopen it you will be exactly where you left off in the game if you didn't move. `Local` is preferred for seated games and `Stage` is preferred for room scale games with real space walking.

## Headset / Controllers / Extra latency mode [Advanced]

To reduce stuttering, this must be checked.

## Connection / Trust clients automatically [Advanced]

If you uncheck this, clients will connect automatically without the need for trusting them. Is is a risk for security and it is off by default.

## Connection / Web server port [Advanced]

The IP port used to connect to the dashboard. If this is changed, the launcher will stop working.

## Headset / Stream protocol [Basic]

A network protocol is a procedure and set of rules used for communication between devices connected in a network.

The stream protocol can be either UDP or TCP, each with its use-case. UDP has lower latency but it is unreliable (packet loss is more likely to happen). TCP is reliable, lost packets are automatically detected and resent. The re-sending of packets is the principal cause of higher latency. UDP is preferred for reliable networks, and TCP is preferred for networks prone to packet loss.

## Headset / Stream protocol / UDP / Throttling buffer [Advanced]

The throttling buffer is an algorithm used to avoid packet loss caused by packet bursts. You can read more [here](How-ALVR-works#throttling-buffer). Unlike other throttling buffer implementations (like the leaky bucket) the algorithm used can automatically regulate the bitrate.

## Headset / Stream protocol / UDP / Throttling buffer / Packet payload size [Advanced]

This is the maximum size in bytes of a single UDP packet. To avoid defeating the purpose of the throttling buffer, this size must be chosen carefully to respect the Maximum Transmission Unit (MTU) for your current network configuration and avoid IP fragmentation.

## Headset / Stream protocol / UDP / Throttling buffer / History mean lifetime [Advanced]

Parameter used to regulate the strength of the effect of past events. Increase the value if the network performance is unstable.

## Headset / Streaming port [Advanced]

Port used for streaming (server to client, client to server).

## Headset / Aggressive keyframe resend [Basic]

When checked, the encoder is allowed to resend keyframes faster with a timeout of 5ms.

Usually video codecs compress the video stream by sending only what changed in the image to reduce network usage. This means that most frames actually contain incomplete information, that is completed by information retrieved by previous frames. This is why in case of packet loss the image becomes glitchy and blocky. A keyframe (as known as IDR frame) is a special packet that contains a whole video frame. No previous information is needed to reconstruct this frame. Because of this, IDR frames are really heavy and should be sent only when needed, otherwise the network will completely hog.

## Headset / On connect script [Advanced]

Specify a command to be run when the server and headset connects. The environment variable `ACTION` will be set to the string `connect`.

## Headset / On disconnect script [Advanced]

Specify a command to be run when the server and headset disconnects. The environment variable `ACTION` will be set to the string `disconnect`.

## Headset / Enable FEC [Advanced]

FEC stands for Forward Error Correction. It is an algorithm used by the video streaming pipeline.

This settings MUST NOT be set to false. Support for disabling this feature is incomplete and will likely cause a crash.

## Extra / Theme [Basic]

Theme used for the dashboard. `System` can switch between light and dark mode depending on your system preference.

## Extra / Client dark mode [Basic]

Simple color invert for the loading room/lobby in the headset. This is applied only after a sleep-wake cycle of the headset.

## Extra / Confirm revert [Basic]

Show a confirmation dialog before reverting a setting to the default value.

## Extra / Confirm SteamVR restart [Basic]

Show a confirmation dialog before restarting SteamVR. When SteamVR restarts, the VR game that was running gets closed and any unsaved progress is lost.

## Extra / Prompt before update [Basic]

When an update is available, install it immediately without asking. Only happens at startup.

## Extra / Update channel [Basic]

The update channel is a setting that controls what kind of update to receive. `No updates` disables updates, `Stable` is to receive stable updates, `Beta` is to receive pre-release updates that had only limited testing, `Nightly` are completely untested releases that may not work at all, but you get the latest features before anyone else.

## Extra / Log to disk [Basic]

Save the file `session.txt` at the root of the ALVR installation folder. This is useful to get get debug information when a crash happens. By default this is disabled because this file continues to grow as long as ALVR is kept open and it keeps growing until the whole hard-drive is filled.

## Extra / Notification level [Advanced]

Select what kind of notification should be displayed in the bottom left corner of the dashboard. Each level contains all levels with higher severity.

## Extra / Exclude notifications without ID [Advanced]

This is a legacy setting. it should be set to false for now.