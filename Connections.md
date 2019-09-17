# [[connection.png | width=100px | alt=Connection]] Connections

A 'Connection' is a user object that allows input and/or output from external things / devices.

Connections are line-based, and are typically used to pass commands or data lines.

Typically, text received via a Connection is treated as a command if it begins with the Command Prefix, or as a Device command if it begins with a Prefix including the Device name - these are configured via the 'Routes' of each Connection (see the [[Routing|Routing]]).

The Command Prefix defaults to '$cc:' but can be changed - see the SET and DISPLAY commands.

If a prefix is blank, all input arriving via Connections is processed. For example, if the Command Prefix is cleared, all text lines arriving via active Connections are executed as if they are ArdJack Commands.

The Connection types available are:

* HTTP - Send text to a web server at the specified URL / receive text via a GET request to an internal HTTP server.
* Serial - Send to / receive from a serial port.
* TCP - Send to / receive from a TCP/IP socket.
* UDP - Send to / receive from a UDP socket.

All Connections have the Configuration properties shown below, and some types have additional properties (see the separate Wiki entry for each type).


## Interacting with Connections

* Use the ACTIVATE command to activate a Connection.
* Use the ADD command to create a Connection.
* Use a `Beacon` to send regular output via a Connection.
* Use a `Bridge` to transfer data between two Connections.
* Use the CONFIGURE command to modify a Connection's Configuration.
* Use a `Data Logger` to log data from a Device to a Connection.
* Use the DEACTIVATE command to deactivate a Connection.
* Use the DELETE command to delete a Connection.
* Use the DISPLAY command to view a Connection (or just type the Connection's name as a command).
* Use the SEND command to send text to a Connection.
* Use the DISPLAY CONNECTIONS command to view all current Connections.


## Announce Configurations

ArdJack can 'announce' each incoming Connection input or outgoing Connection output, e.g. by flashing an LED.

Input and Output announcements are configured separately via the `InAnnounce` and `OutAnnounce` properties.


## Configuration

| Property | Description | Default value | Type | Unit
| --- | --- | --- | --- | ---
| `CanInput` | Can input? | `true` | Boolean | -
| `CanOutput` | Can output? | `false` | Boolean | -
| `CommandPrefix` | Command prefix, used to setup the default `Commands` Route. | 1000 | Integer | ms
| `CommentPrefix` | Comment prefix - input lines starting with this are ignored. | 1000 | Integer | ms
| `DefaultRoute` | Default route - input lines are handled by this if no other Routes handle them. | | String | - | -
| `InAnnounce` | Announce each input? | `false` | Boolean | -
| `OutAnnounce` | Announce each output? | `false` | Boolean | -
| `WarnUnhandled` | Warn on each unhandled input? | `true` | String | -


## Implementation

| Class | Source files |
| --- | --- |
| `Connection` | Connection.h <br/> Connection.cpp <br/> ConnectionManager.h <br/> ConnectionManager.cpp |
| `HttpConnection` | HttpConnection.h <br/> HttpConnection.cpp |
| `SerialConnection` | SerialConnection.h <br/> SerialConnection.cpp |
| `TcpConnection` | TcpConnection.h <br/> TcpConnection.cpp |
| `UdpConnection` | UdpConnection.h <br/> UdpConnection.cpp |

