The Elecrow Simduino combines Arduino uno and sim808 module. It will save more cost and space for your project and easier to build other modules. It not only by DC power supply, we have designed a battery interface for it, you can also use a 7.4V lithium battery to power it. Whether you want to get a Arduino or a SIM808 module, even start a SIM808 related application that base on Arduino. It will make your satisfaction. Come on and add it to your shopping cart.
Same as the Arduino UNO, the SIMduino also has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz ceramic resonator, a USB connection, a power jack, an ICSP header, a reset button, and of course a Mini USB cable, simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started.

![1](https://www.elecrow.com/wiki/images/thumb/b/be/Simduino.JPG/600px-Simduino.JPG)

Features：
UNO+SIM808,TWO in one board;
Flat DC Jack.
Inherits all of Arduino Uno's features.
Compatible to Uno's pin layout, screw hole and dimensions.
Evolved with SMD components.
Quad-band 850/900/1800/1900MHz
GPRS mobile station class B
Controlled by AT Command (3GPP TS 27.007, 27.005 and SIMCOM enhanced AT Commands)
Integrated GPS/CNSS and supports A-GPS
Low power consumption, 1mA in sleep mode
Supports GPS NMEA protocol
Standard Micro SIM Card
GPRS multi-slot class12 connectivity: max. 85.6kbps(down-load/up-load)
Indicator LEDs for power and network connectivity
uFL connection for external passive GPS & external GSM antenna
Any standard 2G SIM slides into a secure connector
Standard 4-pole TRRS headphone jack. Use any 'Android' or 'iPhone'-compatible headset with mic

Interface Function：

![2](https://www.elecrow.com/wiki/images/c/cb/SIMduino_interface1.jpg)

Connectors：
JST 2-PIN: This is the battery input connector.(7-12V)
MiniUSB connector:Arduino IDE Programming port.
Headset jack:This is a 'standard' TRRS 3.5mm phone headset jack with stereo earphone and mono microphone.

Antenna ports：
There is two antenna inferface in the board,"GSM" where you can plug your GSM antennea and "GPS" connect the GPS antenna.
SIM Connector (on Back)
A 2G Micro SIM card is required to use the module. Nearly any cell phone shop can sell you a SIM card. It must be a 2G GSM card. AT&T in the US does not sell these anymore!

LEDs：
PWR:RED
NET:Orange!You can use this for checking the current state without sending an AT command:
--64ms on, 800ms off - the module is running but hasn't made connection to the cellular network yet
--64ms on, 3 seconds off - the module has made contact with the cellular network and can send/receive voice and SMS
--64ms on, 300ms off - the GPRS data connection you requested is active
--By watching the blinks you can get a visual feedback on whats going on
STA：Blue!Lit when the SIM808 module is booted and running.

The Usage of UNO：
The usage of SIMduino is same as the Arduino UNO:
The Usage of SIM808

Attaching Antenna：
GPS antenna and GSM antenna is required!

![3](https://www.elecrow.com/wiki/images/thumb/9/92/SIM808_Antenna.jpg/500px-SIM808_Antenna.jpg)

SIM Card
You must insert a SIM card to do anything but the most basic tests. GPS does work without a SIM but of course you cannot send or receive texts, calls, etc!
The SIM card holder is on the back. It holds a very-standard "Micro SIM",Mini SIMs will not work! Make sure you get a "Micro SIM".

![4](https://www.elecrow.com/wiki/images/thumb/d/d5/SIM808_SIM_card.jpg/500px-SIM808_SIM_card.jpg)

Connect the USB and DC power
Due to the SIM808 power up need more than 2.5A current, you need to connect a DC power to it.

![5](https://www.elecrow.com/wiki/images/thumb/5/5d/Usb_connect.jpg/500px-Usb_connect.jpg)

Power the SIM808
Press the KEY more than 3S, the STA LED will light up and the NET LED will blink.

![6](https://www.elecrow.com/wiki/images/thumb/8/8f/Power_sim808.jpg/500px-Power_sim808.jpg)

