# Arduino Toys Home Page

## What is it About?
This project is a platform for AVR-based children's toys. It provides a platform for games that have up to five buttons, up to five LEDs, and up to 256 pre-recorded 8-bit sounds played at 30KHz.

## What Can I do With It?
Games like Simon [http://en.wikipedia.org/wiki/Simon_(game)] can be implemented using this platform. Other games like speed games and translation games can be implemented as well. Any simple game that involves basic sounds, buttons, and LEDs can be implemented. See some code samples on the main branch for a few examples.

## How Can I Build It?
Building this project includes the following:
* Building the code and uploading it to an ATMega328 (or similar, with some porting) - see [[compiling]]
* Building the electronics: the board, the chip, and some other parts - see [[electronics]]
* Preparing a Micro SD card with sounds and some assembled proprietary code for the game of your choice - see [[SD card|sd_card]]