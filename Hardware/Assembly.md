
# PCB Assembly
The following section will describe the soldering process for the PCB of *R3.2*,
other PCB versions haven't been documented yet (or don't exist :P)

Follow these steps one by one, and you should end up with a functional module every time!

## Prerequisites
### Required materials:
- 1x PCB
- 1x batch of parts as documented on Aisler.
- A roll of 0805 100nF, 1uF and 10uF caps. These should always be in your lab!
- A set of 0805 resistors. Most board values aren't critical, so deviating a bit
	is fine if you need to. Just make sure not to overdrive the PMBT2222A, and keep
	the battery sense voltage divider ratio (100k and 200k resistors) the same!

### Required Tools

This really depends on your process. The minimum is a good soldering Iron, something
with enough power to melt the ESP32's ground pads. Oh, and maybe some ESD
safe gear, but that's just a recommendation.

If you like *hot air reflow*, which is how I did it, you'll also need the hot
air gun (obviously), as well as a stencil for the backside of the PCB (the one
without the ESP) and some good solder paste.
I also recommend a hotplate to ensure a good ground pad melt, but that's personal
preference!

## Backside soldering

I'll be soldering the backside using hot air reflow, while the front side will be
done piece by piece. This is alright because most small components, as well as
the QFN and LGA chips, have been placed onto that side.

First things first, make sure to apply a even coating of solder paste using the
stencil, to the backside. You can leave out some components if you want to save
on paste, but you need to use this for the QFN and LGA ICs.

Then, proceed to place the following chips:

#### Resistors

|Value|Quantity|Identifiers
|---|---|---|
|220R|4|R12, R7, R8, R9|
|2.2k|3|R5, R6, R35|
|10k|3|R14, R15, R52|
|100k|1|R55|
|200k|1|R56|

#### Capacitors
|Value|Quantity|Identifiers
|---|---|---|
|0.1uF|5|C2, C3, C8, C19, C31|
|1uF|1|C50|
|10uF|4|C4, C9, C52, C53|
|47uF (1206)|1|C5|

#### Remaining components

With the capacitors and resistors placed, it's now time to go about the rest of the board.

- Q6, Q35 and Q30 are PMBT2222A BJTs
- QPWR1 is a P-Channel FET, for example IRLML6402
- D8 is the 3.3V ESD protection diode
- D35 and DPWR1 are schottky diodes
- The MAX Audio Amplifier chip goes onto AMP1
- And the 6DOF IMU (LSM6DS3) goes onto U3

*Leave out* the navigation slide switch as well as the WS2812s. They don't
like being hot air flowed!

![Pre-Soldering][IMG_PRE_SOLDER]

Now, bring your board up to soldering temperature using either a soldering oven
or hot air gun (hotplate is recommend), and give it a nice, even solder. Take
special care towards the two ICs, heat them up until you can see them sitting
firmly on the PCB! Sometimes the ground pads below need longer to heat up.

If you did things well, your board should look similar to this:

![A nicely reflowed board][IMG_HOT_AIR_SOLDERED]


#### Finish up the backside

Now, take out your regular soldering iron. The navigation switch as well as the two
WS2812s can now be soldered on. Components like the vibration motor, trigger switch
and the front IR and Nozzle LED will be added once we're inside the casing.

## Front soldering

Soldering the front was done using a standard soldering iron. No small components
that need solder paste are present, and it's quite relaxing this way, really!

#### Capacitors
There's really just one.
C54, 1uF

#### Resistors
|Value|Quantity|Identifiers
|---|---|---|
|220|5|R1, R2, R3, R4, R30|
|10k|1|R13|

#### Remaining components

- The battery charge IC (MAX1555EZK_T) to U4
- The lovely beefy 3.3V regulator (AP2114H-3_3TRG1) to U50
- 0805 blue SMD LED to D7
- 0805 LED (any color :>) to "USB"
- The double R/G SMD LED to D6 - **Caution**: The stripe needs to face
	away from KiCAD's marking! (Not my footprint >:C)
- A PMBT2222A BJT to Q5
- The FTDI USB to UART converter to U13
- The USB-B port onto J3
- Two WS2812s to D2 and D5
- The LiPo JST PH socket (can be omitted if you're soldering the battery on
	directly).
- The big-ass D-Sub connector
- And the crowning jewels, the ESP32-WROOM Module <3

## First bootup

*Caution:* Soldering is never perfect! Take out your multimeter and give
the 3.3V line and battery voltage line a test to ground. You can probe them both
on the 3.3V regulator. If there's a short, don't power up!

The board, as-is, should now be programmable!
Plug it in via USB and run "make monitor" in any ESP IDF project. The standard
ESP32 program should run and will try to start WiFi. If you see a good
UART output, your boards are now ready to be used!

*Note:* Without the front WS2812 LED in place, the on-board LEDs won't light.
That's normal. You can solder in a LED right away, but it's recommended to
first install the PCB into the casing, then add the front LED.

![First bootup of the R3.2 boards][IMG_3.2_RUNNING]

[IMG_PRE_SOLDER]: Hardware/R3.2_Pre_Solder.jpg
[IMG_HOT_AIR_SOLDERED]: Hardware/LZRTag_HotAirFlowed.jpg
[IMG_3.2_RUNNING]: Hardware/LZRTag_3.2_Bootup.jpg
