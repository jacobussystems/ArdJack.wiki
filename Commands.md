# Commands

## ACTIVATE

Activate one or more user objects by name.

**Syntax**

 `ACTIVATE object1 object2 ...`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`object1` | Name of first object to activate. | - | String | - | -
`object2` | Name of second object to activate. | - | String | - | -

**Examples**

Command | Description
--- | ---
`activate udp0` | Activate user object *udp0*.
`activate udp0 udp1 bridge0` | Activate user objects *udp0*, *udp1*  and *bridge0*.


## ADD

Add a new user object.

**Syntax**

`ADD type name subtype`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`type` | Object type. | - | Enumeration | - | `Beacon` `Bridge` `Connection` `DataLogger` `Device`
`name` | Name of object to create. | - | String | - | -
`subtype` | Object subtype (for a Connection, Device). | - | Enumeration | -

**Examples**

Command | Description
--- | ---
`add beacon beacon0` | Add a new Beacon called *beacon0*.


## CONFIGURE

Configure one or more properties of the specified user object.

If the object is active, the command first deactivates it. After modifying the configuration, it is reactivated.

**Syntax**

`CONFIGURE object name1=value "name2=value including spaces"`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`object1` | Name of first object to activate. | - | String | - | -
`object2` | Name of second object to activate. | - | String | - | -

**Examples**

Command | Description
--- | ---
`configure beacon0 target=udp0 “text=Hi from xx” interval=1000` | Configure Beacon *beacon0* to send the specified text via Connection *udp0* every second.


## DEACTIVATE

Deactivate one or more user objects by name.

**Syntax**

`DEACTIVATE object1 object2 ...`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`object1` | Name of first object to deactivate. | - | String | - | -
`object2` | Name of second object to deactivate. | - | String | - | -

**Examples**

Command | Description
--- | ---
`deactivate udp0` | Deactivate user object *udp0*.
`deactivate udp0 udp1 bridge0` | Deactivate user objects *udp0*, *udp1*  and *bridge0*.


## DEFINE

Define a macro.

**Syntax**

`DEFINE name contents`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`name` | Name of the macro to add. | - | String | - | -
`contents` | The macro contents. | - | String | - | -

**Examples**

Command | Description
--- | ---
`define m1 net wifi0 scan` | Define a macro called *m1* which scans for WiFi networks.
`|define m2 udp0 ; wifi0` | Define a macro called *m2* which displays user objects *udp0* and *wifi0*.

The second example uses `|`, the default One Command Prefix (see `Settings` in this Wiki), to ensure that it is treated as one DEFINE command (and not the command `define m2 udp0` followed by the command `wifi0`).


## DELAY

Delay execution for the specified number of milliseconds.

**Syntax**

`DELAY interval`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`interval` | The time interval. | 1000 | Integer | ms | -

**Examples**

Command | Description
--- | ---
`delay 2000` | Delay execution by 2 seconds.


## DELETE

Delete one or more user objects by name.

The memory used by each object is released, but heap fragmentation may build up leading to eventual memory shortage.

**Syntax**

`DELETE object1 object2 ...`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`object1` | Name of first object to delete. | - | String | - | -
`object2` | Name of second object to delete. | - | String | - | -

**Examples**

Command | Description
--- | ---
`delete udp0` | Delete user object *udp0*.
`delete udp0 udp1 bridge0` | Delete user objects *udp0*, *udp1*  and *bridge0*.


## DEVICE

Execute a Device operation on the specified Device (a user object).

**Syntax**

`DEVICE name operation arguments`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`name` | Name of a Device. | - | String | - | -
`operation` | The Device operation. | - | Enumeration | - | `Beep` `Configure` `ConfigurePart` `Flash` `GetCount` `GetInventory` `GetName` `Open` `Read` `Subscribe` `Unsubscribe` `Write`
`arguments` | Arguments for the operation. | - | String | - | -

**Examples**

Command | Description
--- | ---
`device ard !led0` | Toggle the state of part *led0* on Device *ard* (the Arduino-compatible board that the code is running on).
`device ard write led0` | Toggle the state of part *led0* on Device *ard* (the Arduino-compatible board that the code is running on).
`device ard write do0 1` | Write '1' to part *do0* (digital output 0) on Device *ard* (the Arduino-compatible board that the code is running on).


## DISPLAY

Display information.

**Syntax**

`DISPLAY type`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`type` | The type of information to display. | - | Enumeration | - | `Beacons` `Bridges` `Connections` `DataLoggers` `Devices` `Macros` `Memory` `Net` `Objects` `Sizes` `Status`

**Examples**

Command | Description
--- | ---
`display memory` | Displays memory info.
`display net` | Displays the current network.
`display objects` | Displays the current user objects.
`display udp0` | Displays user object *udp0*.
`udp0` | Shortcut to display user object *udp0*.


## HELP

Display the available commands.

**Syntax**

`HELP`

**Examples**

Command | Description
--- | ---
`help` | Displays the available commands.


## NET

Execute a network command using the specified network interface (a user object).

**Syntax**

`NET command arguments`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`command` | The network command to execute. | - | Enumeration | - | `DNS` `PING` `SCAN` `STATUS` `TIME`
`arguments` | Arguments for the commmand. | - | String | - | -

**Examples**

Command | Description
--- | ---
`net wifi0 dns github.com` | Executes the network DNS command using user object *wifi0*, displaying the IP address of *github.com*.
`net wifi0 ping github.com` | Executes the network PING command using user object *wifi0*, displaying the result of an attempted ping of *github.com*.
`net wifi0 scan github.com` | Executes the network SCAN command using user object *wifi0*, displaying the result of a scan of available WiFi networks.
`net wifi0 status` | Executes the network STATUS command using user object *wifi0*, displaying the status of *wifi0*.
`net wifi0 time` | Executes the network TIME command using user object *wifi0*, displaying the network time retrieved from *wifi0*.


## REPEAT

Repeat a command a specified number of times.

**Syntax**

`REPEAT number command`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`number` | The number of repeats. | - | Integer | ? | -
`commmand` | The command to repeat. | - | String | - | -

**Examples**

Command | Description
--- | ---
`repeat 10 send udp0 Hi!` | Repeats the command `send udp0 Hi!` 10 times.


## RESET

Reset (restart) the board / device.

**Syntax**

`RESET`


## SEND

Send the specified text via the specified Connection (a user object).

**Syntax**

`SEND connection text`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`connection` | The Connection name. | - | String | -
`text` | The text to send. | - | String | - | -

**Examples**

Command | Description
--- | ---
`send udp0 Hi!` | Sends text 'Hi!' via Connection *udp0*.


## SET

Sets an application setting.

**Syntax**

`SET name value`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`name` | The name of the setting. | - | String | -
`value` | The new value. | - | String | - | -

**Examples**

Command | Description
--- | ---
`set commandprefix $c:` | Sets the Command Prefix to "$c:".
`set v 3` | Sets the Verbosity to 3.


## VERBOSITY

Set the verbosity level of the application's log output, with 0 being no logging, and 10 or more maximum verbosity.

**Syntax**

`VERBOSITY level`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`level` | The new verbosity level. | - | Integer | -

**Examples**

Command | Description
--- | ---
`verbosity 4` | Sets the Verbosity to 4.


# Command Syntax

Command arguments are separated by one or more spaces.

Multiple commands may be combined on a line using the 'Command Separator' (which defaults to `;` - see `Settings` in this Wiki), e.g.

`activate udp0 ; send udp0 Hi!`

In some situations the 'One Command Prefix' (which defaults to `|` - see `Settings` in this Wiki) is needed to ensure that a command line is interpreted as intended, for example consider the command line:

`|define m2 udp0 ; wifi0`

This needs the initial `|` if it's intended to define a macro called *m2* which displays user objects *udp0* and *wifi0*.

Without the `|`, this line would be interpreted as the command `define m2 udp0` followed by the command `wifi0`.


## Implementation

Class | Source files
--- | ---
`CommandSet` | CommandSet.h <br/> CommandSet.cpp
`CmdInterpreter` | CmdInterpreter.h <br/> CmdInterpreter.cpp

