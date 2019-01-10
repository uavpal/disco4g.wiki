Country | Carrier | Recommended Modem | Recommended APN | [ZeroTier Connection](https://uavpal.com/disco/faq#ztdirect) | Notes                       
--- | --- | --- | --- | --- | ---
Australia | Telstra | E3372h-153, E3372h-607 | telstra.wap | Direct
France | Bouygues | E3372h-153, E3372h-607 | mmsbouygtel.com | Direct/Relayed
Poland | Orange | E3372h-153, E3372h-607 | internet | Relayed
Portugal | Vodafone | E3372h-153, E3372h-607 | internet.vodafone.pt | Direct
Singapore | Singtel | E3372h-153, E3372h-607 | e-ideas | Direct
Singapore | StarHub | E3372h-153, E3372h-607 | shwap | Direct
Spain | Movistar | E3372h-153, E3372h-607 | movistar.es | Direct
Switzerland | Salt | E3372h-153, E3372h-607 | internet | Relayed
Switzerland | Sunrise | E3372h-153, E3372h-607 | internet | Relayed
Switzerland | Swisscom | E3372h-153, E3372h-607 | gprs.swisscom.ch | ?
UK | EE | E3372h-153, E3372h-607 | everywhere | Direct
USA | T-Mobile | E3372h-510 | fast.t-mobile.com | Direct 
USA | Verizon | E3372h-510 | vzwinternet | Direct | Verizon data only postpaid works great. To enable the SIM card, insert it into a Verizon-approved device (e.g. old phone) and provide them the IMEI number of that device. Once the SIM is enabled, you can use it on the Huawei modem.

Please help us to keep this table updated. Drop us a note on [Slack](https://uavpal.com/slack) and tell us what is or is not working for you.

<br><br>
# previous content (to be merged into table above)

This page will document known working, and not working, mobile carriers and their settings. A large part of having a successful, low lag and clear video connection depends on whether or not the SkyController and Disco have a direct connection. To see how you can determine if you have a direct connection or not, see the telnet command for "list peers" [HERE](https://github.com/uavpal/disco4g/wiki/FAQ#software). It is commonly agreed upon that having the SkyController and the mobile hotspot device on the same APN and have them both connect to that APN at the same time (within seconds of eath-other) will also help with a good connection.

## **China**

### **China Telecom, China Mobile**

APN: "cmnet" Users report direction connection on both carriers.


## **USA**

### **[AT&T](https://www.att.com/wireless/)**

So far no one has been able to confirm they have a direct connection through AT&T. Some people have reported they have an acceptable connection with low lag and good video quality without having a direct connection. Both an H and S modem have been tested with the same results. The majority of users have not been able to get an acceptable connection with AT&T and have verified LTE and strong signals.

AT&T APN settings can be found [HERE](https://developer.att.com/technical-library/apns/apn-descriptions-and-characteristics)

### **[Project Fi (Google)](https://fi.google.com/about/)**

Project Fi uses several other carriers for their network (Sprint, T-Mobile, and U.S. Cellular). Although you must have a "[Compatible](https://support.google.com/fi/answer/6224695#supported_model)" device to activate Project Fi, once activated you can put the sim card into "Incompatible" devices such as the modem stick for the 4G Mod. The compatible devices are able to work on several different carrier signals so using the sim in an incompatible device my limit the signal you get. As an example if you do not have T-Mobile in your area (which the modem stick can use) you will not have good, or possibly any signal. A big advantage of Project Fi is that you pay for data as you go, with a maximum cost regardless of how much data you use. Also, it is unlimited AND you can get as many additional data only sims as you want that will pull from the same data bucket each month.

Project Fi has been tested and a direct connection has been CONFIRMED. A full phone sim has been tested in an S modem and found to work with sending texts for [Glympse](https://www.glympse.com/what-is-glympse). In this test the data only sim was tested as a mobile hotspot in an incompatible device that showed a 3g only connection but throughput was found to be too low (confirmed with a speed test) and there was a lot of lag/pixelation. The data only sim was then tested as a mobile hotspot in a compatible device (LG Nexus 5X) and the connection/video was found to be as good as a Wifi connection.

Project Fi APN info can be found [HERE](https://support.google.com/fi/answer/6330195?hl=en)

### **[T-Mobile](https://www.t-mobile.com/) (AKA [Ting](https://ting.com/))**

T-Mobile One Unlimited and One Plus plan has been found to work. Seems you must be using one of these 2 top-tier plans for acceptable throughput/performance. APNs used are fast.t-mobile.com or epc.tmobile.com. Direct connection confirmed in S mode and H mode by at least 2 users.

A sample screen recording from a user on the T-Mobile One Unlimited plan can be viewed [HERE](https://www.youtube.com/watch?v=0xxU5RZV2Ak&feature=youtu.be)

Ting, which provides service on the T-Mobile network, has been found to work using the APN "wholesale" on an S modem but has not been tested with an H modem on the latest code. On previous code the H modem had poor performance.