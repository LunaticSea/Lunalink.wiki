A class for managing track queue

## Constructor

### Queue()

## Properties

| Name | Type | Description |
|-|-|-|
| current | '[[Track]]/nil' | Current playing track |
| duration | number | Get the queue's duration |
| isEmpty | boolean | Check if the queue is empty or not |
| list | 'Table<[[Track]]>' | Current playing tracks |
| lunalink | [[Core]] | Manager class |
| player | [[Player]] | A player class |
| previous | 'Table<[[Track]]>' | Previous playing tracks |
| size | number | Get the size of queue |
| totalSize | number | Get the size of queue including current |

## Methods

### __init(lunalink, player)

| Parameter | Type |
|-|-|
| lunalink | [[Core]] |
| player | [[Player]] |

The lunalink track queue handler class

**Returns:** 

----

### add(track)

| Parameter | Type |
|-|-|
| track | [[Track]] |

Add track(s) to the queue

**Returns:** [[Queue]]

----

### clear()

Clear the queue

**Returns:** [[Queue]]

----

### remove(position)

| Parameter | Type |
|-|-|
| position | number |

Remove track from the queue

**Returns:** [[Queue]]

----

### shuffle()

Shuffle the queue

**Returns:** [[Queue]]

----

