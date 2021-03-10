# Progress
## 2021-03-10

An experimental branch is available at https://github.com/xytovl/ALVR/tree/linux-port-openvr with many limitations

### Adopted solution
We use SteamVR direct rendering mode on a fake screen, and capture the output of the screen. Current implementation only works for AMD (and probably Intel) open source drivers.

### Limitations
- audio streaming is not working
- foveated encoding is not implemented
- requires superuser access for setup
- mostly untested
- requires a free port on the graphic card
- TCP streaming seems not to be working
- vrserver does not quit properly and needs to be terminated (kill -9)
- latency is extreme (> 300ms) and video quality questionnable
- only supports open source drivers

### Build requirements
* rust and cargo
* ffmpeg-devel
* meson
* libdrm-devel

### Setup
Build instructions:
```bash
#Build the main project
cargo xtask build-server --release
#Build the helper binaries
meson setup tools alvr/server/cpp/tools/ --buildtype release
meson compile -C tools
```

**WARNING the following lines need to be customized for your setup**
```bash
#generate display information (EDID) for your virtual headset
#for a Quest 1 and default rendering settings, it will be 2112x1184 72 Hz
tools/edid-gen <width> <height> <refresh rate> > edid.data
```

The following lines need to be ran as root, and 0/DP-1 must be replaced by the index of the GPU you want to use, and a display that is not currently in use
```bash
#force an output on the graphic card
cat edid.data > /sys/kernel/debug/dri/0/DP-1/edid_override
echo digital > /sys/kernel/debug/dri/0/DP-1/force
echo 1 > /sys/kernel/debug/dri/0/DP-1/trigger_hotplug
```

Install the grabber binary and add the `cap_sys_admin` capability.
This assumes that /usr/local/bin is in your PATH, it is currently required that the grabber binary is found via PATH.

**WARNING this gives the grabber binary root-like permissions, and it uses ffmpeg, which may have security vulnerabilities**
```bash
cp tools/grabber /usr/local/bin
setcap cap_sys_admin+pe /usr/local/bin/grabber
```

## Usage
Run `build/alvr_server_linux/ALVR Launcher`

On first setup, SteamVR will probably show the VR display on your screen, with the configuration window. If you have dual screen, you can move the configuration window to a visible area (with Alt + drag on most desktop environments).

In the setup, deactivate audio streaming, switch connection to UDP, and deactivate foveated encoding.

On the headset, launch the application, then click trust on the configuration window, which will quit.

The headset says that the server will restart, but it will not. You must relaunch it manually.

If you are here, once it is all restarted, you should be able to get the stream on the headset.
## 2021-01-15

The development road has been defined, but we are not completely sure everything will work.

* We can try to extract frames from the VR game using a custom Vulkan validation layer. Examples are:
  * Vulkan tools screenshot: https://github.com/LunarG/VulkanTools/blob/master/layersvt/screenshot.cpp
  * RenderDoc: https://github.com/baldurk/renderdoc
* For the compositor (layering, color correction and foveated rendering) we are going to use Vulkan as the underlying API. We can use the backend agnostic library gfx-hal, that supports Vulkan and DirectX. Reference: https://github.com/gfx-rs/gfx
* For the encoder we can use FFmpeg. FFmpeg's hardware acceleration API supports passing pointers to GPU memory buffers directly. FFmpeg supports various acceleration APIs (hardware agnostic or not) but to minimize the effort we can go with Vulkan for Linux and DirectX 11 for Windows. Reference: https://ffmpeg.org/doxygen/trunk/hwcontext_8h.html
* For audio we are going to use the Rust library CPAL, which is an audio backend abstraction layer. We can switch (maybe even at runtime) between ALSA and JACK. CPAL supports also Windows (WASAPI, ASIO), Android (OpenSL, AAudio), Web (Emscripten) and even macOS (Core Audio) if we need that in the future. Reference: https://github.com/RustAudio/cpal

## Earlier

We cannot find a way of obtaining the frames rendered by the VR game from SteamVR. The OpenVR API exposes methods to do this but they don't work on Linux (at least we were not able to make them work). The two methods to obtain frames with OpenVR are by implementing the interfaces `IVRVirtualDisplay` and `IVRDriverDirectModeComponent`. On Windows, ALVR uses `IVRDriverDirectModeComponent`. On Linux, `IVRVirtualDisplay` crashes on Nvidia GPUs and does nothing on AMD. Similarly `IVRDriverDirectModeComponent` does not work on Linux. We tried to get help from Valve through multiple channels but we were not successful.

References:
* OpenVR driver header: https://github.com/ValveSoftware/openvr/blob/master/headers/openvr_driver.h
* Main OpenVR issue tracker: https://github.com/ValveSoftware/openvr/issues
* Virtual display sample issue tracker: https://github.com/ValveSoftware/virtual_display/issues
* Linux SteamVR issue tracker: https://github.com/ValveSoftware/steam-for-linux/issues