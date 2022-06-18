# Basic installation

PC side:

* Install SteamVR, **launch it once** then close it. This is to make sure it sets the environment correctly for ALVR.
* Go to the latest release [download page](https://github.com/alvr-org/ALVR/releases/latest). In the "Assets" section at the bottom download the ALVR Installer.
* Run the installer. If prompted, allow the execution in the SmartScreen popup. You need to give administrator permissions to install ALVR. For best compatibility do not change the installation folder.
* Once the installation finished, launch ALVR. You are greeted with a setup wizard. Follow the setup to set the firewall rules and presets.

**If you have problems launching ALVR, follow the guide below to use the portable version**

Headset side:

* Install SideQuest on your PC and enable developer mode on the headset. You can follow [this guide](https://sidequestvr.com/setup-howto).
* Connect your headset to Sidequest. If you have an Oculus Quest 1/2 download the ALVR app [here](https://sidequestvr.com/app/9), if you have an Oculus Go download it [here](https://sidequestvr.com/app/2658)

### Usage

* Launch ALVR on your headset. While the headset screen is on, click `Trust` next to the client entry (on the PC) to start streaming.  
* You can change settings on the PC in the `Settings` tab. Most of the settings require to restart SteamVR to be applied. Use the apposite button on the bottom right corner.

For any problem visit the [troubleshooting page](https://github.com/alvr-org/ALVR/wiki/Troubleshooting).

# Advanced installation

## Portable version
There is also a portable version for the PC that requires more manual steps to make it work.

* Install SteamVR and launch it once.
* Download `alvr_server_windows.zip` from the latest release [download page](https://github.com/alvr-org/ALVR/releases/latest).
* Unzip into a path that contains only ASCII characters and has edit permissions without administrator rights.

## Nightly

If you want to get new features early or you want to help with testing you can install a nightly version.

Download the latest nightly server [here](https://github.com/alvr-org/ALVR-nightly/releases/latest). Download the latest nightly client from Sidequest ([Quest version](https://sidequestvr.com/app/2281), [Go version](https://sidequestvr.com/app/2580)).

Since nightly releases can be unstable, for maximum compatibility always use matching versions for PC and headset. They are updated once a day.

## Microphone streaming

To use the microphone you need to install the [VB-CABLE driver](https://vb-audio.com/Cable/). Set "CABLE Output" as the default microphone. Then you can enable the microphone in the ALVR setting, leave "Virtual microphone input" to Default.

## Connect headset and PC on separate networks

Check out the guide [here](https://github.com/alvr-org/ALVR/wiki/ALVR-client-and-server-on-separate-networks).

## Use ALVR together with third-party drivers

By default ALVR disables other SteamVR drivers before starting. Among these drivers there is [Driver4VR](https://www.driver4vr.com/) for full body tracking. ALVR disables these drivers to maximize compatibility with every PC setup. You can disable this behavior by manually registering the ALVR driver. Go to the `Installation` tab and click on `Register ALVR driver`. The next time you launch ALVR you will be able to use the other drivers concurrently.

## Launch ALVR together with SteamVR

You can skip the ALVR Launcher and open ALVR automatically together with SteamVR. Open ALVR, go to the `Installation` tab and click on `Register ALVR driver`.

## Use a browser different than Chrome

ALVR requires a Chromium based browser to correctly display the dashboard. Chrome and Edge work out of the box, but Edge has a few bugs that make ALVR behave weirdly. If you want to use other Chromium based browsers like Brave or Vivaldi you have to add an environment variable `ALCRO_BROWSER_PATH` pointing to the path of the browser executable (for example `C:\Program Files\Vivaldi\Application\vivaldi.exe`). Unfortunately Firefox is not supported.

## Connect headset and PC via a USB Cable
Check out the guide [here](https://github.com/alvr-org/ALVR/wiki/Use-ALVR-through-a-USB-connection).


## Linux
### Natively Packaged Repositories
 `deb` and `rpm` repository users please note:
 * Packages are built and provided free of charge on an as-is basis
 * Formatting used for packages is:
   <br/>`alvr_<alvr_version>-<epoch_time>-<shorthash>`
   <br/>where the `shorthash` should be used to match the PC and headset versions
 * Updates are provided in 2 channels, both included in the `repo` and `sources` files:
   * Nightly (**enabled by default**) - Provides automated nightly builds of ALVR master
   * Stable - Provides stable builds of ALVR (though Linux support in and of itself is still experimental) **UNRELEASED**
 * Repositories are load balanced; the two primary servers may be reached individually if necessary at:
   * https://repo01.trae32566.org/#browse/browse
   * https://repo02.trae32566.org/#browse/browse
 * If packages seem to be missing on `repo01`, please check `repo02`; this is where builds are initially published.

#### PC
##### Arch Linux
Install [alvr](https://aur.archlinux.org/packages/alvr)<sup>AUR</sup>, [alvr-nightly](https://aur.archlinux.org/packages/alvr-nightly)<sup>AUR</sup>, or [alvr-git](https://aur.archlinux.org/packages/alvr-git)<sup>AUR</sup>

Note: alvr-git *is not* a nightly build of ALVR, to use it you need to compile the client from source.

#### Debian / Ubuntu / Pop! OS
Native pre-packaged builds are available in repositories for:
 * Debian 11, Pop!_OS, Ubuntu 20.04 (Focal), Ubuntu 21.04 (Hirsute), Ubuntu 21.10 (Impish):
```sh
# Import OS info
. /etc/os-release
# Import GPG key
wget -qO- 'https://repo.trae32566.org/repository/alvr_static/RPM-GPG-KEY-alvr' | gpg --dearmor | sudo tee '/usr/share/keyrings/alvr-archive-keyring.gpg' > /dev/null
# Grab correct repository
wget -qO- "https://repo.trae32566.org/repository/alvr_static/alvr-${UBUNTU_CODENAME:-${ID}}.sources" | sudo tee "/etc/apt/sources.list.d/alvr-${UBUNTU_CODENAME:-${ID}}.sources" > /dev/null
sudo chmod +r '/usr/share/keyrings/alvr-archive-keyring.gpg' "/etc/apt/sources.list.d/alvr-${UBUNTU_CODENAME:-${ID}}.sources"
sudo apt-get update
sudo apt-get install alvr
```
 * Fedora 34+:
```sh
sudo rpm --import 'https://repo.trae32566.org/repository/alvr_static/RPM-GPG-KEY-alvr'
sudo dnf config-manager --add-repo 'https://repo.trae32566.org/repository/alvr_static/alvr.repo'
sudo dnf -y install alvr
```
These can also be downloaded and installed manually at: https://repo.trae32566.org/#browse/browse

Note: The repositories are outdated, for a up-to-date version download a build from [Releases](https://github.com/alvr-org/ALVR/releases).

#### Headset
Download and install the Android `apk` which matches your installed PC package short hash (ex: `900aceb6`):
<br>https://repo.trae32566.org/#browse/browse:alvr_android

### Portable Build
#### Linux experimental build (PC side, Ubuntu 20.04)

**Warning:** These instructions are not officially supported, you may have better luck following [this page](https://github.com/alvr-org/ALVR/wiki/Building-From-Source#Linux).

* Install FFmpeg with VAAPI + DRM + Vulkan + x264 support (Build instructions above may be used for reference), or just use this [ppa:savoury1/ffmpeg4](https://launchpad.net/~savoury1/+archive/ubuntu/ffmpeg4) under Ubuntu)
* Install SteamVR, **launch it once** then close it.
* Download `alvr_server_ubuntu_20_04.zip` from the [nightly releases page](https://github.com/alvr-org/ALVR-nightly/releases)

Some settings are required:
* Foveated encoding: OFF
* Color correction: OFF
* Game audio: OFF
* Microphone: OFF
* Streaming protocol: UDP (TCP also worked for some people)

If you do not install the correct version of FFmpeg systemwide, a common problem is the server crashing or failing to show images on the headset because SteamVR loads the wrong version of FFmpeg.

One of the solution is find out the path where you installed the new FFmpeg, and open two terminal and run `export LD_PATH_LIBRARY=/path/to/new/FFmpeg:$LD_PATH_LIBRARY`(eg: `export LD_PATH_LIBRARY=/usr/local/lib:$LD_PATH_LIBRARY`). Then run steam and alvr in the two terminals respectively.

### Setup Audio

Audio is difficult to make it work on Linux. There is a script that can help with the setup: https://github.com/20PercentRendered/ALVR-audio