This project makes use of an Arduino Uno, Arduino Mega, Adafruit 32x32 LED Matrix, Adafruit nRF8001 Bluetooth Low Enegy Breakout Chip, and Adafruit “Music Maker” shield. The Arduino Uno is paired with the Adafruit 32x32 Matrix, and the Arduino Uno is paired with the Adafruit “Music Maker” Shield.

The Adafruit “Music Maker” shield can be powered by the arduino, plugged into the computer. The LED Matrix will need an external power supply connected. I used the 5V 4A switching power supply from Adafruit, found here: 
https://www.adafruit.com/product/1466

The Setup of the LED Matrix with the Arduino Mega can be found here
:https://learn.adafruit.com/32x16-32x32-rgb-led-matrix/new-wiring

The Setup of the Adafruit “Music Maker” Shield with the Arduino Uno can be found here:
https://learn.adafruit.com/adafruit-music-maker-shield-vs1053-mp3-wav-wave-ogg-vorbis-player/assembly

The Adafruit nRF8001 Bluetooth Low Energy Breakout chip is attached to the Arduino Mega using the following pins:
### Arduino - BLE Chip
* 5V – VIN
* GND – GND
* 52 – SCK
* 50 – MISO
* 51 – MOSI
* 10 – REQ
* 7 – RST
* 2 – RDY

Additionally, the Arduino Mega is connected to the Arduino Uno using the following pins:
### MEGA – UNO
* 40 – A0
* 41 – A1
* 42 – A2
* 43 – A3
* 44 – A4
* 45 – A5
* 46 – 8
* 47 – 9

These pins allow the two Arduinos to communicate without using Serial communication, as the Uno is already using a different form of serial communication with the Adafruit Music Maker Shield. My original intent was to use less pins and a binary setup, where all pins low does nothing, pin0 high plays song 1, pins 0 and 1 high plays song 3, etc., but this caused issues with a few of the functions. Changing from binary to direct-line shortened the code immensely, and made it easier to understand. The most important part of this is knowing that Analog pins can be used as standard digital GPIO pins when addressed correctly. However, this direct-line communication limits the Arduino’s functions due to lack of pins, but it was enough for this project. 

Information about the current song playing and volume are displayed on a 32x32 LED Matrix. Although the amount of information displayed is limited, it provides the same amount of information as other small mp3 players or radios, if not more.

![Schematic](https://github.com/Landreej/Landreville_ECE_387_Final/blob/master/Schematic.PNG)

The schematic does not include the pinouts for the LED Matrix, but those can be found by following the link previously stated.
