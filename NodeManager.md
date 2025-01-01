The node manager class for managing all audio sending server/node

*Instances of this class should not be constructed by users.*

## Properties

| Name | Type | Description |
|-|-|-|
| lunalink | [[Core]] | The core class to get some useful infomation |

## Methods

### __init(lunalink)

| Parameter | Type |
|-|-|
| lunalink | [[Core]] |

The main class for handling lavalink servers

**Returns:** 

----

### add(node)

| Parameter | Type |
|-|-|
| node | [[Node]] |

Add a new node

**Returns:** 

----

### all()

Get all current nodes

**Returns:** 'a

----

### getLeastUsed(custom_node_array)

| Parameter | Type |
|-|-|
| custom_node_array | array of [[Node]] |

Get a least used node.

**Returns:** [[Node]]

----

### remove(name)

| Parameter | Type |
|-|-|
| name | string |

Remove a node.

**Returns:** 

----

