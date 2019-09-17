# [[part.png | width=100px | alt=Part]] User Parts

'User Parts' are `Parts` that require additional code support, e.g.

* DHT11 temperature/humidity sensors.
* DHT22 temperature/humidity sensors.
* Actuators, e.g. servos.
* Displays.

User Parts are handled identically to Parts in ArdJack commands, but are implemented by additional classes.

ArdJack includes code for DHT11/DHT22 temperature/humidity sensors and for Adafruit NeoPixel displays.


## DHT11/DHT22 Temperature/Humidity Sensors

These sensors are handled by a subclass of `UserPart` called `ArduinoDHT`.

If the conditional `IOTJ_INCLUDE_ARDUINO_DHT` is defined at the top of file `Globals.h`:

* The `ArduinoDHT` code is included.
* An `ArduinoDHT` Part called `dht0` is included in the board / device setup code in file `ArduinoDevice.cpp`, e.g. in methods similar to `ConfigureDUE`.


## Adafruit NeoPixel Displays

These are handled by a subclass of `UserPart` called `ArduinoNeoPixel`.

If the conditional `IOTJ_INCLUDE_ARDUINO_NEOPIXEL` is defined at the top of file `Globals.h`:

* The `ArduinoNeoPixel` code is included.
* At present, no `ArduinoNeoPixel` Parts are included in the board / device setup code in file `ArduinoDevice.cpp`.


## Implementation

Class | Source files
--- | ---
`UserPart` | UserPart.h <br/> UserPart.cpp
`ArduinoDHT` | ArduinoDHT.h <br/> ArduinoDHT.cpp
`ArduinoNeoPixel` | ArduinoNeoPixel.h <br/> ArduinoNeoPixel.cpp

