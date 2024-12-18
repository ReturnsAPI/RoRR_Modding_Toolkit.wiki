This object type allows for easier manipulation of GameMaker arrays.

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#static-methods)
  * [`Array.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#new)
  * [`Array.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#instance-methods)
  * [`array:get`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#get)
  * [`array:set`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#set)
  * [`array:size`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#size)
  * [`array:resize`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#resize)
  * [`array:push`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#push)
  * [`array:pop`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#pop)
  * [`array:insert`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#insert)
  * [`array:delete`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#delete)
  * [`array:clear`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#clear)
  * [`array:contains`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#contains)
  * [`array:find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#find)
  * [`array:sort`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#sort)

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Array.new([size], [value]) -> Array object
Array.new(table) -> Array object
```

Returns an Array object of a newly created GameMaker array.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[size]`      | number   | The size of the array. <br>`0` by default. |
| `[value]`     | any      | The value to populate the array with. <br>`0` by default. |

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `table`       | table    | A lua table to convert into an array. |

<br><br>

<a name="wrap"></a>
```lua
Array.wrap(array) -> Array object
```

Returns an Array object from the given GameMaker array.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `array`       | array    | The array to wrap. |

<br><br>

---

## Instance Methods

<a name="get"></a>
```lua
array:get(index) -> any
```

Returns the value at the specified index, starting at `0`.  
You can also use lua syntax (e.g., `array[4]`), which starts at `1`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to get at. |

<br><br>

<a name="set"></a>
```lua
array:set(index, value) -> nil
```

Sets the value at the specified index, starting at `0`.  
You can also use lua syntax (e.g., `array[4] = 56`), which starts at `1`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to set at. |
| `value`       | any      | The value to set. |

<br><br>

<a name="size"></a>
```lua
array:size() -> number
```

Returns the size (length) of the array.  
You can also use lua syntax (i.e., `#array`).

**Parameters:**  
None

<br><br>

<a name="resize"></a>
```lua
array:resize(size) -> nil
```

Resizes the array.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `size`        | number   | The new size of the array. |

<br><br>

<a name="push"></a>
```lua
array:push(...) -> nil
```

Appends values to the end of the array.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | any      | A variable amount of values to push. |

<br><br>

<a name="pop"></a>
```lua
array:pop() -> any
```

Removes and returns the last element of the array.

**Parameters:**  
None

<br><br>

<a name="insert"></a>
```lua
array:insert(index, value) -> nil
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
array:delete(index) -> nil
```

Deletes the value at the specified index, starting at `0`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to delete at. |

<br><br>

<a name="clear"></a>
```lua
array:clear() -> nil
```

Deletes all elements of the array and resizes it to 0.

**Parameters:**  
None

<br><br>

<a name="contains"></a>
```lua
array:contains(value, [offset], [length]) -> bool
```

Returns `true` if the array contains the specified value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | any      | The value to search for. |
| `[offset]`    | number   | The starting index of a subset to search in (`0`-based). <br>`0` by default. |
| `[length]`    | number   | The length of a subset to search in. <br>`array length` by default. |

<br><br>

<a name="find"></a>
```lua
array:find(value) -> number
```

Returns the position of the first instance of the specified value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | any      | The value to search for. |

<br><br>

<a name="sort"></a>
```lua
array:sort([descending]) -> nil
```

Sorts the array.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[descending]` | bool    | If `true`, will sort in descending order. |