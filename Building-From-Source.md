ALVR can be built on Windows and Linux.

# Windows

Preferred IDE (optional): Visual Studio Code with rust-analyzer extension

## Server

 * Install [rustup](https://rustup.rs/)
 * Install [LLVM](https://releases.llvm.org/download.html)
 * Install MSVC compiler (for example from C++ build tools with [Visual Studio](https://visualstudio.microsoft.com/downloads))

On the repository root execute:
```
cargo xtask build-server --release
```
ALVR server will be built into `/build/alvr_server_windows`.

## Client

 * Install [rustup](https://rustup.rs/)
 * Install [LLVM](https://releases.llvm.org/download.html)
 * Latest version of [Android Studio](https://developer.android.com/studio), SDK level 30, NDK v22
 * Environment variable `JAVA_HOME` set to `C:\Program Files\Android\Android Studio\jre`
 * Environment variable `ANDROID_SDK_ROOT` set to `%LOCALAPPDATA%\Android\Sdk`
 * For building Android dependencies (optional): [Python](https://www.microsoft.com/store/productId/9P7QFQMJRFP7)

On the repository root execute:
```
cargo xtask build-android-deps
cargo xtask build-client --release
```
ALVR client APKs will be built as `/build/alvr_client_*.apk`.

You can debug the client normally by opening the Android Studio project at `alvr/client/android`.

### Troubleshooting

If you have problems running `build-android-deps`:

1. Go to the [nightly CI runs list](https://github.com/alvr-org/ALVR-nightly/actions)
2. Open the latest workflow run
3. Download the artifact `android-deps`
4. Create a `deps` folder on the project root
5. Unzip `android-deps.zip` inside the `deps` folder. You should have the file `deps/rust-android-gradle/runst-android-0.8.3.jar`


# Linux
**Note: Linux builds of ALVR are still experimental!**

## Supported GPU Configurations

 * AMD using radv is known to work, with hardware encoding
 * AMD using amdvlk does not work
 * NVIDIA using proprietary driver works, with software encoding
 * Intel is untested

## Packaged Builds

### Deb and RPM Distributions
The build script located at `packaging/alvr_build_linux.sh` allows building of client and server together or independently, along with installation of any necessary dependencies if requested. This script will respect existing git repositories; if you would like a specific release, simply clone this repository at the release tag you need, then run the script in the directory above the repository.

#### Note:
 * This must be run from _outside_ of the git repository; support for running inside will be added later
 * Fedora **client** builds are not recommended as they may potentially pollute the system Rust install; better support for this will be added later
 * Releases prior to the merge of [PR 786](https://github.com/alvr-org/ALVR/pull/786) will not function due to a lack of required packaging files

#### Usage:
```
Usage: alvr_build_linux.sh ACTION
Description: Script to prepare the system and build ALVR package(s)
Arguments:
    ACTIONS
        all             Prepare and build ALVR client and server
        client          Prepare and build ALVR client
        server          Prepare and build ALVR server
    FLAGS
        --build-only    Only build ALVR package(s)
        --prep-only     Only prepare system for ALVR package build
```

#### Example:
```bash
curl 'https://raw.githubusercontent.com/alvr-org/ALVR/master/packaging/alvr_build_linux.sh' > alvr_build_linux.sh
chmod +x alvr_build_linux.sh
./alvr_build_linux.sh all
```

## Unpackaged Builds

### Dependencies

You need [rustup](https://rustup.rs/) and the following platform specific dependencies:

* **Arch**
  ```bash
  sudo pacman -Syu clang curl nasm pkgconf yasm vulkan-headers libva-mesa-driver
  ```
  You may also need to install the [FFmpeg Vulkan AUR](https://aur.archlinux.org/packages/ffmpeg-vulkan/).
  ```bash
  # This may be done with an AUR Helper...
  yay -S ffmpeg-vulkan
  paru -S ffmpeg-vulkan
  # ... or manually (requires the fakeroot package)
  git clone https://aur.archlinux.org/ffmpeg-vulkan.git
  cd ffmpeg-vulkan
  makepkg -si
  ```
  You will also need to downgrade the [Vulkan Headers package](https://archlinux.org/packages/extra/any/vulkan-headers/) to the earliest 1.2.X revision, this can be done using the [Downgrade utility](https://github.com/pbrisbin/downgrade).
  ```bash
  # An AUR helper could be used once again...
  yay -S downgrade
  paru -S downgrade

  # ... or you could still do it manually
  git clone https://aur.archlinux.org/downgrade.git
  cd downgrade
  makepkg -si

  
  sudo downgrade vulkan-headers
  # In the proceeding prompt, find the earliest 1.2.X revision and enter it as your selection
  ```


* **Gentoo**
    * `media-video/ffmpeg >= 4.4 [encode vulkan vaapi]`
    * `sys-libs/libunwind`
    * `dev-lang/rust >= 1.51`

* **Nix(OS)**

    Use the `shell.nix` in `packaging/nix`.

* **Ubuntu / Pop!_OS 20.04**
    ```bash
    sudo apt install build-essential pkg-config libclang-dev libssl-dev libasound2-dev libgtk-3-dev libvulkan-dev libunwind-dev gcc-8 g++-8 yasm nasm curl libx264-dev libx265-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libspeechd-dev libxkbcommon-dev libdrm-dev
    ```

### Building
**Note:** A YouTube tutorial for Ubuntu / Pop!\_OS 20.04 (and possibly others) is available [here](https://youtu.be/OtnsWxJ1FwY)

Normal build:
```bash
cargo xtask build-server --release
```

Nightly build (run first):
```bash 
cargo xtask bump-versions --nightly
```

**Note:** The Nightly command stamps the current date as the nightly (regardless of how old the checkout is), don't run it multiple times on the same checkout out repository (git clone a new one first) or it will continue to duplicate the date each time on the version string. ie: 16.0.0+nightly.2021.11.07+nightly.2021.11.07... etc...

If the ffmpeg package provided by your distribution does not have vulkan support enabled (such as Ubuntu):
```bash
cargo xtask build-server --release --bundle-ffmpeg
```


### Troubleshooting

On some distributions, Steam Native runs ALVR a little better. To get Steam Native on Ubuntu run it with:
```bash
env STEAM_RUNTIME=0 steam
```

On Arch Linux, you can also get all the required libraries by downloading the `steam-native-runtime` package from the multilib repository
```bash
sudo pacman -S steam-native-runtime
```

Dependencies might be missing then, so run:
```bash
cd ~/.steam/root/ubuntu12_32
file * | grep ELF | cut -d: -f1 | LD_LIBRARY_PATH=. xargs ldd | grep 'not found' | sort | uniq
```

Some dependencies have to be fixed manually for example instead of forcing a downgrade to libffi version 6 (which could downgrade a bunch of the system) you can do a symlink instead (requires testing):

```bash
cd /lib/i386-linux-gnu
ln -s libffi.so.7 libffi.so.6
```
and
```bash
cd /lib/x86_64-linux-gnu
ln -s libffi.so.7 libffi.so.6
```

A few dependencies are distro controlled, you can attempt to import the package at your own risk perhaps needing the use of alien or some forced import commands, but its not recommended (turns your system into a dependency hybrid mess), nor supported!
