* **Q:** How much data per hour is required? / What bandwidth is required?
* **A:** For 720p video stream: ~1.1 GB/hour, bandwidth: ~2.4 Mbit/s\
For 1080p video stream: ~2.2 GB/hour, bandwidth: ~4.8 Mbit/s\
Tip: to switch resolution, change the recording resolution in FreeFlight Pro. If recording is set to 1080p, the live video stream will be 720p (and vice-versa)\
Note: the data usage will arise on both SIM cards, depending on your operator. Hence, you might get charged twice for the data usage mentioned above.
***
* **Q:** Does it work on 3G as well? Is there a seamless switch-over from 4G to 3G in case there is no 4G network coverage?
* **A:** Yes, but has not been thoroughly tested. For best performance 4G/LTE is recommended.
***
* **Q:** Can I use other USB modems than the Huawei E3372?
* **A:** Technically yes, but the current scripts currently only support the Huawei E3372. You will need to apply the changes required yourself.
***
* **Q:** Where should I buy the hardware?
* **A:** Try aliexpress.com or amazon.com (not affiliated)
***
* **Q:** Ain't the extra hardware too heavy for the Disco?
* **A:** No, the modem with cable and antennas is 43g only. The Disco can handle it without a problem.
***
* **Q:** What if the Wi-Fi connection to the tethering device is lost/interrupted during a 4G/LTE flight?
* **A:** The LED on Skycontroller 2 will start to flash red. There is currently no auto-reconnect. But you can manually switch into Wi-Fi mode and then back to 4G/LTE mode. This will re-initiate the Wi-Fi connection to your tethering device.
***
* **Q:** Awesome! Now with virtually no range limit how can I furhter increase my flight time?
* **A:** Search for Disco Battery Mod on Youtube, some people claim to get more than 1.5 hours of flight time with bigger batteries. Sounds like the perfect combination for the 4G/LTE mod. :)
***
* **Q:** Will a firmware upgrade "destroy" the softmod?
* **A:** Partially yes. Safe answer: Follow the setup instructions again step by step.
***
* **Q:** How to uninstall/remove the softmod?
* **A:** Reverse the installation steps. We plan to provide a removal script.
***
* **Q:** Why did you chose blue LED on Skycontroller 2 to indicate 4G/LTE mode?
* **A:** Inspired by [Rambo III](https://www.youtube.com/watch?v=SEz70ClCetM)
***
* **Q:** How can I debug issues on the Disco?
* **A:** You can connect your PC via Wi-Fi to the Disco and telnet into 192.168.42.1
***
* **Q:** How can I debug issues on Skycontroller 2?
* **A:** a) You can connect your PC via Wi-Fi to the Disco (see above) and run adb there to connect to Skycontroller 2\
b) You can directly connect from your PC to Skycontroller 2 using a USB Ethernet adapter on Skycontroller 2 connected via Ethernet to your PC. You need adb which is freely available for all major OS platforms. The Apple USB Ethernet Adapter (MC704ZM/A) is known to work.
***
* **Q:** My question is not covered in here, can you help me?
* **A:** Feel free to [contact us](https://github.com/uavpal/disco4g/blob/master/README.md#contactcontribute)! We will try to add more relevant questions and answers to this FAQ
***

