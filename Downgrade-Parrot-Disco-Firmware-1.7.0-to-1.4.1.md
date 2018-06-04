- Download [https://firmware.parrot.com/Drones/090e/1.4.1/ALL/disco_update.plf](https://firmware.parrot.com/Drones/090e/1.4.1/ALL/disco_update.plf)
- Make sure nothing is plugged into the Disco's USB ports!
- Turn on your Disco.
- Connect your PC's Wi-Fi to the Disco (e.g. DISCO-123456).
- Use an FTP tool (e.g. [FileZilla](https://filezilla-project.org/download.php?type=client)) to upload the firmware to your Disco.
   - Connect via FTP to 192.168.42.1 (**IMPORTANT: use Port 51 instead of the default 21!** no username/password required)
   - Transfer disco_update.plf to the "/" folder on the Disco.
- Double press the Disco's power button to enable telnet (this is a new "feature" of firmware 1.7.0)
- Open a Command Prompt (Windows)/Terminal (macOS/Linux) and Copy/Paste the following commands manually to downgrade the firmware.
   - `telnet 192.168.42.1` (If you get an error under Windows, make sure the [Telnet Client is installed](https://www.technipages.com/windows-10-enable-telnet))
   - `/usr/bin/pinst_trigger 1`
   - `reboot`
- Wait for about 3 minutes while the Disco firmware gets downgraded (the Disco will reboot 3 times).
- Turn on Skycontroller 2, once you get green LED on the controller's power button (Wi-Fi connection), the downgrade process is completed.

If the 4G/LTE softmod was installed before under 1.4.1 and you want to use it again, run the [installation steps](https://github.com/uavpal/disco4g/wiki/Installation) again, however:
- Make sure you update the config files again before uploading via ftp
- Only follow the installation steps until (and including) `/tmp/disco4g/disco/disco_install.sh`
- Restart your Disco after that and ignore the rest of the steps.
