The interface class to make a custom library for audio node

## Constructor

### AbstractLibrary()

## Properties

| Name | Type | Description |
|-|-|-|
| id | string | The bot ID |
| shardCount | string | The bot shardCount for some audio node |

## Methods

### listen(nodes)

| Parameter | Type |
|-|-|
| nodes | table of [[LunalinkNodeOptions]] |

Listen attaches the event listener to the library you are using

**Returns:** 

----

### sendPacket(shardId, payload, important)

| Parameter | Type |
|-|-|
| shardId | number |
| payload | any |
| important | boolean |

Where your library send packets to Discord Gateway

**Returns:** 

----

