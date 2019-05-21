# UNDER CONSTRUCTION - PHOTOS TO BE ADDED

## How to fix a broken Micro USB port on CHUCK?

The Micro USB ports on CHUCK can chip off due to the impact of a crash or even due to many plug/unplug operations.

[Photo with angry smiley - cut to make only top part + power cable visible]

There are two solutions to it:

1. Soldering a USB OTG cable directly on the PCB
This option requires micro soldering and a very still hand!
First, you need to open CHUCK (remove the sticker on top to reach the screws). Please note, we do not recommended to solder the original port back onto the PCB, the soldering points are too small. There are bigger soldering points behind, onto which you can solder a cable directly. If the cable is taken out on top of CHUCK (see photo below -  requires to drill a small hole through the cover), the soldering points are well protected from the impact of a crash.

[Photo cable top load 1]
[Photo cable top load 2]

Follow the schematics below. Don't forget to bridge pin 4 and 5 where the micro USB port broke off.

[Photo soldering schematics]


2. Using the other Micro USB port with 5V power taken from the SBUS connector
This option makes use of the left Micro USB port and can be done without opening CHUCK and no soldering. However, it cannot prevent the other port to chip off as well.

[NEW photo of hack-cable plugged into CHUCK - without showing the blue cable side]

Use a servo cable with a 3 pin female connector (JR or Futaba connector with 0.1" pin spacing) to get power from CHUCK's SBUS connector.
The left pin is negative (brown or black) and the middle pin is positive, the signal cable for the right pin is not required.

Strip the USB OTG cable in the middle and cut the existing power supply (VCC - red and GND - black) coming from the Micro USB connector!
Now connect the servo cable's wires to the USB VCC/GND wires (the ones connecting towards the female USB plug and **not** towards the Micro USB conneetor!) accordingly.

TODO: FAQ: new article and link to Wiki