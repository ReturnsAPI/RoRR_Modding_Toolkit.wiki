Player RMT objects are children of both [`Instance`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance-.33#instance-methods) and [`Actor`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#instance-methods) objects, and can use their instance methods.

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#static-methods)
  * [`Player.get_client()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#get_client)
  * [`Player.get_host()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#get_host)
  * [`Player.get_from_name()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#get_from_name)
  * [`Player.add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#add_callback)
  * [`Player.remove_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#remove_callback)
  * [`Player.callback_exists()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#callback_exists)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#instance-methods)
  * [`player:get_equipment()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#get_equipment)
  * [`player:set_equipment()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#set_equipment)
  * [`player:get_equipment_cooldown()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#get_equipment_cooldown)
  * [`player:reduce_equipment_cooldown()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#reduce_equipment_cooldown)
  * [`player:get_equipment_use_direction()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#get_equipment_use_direction)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#callbacks)

<br><br>

---

## Static Methods

<a name="get_client"></a>
```lua
Player.get_client() -> Player object or Instance object
```

Returns the Player object of this game client, or an invalid Instance object.

**Parameters:**  
None

<br><br>

<a name="get_host"></a>
```lua
Player.get_host() -> Player object or Instance object
```

Returns the Player object of the lobby host, or an invalid Instance object.
Returns `nil` if not online.

**Parameters:**  
None

<br><br>

<a name="get_from_name"></a>
```lua
Player.get_from_name(name) -> Player object or Instance object
```

Returns the Player object with the given name (for `oP` instances, the variable is `user_name`), or an invalid Instance object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `name`        | string   | The name of the player to get. |

<br><br>

<a name="add_callback"></a>
```lua
Player.add_callback(callback, id, func, [skill], [all_damage]) -> nil
```

Registers an [Instance callback](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#add_callback) to be added for the local player at the start of each run.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Player-.33#callbacks).

<br><br>

<a name="remove_callback"></a>
```lua
Player.remove_callback(id) -> nil
```

Removes the callback with the given ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback to remove. |

<br><br>

<a name="callback_exists"></a>
```lua
Player.callback_exists(id) -> nil
```

Returns `true` if a callback with that id exists.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback to check. |

<br><br>

---

## Instance Methods

<a name="get_equipment"></a>
```lua
player:get_equipment() -> Equipment object
```

Returns the [Equipment object](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment) of the player's current equipment.

**Parameters:**  
None

<br><br>

<a name="set_equipment"></a>
```lua
player:set_equipment(equipment) -> nil
```

Sets the player's current equipment.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `equipment`   | number or Equipment object | The new equipment to set. <br>If `-1`, removes equipment. |

<br><br>

<a name="get_equipment_cooldown"></a>
```lua
player:get_equipment_cooldown() -> number
```

Returns the cooldown of the player's current equipment (in frames).  

**Parameters:**  
None

<br><br>

<a name="reduce_equipment_cooldown"></a>
```lua
player:reduce_equipment_cooldown(amount) -> nil
```

Reduces the cooldown of the player's current equipment by the specified amount (in frames).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The amount to reduce by (in frames). |

<br><br>

<a name="get_equipment_use_direction"></a>
```lua
player:get_equipment_use_direction() -> number, bool
```

Returns the direction to use the equipment in.  
The first return value is either `1.0` (right) or `-1.0` (left).  
The second return value is either `true` (right) or `false` (left).

**Parameters:**  
None