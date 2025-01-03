#### *extends [[Emitter]]*

A voice channel handling class, most complex

## Constructor

### Voice()

## Properties

| Name | Type | Description |
|-|-|-|
| deaf | boolean | Whether the player is deafened or not |
| guildId | string | Player's guild id |
| lastRegion | 'string/nil' | Last region of the connected voice channel |
| lastvoiceId | 'string/nil' | ID of the last voiceId connected to |
| lunalink | [[Core]] | Main manager class |
| mute | boolean | Whether the player is muted or not |
| options | [[VoiceChannelOptions]] | Voice Options |
| region | 'string/nil' | Region of connected voice channel |
| serverUpdate | [[ServerUpdate]] | Cached serverUpdate event from Lavalink |
| sessionId | 'string/nil' | ID of current session |
| shardId | string | ID of the Shard that contains the guild that contains the connected voice channel |
| state | '[VoiceConnectState](Enumerations.md#voiceconnectstate)' | Connection state |
| voiceId | 'string/nil' | Player's voice id |

## Methods Inherited From [[Emitter]]

### emit(name, ...)

| Parameter | Type |
|-|-|
| name | string |
| ... | unknown |

Emits the named event and a variable number of arguments to pass to the event callbacks.

**Returns:** nil

----

### getListenerCount(name)

| Parameter | Type |
|-|-|
| name | string |

Returns the number of callbacks registered to the named event.

**Returns:** number

----

### getListeners(name)

| Parameter | Type |
|-|-|
| name | string |

Returns an iterator for all callbacks registered to the named event.

**Returns:** function

----

### on(name, fn)

| Parameter | Type |
|-|-|
| name | string |
| fn | function |

Subscribes a callback to be called every time the named event is emitted.
Callbacks registered with this method will automatically be wrapped as a new
coroutine when they are called. Returns the original callback for convenience.

**Returns:** function

----

### onSync(name, fn)

| Parameter | Type |
|-|-|
| name | string |
| fn | function |

Subscribes a callback to be called every time the named event is emitted.
Callbacks registered with this method are not automatically wrapped as a
coroutine. Returns the original callback for convenience.

**Returns:** function

----

### once(name, fn)

| Parameter | Type |
|-|-|
| name | string |
| fn | function |

Subscribes a callback to be called only the first time this event is emitted.
Callbacks registered with this method will automatically be wrapped as a new
coroutine when they are called. Returns the original callback for convenience.

**Returns:** function

----

### onceSync(name, fn)

| Parameter | Type |
|-|-|
| name | string |
| fn | function |

Subscribes a callback to be called only the first time this event is emitted.
Callbacks registered with this method are not automatically wrapped as a coroutine.
Returns the original callback for convenience.

**Returns:** function

----

### removeAllListeners(name)

| Parameter | Type |
|-|-|
| name | string |

Unregisters all callbacks for the emitter. If a name is passed, then only
callbacks for that specific event are unregistered.

**Returns:** nil

----

### removeListener(name, fn)

| Parameter | Type |
|-|-|
| name | string |
| fn | function |

Unregisters all instances of the callback from the named event.

**Returns:** nil

----

### waitFor(name, timeout, predicate)

| Parameter | Type |
|-|-|
| name | string |
| timeout | number |
| predicate | function |

When called inside of a coroutine, this will yield the coroutine until the
named event is emitted. If a timeout (in milliseconds) is provided, the function
will return after the time expires, regardless of whether the event is emitted,
and `false` will be returned; otherwise, `true` is returned. If a predicate is
provided, events that do not pass the predicate will be ignored.

**Returns:** boolean,

----

## Methods

### __init(lunalink, voiceOptions)

| Parameter | Type |
|-|-|
| lunalink | [[Core]] |
| voiceOptions | [[VoiceChannelOptions]] |

Rainlink voice handler class

**Returns:** 

----

### connect()

Connect from the voice channel

**Returns:** [[Voice]]

----

### disconnect()

Disconnect from the voice channel

**Returns:** nil

----

### sendDiscord(data)

| Parameter | Type |
|-|-|
| data | any |

Send data to Discord

**Returns:** 

----

### sendVoiceUpdate()

Send voice data to discord

**Returns:** nil

----

### setServerUpdate(data)

| Parameter | Type |
|-|-|
| data | [[ServerUpdate]] |

Sets the server update data for this connection

**Returns:** 

----

### setStateUpdate(data)

| Parameter | Type |
|-|-|
| data | [[StateUpdatePartial]] |

Update Session ID, Channel ID, Deafen status and Mute status of this instance

**Returns:** 

----

