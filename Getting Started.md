# [[tutorial.png | width=100px | alt=Tutorial]] Getting Started

ArdJack is an Arduino application intended to help embedded / SBC developers who work with Arduinos.

ArdJack has been tested on the following products:

* `Arduino MKR1010`.
* `Adafruit Feather M0`.
* `DEVKIT ESP32`.
* `SparkFun RedBoard Turbo`.
* `Arduino Due` (no WiFi).

The code is 'normal Arduino' C++, developed using Visual Studio 2019 with Visual Micro.  While it is usable in the Arduino IDE (1.8.10), most testing has been done with VS.

The application is complete, in the sense that it should compile, link, upload and run on an Arduino IDE-compatible board with at least 32KB of SRAM.  This assumes that:

* The required Arduino libraries are installed (see below).
* You've made any necessary changes to the Visual Studio solution and project files if you're using them, e.g. the Include folders. (You could also just start in VS from the source C++ files.)

Most debugging has been using another open-source application, `ArdJackW` (the source is in the `ArdJackW` folder), in Visual Studio.  ArdJackW uses most of the ArdJack code and user commands etc., but runs on a PC as a Windows console application.  See the `ArdJackW` Wiki entry for more information.


## Building for Different Boards

The source code generally uses `#ifdef` conditionals to adjust itself to different boards (see source file `DetectBoard.h`), with the exception of the Arduino WiFi libraries, for which you need to make small edits (commenting/uncommenting three include statements) in two places:

* ArdJack.ino
* WiFiLibrary.h

Look for the 'IMPORTANT' comments in these two files.

(The code originally used `#ifdef` conditionals in those two places too, but became unreliable with Visual Studio and Visual Micro.)


## Customisation

The code can be customised by:

* Modifying the startup code in file `ArdJack.ino`, especially in the `StartupCommands` method. 
* Adjusting the various `#defines` at the top of file `Globals.h`.
* Modifying the board-dependent logic in file `DetectBoard.h`.
* Modifying and/or sub-classing any C++ class.


## Arduino Libraries

The Arduino libraries required depend on the settings of `#defines` etc., see Customisation above, but may include:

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

