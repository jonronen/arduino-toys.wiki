The electronics of the project consist of:

* An ATMega328 AVR chip (used for an Arduino Uno)
* A Micro SD card
* 3V power supply (e.g. two AA batteries)
* Five (or less) LEDs
* Five (or less) push buttons
* 16MHz crystal
* Resistors and capacitors

The first board I built for this project can be seen here (TODO).
Later on, I designed a proof-of-concept PCB that can be seen here (TODO).

## Technical Information
See the [[Hardware Materials]] page for a full list.
The schematics was designed using [gEDA](http://www.geda-project.org/). See board.sch under the schematics folder in the repository for more details, or take a look at the [[Schematics]] page for a diagram.

## The board
The board was designed using [pcb](http://pcb.geda-project.org/). It is by no means an official product and still requires some work.
I used [Osh Park](http://www.oshpark.com/) to make three copies of the board for myself.
The board is currently designed for thru-hole components and works with a Micro SD card module I bought [here](http://dx.com/p/micro-sd-card-storage-memory-board-module-for-arduino-146706).

### To Do - For Future Board Versions
* Support SMT as well as thru-hole
* Add a Micro SD card socket on board
* Add an ISP header for programming the AVR
* Amplify the sounds coming from the chip
* Support 4.5V as well as 3V
