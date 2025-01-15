This class contains several functions involving tables and other miscellaneous uses.

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#static-methods)
  * [`Helper.log_hook`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#log_hook)
  * [`Helper.log_struct`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#log_struct)
  * [`Helper.is_true`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#is_true)
  * [`Helper.is_false`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#is_false)
  * [`Helper.chance`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#chance)
  * [`Helper.ease_in`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#ease_in)
  * [`Helper.ease_out`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#ease_out)
  * [`Helper.table_has`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#table_has)
  * [`Helper.table_remove`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#table_remove)
  * [`Helper.table_merge`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#table_merge)
  * [`Helper.table_to_string`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#table_to_string)
  * [`Helper.string_to_table`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#string_to_table)
  * [`Helper.mixed_hyperbolic`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#mixed_hyperbolic)
  * [`Helper.read_json`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#read_json)
  * [`Helper.sync_crate_contents`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Helper#sync_crate_contents)

<br><br>

---

## Static Methods

<a name="log_hook"></a>
```lua
Helper.log_hook(self, other, result, args) -> nil
```

Prints debug info to the console.  
GameMaker instances will have their object name displayed, and arrays and structs will be expanded.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `self`        |          | The `self` argument of the hook.   |
| `other`       |          | The `other` argument of the hook.  |
| `result`      |          | The `result` argument of the hook. |
| `args`        |          | The `args` argument of the hook.   |

<br><br>

<a name="log_struct"></a>
```lua
Helper.log_struct(struct, [indent], [no_borders]) -> nil
```

Logs a struct to the console.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `struct`      | struct   | The struct to log. |
| `[indent]`    | string   | Text to prefix each line with. |
| `[no_borders]` | bool    | If `true`, top and bottom border lines will not surround the output. |

<br><br>

<a name="is_true"></a>
```lua
Helper.is_true(value) -> bool
```

Returns `true` if `value` is a true lua value, or `1`.  
NOTE: Just use `gm.bool` instead actually.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | bool or number | The value to check. |

<br><br>

<a name="is_false"></a>
```lua
Helper.is_false(value) -> bool
```

Returns `true` if `value` is a false lua value, or `0`.  
NOTE: Just use `gm.bool` instead actually.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | bool or number | The value to check. |

<br><br>

<a name="chance"></a>
```lua
Helper.chance(n) -> bool
```

Returns `true` on success, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `n`           | number   | The chance to succeed, between 0 and 1. |

<br><br>

<a name="ease_in"></a>
```lua
Helper.ease_in(x, [n]) -> number
```

Returns an ease in value for a given value `x` between 0 and 1.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The value to apply easing to, <br>between 0 and 1. |
| `[n]`         | number   | The easing power. <br>`2` by default (quadratic). |

<br><br>

<a name="ease_out"></a>
```lua
Helper.ease_out(x, [n]) -> number
```

Returns an ease out value for a given value `x` between 0 and 1.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The value to apply easing to, <br>between 0 and 1. |
| `[n]`         | number   | The easing power. <br>`2` by default (quadratic). |

<br><br>

<a name="table_has"></a>
```lua
Helper.table_has(table, value) -> bool
```

Returns `true` if the table contains the value, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `table`       | table    | The table to search through. |
| `value`       | any      | The value to search for. |

<br><br>

<a name="table_remove"></a>
```lua
Helper.table_remove(table, value) -> nil
```

Removes the first instance of the specified value from the table.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `table`       | table    | The table to remove from. |
| `value`       | any      | The value to remove. |

<br><br>

<a name="table_merge"></a>
```lua
Helper.table_merge(...) -> table
```

Returns a new table containing the values from input tables.  

Combining two number indexed tables will order them in the order that they were inputted.  
When mixing number indexed and string keys, the indexed values will come first in order, while string keys will come after unordered.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | table(s) | A variable amount of tables to combine. |

<br><br>

<a name="table_to_string"></a>
```lua
Helper.table_to_string(table) -> string
```

Returns a string encoding of a _numerically-indexed_ table.  
The table should contain only Lua types (bool, number, string, table, nil).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `table`       | table    | The table to encode. |

<br><br>

<a name="string_to_table"></a>
```lua
Helper.string_to_table(string) -> table
```

Returns the table from a string encoding.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `string`      | string   | The string to decode. |

<br><br>

<a name="mixed_hyperbolic"></a>
```lua
Helper.mixed_hyperbolic(stack_count, chance, [base_chance]) -> number
```

Returns the % chance (between 0 and 1) of the stack count using a variant of hyperbolic scaling.  
The first stack will always equal the stack %, and not slightly under (as is with the normal hyperbolic formula used).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `stack_count` | number   | The stack count. |
| `chance`      | number   | The proc chance/scaling/etc. per stack, between 0 and 1. |
| `[base_chance]` | number | A base % value (between 0 and 1), should the additional <br>stack value be different from the first stack. |

<br><br>

<a name="read_json"></a>
```lua
Helper.read_json(filepath) -> table
```

Reads and parses a json file into a lua table.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `filepath`    | string   | The json file to read. |

<br><br>

<a name="sync_crate_contents"></a>
```lua
Helper.sync_crate_contents(crate) -> nil
```

Syncs the item contents of a given crate.  
Can be run as either host or client.  
Does nothing in singleplayer.  

NOTE: If this packet arrives before the base game syncs a crate's creation, it will not work.  
If this is to be run on the same frame a crate is created (i.e., alongside creation), consider putting it in a 1-frame alarm.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `crate`       | CInstance or Instance object | The crate to sync. |