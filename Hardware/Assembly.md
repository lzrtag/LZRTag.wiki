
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

### Resistors

|Value|Quantity|Identifiers
|---|---|---|
|220R|4|R12, R7, R8, R9|
|2.2k|3|R5, R6, R35|
|10k|3|R14, R15, R52|
|100k|1|R55|
|200k|1|R56|

### Capacitors
|Value|Quantity|Identifiers
|---|---|---|
|0.1uF|5|C2, C3, C8, C19, C31|
|1uF|1|C50|
|10uF|4|C4, C9, C52, C53|
|47uF (1206)|1|C5|
