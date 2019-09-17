# Filters

A 'Filter' is a user object for signal filtering, used to debounce digital inputs, or slow the data rate of analog inputs ('throttling').

Filters are used when a Device is sending change notifications via its output Connection - see the SUBSCRIBE and UNSUBSCRIBE Device operations ([Device Operations](http:\\Device Operations.md)) (`[Device Operations](Device Operations.md "Device Operations")` Wiki entry).


## Interacting with Filters

* Use the ADD command to create a Filter.
* Use the CONFIGURE command to configure a Filter.
* Use the CONFIGURE command to configure one or more Parts of a Device to use a Filter.
* Use the DELETE command to delete a Filter.
* Use the DISPLAY command to view a Filter (or just type the Filter's name as a command).
* Use the DISPLAY FILTERS command to view all current Filters.


## Configuration

Property | Description | Default value | Type | Unit
--- | --- | --- | --- | ---
`MaxInterval` | Maximum interval (from last notification time, analog inputs only). | 1000 | Integer | ms
`MinDiff` | Minimum difference (from last notified state, analog inputs only). | 2.5 | Real | -
`MinInterval` | Minimum interval (debounce time, digital inputs only). | 100 | Integer | ms

The `MaxInterval` allows an automatic 'flush' to ensure that notifications are sent periodically, even if a signal is changing slowly and the `MinDiff` threshold has not been reached.


## Examples

Commands | Description
--- | ---
`add Filter Filter1` <br/> `configure filter1 mindiff=40` <br/> `display filter1` <br/> `configure dev0.ai filter=filter1` | Create a Filter called `filter1`, configure it, display it, and use it with all analog inputs for Device `dev0`. <br> Changes to `dev0`'s analog inputs will only be notified via its `Output` Connection when the value difference is `MinDiff` or more (relative to the last notified value), or when the `maxInterval` is reached (from the time of the last notification).
`configure dev0.ai filter=` | Remove filters from all analog inputs for Device `dev0`.


## Implementation

Class | Source files
--- | ---
`Filter` | Filter.h <br/> Filter.cpp
`FilterManager` | FilterManager.h <br/> FilterManager.cpp

