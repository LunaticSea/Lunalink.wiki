A key-based temporary database system that handles temporary data.

## Constructor

### Cache()

## Methods

### clear()

Clear all database data

**Returns:** nil

----

### delete(key)

| Parameter | Type |
|-|-|
| key | string |

Delete specific key

**Returns:** nil

----

### for_each(callback)

| Parameter | Type |
|-|-|
| callback | function |

A function to execute for each element in the array.
Its return value is discarded.
The function is called with the following arguments:
- `value` - the current data
- `key` - the current key

**Returns:** nil

----

### full()

List all cache values and keys

**Returns:** table

----

### get(key)

| Parameter | Type |
|-|-|
| key | string |

Get existed data using keys, returns nil when not existed

**Returns:** unknown

----

### set(key, value)

| Parameter | Type |
|-|-|
| key | string |
| value | unknown |

Set a new data with keys

**Returns:** 

----

### size()

get the sizes of the database

**Returns:** number

----

### values()

List all cache values

**Returns:** table

----

