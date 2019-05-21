The Micro USB ports on CHUCK can chip off due to the impact of a crash or even due to many plug/unplug operations.

![Broken Micro USB port](https://uavpal.com/img/brokenport.jpg)

The good news: there are two solutions/fixes to it.

## Option 1: Soldering an USB OTG cable directly on the PCB
This option requires micro soldering and a very still hand! Please note, we do not recommended to solder the original port back onto the PCB, the soldering points are simply too tiny.

If the cable is taken out on top of CHUCK, as per the photo below, the soldering points are well protected from the impact of a crash. This requires to drill a small hole through the plastic cover.

![USB OTG cable soldered to CHUCK's PCB](https://uavpal.com/img/solderedcable.jpg)

First, you need to open CHUCK (remove the sticker on top to reach the screws). There are bigger soldering points behind, onto which you can solder the cable directly. Follow the schematics below. Don't forget to bridge pin 4 and 5 where the Micro USB port chipped off.

![USB OTG cable soldering schematics](https://uavpal.com/img/solderingschematics.jpg)

## Option 2: Using the other Micro USB port with 5V power taken from the SBUS connector
This option makes use of the left Micro USB port and can be done without opening CHUCK and without any soldering. However, it cannot prevent the other port to chip off as well.

[photo]

Use a servo cable with a 3 pin female connector (JR or Futaba connector with 0.1" pin spacing) to get power from CHUCK's SBUS connector.
The left pin is negative (brown or black) and the middle pin is positive, the signal cable for the right pin is not required.

Strip the USB OTG cable in the middle and cut the existing power supply (VCC - red and GND - black) coming from the Micro USB connector!
Now connect the servo cable's wires to the USB VCC/GND wires (the ones connecting towards the female USB plug and **not** towards the Micro USB connector!) accordingly.
