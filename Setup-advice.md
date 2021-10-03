# PC
- You need a fast PC: ALVR is not a cheap alternative to a PCVR HMD
- Again, a high-end CPU/GPU is needed, if you run at 100% load, frames will get lost.
- ALVR does support SteamVR multi-sampling and you can also set the video resolution
- I have a GTX 1070 and cannot run Skyrim at SS 1.25, you probably can't either! 
- If your PC can barely keep up at 72Hz, you will drop frames! SteamVR motion smoothing is not compatible. You need to maintain 72fps.
- Dropping frames on rendering is very bad for ALVR and the overall experience. 
- Check dropped frames using [OVR Advanced Settings](https://github.com/OpenVR-Advanced-Settings/OpenVR-AdvancedSettings) 
- Higher bit-rates will cause higher delays / latency.
- Ensure all of your drivers are up to date, GPU and Network drivers especially!
# Network
- A wired connection from your PC to the 5Ghz is *extremely recommended*
- Choose a free WiFi channel, I'm using the DFS channel 136 cause nothing else was free. Lower is better. Use a Wi-Fi analyzer from your smartphone to check.
- ALVR suffers a lot of the WiFi is crowded with other devices. Check it with the Wi-Fi analyzer mentioned above.
- Avoid mixed WiFi band and protocols, and use only 5Ghz 802.11AC protocol.
- Alternatively, use a separated 5Ghz WiFi access point for HMD-PC connection. No need for a router, an access point is sufficient and there are very cheap ones on the market.
- Start with 100% res video and 30mbit- 200kb buffer settings. In this config it should be butter smooth, with almost no lag and no packet loss. If you have packet loss, it’s probably not a matter of ALVR settings but almost certainly network problems.
- Limit your WiFi channel width to 40Mhz for better performance with ALVR
- Firewalls and virus scanner can interfere with the network traffic. Windows defender and Sophos Endpoint Protection seem to work, others may not
- Enable full duplex in your network settings, just incase it wasn't enabled already (it should be)


***

Someone did a few blog-posts on some of the points:
https://imaginevr.home.blog/author/imaginevrresearch/

Some points came from [FingrMastr](https://github.com/FingrMastr)

