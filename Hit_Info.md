Hit_Info objects are "children" of [`Attack_Info`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#instance-methods) objects, and can use their instance methods.

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#static-methods)
  * [`Hit_Info.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#instance-methods)
  * [`hit_info:use_raw_damage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#use_raw_damage)
  * [`hit_info:set_damage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#set_damage)
  * [`hit_info:set_critical`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#set_critical)

<br><br>

---

## Static Methods

<a name="wrap"></a>
```lua
Hit_Info.wrap(value) -> Hit_Info object
```

Returns a Hit_Info object from the given `hit_info` struct.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | struct   | The `hit_info` struct to wrap. |

<br><br>

---

## Instance Methods

<a name="use_raw_damage"></a>
```lua
hit_info:use_raw_damage() -> nil
```

_"Override" of `attack_info:use_raw_damage`_  

If called, the attack's damage will be treated as a raw value, and not as a damage coefficient of the actor.  
(e.g., `1.0` damage will literally deal 1 damage, and not 100% damage.)

**Parameters:**  
None

<br><br>

<a name="add_climb"></a>
```lua
hit_info:add_climb(offset) -> nil
hit_info:add_climb(attack_info, [offset]) -> nil
```

Adds vertical offset ("climb") to the damage number.  
A positive value means upwards.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `offset`      | number   | The amount of `climb` to add.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `attack_info` | struct or Attack_Info object | The `attack_info` to base off of.
| `[offset]`    | number   | The amount of `climb` to add from `attack_info`'s `climb`. <br>`10` by default.

<br><br>

<a name="set_color"></a>
```lua
hit_info:set_color(col) -> nil
hit_info:set_colour(col) -> nil
```

Sets the color for the damage number.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `col`         | number   | The color to set. |

<br><br>

<a name="set_damage"></a>
```lua
hit_info:set_damage(damage) -> nil
```

Sets the damage of the attack (before critical calculation).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `damage`      | number   | The damage value to set. |

<br><br>

<a name="set_critical"></a>
```lua
hit_info:set_critical(bool) -> nil
```

Sets the critical hit state of the attack.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - The attack will be a critical hit. <br>`false` - The attack will not be a critical hit. |

<br><br>

<a name="allow_stun"></a>
```lua
hit_info:allow_stun() -> nil
```

If called, the attack will be able to inflict stun even if `proc` is `false`.  

**Parameters:**  
None

<br><br>

<a name="get_stun"></a>
```lua
hit_info:get_stun() -> number
```

Returns the stun duration of the attack (in seconds).

**Parameters:**  
None

<br><br>

<a name="set_stun"></a>
```lua
hit_info:set_stun(seconds, [knockback_dir], [knockback_kind]) -> nil
```

Sets the stun duration of the attack (in seconds).  
This also calls `hit_info:allow_stun` automatically.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `seconds`     | number   | The duration to set (in seconds). |
| `[knockback_dir]` | number | The [`Hit_Info.KNOCKBACK_DIR`ection](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#KNOCKBACK_DIR) of the stun. |
| `[knockback_kind]` | number | The [`Hit_Info.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#KNOCKBACK_KIND) for the stun. |

<br><br>

<a name="get_attack_flag"></a>
```lua
hit_info:get_attack_flag(flag) -> bool
```

Returns `true` if the attack flag is active, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `flag`        | number   | The [flag](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#ATTACK_FLAG) to check. |

<br><br>

<a name="set_attack_flags"></a>
```lua
hit_info:set_attack_flags(flags, state) -> nil
```

Sets `attack_flags` for the attack.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `flags`       | table    | A table of [flags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Hit_Info#ATTACK_FLAG) to modify. |
| `state`       | bool     | `true` - Enable flags <br>`false` - Disable flags |