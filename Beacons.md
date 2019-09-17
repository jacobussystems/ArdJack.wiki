<font size="9pt">
[[Beacons|Beacons]] -
[[Bridges|Bridges]] -
[[Commands|Commands]] -
[[Connections|Connections]] -
[[Data-Loggers|Data Loggers]] -
[[Devices|Devices]] -
[[Device-Operations|Device Operations]] -
[[Filters|Filters]] -
[[Getting-Started|Getting Started]] -
[[Introduction|Introduction]] -
[[Messages|Messages]] -
[[Parts|Parts]] -
[[Routing|Routing]] -
[[Settings|Settings]] -
[[Shields|Shields]] -
[[User-Objects|User Objects]] -
[[User-Parts|User Parts]]
</font>

---

# [[beacon.png | width=100px | alt=Beacon]] Beacons

A 'Beacon' is a user object that outputs via various means at a regular interval.

Beacons can output to a `Connection` or `Device`, or can issue any ArdJack command.


## Typical Use Cases

* Heartbeat - the specified text is sent via a `Connection` at a regular interval.
* Signalling - using commands or macros, a Part on a `Device` can be controlled, e.g. LED(s) flashed, or a buzzer sounded, at a regular interval.
* Time server - the current time is sent in the specified format to a `Connection` or `Device`.
* Pinger - using the NET PING command, a device or remote address can be pinged at a regular interval.


## Output to a Target Connection or Device

Each Beacon sends output to the target object specified by Configuration property `Target`.

The target may be one of the following:

* A Connection - The output is sent to the target `Connection`.
* A Device - The output is sent to the specified Part of the target `Device`.


## Executing Commands

A Beacon can execute any ArdJack command(s) - see the `Command` Configuration property.

As usual, the commands may include Macros.


## Timing

The Beacon repeats the same action(s) every `Interval` milliseconds.


## Interacting with Beacons

* Use the ACTIVATE command to activate a Beacon.
* Use the ADD command to create a Beacon.
* Use the CONFIGURE command to modify a Beacon's Configuration.
* Use the DEACTIVATE command to deactivate a Beacon.
* Use the DELETE command to delete a Beacon.
* Use the DISPLAY command to view a Beacon (or just type the Beacon's name as a command).
* Use the DISPLAY BEACONS command to view all current Beacons.


## Configuration

Property | Description | Default value | Type | Unit
--- | --- | --- | --- | ---
`Command` | ArdJack command to execute at every output time. | - | String | -
`DateFormat` | Date format (when `Text` contains `[date]`). | `dd MM yyyy` | String | -
`Interval` | Cycle interval. | 1000 | Integer | `ms`
`Part` | Part to output to (when `Target` is a Device). | - | String | -
`Target` | Target object (name of a Connection or Device). | - | String | -
`Text` | Text to output. | - | String | -
`TimeFormat` | Time format (when `Text` contains `[time]`). | `HH mm ss` | String |  -


## Implementation

| Class | Source files |
| --- | --- |
| `Beacon` | Beacon.h <br/> Beacon.cpp  <br/> BeaconManager.h <br/> BeaconManager.cpp |

