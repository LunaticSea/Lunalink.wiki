Modified coro-websocket client based on event system

## Constructor

### WebSocket()

## Methods

### __init(options)

| Parameter | Type |
|-|-|
| options | [[WebSocketOptions]] |

Initial class for WebSocket class

**Returns:** 

----

### cleanEvents()

Clean all events

**Returns:** nil

----

### close(code, reason)

| Parameter | Type |
|-|-|
| code | number |
| reason | string |

Close the websocket connection

**Returns:** 

----

### connect()

Connect to the websocket

**Returns:** boolean

----

### send(payload)

| Parameter | Type |
|-|-|
| payload | string |

Send message to websocket

**Returns:** boolean

----

