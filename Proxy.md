```lua
Proxy.new([t]) -> table
```

Returns a table with the ability to lock certain keys (or the entire table) from being modified (i.e., read-only).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[t]`         | table    | _Optional:_ A base table to use. |

<br><br>

```lua
Proxy.make_lock_table(t) -> table
```

Takes in a sequential table (e.g., `{"a", "b", "c"}`) of keys to lock,  
and returns a table you can pass into `:lock()`.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `t`           | table    | A sequential table of keys. |

<br><br>

```lua
proxy:lock([lock_table]) -> table
```

Locks the table, or specified keys.  
NOTE: Once a key lock table is set, it cannot be changed.  

Returns the proxy reference back.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[lock_table]` | table   | _Optional:_ A "lock table" (from `Proxy.make_lock_table`). |