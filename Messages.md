# [[message.png | width=100px | alt=Message]] Messages

Text lines received by an ArdJack Connection are termed 'Messages', and ArdJack supports the following two message formats.


## Message Format 0

Message are classed as Format 0 if they don't start with a header, i.e. don't start with '['.

The message text may include a part intended for filtering, e.g. a prefix:

	$cc: body

The default `Commands` Route (see [[Routing|Routing]]) is initially setup with operation `StartsWith` and text equal to the ArdJack `CommandPrefix` setting, '$cc:' (see [[Settings|Settings]]), so it's effectively a filter on message prefix.

*Example Messages in Format 0*

Message | Description
--- | ---
`$cc: device ard !led0` | Execute the ArdJack command `device ard !led0` to toggle the state of Part `led0` on Device `ard` (assuming the default `Commands` Route is setup for the Connection).
`$ard: !led0` | Execute a Device request to toggle the state of Part `led0` on Device `ard` (assuming a suitable Route is setup for the Connection).


## Message Format 1

Messages in Format 1 have a header enclosed in square brackets, followed by zero or more spaces and a body, e.g.

	[header] body

The header has several optional parts, e.g.

	[type=request from=device to=device] body

The `from` and `to` items are paths in a UNC-like format:

	\\computer\resource

where `computer` is the name of the PC, Arduino etc., and `resource` is usually a Device name.

*Example Messages in Format 1*

Message | Description
--- | ---
`[type=command] device ard !led0` | Execute the ArdJack command `device ard !led0` to toggle the state of Part `led0` on Device `ard`.
`[type=command to=\\mkr2] device ard !led0` | If received on computer `mkr2`, execute the ArdJack command `device ard !led0` to toggle the state of Part `led0` on Device `ard`. Otherwise ignored.
`[type=command from=\\pc1 to=\\mkr2] configure ard shield=thinker` | Execute the ArdJack command `configure ard shield=thinker` on computer `mkr2`, which will configure the `ard` Device to use a shield called `thinker`.
`[type=request from=\\pc1 to=\\mkr2\ard] write led0 1` | Request `ard` on `mkr2` to set the current value of Part `led0` to `1` (true).
`[type=request from=\\pc1 to=\\mkr2\ard] read ldr0` | Request `ard` on `mkr2` to send the current value of Part `ldr0`.
`[type=request from=\\pc1\rem0 to=\\mkr2\ard] ?ai.count` | Request `ard` on `mkr2` to send the current number of analog inputs.
`[type=response from=\\mkr2\ard to=\\pc1\rem0] ldr0 456` | Response from `ard` on `mkr2` with the current value of Part `ldr0` (`456`).
`[type=response from=\\mkr2\ard to=\\pc1\rem0] ai.count 8` | Response from `ard` on `mkr2` with the current count of analog inputs (`8`).


## Implementation

Class | Source files
--- | ---
`IoTMessage` | IoTMessage.h <br/> IoTMessage.cpp
`MessageFilter` | IoTMessageFilter.h <br/> IoTMessageFilter.cpp
`MessageFilterItem` | IoTMessageFilterItem.h <br/> IoTMessageFilterItem.cpp

