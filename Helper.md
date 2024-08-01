## Functions

`Helper.table_merge() -> table`

Returns a new table containing the values from input tables.  

Combining two number indexed tables will order them in the order that they were inputted.  
When mixing number indexed and string keys, the indexed values will come first in order, while string keys will come after unordered.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| ...           | table    | A variable amount of tables to combine.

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