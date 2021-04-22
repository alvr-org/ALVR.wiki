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

### Required dependencies
The following packages are required:
#### Gentoo
- `media-video/ffmpeg >= 4.3 [encode vulkan vaapi]`
- `sys-libs/libunwind`
- `dev-lang/rust >= 1.51`
#### Ubuntu (not verified)
- OpenSSL (`libssl-dev`)
- ALSA (`libasound2-dev`)
- GTK (`libgtk-3-dev`)
- ffmpeg (`libavcodec-dev`, `libavfilter-dev`, `libavformat-dev` and `libavutil-dev`) with vulkan and vaapi support
- libunwind
#### Nix(OS)
For the Vulkan layer, you can use the included [`shell.nix`](https://github.com/alvr-org/ALVR/blob/64288f492b42f1812ffbaf17a03ee332ee318d92/alvr/server/cpp/tools/vulkan-layer/shell.nix) file with `nix-shell`. Building the main project is currently problematic as the `ffmpeg-full` package does not have an option to `--enable-vulkan` or `--enable-glslang` at compile-time, if you want to have a go at it anyway, here's a [`shell.nix`](https://gist.github.com/ronthecookie/7140b0693f3f050d35d99e67d1cced44).

### Build instructions
```bash
#Build the main project
cargo xtask build-server --release
#Build the vulkan capture layer
cd alvr/server/cpp/tools/vulkan-layer
mkdir build && cd build
cmake ..
make -j
```