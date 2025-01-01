#### *extends [[Emitter]]*

The heart of Lunalink. Manage all package action

## Constructor

### Core()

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

### __init(options)

| Parameter | Type |
|-|-|
| options | [[LunalinkOptions]] |

Initial function for Lunalink
(you don't need to call this function only if you want to extend)

**Returns:** 

----

### create(options)

| Parameter | Type |
|-|-|
| options | VoiceChannelOptions |

Create a new player.

**Returns:** Player

----

### destroy(guild_id)

| Parameter | Type |
|-|-|
| guild_id | string |

Destroy a specific player.

**Returns:** nil

----

### search(query, options)

| Parameter | Type |
|-|-|
| query | string |
| options | SearchOptions |

Search a specific track.

**Returns:** nil

----

