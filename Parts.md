# [[part.png | width=100px | alt=Part]] Parts

Each Device has 'Parts', for example one Part for each analog or digital input or output, button, switch or LED.

The Part types include:

* Analog inputs.
* Analog inputs.
* Buttons.
* Digital inputs.
* Digital outputs.
* Humidity sensors.
* Push buttons.
* Switches.
* LEDs.
* Potentiometers.
* Temperature sensors.

Parts requiring specialised code are implemented as `User Parts`.  These are handled identically to Parts in ArdJack commands, but are implemented by additional classes in the code - see [[User Parts|User-Parts]].


## Configuration

Property | Description | Default value | Type
--- | --- | --- | ---
`Pin` | Pin number. | 0 | Integer


## Implementation

Class | Source files
--- | ---
`Part` | Part.h <br/> Part.cpp
`PartManager` | PartManager.h <br/> PartManager.cpp

