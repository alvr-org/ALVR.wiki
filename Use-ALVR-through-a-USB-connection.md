# Using ALVR through a USB connection

## Configuration

### ALVR Client (Headset):

* WiFi must be turned on and connected, otherwise ALVR will not search for the server.

### ALVR Server (PC):

* If your headset is detected, click "Trust." Click "Configure" and add the IP address `127.0.0.1`. Remove the other IP address.
* If your headset is not detected, click "Add client manually" and use the IP address `127.0.0.1`. Use the hostname displayed on your headset screen.
* Turn off client discovery in Settings > Connection.
* Switch the connection streaming protocol to TCP in Settings > Connection.

### SideQuest:

* These steps will need to be performed every time you connect your  headset.
* If you haven't already, connect a USB cable from your PC to your headset. USB 2.0 will work fine but 3.0 and higher is best.
* Run these adb commands in SideQuest: 
    * `adb forward tcp:9943 tcp:9943`
    * `adb forward tcp:9944 tcp:9944`
* Keep SideQuest opened until you want to close the connection.

### Alternatives to using SideQuest to forward ADB:

The following programs serve to simplify the process of doing the above commands in SideQuest, both of them will automatically reconnect the headset if the USB connection is lost.

* [C# Application](https://github.com/AtlasTheProto/ADBForwarder) (One-click application, very easy to use)
   * May require [DOTNET 6 Runtime](https://dotnet.microsoft.com/download/dotnet/thank-you/runtime-6.0.0-rc.1-windows-x64-binaries) if it doesn't run
   * Downloads ADB for you

* [Python Script](https://canary.discord.com/channels/720612397580025886/720639083616927795/825100859305099344) (Very lightweight and simple, may require fiddling to set-up consistently)
   * Requires [Python 3](https://www.python.org/downloads/) and [PyWin32](https://pypi.org/project/pywin32/)
   * Requires [ADB Platform Tools](https://developer.android.com/studio/releases/platform-tools) to be in the same directory as `main.py`
       * Just extract `platform-tools` to your desktop and place `main.py` in that folder, should work when you run the script

* [Batch Script](https://gist.github.com/AtlasTheProto/1f03c3aeac70c4af5b4f2fcd9b9273c0)
   * Requires [ADB Platform Tools](https://developer.android.com/studio/releases/platform-tools), edit the path in line 2 to point to the directory where you extracted `platform-tools`

***

Once you are finished, the headset should now establish a connection over USB.