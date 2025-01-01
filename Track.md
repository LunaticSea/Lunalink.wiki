A class for managing track info

## Constructor

### Track()

## Properties

| Name | Type | Description |
|-|-|-|
| artworkUrl | 'string/nil' | Track's artwork URL |
| author | string | Track's author |
| driverName | string | Name of the driver that search this track |
| duration | number | Track's duration |
| encode | string | Encoded string from lavalink |
| identifier | string | Identifier string from lavalink |
| isPlayable | boolean | Whenever track is able to play or not |
| isSeekable | boolean | Whenever track is seekable or not |
| isStream | boolean | Whenever track is stream able or not |
| isrc | 'string/nil' | Track's isrc |
| pluginInfo | unknown | Data from lavalink plugin |
| position | number | Track's position |
| raw | [[RawTrack]] | Get all raw details of the track |
| realUri | 'string/nil' | Track's realUri (youtube fall back) |
| requester | unknown | Track's requester |
| source | string | Track's source name |
| title | string | Track's title |
| uri | 'string/nil' | Track's URL |

## Methods

### __init(options, requester, driverName)

| Parameter | Type |
|-|-|
| options | [[RawTrack]] |
| requester | string |
| driverName | string/nil |

The rainlink track class for playing track from lavalink

**Returns:** 

----

