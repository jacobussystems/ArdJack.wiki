# [[bridge.png | width=100px | alt=Bridge]] Bridges

[[File:bridge.png|Bridge]]

A 'Bridge' is a user object that connects two `Connections`, so that data read from one is copied to the other and vice versa. 

A direction is specified, so that the transfer is bidirectional, or unidirectional from `Object1` to `Object2`, or unidirectional from `Object2` to `Object1`.

Data is transferred when the Bridge receives a new input line from a Connection.


## Typical Use Cases

* A Bridge can be used to link two different Connection technologies, for example all input from a UDP Connection could be copied to a Serial Connection, and vice versa.
* A Bridge can be used to link two different Serial Connections.


## Interacting with Bridges

* Use the ACTIVATE command to activate a Bridge.
* Use the ADD command to create a Bridge.
* Use the CONFIGURE command to modify a Bridge's Configuration.
* Use the DEACTIVATE command to deactivate a Bridge.
* Use the DELETE command to delete a Bridge.
* Use the DISPLAY command to view a Bridge (or just type the Bridge's name as a command).
* Use the DISPLAY BRIDGES command to view all current Bridges.


## Configuration

Property | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`Direction` | Command to execute at every output time. | `Bidir` | Enumeration | - | `Bidir` `Unidir12` `Unidir21`
`Object1` | Object 1 (a Connection name). | - | String | - | -
`Object2` | Object 2 (a Connection name). | - | String | - | -


## Implementation

Class | Source files
--- | ---
`Bridge` | Bridge.h <br/> Bridge.cpp
`BridgeManager` | BridgeManager.h <br/> BridgeManager.cpp

