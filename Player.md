A class for managing player action.

## Constructor

### Player()

## Properties

| Name | Type | Description |
|-|-|-|
| _sudoDestroy | [[Core]] | Main manager class |
| data | [[Cache]] | The temporary database of player, u can set any thing here and us like Map class! |
| deaf | boolean | Whether the player is deafened or not |
| filter | [[AudioFilter]] | Filter class to set, clear get the current filter data |
| functions | [[Functions]] | All function to extend support driver |
| guildId | string | Player's guild id |
| loop | '[LoopMode](Enumerations.md#loopmode)' | Get the current loop mode of the player |
| lunalink | [[Core]] | Main manager class |
| mute | boolean | Whether the player is muted or not |
| node | [[Node]] | Player's current using lavalink server |
| paused | boolean | Whether the player is paused or not |
| playing | boolean | Whether the player is playing or not |
| position | number | Get the current track's position of the player |
| queue | [[Queue]] | Player's queue |
| shardId | string | ID of the Shard that contains the guild that contains the connected voice channel |
| state | '[PlayerState](Enumerations.md#playerstate)' | Get the current state of the player |
| textId | string | Player's text id |
| track | string | ID of the current track |
| voice | [[Voice]] | Voice handler class |
| voiceId | 'string/nil' | Player's voice id |
| volume | number | Get the current volume of the player |

## Methods

### __init(lunalink, voice, node)

| Parameter | Type |
|-|-|
| lunalink | [[Core]] |
| voice | [[Voice]] |
| node | [[Node]] |

Initial function for Player class

**Returns:** 

----

### clean(emitEmpty)

| Parameter | Type |
|-|-|
| emitEmpty | boolean |

Reset all data to default

**Returns:** nil

----

### destroy()

Destroy the player

**Returns:** nil

----

### disconnect()

Disconnect from the voice channel

**Returns:** [[Player]]

----

### pause()

Pause the track

**Returns:** [[Player]]

----

### play(track, options)

| Parameter | Type |
|-|-|
| track | [[Track]] |
| options | [[PlayOptions]] |

Play a track

**Returns:** [[Player]]

----

### previous()

Play the previous track

**Returns:** [[Player]]

----

### resume()

Resume the track

**Returns:** [[Player]]

----

### search(query, options)

| Parameter | Type |
|-|-|
| query | string |
| options | [[SearchOptions]] |

Search track directly from player

**Returns:** [[SearchResult]]

----

### seek(position)

| Parameter | Type |
|-|-|
| position | number |

Seek to another position in track

**Returns:** [[Player]]

----

### send(data)

| Parameter | Type |
|-|-|
| data | [[UpdatePlayerInfo]] |

Send custom player update data to lavalink server

**Returns:** [[Player]]

----

### sendServerUpdate()

Sends server update to lavalink

**Returns:** nil

----

### setDeaf(enable)

| Parameter | Type |
|-|-|
| enable | boolean |

Set player to deaf or undeaf

**Returns:** [[Player]]

----

### setLoop(mode)

| Parameter | Type |
|-|-|
| mode | [LoopMode](Enumerations.md#loopmode) |

Set the loop mode of the track

**Returns:** [[Player]]

----

### setMute(enable)

| Parameter | Type |
|-|-|
| enable | boolean |

Set player to mute or unmute

**Returns:** [[Player]]

----

### setTextChannel(textId)

| Parameter | Type |
|-|-|
| textId | string |

Set text channel

**Returns:** [[Player]]

----

### setVoiceChannel(voiceId)

| Parameter | Type |
|-|-|
| voiceId | string |

Set voice channel and move the player to the voice channel

**Returns:** [[Player]]

----

### setVolume(volume)

| Parameter | Type |
|-|-|
| volume | number |

Set another volume in player

**Returns:** [[Player]]

----

### skip()

Skip the current track

**Returns:** [[Player]]

----

### stop(destroy)

| Parameter | Type |
|-|-|
| destroy | boolean |

Stop all avtivities and reset to default

**Returns:** [[Player]]

----

