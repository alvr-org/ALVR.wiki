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

* Install [Python](https://www.microsoft.com/store/productId/9MSSZTT1N39L)  
* Install Android Studio >=4.0, API Level 30. Requires latest LLDB and NDK packages.  
* Set the environment variable `JAVA_HOME` to `C:\Program Files\Android\Android Studio\jre`.  
* Set the environment variable `ANDROID_SDK_ROOT` to `%LOCALAPPDATA%\Android\Sdk`.  
* On the repository root execute:
    ```bash
    rustup target add aarch64-linux-android
    cargo xtask build-client --release
    ```
* ALVR client will be built into `/build`.

Note: After doing the above steps, you can debug the client normally by opening the Android Studio project at `alvr/client/android`.

## Linux experimental build

Instructions to build ALVR on Linux. Only the webserver works, there is no SteamVR integration. Tested on Ubuntu 18.04

* Install OpenSSL (`libssl-dev`), ALSA (`libasound2-dev`), GTK (`libgtk-3-dev`).
* On the repository root execute:
    ```bash
    cargo xtask build-server --release
    ```
* ALVR server will be built into `/build/alvr_server_linux`.