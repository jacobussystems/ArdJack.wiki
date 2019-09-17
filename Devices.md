# [[device.png | width=100px | alt=Device]] Devices

A 'Device' is a user object that represents things/devices connected directly or indirectly to the board or device running ArdJack.

Device types include:

* `ArduinoDevice` - controls the Arduino IDE-compatible board/device that ArdJack is running on.

Each Device has `Parts`, for example one Part for each analog or digital input, output, button, switch or LED, and ArdJack includes various ways of reading input Parts and controlling output Parts - see [[Parts|Parts]].

All Devices have the Configuration properties shown below, and some types have additional properties (see the Wiki entry for each Device type). 


## Interacting with Devices

* Use the ACTIVATE command to activate a Device.
* Use the ADD command to create a Device.
* Use the CONFIGURE command to modify a Device's Configuration.
* Use a `Data Logger` to log data from a Device to a Connection.
* Use the DEACTIVATE command to deactivate a Device.
* Use the DELETE command to delete a Device.
* Use the DISPLAY command to view a Device (or just type the Device's name as a command).
* Use the DISPLAY DEVICES command to view all current Devices.


## Configuration

Property | Description | Default value | Type | Unit
--- | --- | --- | --- | ---
`Input` | Input Connection name. | - | String | -
`Output` | Output Connection name. | - | String | -
`MessageFormat` | Message format (0 or 1). | `1` | Integer | -
`MessagePrefix` | Message prefix (prepended to each output line when `MessageFormat` is 0). | `$rem0:` | Integer | -
`MessageTo` | Message `To` path (used when `MessageFormat` is 1). | `\\pcname\rem0` | Integer | -
`Shield` | Shield name (`AMFS` or `Thinker`). | - | String | -


## Implementation

Class | Source files
--- | ---
`Device` | Device.h <br/> Device.cpp
`DeviceManager` | DeviceManager.h <br/> DeviceManager.cpp

