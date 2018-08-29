**Feature Requests**
- ~~Automated Uninstaller~~
- Glympse showing current speed of Disco (if data from GPS module doesn't provide it, maybe calculate it manually)
- Glympse compass would be cool! (showing direction of Disco in Glympse)
- ~~Some data only SIM don't allow sending SMS - use Pushbullet instead as free service for Push Notifications (config file with API key required)~~
- Handle Wi-fi disconnections between SC2 <-> tethering device: either reconnect or change to Wi-Fi mode (probably easier). Update FAQ.
- ~~unplugging of USB modem is not yet handled: need to look into udev (ACTION=="remove") and kill all daemons launched by uavpal_disco.sh, uavpal_glympse.sh, scripts themselves and kernel modules.~~

**Minor Improvements/Nice to have**
- Write separate Wiki articles with more detailed setup instructions (screenshots) for
   - Glympse Developer Account
   - ZeroTier Account
- ~~Split FAQ Wiki article into sections: General Questions, Before Buying, Operating Disco over 4G/LTE, Troubleshooting~~
- Better Error Handling in uavpal_glympse.sh
- Video (screen recording) of Installation steps live conducted
- NCM/NDISDUP instead of ppp: [Link 1](https://forum.lede-project.org/t/huawei-e3372-with-ncm/11778/2), [Link 2](https://wiki.openwrt.org/doc/recipes/ethernetoverusb_ncm)
- fix jstest crashes (crashes on event, currently doing clean-up of crash logs to prevent disk space issue)
- change ntpd to something easier, e.g. http://seriot.ch/ntp.php (no ntpd.conf required)
- recompile all bins from source with original toolchain (statically linked)