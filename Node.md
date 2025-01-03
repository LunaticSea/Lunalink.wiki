The node manager class for managing all audio sending server/node

## Constructor

### Node()

## Properties

| Name | Type | Description |
|-|-|-|
| driver | [[AbstractDriver]] | Driver for connect to current version of voice server |
| lunalink | [[Core]] | Core class for getting some userful infomation |
| online | boolean | The voice server online status |
| options | [[LunalinkNodeOptions]] | Raw node options from LunalinkOptions |
| rest | [[Rest]] | The lunalink rest manager |
| state | '[ConnectState](Enumerations.md#connectstate)' | The lavalink server connect state |
| stats | '[NodeStats](https://lavalink.dev/api/rest.html#get-lavalink-stats)' | The lavalink server all status |

## Methods

### __init(lunalink, options)

| Parameter | Type |
|-|-|
| lunalink | Code |
| options | [[LunalinkNodeOptions]] |

Initial function for Node class

**Returns:** 

----

### clean(online)

| Parameter | Type |
|-|-|
| online | boolean |

Clean all the lavalink server state and set to default value

**Returns:** 

----

### connect()

Connect this lavalink server

**Returns:** [[AbstractDriver]]

----

### disconnect()

Disconnect this lavalink server

**Returns:** nil

----

### reconnect(noClean)

| Parameter | Type |
|-|-|
| noClean | boolean |

Reconnect back to this lavalink server

**Returns:** 

----

