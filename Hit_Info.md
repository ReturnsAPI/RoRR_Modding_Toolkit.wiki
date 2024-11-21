Hit_Info objects are "children" of [`Attack_Info`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#instance-methods) objects, and can use their instance methods,  
as well as get/set `attack_info` struct variables.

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

_"Override" of_ `attack_info:use_raw_damage`  

If called, the attack's damage will be treated as a raw value, and not as a damage coefficient of the actor.  
(e.g., `1.0` damage will literally deal 1 damage, and not 100% damage.)

**Parameters:**  
None

<br><br>

<a name="set_damage"></a>
```lua
hit_info:set_damage(damage) -> nil
```

_"Override" of_ `attack_info:set_damage`  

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

_"Override" of_ `attack_info:set_critical`  

Sets the critical hit state of the attack.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - The attack will be a critical hit. <br>`false` - The attack will not be a critical hit. |