Lunalink config interface

*This is a properties table, not class!*

## Properties

| Name | Type | Description |
|-|-|-|
| additionalDriver | table | Additional custom driver for rainlink (no need 'new' keyword when add). Example: `additionalDriver: Lavalink4` |
| config | [[LunalinkConfig]] | Lunalink config options |
| library | [[AbstractLibrary]] | The discord library for using voice manager, example: discordjs, erisjs |
| nodes | [[LunalinkNodeOptions]] | The lavalink server credentials array |
| plugins | LunalinkPlugin | The rainlink plugins array. Check Plugin |

