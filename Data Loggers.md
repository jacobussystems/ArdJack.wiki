# [[datalogger.png | width=100px | alt=DataLogger]] Data Loggers

A 'Data Logger' is a user object that defines a background data logging activity to copy incoming data from a `Device` to a `Connection`.


## Input from a Device

Each Data Logger receives input from the object specified by Configuration property `Input`, which currently must be the name of a Device.


## Output to a Connection

Each Data Logger sends output to the target object specified by  the  `Output` Configuration property, which currently must be the name of a Connection.


## Timing

The Data Logger samples the specified Part(s) of the input Device every `Interval` milliseconds.


## Interacting with Data Loggers

* Use the ACTIVATE command to activate a Data Logger.
* Use the ADD command to create a Data Logger.
* Use the CONFIGURE command to modify a Data Logger's Configuration.
* Use the DEACTIVATE command to deactivate a Data Logger.
* Use the DELETE command to delete a Data Logger.
* Use the DISPLAY command to view a Data Logger (or just type the Data Logger's name as a command).
* Use the DISPLAY DATALOGGERS command to view all current Data Loggers.


## Configuration

Property | Description | Default value | Type | Unit
--- | --- | --- | --- | ---
`DateFormat` | Date format (when `Prefix` contains `[date]`). | `dd MM yyyy` | String | -
`InParts` | Device Parts to log (space-separated names). | - | String | -
`Input` | Input Device. | `ard` | String | -
`Interval` | Sample interval. | `1000` | Integer | ms
`OutFormat` | Output format. | - | String | -
`Output` | Output Connection. | - | String | -
`OutTime` | Output time? | `true` | Boolean | -
`Prefix` | Prefix prepended to each output line. | - | String | -
`TimeFormat` | Time format (when `Prefix` contains `[time]`). | `HH mm ss` | String |  -


## Implementation

Class | Source files
--- | ---
`DataLogger` | DataLogger.h <br/> DataLogger.cpp <br/>
`DataLoggerManager` | DataLoggerManager.h <br/> DataLoggerManager.cpp

