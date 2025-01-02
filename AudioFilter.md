This class is for set, clear and managing filter

## Constructor

### AudioFilter()

## Properties

| Name | Type | Description |
|-|-|-|
| player | [[Player]] | A player class |

## Methods

### __init(player)

| Parameter | Type |
|-|-|
| player | [[Player]] |

Initial function for AudioFilter

**Returns:** 

----

### clear()

Clear all filter that avaliable.

**Returns:** [[Player]]

----

### set(filter)

| Parameter | Type |
|-|-|
| filter | [[AudioFilterOptions]] |

Create a new player.

**Returns:** [[Player]]

----

### setChannelMix(channelMix)

| Parameter | Type |
|-|-|
| channelMix | { leftToLeft = number, leftToRight = number, rightToLeft = number, rightToRight = number, } |

Set channelMix options

**Returns:** [[Player]]

----

### setDistortion(distortion)

| Parameter | Type |
|-|-|
| distortion | [LavalinkDistortion](https://lavalink.dev/api/rest#rotation) |

Set tremolo options

**Returns:** [[Player]]

----

### setEqualizer(equalizer)

| Parameter | Type |
|-|-|
| equalizer | Table<{ band = number, gain = number }> |

Set equalizer in filter

**Returns:** [[Player]]

----

### setKaraoke(karaoke)

| Parameter | Type |
|-|-|
| karaoke | { level = number, monoLevel = number, filterBand = number, filterWidth = number } |

Set karaoke filter with extended options

**Returns:** [[Player]]

----

### setLowPass(lowPass)

| Parameter | Type |
|-|-|
| lowPass | { smoothing = number } |

Set lowPass options

**Returns:** [[Player]]

----

### setRotation(rotation)

| Parameter | Type |
|-|-|
| rotation | { rotationHz = number } |

Set rotation options

**Returns:** [[Player]]

----

### setTimescale(timescale)

| Parameter | Type |
|-|-|
| timescale | { speed = number, pitch = number, rate = number } |

Set timescale options

**Returns:** [[Player]]

----

### setTremolo(tremolo)

| Parameter | Type |
|-|-|
| tremolo | { frequency = number, depth = number } |

Set tremolo options

**Returns:** [[Player]]

----

### setVibrato(vibrato)

| Parameter | Type |
|-|-|
| vibrato | { frequency = number, depth = number } |

Set vibrato options

**Returns:** [[Player]]

----

### setVolume(volume)

| Parameter | Type |
|-|-|
| volume | number |

Set filter volume (not global)

**Returns:** [[Player]]

----

