# Hardware Documentation

## Summary

A custom audio card has been designed for the Raspberry Pi 3,
based on the Cirrus Logic WM8731 audio codec. The audio card features a built in microphone, an analogue line in and an analogue line out. It also features built in memory, in order to load the correct drivers once attached to a Raspberry Pi. The design of the audio card has been inspired by an open source project featuring a Raspberry Pi Zero form factor audio card, featured [here](https://github.com/skiselev/i2s_audio_phat). On this repository, set up of necessary drivers, along with programming the EEPROM on this card (for HAT compatibility), is detailed.

All of the ONDA schematics and PCB outlines are found in the Master branch under the Documentation folder. 

## Component choice

Few ADC's available offer driver support for the Raspberry Pi and as such, the choice was limited. Many audio projects for the Raspberry Pi start with an off-the-shelf audio 'daughter' card, which provide a ready-made solution to adding audio capability to the device. However, due to the scope of this project (carried out at the University of Glasgow), it was required that a custom audio card was created. Most importantly, the audio codec chosen had to have driver support and so, the WM8731 was chosen. This codec has several useful features, such as standard sampling rates between 8KHz and 96KHz, 2 ADC's for two input channels (Mic and Line In), and 2 DAC's for digital output.

## How to build

The schematic for the audio card is provided in this branch, along with clear outlines of both sides of the PCB. The schematic and PCB were designed in OrCAD and the raw files are available on request. A bill of components is available [here](https://www.mouser.co.uk/ProjectManager/ProjectDetail.aspx?AccessID=6262cdf84a). An image of the PCB HAT can be seen below
 ![HAT](https://github.com/Dan-escu/ONDA/blob/Hardware-Documentation/ONDA_HAT.jpg).

There are many surface mount components on the board and as such, care should be taken when soldering components. Along with this, the WM8731 codec is sensitive to static shocks and so care should be taken to avoid touching it directly. 

Once the PCB is built, the LCD can be connected to the spare GPIO pins and programmed according to this guide [here](http://www.circuitbasics.com/raspberry-pi-lcd-set-up-and-programming-in-c-with-wiringpi/).

Datasheets can be found in Documentation in the Master branch.

Good luck!
