# [[settings.png | width=100px | alt=Settings]] Settings

ArdJack has various user-modifiable settings, listed below.

The 'Code', where present, is a shorthand alternative to the 'Name', and the case is ignored for both.

Name | Code(s) | Description | Default
--- | --- | --- | ---
`CommandPrefix` | `COMMANDPREFIX` or `CP` | Used to initialize each Connection's `Commands` Route. | `$cc:`
`CommandSeparator` | `COMMANDSEPARATOR` or `CS` | Used to separate multiple ArdJack commands on a line. | `;`
`CommentPrefix` | `COMMENTPREFIX` or `COP` | Commands beginning with this are ignored. | `#`
`Date` | `DATE` | Set ArdJack's current date (use format `dd/mm/yyyy`). | -
`LogMemory` | `LOGMEMORY` | If set, every line of log output is prefixed with memory usage information. | -
`LogPrefix` | `LOGPREFIX` | If set, every line of log output is prefixed with this value. | -
`LogTime` | `LOGTIME` | If set, every line of log output is prefixed with the time (after the Log Prefix). | `no`
`LogTo` | `LOGTO` | A Connection name. If set, subsequent log output is sent to this Connection. | -
`Name` | `NAME` | Set the name of the board/device. | `(the board type)`
`OneCommandPrefix` | `ONECOMMANDPREFIX` or `OCP` | A command line starting with this value is taken to be one command line only, even if it contains the `CommandSeparator`. | <code>&#124;</code>
`Time` | `TIME` | Set ArdJack's current time (use format `hh:mm:ss`). | -
`Verbosity` | `VERBOSITY` or `V` | Set the verbosity level of ArdJack's log output, with 0 being no logging, and 10 or more maximum verbosity. | `4`

