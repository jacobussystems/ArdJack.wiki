# [[tutorial.png | width=100px | alt=Tutorial]] Getting Started

ArdJack is an Arduino application intended to help embedded / SBC developers who work with Arduinos.

The application is complete, in the sense that it should compile, link, upload and run on an Arduino IDE-compatible board with at least 32KB of SRAM.

ArdJack has been tested on the following products:

* `Arduino MKR1010`.
* `Adafruit Feather M0`.
* `DEVKIT ESP32`.
* `SparkFun RedBoard Turbo`.
* `Arduino Due` (no WiFi).

The code is developed using Visual Studio 2019 with Visual Micro, and while it should be usable in the Arduino IDE, most testing has been with this combination.

Most debugging has been in a companion open-source application, `ArdJackW` (http://www.github.com/ardjackw).  This uses most of the ArdJack code and user commands etc. but runs on a PC as a Windows console application.


## Customisation

The code can be customised by:

* Adjusting various #defines at the top of file `Globals.h`.
* Modifying the board-dependent logic in file `DetectBoard.h`.
* Modifying and/or subclassing any C++ class.


## TO BE CONTINUED...

