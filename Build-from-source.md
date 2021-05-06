# Build from source

Preferred IDE (optional): Visual Studio Code with rust-analyzer extension

## Requisites

* [rustup](https://rustup.rs/)
* [LLVM](https://releases.llvm.org/download.html)
* MSVC compiler (for example from C++ build tools with [Visual Studio](https://visualstudio.microsoft.com/downloads))
* Latest version of [Android Studio](https://developer.android.com/studio), SDK level 30, NDK v22
* Environment variable `JAVA_HOME` set to `C:\Program Files\Android\Android Studio\jre`
* Environment variable `ANDROID_SDK_ROOT` set to `%LOCALAPPDATA%\Android\Sdk`
* For building Windows dependencies (optional): [Ubuntu](https://www.microsoft.com/store/productId/9NBLGGH4MSV6) subsystem (you need to have WSL1 or WSL2 feature enabled)
* For building Android dependencies (optional): [Python](https://www.microsoft.com/store/productId/9P7QFQMJRFP7)

## Build server

On the repository root execute:
```bash
cargo xtask build-server --release
```
ALVR server will be built into `/build/alvr_server_windows`.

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

### Required dependencies

You need [rustup](https://rustup.rs/) and the following platform specific dependencies:

#### Ubuntu (20.04)
```
sudo apt install build-essential llvm pkg-config libasound2-dev libgtk-3-dev libvulkan-dev libunwind-dev
```
For the FFmpeg depencency:
* Go to the [nightly CI runs list](https://github.com/alvr-org/ALVR-nightly/actions)
* Open the latest workflow run
* Download and extract the artifact `ubuntu-deps`
* Navigate to `deps/ubuntu/FFmpeg-n4.4` then `make install`

Note: This FFmpeg build might work also on other Linux distributions, but if a your package manager provides FFmpeg with VAAPI + DRM + Vulkan + x264 you are encouraged to use their package.

#### Gentoo
- `media-video/ffmpeg >= 4.4 [encode vulkan vaapi]`
- `sys-libs/libunwind`
- `dev-lang/rust >= 1.51`

#### Nix(OS)
Use the `shell.nix` in `alvr/xtask`.

### Build command

```bash
cargo xtask build-server --release
```

### Build FFmpeg from source (Ubuntu 20.04)

```
sudo apt install build-essential pkg-config nasm libva-dev libdrm-dev libvulkan-dev libx264-dev libx265-dev

# Donwload and cd into ffmpeg dir
./configure --enable-gpl --enable-version3 --disable-static --enable-shared --enable-libx264 --enable-libx265 --enable-vulkan --enable-libdrm
make -j$(nproc) && make install
```