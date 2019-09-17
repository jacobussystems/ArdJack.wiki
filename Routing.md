# [[route.png | width=100px | alt=Route]] Routing

The purpose of routing is to route messages arriving at a Connection to the required target, for example they may be executed as an ArdJack command or passed to a Device as a Device request.

All text lines received by an ArdJack Connection are termed 'Messages', and ArdJack currently supports two message formats - see [[Messages|Messages]].

When a Connection is created in ArdJack it is given the following default `Commands` Route:

* For Format 0 messages, if the message passes the `Text` filter it is passed to the Command Interpreter via the global Command Buffer. The Route's `Text` filter defaults to operation `StartsWith` and text set to ArdJack's `DevicePrefix` setting, '$cc:' (see [[Settings|Settings]]) but these settings may be changed later in code or via ArdJack commands.

* For Format 1 messages, if the message header has a `Type` part and it's set to 'command' (so the minimum header is `[type=command]`, the message is passed to the Command Interpreter via the global Command Buffer.
 
Each Route comprises a FILTER and a TARGET.


## Filters

* Each input message is analysed and filtered to test if it can be handled by the Route.
* If a message starts with '[', it's assumed to be in Message Format 1, otherwise Message Format 0 - see [[Messages|Messages]].
* Format 0 messages are handled by the `Text` filter.
* Format 1 messages are handled by the `From`, `To`, `Type` and `Body` filters.
 
Each filter has the following properties:

Name | Description
---| ---
`IgnoreCase` | Ignore the case when comparing text?
`Operation` | The comparison operation used by the filter, one of `Contains`, `Equals`, `False`, `NotContains`, `NotEquals`, `NotStartsWith`, `StartsWith`, `True`.
`Text` | The filter text.


## Filtering Logic for Message Format 0

* The message text is evaluated against each Route's `Text` filter.
* If the message is passed by a Route's `Text` filter, the Route's `StopOnRouted` property is checked - if true, other Routes are not tried.


## Filtering Logic for Message Format 1

* If the message header contains a `To` part which differs from the current computer name, the message is not passed (i.e. messages addressed to other computers are ignored).
* If the message header contains a `From` part which equals the current computer name, the message is not passed (i.e. messages from the same computer are ignored).
* Routes have separate filters for the `From`, `To`, `Type` and `Body` (body text) parts.
* A Route only passes a message if <u>all</u> 'active' filters are passed (a filter is active if its `Operation` value is not `False` and its `Text` value is non-blank).
* If a message is passed by a Route's filter, the Route's `StopOnRouted` property is checked - if true, other Routes are not tried.


## Targets

A Target comprises a target Type and an optional target object.

Type | Target | Description
--- | --- | ---
Command | - | Message is passed to the Command Interpreter via the global Command Buffer.
Request | a Device | Message is passed to the Device via a buffer.


## Always Use (a Route)

A Route can be set to `AlwaysUse`, meaning that its filters are ignored and every message is passed to the Route's Target.

There are two exceptions:

* If a Format 1 message header contains a `To` part which differs from the current computer name, the message is not passed.

* If a Format 1 message header contains a `From` part which equals the current computer name, the message is not passed.

The property can be set using the CONFIGURE command, e.g.

`configure udp0 routes.commands.alwaysuse`
`configure udp0 routes.commands.alwaysuse=0`


## Default Route

If no Route handles a message, the Connection's `DefaultRoute` property is checked.  If it's set to a valid Route name, that Route is used to handle the message.

The property can be set using the CONFIGURE command, e.g.

`configure udp0 defaultroute=commands`
`configure udp0 defaultroute=device_ard`


## Routing Configuration

You can change routing configuration at runtime using ArdJack commands, e.g.:

Command | Description
--- | ---
`configure udp0 routes.commands.filter.text.operation=true` | Change `udp0`'s  `Text` filter operation to `True`, which will allow all messages to pass the filter.
`configure udp0 routes.commands.filter.text.text=$XX:` | Change `udp0`'s  `Text` filter text to '$XX:'.
`configure udp0 routes.commands.alwaysuse` | Set the `AlwaysUse` setting of the `Commands` Route of Connection `udp0` to true. 
`configure udp0 routes.commands.alwaysuse=0` | Set the `AlwaysUse` setting of the `Commands` Route of Connection `udp0` to false.
`configure udp0 defaultroute=commands` | Set the `DefaultRoute` property of `udp0` to 'commands'.  Messages not passing any Route's filters will be passed to the `Commands` Route (which is automatically added when the Connection is created).
`configure udp0 defaultroute=device_ard` | Set the `DefaultRoute` property of `udp0` to 'device_ard'.  Messages not passing any Route's filters will be passed to the `Device_ard` Route (which is automatically added when Device `ard` is activated with its `Input` property set to 'udp0').


## Implementation

Class | Source files
--- | ---
`Route` | Route.h <br/> Route.cpp


