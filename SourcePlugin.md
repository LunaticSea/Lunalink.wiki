#### *extends [[Plugin]]*

The interface class for track resolver plugin, extend it to use

*Instances of this class should not be constructed by users.*

## Properties Inherited From [[Plugin]]

| Name | Type | Description |
|-|-|-|
| isLunalinkPlugin | boolean | Is a lunalink plugin or not |

## Properties

| Name | Type | Description |
|-|-|-|
| isLunalinkPlugin | boolean | Is a lunalink plugin or not |

## Methods Inherited From [[Plugin]]

### load()

Load function for make the plugin working

**Returns:** nil

----

### name()

Name function for getting plugin name

**Returns:** nil

----

### type()

Type function for diferent type of plugin

**Returns:** nil

----

### unload()

unload function for make the plugin stop working

**Returns:** nil

----

## Methods

### directSearchChecker(query)

| Parameter | Type |
|-|-|
| query | string |

directSearchChecker function for checking if query have direct search param.

**Returns:** nil

----

### searchDirect(query, options)

| Parameter | Type |
|-|-|
| query | string |
| options | [[SearchOptions]] |

searchDirect function for source plugin search directly without fallback.
This will avoid overlaps in search function

**Returns:** [[SearchResult]]

----

### sourceIdentify()

sourceIdentify function for source plugin register search engine.
This will make plugin avalible to search when set the source to default source

**Returns:** nil

----

### sourceName()

sourceName function for source plugin register search engine.
This will make plugin avalible to search when set the source to default source

**Returns:** nil

----

