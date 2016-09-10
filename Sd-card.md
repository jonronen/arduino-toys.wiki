This project uses a Micro SD card for storing the sounds and the game programs.

## Sounds
Sounds are actually .wav files, with the following format:

`8-bit, 16KHz, mono`

You can either record sounds on your own (using your favourite sound recording program, just make sure it's loud enough so you can hear it) or generate them with a Python script.

Here's how to record sounds using arecord:

`arecord --device=default -c 1 -f U8 -r 16000 b0.wav -v -v`

### Sound Generation with a Python Script
TODO

## Game Programs
TODO

## Compiling it all Together
TODO

## Loading it to the Card
TODO