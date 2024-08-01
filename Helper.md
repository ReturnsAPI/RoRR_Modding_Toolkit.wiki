## Functions

`Helper.initialize(func) -> void`

Marks the function for initialization, which runs once after everything is loaded.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function to run at initialization time. |

<br><br>

`Helper.chance(n) -> bool`

Returns `true` on success, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| n             | number   | The chance to succeed, between 0 and 1. |

<br><br>

`Helper.ease_in(x, [n]) -> number`

Returns an ease in value for a given value `x` between 0 and 1.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| x             | number   | The value to apply easing to, <br>between 0 and 1. |
| [n]           | number   | The easing power. <br>`2` by default (quadratic). |

<br><br>

`Helper.ease_out(x, [n]) -> number`

Returns an ease out value for a given value `x` between 0 and 1.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| x             | number   | The value to apply easing to, <br>between 0 and 1. |
| [n]           | number   | The easing power. <br>`2` by default (quadratic). |

<br><br>

`Helper.table_merge() -> table`

Returns a new table containing the values from input tables.  

Combining two number indexed tables will order them in the order that they were inputted.  
When mixing number indexed and string keys, the indexed values will come first in order, while string keys will come after unordered.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| ...           | table    | A variable amount of tables to combine. |

<br><br>

`Helper.table_to_string(table) -> string`

Returns a string encoding of a table.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| table         | table    | The table to encode. |

<br><br>

`Helper.string_to_table(string) -> table`

Returns the table from a string encoding.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| string        | string   | The string to decode. |