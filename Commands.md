# Commands

## ACTIVATE
Activate one or more user objects by name.

**Syntax**

 `ACTIVATE object1 object2 ...`

**Examples**

| Command | Description |
| --- | --- |
| `activate udp0` | Activates user object *udp0*. |
| `activate udp0 udp1` | Activates user objects *udp0* and *udp1*. |


## ADD
Add a new user object.

**Syntax**

`ADD type name subtype`

**Examples**

| Command | Description |
| --- | --- |
| `add beacon beacon0` | Adds a new Beacon called *beacon0*. |


## CONFIGURE
Configure the specified user object.

**Syntax**

`CONFIGURE object name1=value "name2=value including spaces"`

**Examples**

| Command | Description |
| --- | --- |
| `configure beacon0 target=udp0 “text=Hi from xx” interval=1000` | Configures Beacon *beacon0* to send the specified text via Connection *udp0* every second. |


## CONNECTION


## DEACTIVATE

Deactivate one or more user objects by name.

**Syntax**

`DEACTIVATE object1 object2 ...`

**Examples**

| Command | Description |
| --- | --- |
| `deactivate udp0 udp1` | Deactivates user objects *udp0* and *udp1*. |


## DEFINE

Define a macro.

**Syntax**

`DEFINE name contents`

**Examples**

| Command | Description |
| --- | --- |
| `define m1 net wifi0 scan` | Defines a macro called *m1* which scans for WiFi networks. |
| `|define m2 udp0 ; wifi0` | Defines a macro called *m2* which displays user objects *udp0* and *wifi0*. |

The second example uses `|`, the default One Command Prefix (see `Settings` in this Wiki), to ensure that it is treated as one DEFINE command (and not the command `define m2 udp0` followed by the command `wifi0`).


## DELAY

Delay execution for the specified number of milliseconds.

**Syntax**

`DELAY interval`

**Examples**

| Command | Description |
| --- | --- |
| `delay 2000` | Delays execution by 2 seconds. |


## DELETE

Delete one or more user objects by name.

The memory used by each object is released, but heap fragmentation may build up leading to eventual memory shortage.

**Syntax**

`DEACTIVATE object1 object2 ...`

**Examples**

| Command | Description |
| --- | --- |
| `deactivate udp0 udp1` | Deactivates user objects *udp0* and *udp1*. |


## DEVICE

Execute a Device command for the specified Device (a user object).

**Syntax**

`DEVICE name command arguments`

**Examples**

| Command | Description |
| --- | --- |
| `device ard !led0` | Toggle the state of part *led0* on Device *ard* (the Arduino board that the code is running on). |
| `device ard write led0` | Toggle the state of part *led0* on Device *ard* (the Arduino board that the code is running on). |
| `device ard write do0 1` | Write '1' to part *do0* (digital output 0) on Device *ard* (the Arduino board that the code is running on). |


## DISPLAY

Display information.

**Syntax**

`DISPLAY type`

**Examples**

| Command | Description |
| --- | --- |
| `display memory` | Displays memory info. |
| `display net` | Displays the current network. |
| `display objects` | Displays the current user objects. |
| `display udp0` | Displays user object *udp0*. |
| `udp0` | Shortcut to display user object *udp0*. |


## HELP

Display the available commands.

**Syntax**

`HELP`

**Examples**

| Command | Description |
| --- | --- |
| `help` | Displays the available commands. |


## NET

Execute a network command using the specified network interface (a user object).

**Syntax**

`NET command arguments`

where *command* is one of DNS, PING, SCAN, STATUS or TIME.

**Examples**

| Command | Description |
| --- | --- |
| `net wifi0 dns github.com` | Executes the network DNS command using user object *wifi0*, displaying the IP address of *github.com*. |
|  `net wifi0 ping github.com` | Executes the network PING command using user object *wifi0*, displaying the result of an attempted ping of *github.com*. |
|  `net wifi0 scan github.com` | Executes the network SCAN command using user object *wifi0*, displaying the result of a scan of available WiFi networks. |
|  `net wifi0 status` | Executes the network STATUS command using user object *wifi0*, displaying the status of *wifi0*. |
|  `net wifi0 time` | Executes the network TIME command using user object *wifi0*, displaying the network time retrieved from *wifi0*. |


## REPEAT

Repeat a command a specified number of times.

**Syntax**

`REPEAT number command`

**Examples**

| Command | Description |
| --- | --- |
| `repeat 10 send udp0 Hi!` | Repeats the command `send udp0 Hi!` 10 times. |


## RESET



## SEND

Send the specified text via the specified Connection (a user object).

**Syntax**

`SEND connection text`

**Examples**

| Command | Description |
| --- | --- |
| `send udp0 Hi!` | Sends text 'Hi!' via Connection *udp0*. |


## SET

Sets an application setting.

**Syntax**

`SET name value`

**Examples**

| Command | Description |
| --- | --- |
| `set commandprefix $c:` | Sets the Command Prefix to "$c:". |
| `set v 3` | Sets the Verbosity to 3. |


## VERBOSITY

Set the verbosity level of the application's log output, with 0 being no logging, and 10 or more maximum verbosity.

**Syntax**

`VERBOSITY level`

**Examples**

| Command | Description |
| --- | --- |
| `verbosity 4` | Sets the Verbosity to 4. |



# Command Syntax

Command arguments are separated by one or more spaces.

Commands may be combined on a line using the 'command separator', which defaults to a semi-colon (`;`).
E.g.

`activate udp0 ; send udp0 Hi!`

In some situations the One Command Prefix (which defaults to `|` - see `Settings` in this Wiki) is needed to ensure that a command line is interpreted as intended, for example consider the command line:

`|define m2 udp0 ; wifi0`

This needs the initial `|` if it's intended to define a macro called *m2* which displays user objects *udp0* and *wifi0*.

Without the `|`, this line would be interpreted as the command `define m2 udp0` followed by the command `wifi0`.

