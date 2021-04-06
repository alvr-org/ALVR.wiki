# Build from source

Preferred IDE (optional): Visual Studio Code with rust-analyzer extension

## Requisites

* [rustup](https://rustup.rs/)
* [LLVM](https://releases.llvm.org/download.html)
* MSVC compiler (for example from C++ build tools with [Visual Studio](https://visualstudio.microsoft.com/downloads))
* Latest version of [Android Studio](https://developer.android.com/studio), SDK level 30, NDK v22
* Environment variable `JAVA_HOME` set to `C:\Program Files\Android\Android Studio\jre`
* Environment variable `ANDROID_SDK_ROOT` set to `%LOCALAPPDATA%\Android\Sdk`
* For building Windows dependencies: [Ubuntu](https://www.microsoft.com/store/productId/9NBLGGH4MSV6) subsystem (you need to have WSL1 or WSL2 feature enabled)
* For building Android dependencies: [Python](https://www.microsoft.com/store/productId/9P7QFQMJRFP7)

## Build server

On the repository root execute:
```bash
cargo xtask build-windows-deps
cargo xtask build-server --release
```
ALVR server will be built into `/build/alvr_server_windows`.

Note: If you have problems running `build-windows-deps`:
* Go to the [nightly CI runs list](https://github.com/alvr-org/ALVR-nightly/actions)
* Open the latest workflow run
* Download the artifact `windows-deps`
* Create a `deps` folder on the project root
* Unzip `windows-deps.zip` inside the `deps` folder. You should have the folder structure `deps/windows/ffmpeg/...`

### New dashboard experimental build

Install [npm](https://www.npmjs.com/get-npm).

```
cargo install wasm-pack
cargo xtask build-server --release --new-dashboard
```

To debug cd into `alvr/dashboard`, run `npm start` and open `localhost:8080` in the browser. The ALVR server must be running for the dashboard to load.

## Build client

On the repository root execute:
```bash
cargo xtask build-android-deps
cargo xtask build-client --release
```
ALVR client APKs will be built as `/build/alvr_client_*.apk`.

Note: You can debug the client normally by opening the Android Studio project at `alvr/client/android`.

Note: If you have problems running `build-android-deps`:
* Go to the [nightly CI runs list](https://github.com/alvr-org/ALVR-nightly/actions)
* Open the latest workflow run
* Download the artifact `android-deps`
* Create a `deps` folder on the project root
* Unzip `android-deps.zip` inside the `deps` folder. You should have the file `deps/rust-android-gradle/runst-android-0.8.3.jar`

## Linux experimental build

Instructions to build ALVR on Linux.

* Install OpenSSL (`libssl-dev`), ALSA (`libasound2-dev`), GTK (`libgtk-3-dev`), libdrm (`libdrm-dev`), ffmpeg (`libavcodec-dev`, `libavdevice-dev`, `libavfilter-dev`, `libavformat-dev` and `libavutil-dev`).
```bash
#Build the main project
cargo xtask build-server --release
#Build the helper binaries
meson setup tools alvr/server/cpp/tools/ --buildtype release
ninja -C tools
```

**WARNING the following lines need to be customized for your setup**
```bash
#generate display information (EDID) for your virtual headset
#for a Quest 1 and default rendering settings, it will be 2112x1184 72 Hz ( tools/edid-gen 2112 1184 72 > edid.data )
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