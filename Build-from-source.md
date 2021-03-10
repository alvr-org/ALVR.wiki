# Build from source

Preferred IDE (optional): Visual Studio Code with rust-analyzer extension

## Common requisites

* Install [LLVM](https://releases.llvm.org/download.html)  
* Install [rustup](https://rustup.rs/)  
* Download this repository

## Build server

* Install the MSVC compiler (for example installing C++ build tools with [Visual Studio](https://visualstudio.microsoft.com/downloads))  
* On the repository root execute:
    ```bash
    cargo xtask build-server --release
    ```
* ALVR server will be built into `/build/alvr_server_windows`.

## Build client

* `rustup target add aarch64-linux-android`  
* Install latest version of Android Studio, SDK level 30, NDK v22.  
* Set the environment variable `JAVA_HOME` to `C:\Program Files\Android\Android Studio\jre`.  
* Set the environment variable `ANDROID_SDK_ROOT` to `%LOCALAPPDATA%\Android\Sdk`.  
* On the repository root execute:
    ```bash
    cargo xtask build-client --release
    ```
* ALVR client APKs will be built into `/build/alvr_client_*`.

Note: After doing the above steps, you can debug the client normally by opening the Android Studio project at `alvr/client/android`.

## Linux experimental build

Instructions to build ALVR on Linux. Only the webserver works, there is no SteamVR integration. Tested on Ubuntu 18.04

* Install OpenSSL (`libssl-dev`), ALSA (`libasound2-dev`), GTK (`libgtk-3-dev`), libdrm (`libdrm-dev`), ffmpeg (`libavcodec-dev`, `libavdevice-dev`, `libavfilter-dev`, `libavformat-dev` and `libavutil-dev`).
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