The interface class to make a custom driver for audio node

## Constructor

### AbstractDriver()

## Properties

| Name | Type | Description |
|-|-|-|
| functions | [[Functions]] | List of custom function for Driver |
| httpUrl | string | Http url for requesting REST api |
| id | string | A driver id to identify |
| lunalink | [[Core]] | Core class for getting some useful information |
| node | [[Node]] | A node class to get some basic information like credentials |
| playerFunctions | [[Functions]] | List of custom functions for Player |
| sessionId | string | Session id is for restoreing previous state when lost connection |
| wsUrl | string | Websocket url |

## Methods

### connect()

A function to connect to current node

**Returns:** nil

----

### requester()

A http requester for REST api

**Returns:** nil

----

### updateSession()

A function to update a new session

**Returns:** nil

----

### wsClose()

A function to close connection to current node

**Returns:** nil

----

