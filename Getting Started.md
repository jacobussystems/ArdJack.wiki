# [[tutorial.png | width=100px | alt=Tutorial]] Getting Started

ArdJack is an Arduino application intended to help embedded / SBC developers who work with Arduinos.

The application is complete, in the sense that it should compile, link, upload and run on an Arduino IDE-compatible board with at least 32KB of SRAM.  This assumes the required Arduino libraries are installed (see below).

ArdJack has been tested on the following products:

* `Arduino MKR1010`.
* `Adafruit Feather M0`.
* `DEVKIT ESP32`.
* `SparkFun RedBoard Turbo`.
* `Arduino Due` (no WiFi).

The code is developed using Visual Studio 2019 with Visual Micro, and while it is usable in the Arduino IDE (1.8.10), most testing has been done with VS.

Most debugging has been in another open-source application, `ArdJackW` ([[ArdJackW|ArdJackW]]).  This uses most of the ArdJack code and user commands etc. but runs on a PC as a Windows console application.


## Customisation

The code can be customised by:

* Adjusting various #defines at the top of file `Globals.h`.
* Modifying the board-dependent logic in file `DetectBoard.h`.
* Modifying and/or subclassing any C++ class.


## Arduino Libraries

The Arduino libraries required depend on the settings of #defines etc., see Customisation above, but include:

* Adafruit_NeoPixel (https://github.com/adafruit/Adafruit_NeoPixel)
* Ethernet
* FlashStorage
* MFShield (https://github.com/DireCat/MFShield)
* RTCDue
* RTCZero
* SimpleDHT (https://www.arduinolibraries.info/libraries/simple-dht)
* WiFi
* WiFi101
* WiFiNINA

