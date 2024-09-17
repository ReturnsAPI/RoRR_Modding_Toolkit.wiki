wip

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
  * [`array:sort`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#sort)

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Array.new([size], [value]) -> Array object
```

Returns a newly created GameMaker array.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[size]`      | number   | The size of the array. <br>`0` by default. |
| `[value]`     | any      | The value to populate the array with. <br>`0` by default. |

<br><br>

<a name="wrap"></a>
```lua
Array.wrap(array) -> Array object
```

Returns an Array object from the given GameMaker array.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `array`       | GM array | The array to wrap. |

<br><br>

---

## Instance Methods

<a name="get"></a>
```lua
array:get(index) -> any
```

Returns the value at the specified index, starting at `0`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to get at. |

<br><br>

<a name="set"></a>
```lua
array:set(index, value) -> void
```

Sets the value at the specified index, starting at `0`.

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

**Parameters:**  
None

<br><br>

<a name="resize"></a>
```lua
array:resize(size) -> void
```

Resizes the array.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `size`        | number   | The new size of the array. |

<br><br>

<a name="push"></a>
```lua
array:push(...) -> void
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
array:insert(index, value) -> void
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
array:delete(index) -> void
```

Deletes the value at the specified index, starting at `0`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `index`       | number   | The position to delete at. |

<br><br>

<a name="clear"></a>
```lua
array:clear() -> void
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
| `value`       | number   | The value to search for. |
| `value`       | number   | The value to search for. |

<br><br>

---

## Callbacks

Alternative to [`array:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array#add_callback).  
(`func` parameters can be found there)  

`all_damage` : If `true`, triggers on damagers whose `proc` is `false`.  

`array:onPickup(func)`  
`array:onRemove(func)`  
`array:onStatRecalc(func)`  
`array:onPostStatRecalc(func)`  
`array:onBasicUse(func)`  
`array:onAttack(func, all_damage)`  
`array:onPostAttack(func, all_damage)`  
`array:onHit(func, all_damage)`  
`array:onKill(func)`  
`array:onDamaged(func)`  
`array:onDamageBlocked(func)`  
`array:onHeal(func)`  
`array:onShieldBreak(func)`  
`array:onInteract(func)`  
`array:onEquipmentUse(func)`  
`array:onNewStage(func)`  
`array:onStep(func)`  
`array:onDraw(func)`  