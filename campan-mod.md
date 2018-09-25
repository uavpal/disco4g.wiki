# Intro

TODO: add bla

# Installation
You need a PC for the initial setup (to load the mapping file to Skycontroller 2 via Disco's Wi-Fi connection). These instructions should work on the latest OS versions of Windows, macOS and GNU/Linux.

- [Download .zip archive](https://uavpal.com/dwl/campan-1.0.zip) of the latest campan mod
- Unzip contents (the extraction process automatically creates a new folder "campan-x.y", where by x.y is the release version number)
- Ensure Skycontroller 2 is on the latest Parrot firmware (currently 1.0.7).
- Turn on your Disco.
- Ensure no device is plugged into Skycontroller 2 via USB cable.
- Turn on Skycontroller 2 and wait until it's connected to the Disco via Wi-Fi (green LED).
- Connect your PC's Wi-Fi to the Disco (e.g. DISCO-123456).
- Use an FTP tool (e.g. [FileZilla](https://filezilla-project.org/download.php?type=client)) to upload the softmod to your Disco.
   - Connect via FTP to 192.168.42.1 (no username/password required)
   - You have to set the transfer type to Binary (not ASCII). In FileZilla under Edit &rarr; Settings... &rarr; Transfers &rarr; FTP: File Types &rarr; Default transfer type &rarr; change from Auto to Binary.
   - Transfer the "campan-x.y" folder to the "/internal_000" folder on the Disco.
- On Disco firmware 1.7.0 and newer: Double press the Disco's power button to enable the telnet server.
- Open a Command Prompt (Windows)/Terminal (macOS/Linux) and Copy/Paste the following commands manually to install the campan mod.
   - `telnet 192.168.42.1` (If you get an error under Windows, make sure the [Telnet Client is installed](https://www.technipages.com/windows-10-enable-telnet))
   - `chmod +x /data/ftp/internal_000/campan-*/adb`
   - `sc2_wifi_ip=$(netstat -nu |grep 9988 |grep 192.168.42 | head -1 | awk '{ print $5 }' | cut -d ':' -f 1)`
   - `until (/data/ftp/internal_000/campan-*/adb connect ${sc2_wifi_ip}:9050); do sleep 1; done`
   - `/data/ftp/internal_000/campan-*/adb push /data/ftp/internal_000/campan-*/mapping_disco.cfg /data/lib/mppd/`
   - `/data/ftp/internal_000/campan-*/adb shell "killall mppd"`
   - `rm -rf /data/ftp/internal_000/campan-*`

