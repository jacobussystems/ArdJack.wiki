# [[device.png | width=100px | alt=Device]] Device Operations

These are operations executed by a Device, initiated when either:

* The User enters a DEVICE command (see [[Commands|Commands]]).
* A Connection receives a message and one of its Routes passes it to a Device as a Device Request (see [[Routing|Routing]]).

The input messages, and any messages sent as Device Responses, are encoded by the default Device Codec - see [[Device-Codecs|Device Codecs]].

The `Examples` show the first case, a DEVICE command, using Device `ard`.


## ACTIVATE

Activate the Device.

**Syntax**

`ACTIVATE`

**Examples**

Operation | Description
--- | ---
`device ard activate` | Activate Device `ard`.


## ADD

Add a Part to the Device.

**Syntax**

`ADD name type subtype pin`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`name` | Name of the new Part. | - | String | - | -
`type` | The new Part's type. | - | Enumeration | - | AI AO Button DI DO LED Switch User <i>(Note 1)</i>
`subtype` | The Part's subtype (User Parts only). | None | Enumeration | - | DHT NeoPixel 

Note 1: Only the most common Part types are shown.

**Examples**

Operation | Description
--- | ---
`device ard add ai0 ai` | Add a Part called 'ai0' of type `AI` (Analog Input).
`device ard add ai0 ai - 10` | Add a Part called 'ai0' of type `AI` (Analog Input) on pin 10.
`device ard add switch0 switch - 44` | Add a Part called 'switch0' of type `Switch` on pin 10.


## CLEAR

Clear the Device's inventory (all Parts are removed).

**Syntax**

`CLEAR`

**Examples**

Operation | Description
--- | ---
`device ard clear` | Clear the inventory of Device `ard`, i.e. remove all its Parts.


## CONFIGURE

Configure the Device, applying one or more settings.

**Syntax**

`CONFIGURE name=value "name=value with spaces" ...`

**Examples**

Operation | Description
--- | ---
`device ard configure shield=thinker` | Configure Device `ard`, setting property `shield` to new value `thinker`.


## CONFIGUREPART

Configure one or more Parts of the Device, applying one or more settings.

**Syntax**

`CONFIGUREPART part name=value "name=value with spaces" ...`

`part` can be a Part name or a Part type - in the latter case all Parts of that type will be configured.

**Examples**

Operation | Description
--- | ---
`device ard configurepart ai0 pin=10` | Configure Part `ai0` of Device `ard`, setting its `Pin` property to `10`.
`device ard configurepart ai filter=filter0` | Configure all analog input Parts of Device `ard`, setting each one's `Filter` property to `filter0`.


## DEACTIVATE

Deactivate the Device.

**Syntax**

`DEACTIVATE`

**Examples**

Operation | Description
--- | ---
`device ard deactivate` | Deactivate Device `ard`.


## FLASH

Flash one of the Device's Parts, e.g. an LED, for a specified duration.

**Syntax**

`FLASH part dur`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`part` | Name of the Part to be flashed. | `led0` | String | - | -
`dur` | The required flash duration. | `20` | Integer | `ms` | -

**Examples**

Operation | Description
--- | ---
`device ard flash` | Flash `led0` of Device `ard` for 20 ms.
`device ard flash led1 100` | Flash `led1` of Device `ard` for 100 ms.


## GETCOUNT

Get the count of the specified Part type on the Device.

**Syntax**

`GETCOUNT type`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`type` | Name of the Part type. | - | String | - | -

**Examples**

Operation | Description
--- | ---
`device ard getcount button` | Get the count of Part type `button` on Device `ard`.


## GETINFO

Get some info about the Device.
 
**Syntax**

`GETINFO`

**Examples**

Operation | Description
--- | ---
`device ard getinfo` | Get some info about Device `ard`.


## GETINVENTORY

Get the Device's inventory by reporting the Part count of each Part type on the Device.  By default, reports only non-zero counts.
 
**Syntax**

`GETINVENTORY full`

Argument | Description | Default value | Type | Unit
--- | --- | --- | --- | ---
`full` | If non-blank, the counts for <u>all</u> Part types are reported, otherwise only non-zero counts are reported. | - | String | -

**Examples**

Operation | Description
--- | ---
`device ard getinventory` | Get the inventory of Device `ard`, reporting only non-zero counts.
`device ard getinventory x` | Get the inventory of Device `ard`, reporting a count for every Part type.


## READ

Read the specified Part of the Device.

**Syntax**

`READ part`

Argument | Description | Default value | Type | Unit | Enum values
--- | --- | --- | --- | --- | ---
`part` | Name of the Part to read. | - | String | - | -

**Examples**

Operation | Description
--- | ---
`device ard read ai0` | Read Part `ai0` of Device `ard`.
`device ard ?ai0` | Read Part `ai0` of Device `ard`.
`device ard read switch2` | Read Part `switch2` of Device `ard`.

In each case, the value is sent in a message via the `Output` Connection.

The message format and contents depend on the current values of the Device's `MessageFormat`, `MessagePrefix` and `MessageTo` Configuration properties.


## SUBSCRIBE

Subscribe to change notifications from either a Part or a Part type of the Device.

**Syntax**

`SUBSCRIBE part` 
OR
`SUBSCRIBE partType`

Argument | Description | Default value | Type
--- | --- | --- | ---
`part` | Name of the Part or Part type to subscribe to. | - | String

**Examples**

Operation | Description
--- | ---
`device ard subscribe button0` | Subscribe to change notifications from Part `button0` of Device `ard`.
`device ard subscribe button` | Subscribe to change notifications from Part type `button` of Device `ard`.


## UNSUBSCRIBE

Unsubscribe from change notifications from either a Part or a Part type of the Device.

**Syntax**

`UNSUBSCRIBE part` 
OR
`UNSUBSCRIBE partType`

Argument | Description | Default value | Type
--- | --- | --- | ---
`part` | Name of the Part or Part type to unsubscribe from. | - | String

**Examples**

Operation | Description
--- | ---
`device ard unsubscribe button0` | Unsubscribe from change notifications from Part `button0` of Device `ard`.
`device ard unsubscribe button` | Unsubscribe from change notifications from Part type `button` of Device `ard`.


## UPDATE

**Syntax**

`UPDATE`

**Examples**

Operation | Description
--- | ---
`device ard update` | Update Device `ard`, i.e. ?.


## WRITE

**Syntax**

`WRITE part value`
OR
`WRITE part` (to toggle a digital Part's state)

`part` can be a Part name or a Part type - in the latter case all Parts of that type will be written.

**Examples**

Operation | Description
--- | ---
`device ard write led0 1` | Write value `1` to Part `led0` of Device `ard` (switch the LED on).
`device ard write led0 0` | Write value `0` to Part `led0` of Device `ard` (switch the LED off).
`device ard write led0` | Toggle the state of Part `led0` of Device `ard`.
`device ard write led` | Toggle the state of all LED Parts of Device `ard`.
`device ard !led` | Toggle the state of all LED Parts of Device `ard`.

