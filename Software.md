## General Settings

I used Linuk for this project. I haven't tried to use Windows or Mac but I don't see a reason why it shouldn't work (provided you have the proper tools - see below).

The following tools are needed for building the software of this project:
* avr tools - for compiling the binary and uploading it to the chip. Note: if you have an Arduino environment installed on your computer, you already have the AVR tools.
* sd card programmer - on Linux use dd (probably built in, no need to install)
* Python - for generating sounds and for building the sd card image - I used 2.7, other versions might require minor code changes
* a sound recording application for generating your own .wav files (optional)

## Build Steps

### Step One - Compiling the Code
Make sure you have arduino installed:
'sudo apt get install arduino'

Compile the code using an AVR compiler (e.g. avr-gcc). On Linux you can use the makefile - just type
`make`

Note: you might need to change some paths if 'make' doesn't find the AVR tools, e.g.:
`ARDUINO_FILES=/usr/share/my-arduino-env make`

If everything goes well, a .hex file is generated.

### Step Two - Loading the Code to the Chip
Upload the code to the ATMega328 on your board.

At the moment, the best thing is to place the chip on the Arduino board (assuming it has an Arduino bootloader) and to program the chip using the Arduino.

On Linux - just type
`make upload`

Note: you might need to change the device path, e.g.:
`ARDUINO_PORT=/dev/ttyACM1 make upload`

If everything goes well, the Arduino sets some LEDs and programs the chip for a few seconds.

Place the chip back into the _toys_ board.

### Step Three - Compiling the Sounds and the Game Code
See [[SD card]] for more information on how to prepare the SD card and upload your sounds and games to it.

Once you have an SD Card ready, just plug it into the board, and you're ready to go!