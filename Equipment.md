* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#enums)
  * [`Equipment.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#static-methods)
  * [`Equipment.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#new)
  * [`Equipment.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#find)
  * [`Equipment.get_random`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#get_random)
  * [`Equipment.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#instance-methods)
  * [`equipment:create`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#create)
  * [`equipment:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#add_callback)
  * [`equipment:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#clear_callbacks)
  * [`equipment:set_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#set_sprite)
  * [`equipment:set_loot_tags`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#set_loot_tags)
  * [`equipment:set_cooldown`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#set_cooldown)
  * [`equipment:set_passive`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#set_passive)
  * [`equipment:is_unlocked`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#is_unlocked)
  * [`equipment:add_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#add_achievement)
  * [`equipment:progress_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#progress_achievement)
  * [`equipment:toggle_loot`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#toggle_loot)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Equipment.ARRAY = {
    namespace           = 0,
    identifier          = 1,
    token_name          = 2,
    token_text          = 3,
    on_use              = 4,
    cooldown            = 5,
    tier                = 6,
    sprite_id           = 7,
    object_id           = 8,
    item_log_id         = 9,
    achievement_id      = 10,
    effect_display      = 11,
    loot_tags           = 12,
    is_new_equipment    = 13
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Equipment.new(namespace, identifier, [no_log]) -> Equipment object
```

Creates a new equipment with the given namespace and identifier if it does not already exist.  
Returns the new Equipment object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the equipment. |
| `identifier`  | string   | The identifier for the equipment. |
| `[no_log]`    | bool     | If `true`, an item log will not be created. <br>`false` by default. |

<br><br>

<a name="find"></a>
```lua
Equipment.find(namespace, [identifier]) -> Equipment object
```

Returns an Equipment object of the equipment to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the equipment is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-snowglobe`). |
| `[identifier]` | string  | The identifier of the equipment. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="get_random"></a>
```lua
Equipment.get_random() -> Equipment object
```

Returns a random Equipment object.  

**Parameters:**  
None

<br><br>

<a name="wrap"></a>
```lua
Equipment.wrap(equipment_id) -> Equipment object
```

Returns an Equipment object from the given equipment ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `equipment_id` | number  | The equipment ID. |

<br><br>

---

## Instance Methods

<a name="create"></a>
```lua
equipment:create(x, y, [target]) -> Instance object
```

Spawns and returns an equipment drop. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x spawn coordinate. |
| `y`           | number   | The y spawn coordinate. |
| `[target]`    | Instance | The target instance's position to move the drop towards. <br>The position is determined on spawn, and does not follow the instance if they move. <br>If `nil`, will drop in a random direction around spawn location. |

<br><br>

<a name="add_callback"></a>
```lua
equipment:add_callback(callback, func, [all_damage]) -> nil
```

Registers a callback for the equipment.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onPickup"   | `actor`                            | Called when the equipment is picked up. |
| "onDrop"     | `actor, new`                       | Called when the equipment is dropped. <br>`new` is the Equipment object of the new equipment picked up. |
| "onUse"      | `actor`                            | Called when this actor uses the equipment. |
| "onStatRecalc" | `actor`                          | Called when this actor's stats are recalculated. <br>Use this for items that modify stats. |
| "onPostStatRecalc" | `actor`                      | Called after `onStatRecalc` has been called for all items. <br>Useful for multiplicative stat changes (e.g., Shaped Glass). |
| "onStep"     | `actor`                            | Called every frame. |
| "onDraw"     | `actor`                            | Called every frame (for drawing). |

<br><br>

<a name="clear_callbacks"></a>
```lua
equipment:clear_callbacks() -> nil
```

Removes all callbacks associated with the equipment. 

**Parameters:**  
None

<br><br>

<a name="set_sprite"></a>
```lua
equipment:set_sprite(sprite) -> nil
```

Sets the sprite of the equipment and its log (if it exists).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `sprite`      | sprite   | The GameMaker sprite resource. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources).

<br><br>

<a name="set_loot_tags"></a>
```lua
equipment:set_loot_tags(...) -> nil
```

Sets the loot tags of the equipment.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number(s) | A variable amount of [loot tags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.LOOT_TAG) to add.

<br><br>

<a name="set_cooldown"></a>
```lua
equipment:set_cooldown(cooldown) -> nil
```

Sets the cooldown of the equipment.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `cooldown`    | number   | The cooldown to set (in seconds). |

<br><br>

<a name="set_passive"></a>
```lua
equipment:set_passive(bool) -> nil
```

Sets whether or not the equipment can be activated.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - Passive <br>`false` - Active |

<br><br>

<a name="is_unlocked"></a>
```lua
equipment:is_unlocked() -> bool
```

Returns `true` if the equipment is unlocked, or has no unlock achievement.

**Parameters:**  
None

<br><br>

<a name="add_achievement"></a>
```lua
equipment:add_achievement([progress_req], [single_run]) -> nil
```

Creates an achievement for the equipment.  
The equipment will be locked until it is completed.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[progress_req]` | number | The amount of progress required to gain the achievement. <br>`1` by default. |
| `[single_run]` | bool | If `true`, progress will reset on a new run. <br>`false` by default. |

<br><br>

<a name="progress_achievement"></a>
```lua
equipment:progress_achievement([amount]) -> nil
```

Adds progress towards the equipment's achievement.  
The equipment will be unlocked when the progress requirement is reached.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[amount]`    | number | The amount of progress to add. <br>`1` by default. |

<br><br>

<a name="toggle_loot"></a>
```lua
equipment:toggle_loot(enabled) -> nil
```

Toggles whether or not the equipment can drop as loot.  
It does so by adding/removing from its loot pools.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `enabled`     | bool     | `true` - The equipment can appear as loot. <br>`false` - The equipment cannot appear as loot. |

<br><br>

---

## Callbacks

Alternative to [`equipment:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Equipment#equipment:add_callback).  
(`func` parameters can be found there)  

`equipment:onPickup(func)`  
`equipment:onDrop(func)`  
`equipment:onUse(func)`  
`equipment:onStatRecalc(func)`  
`equipment:onPostStatRecalc(func)`  
`equipment:onStep(func)`  
`equipment:onDraw(func)`  