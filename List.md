This object type allows for easier manipulation of GameMaker DS Lists.  
DS Lists should always be destroyed once they are no longer in use.  

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#static-methods)
  * [`List.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#new)
  * [`List.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#instance-methods)
  * [`list:exists`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#exists)
  * [`list:destroy`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#destroy)
  * [`list:get`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#get)
  * [`list:set`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#set)
  * [`list:size`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#size)
  * [`list:add`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#add)
  * [`list:insert`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#insert)
  * [`list:delete`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#delete)
  * [`list:clear`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#clear)
  * [`list:contains`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#contains)
  * [`list:find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#find)
  * [`list:sort`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/List#sort)

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
List.new([table]) -> List object
```

Returns a List object of a newly created GameMaker DS list.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[table]`     | table    | A lua table to convert into a list. |

<br><br>

<a name="wrap"></a>
```lua
List.wrap(list) -> List object
```

Returns a List object from the given GameMaker DS List.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `list`        | DS List  | The list to wrap. |

<br><br>

---

## Instance Methods

<a name="get"></a>
```lua
list:exists() -> bool
```

Returns `true` if the DS List exists.

**Parameters:**  
None

<br><br>

<a name="destroy"></a>
```lua
list:destroy() -> nil
```

Destroys the DS List.

**Parameters:**  
None

<br><br>

<a name="get"></a>
```lua
list:get(index) -> any
```

Returns the value at the specified index, starting at `0`.  
You can also use lua syntax (e.g., `list[4]`), which starts at `1`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to get at. |

<br><br>

<a name="set"></a>
```lua
list:set(index, value) -> nil
```

Sets the value at the specified index, starting at `0`.  
You can also use lua syntax (e.g., `list[4] = 56`), which starts at `1`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to set at. |
| `value`       | any      | The value to set. |

<br><br>

<a name="size"></a>
```lua
list:size() -> number
```

Returns the size (length) of the list.  
You can also use lua syntax (i.e., `#list`).

**Parameters:**  
None

<br><br>

<a name="add"></a>
```lua
list:add(...) -> nil
```

Appends values to the end of the list.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | any      | A variable amount of values to add. |

<br><br>

<a name="insert"></a>
```lua
list:insert(index, value) -> nil
```

Inserts a value at the specified index, starting at `0`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to insert at. |
| `value`       | any      | The value to insert. |

<br><br>

<a name="delete"></a>
```lua
list:delete(index) -> nil
```

Deletes the value at the specified index, starting at `0`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to delete at. |

<br><br>

<a name="clear"></a>
```lua
list:clear() -> nil
```

Deletes all elements in the list.

**Parameters:**  
None

<br><br>

<a name="contains"></a>
```lua
list:contains(value, [offset], [length]) -> bool
```

Returns `true` if the list contains the specified value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | any      | The value to search for. |

<br><br>

<a name="find"></a>
```lua
list:find(value) -> number
```

Returns the position of the first instance of the specified value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | any      | The value to search for. |

<br><br>

<a name="sort"></a>
```lua
list:sort([descending]) -> nil
```

Sorts the list.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[descending]` | bool    | If `true`, will sort in descending order. |