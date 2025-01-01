The rest class for get and calling from audio sending node/server REST API

## Constructor

### Rest()

## Properties

| Name | Type | Description |
|-|-|-|
| lunalink | [[Core]] | The lunalink manager |
| node | [[Node]] | The node manager (Node class) |

## Methods

### __init(lunalink, options, node)

| Parameter | Type |
|-|-|
| lunalink | [[Core]] |
| options | [[LunalinkNodeOptions]] |
| node | [[Node]] |

The lavalink rest server handler class

**Returns:** 

----

### decodeTrack(encodedTrack)

| Parameter | Type |
|-|-|
| encodedTrack | string |

Decode a single track from "encoded" properties

**Returns:** '[DecodeTrack](https://lavalink.dev/api/rest.html#track-decoding)'

----

### destroyPlayer(guildId)

| Parameter | Type |
|-|-|
| guildId | string |

Destroy a Lavalink player

**Returns:** '[DestroyPlayer](https://lavalink.dev/api/rest.html#destroy-player)'

----

### getInfo()

Get Lavalink info

**Returns:** '[Info](https://lavalink.dev/api/rest.html#get-lavalink-info)'

----

### getPlayers()

Gets all the player with the specified sessionId

**Returns:** '[GetPlayers](https://lavalink.dev/api/rest.html#get-players)'

----

### getRoutePlannerStatus()

Get routeplanner status from Lavalink

**Returns:** '[RoutePlannerStatus](https://lavalink.dev/api/rest.html#get-routeplanner-status)'

----

### getStatus()

Gets current lavalink status

**Returns:** '[getStatus](https://lavalink.dev/api/rest.html#get-lavalink-stats)'

----

### resolver(data)

| Parameter | Type |
|-|-|
| data | string |

A track resolver function to get track from lavalink

**Returns:** '[LoadResults](https://lavalink.dev/api/rest.html#load-result-type)'

----

### unmarkFailedAddress(address)

| Parameter | Type |
|-|-|
| address | string |

Release blacklisted IP address into pool of IPs

**Returns:** '[UnmarkFailedAddress](https://lavalink.dev/api/rest.html#unmark-a-failed-address)'

----

### updatePlayer(data)

| Parameter | Type |
|-|-|
| data | [[UpdatePlayerInfo]] |

Updates a Lavalink player

**Returns:** '[UpdatePlayer](https://lavalink.dev/api/rest.html#update-player)'

----

