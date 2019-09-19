# Device Codecs

** WARNINGS 19 Sep 2019 **
<i>
* There are some inconsistencies in the encode/decode logic in `DeviceCodec1`, please use with caution.
* The Device Codec design should be revisited, for example to convert Codecs to user objects, which would allow configuration and selection by name.
</i>
 
For efficiency (reduced message lengths), ArdJack decodes/encodes messages in the following situations:

* It decodes received Device Requests to extract the [[Device-Operations|Device Operation]].
* It encodes a Device Operation when sending a Device Response.

The current default Device Codec (`DeviceCodec1`) is very simple, and just shortens some operations to a single character as follows:

Operation | Code
--- | ---
Configure | :
ConfigurePart | ^
GetInventory | ~
Read | ?
Subscribe | >
Unsubscribe | <
Write | !

Note that the full operation name can always be used, the codes above are just a shorthand.

The syntax when a code is used is different, e.g.

	`operation` `part` `value`
	`code``part` `value` (no space after the code)


## Examples

Message | Encoded Form | Description
--- | --- | ---
`configure property=value` | `: property=value`
`read ai2` | `?ai2` | Read analog input `ai2`.
`write ao0 123` | `!ao0 123` | Write `123` to analog output `ao0`.


## Implementation

Class | Source files
--- | ---
`DeviceCodec1` | DeviceCodec1.h <br/> DeviceCodec1.cpp

