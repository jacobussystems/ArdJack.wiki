# [[object.png | width=100px | alt=User Object]] User Objects

User Objects are named objects created by User commands when ArdJack is running.


## Object Types

* `Beacons` output via various means at a regular interval. Beacons can output to a Connection or Device, or can issue any command.
* `Bridges` connect two Connections, so that data read from one is copied to the other and vice versa. 
* `Connections` allow input and/or output from external things/devices.
* `Data Loggers` define a background data logging activity to copy incoming data from a Device to a Connection.
* `Devices` represent a thing/device connected directly or indirectly to the board/device running ArdJack.
* `Network Interfaces` represent an Ethernet or WiFi interface connecting to an external network.
* `Shields` represent Arduino shields (or Raspberry Pi hats etc. in other implementations).

See the Wiki entries for more about each object type.


## Object Manipulation Commands

* ACTIVATE - Activate one or more objects.
* ADD - Add an object.
* CONFIGURE - Configure an object.
* CONNECTION - Execute additional Connection-specific commands.
* DEACTIVATE - Deactivate one or more objects.
* DELETE - Activate one or more objects.
* DEVICE - Execute additional Device-specific commands.
* DISPLAY - Display one or more objects.
* NET - Execute additional Network-specific commands.
* SEND - send text via a Connection.
* 
See [[Commands|Commands]] for more about each command.

