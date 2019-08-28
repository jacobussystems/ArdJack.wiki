# Beacons

A 'Beacon' is a user object that outputs via various means at a regular interval.

Beacons can output to a Connection or Device, or can issue any command.

Typical use cases:

* Heartbeat - the specified text is sent via a Connection at a regular interval.
* Signalling - using commands or macros, a Part on a Device can be controlled, e.g. LED(s) flashed, or a buzzer sounded, at a regular interval.
* Time server - the current time is sent in the specified format to a Connection or Device.
* Pinger - using the Network Ping command, a device or remote address can be pinged at a regular interval.


## Output to a Target Connection or Device

Each Beacon sends output to the target object specified by the Configuration property `Target`.
The target may be one of the following:

* A Connection - The output is sent to the target Connection.
* A Device - The output is sent to the specified Part of the target Device.


## Executing Commands

A Beacon can execute any command(s) - see the Configuration property `Command`.
As usual, these commands may include Macros.


## Timing

The Beacon repeats the same action(s) every `Interval` milliseconds.


## Configuration

| Property | Description | Default value | Type | Unit | Enum values |
| --- | --- | --- | --- | --- | --- |
| `Command` | Command to execute at every output time. | | String | | |
| `Interval` | Cycle interval. | 1000 | Integer | ms | |
| `Part` | Part to output to (when 'Target' is a Device). | | String | | |
| `Target` | Target object (name of a Connection or Device). | | String | | |
| `Text` | Text to output. | | String | | |
| `TimeFormat` | Time format (when 'Text' contains "[time]"). | | String | | |


## Implementation

| Class | Source files |
| --- | --- |
| `Beacon` | Beacon.h <br/> Beacon.cpp |

