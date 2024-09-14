wip  

# Item

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#enums)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#static-methods)
  * Item.find
  * Item.new
  * Item.wrap

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#instance-methods)
  * item:create
  * item:add_callback
  * item:set_sprite
  * item:set_tier
  * item:set_loot_tags
  * item:is_unlocked
  * item:add_achievement
  * item:progress_achievement
  * item:toggle_loot

<br><br>

## Enums

```lua
Item.ARRAY = {
    namespace       = 0,
    identifier      = 1,
    token_name      = 2,
    token_text      = 3,
    on_acquired     = 4,
    on_removed      = 5,
    tier            = 6,
    sprite_id       = 7,
    object_id       = 8,
    item_log_id     = 9,
    achievement_id  = 10,
    is_hidden       = 11,
    effect_display  = 12,
    actor_component = 13,
    loot_tags       = 14,
    is_new_item     = 15
}
```

```lua
Item.TIER = {
    common      = 0,
    uncommon    = 1,
    rare        = 2,
    equipment   = 3,
    boss        = 4,
    special     = 5,
    food        = 6,
    notier      = 7
}
```

```lua
Item.LOOT_TAG = {
    category_damage                 = 1 << 0,
    category_healing                = 1 << 1,
    category_utility                = 1 << 2,
    equipment_blacklist_enigma      = 1 << 3,
    equipment_blacklist_chaos       = 1 << 4,
    equipment_blacklist_activator   = 1 << 5,
    item_blacklist_engi_turrets     = 1 << 6,
    item_blacklist_vendor           = 1 << 7,
    item_blacklist_infuser          = 1 << 8
}
```

```lua
Item.TYPE = {
    all         = 0,
    real        = 1,
    temporary   = 2
}
```

<br><br>

## Static Methods

`Item.find(namespace, [identifier]) -> number or nil`

Returns the item ID (number) found in the global `class_item` array, or `nil` if the item does not exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace the item is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-infusion`). |
| [identifier]  | string   | The identifier of the item. <br>Optional if provided in `namespace` already. |

<br><br>

`Item.find_all(...) -> table`

Returns a table of all item ID of the specified tier(s).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| ...           | number(s) | A variable amount of `Item.TIER`s. |

<br><br>

`Item.get_data(item) -> table`

Returns a table of all the `class_item` array properties for the given item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |

**Properties:**
| **Property** | **Type** | **Description** |
| ------------ | -------- | --------------- |
| namespace | string | The namespace the item is in. |
| identifier | string | The identifier of the item. |
| token_name | string | The translation string for the item name. |
| token_text | string | The translation string for the item pickup description.
| on_acquired | number | The callback ID when picked up. |
| on_removed | number | The callback ID when removed from inventory. |
| tier | number | The `Item.TIER` of the item. |
| sprite_id | number | The GameMaker sprite_index of the item. |
| object_id | number | The GameMaker object_index of the item. |
| item_log_id | number or nil | The `class_item_log` ID of its log. <br>`nil` if it does not have one. |
| achievement_id | number or nil | The `class_achievement` ID of the achievement required to unlock the item. <br>`nil` if it does not have one. |
| is_hidden | bool | 
| effect_display |  | 
| actor_component |  | 
| loot_tags | number | The `Item.LOOT_TAGS` of the item, as a sum. |
| is_new_item | bool | `true` for custom items (and possibly items that are new in Returns; need verification). |

<br><br>

`Item.get_random(...) -> number`

Returns a random item ID from the specified tier(s).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| ...           | number(s) | A variable amount of `Item.TIER`s. |

<br><br>

`Item.get_stack_count(actor, item, [type]) -> number`

Returns the stack count of the specified item an actor has.  
Returns `0` if `actor` is invalid or not a child of the object `pActor`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The GameMaker instance of the actor. |
| item          | number    | The item ID. |
| [type]        | number    | The `Item.TYPE` to check. <br>`all` by default. |

<br><br>

`Item.spawn_drop(item, x, y, [target]) -> CInstance`

Spawns and returns an item drop.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |
| x             | number   | The x position of creation. |
| y             | number   | The y position of creation. |
| [target]      | CInstance | The target instance's position to move the item towards. <br>The position is determined on spawn, and does not follow the instance. <br>If `nil`, will drop in a random direction around spawn location. |

<br><br>

`Item.toggle_loot(item, enabled) -> void`

Toggles whether or not the item can drop as loot.  
It does so by adding/removing from its loot pools.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |
| enabled       | bool     | `true` - The item can appear as loot. <br>`false` - The item cannot appear as loot. |

<br><br>

## Instance Methods

`Item.create(namespace, identifier, [no_log]) -> number or nil`

Creates a new item with the given namespace and identifier if it does not already exist.  
Returns the item ID, or `nil` if the item already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace for the item. |
| identifier    | string   | The identifier for the item. |
| no_log        | bool     | If `true`, an item log will not be created. <br>`false` by default. |

<br><br>

`Item.set_sprite(item, sprite) -> void`

Sets the sprite of an item and its log (if it exists).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID. |
| sprite        | sprite   | The GameMaker sprite resource. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources). |

<br><br>

`Item.set_tier(item, tier) -> void`

Sets the tier of an item and performs relevant actions:
* Adds it to the corresponding loot pool (and removes it from its old one).
* Positions the log at the end of the correct tier group when viewing in Logs and Unlockables (if applicable).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID. |
| tier          | number   | The `Item.TIER` to set it to. |

<br><br>

`Item.set_loot_tags(item, ...) -> void`

Sets the loot tags of an item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |
| ...           | number   | A variable amount of `Item.LOOT_TAGS` to add. |

<br><br>

`Item.add_achievement(item, [progress_req], [single_run]) -> void`

Creates an achievement for the item.  
The item will be locked until it is completed.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |
| [progress_req] | number  | The amount of progress required to gain the achievement. <br>`1` by default. |
| [single_run]  | bool     | If `true`, progress will reset on a new run. <br>`false` by default. |

<br><br>

`Item.progress_achievement(item, [amount]) -> void`

Adds progress towards an item achievement.  
The item will be unlocked when the progress requirement is reached.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |
| [amount]      | number   | The amount of progress to add. <br>`1` by default. |

<br><br>

`Item.add_callback(item, callback, func) -> void`

Registers a callback for an item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| item          | number   | The item ID.    |
| callback      | string   | The type of callback to register (listed below). |
| func          | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
You can view `damager` variables [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onPickup"   | `actor, stack_count`               | Called when a stack is added. <br>`stack_count` is the amount after pickup. |
| "onRemove"   | `actor, stack_count`               | Called when a stack is removed. <br>`stack_count` is the amount before removal. |
| "onBasicUse" | `actor, stack_count`               | Called whenever the primary skill is used. |
| "onAttack"   | `actor, damager, stack_count`      | Called whenever an attack damager that can proc is created. |
| "onPostAttack" | `actor, damager, stack_count`     | Called after an attack damager that can proc finishes. <br>The damager variable `kill_number` is set before this is called. |
| "onHit"      | `actor, victim, damager, stack_count` | Called whenever an attack damager that can proc hits a target. |
| "onKill"     | `actor, victim, stack_count`       | Called when this actor kills a target. |
| "onDamaged"  | `actor, damager, stack_count`      | Called when this actor takes damage. |
| "onDamageBlocked" | `actor, damager, stack_count` | Called when this actor blocks damage. |
| "onHeal"     | `actor, amount, stack_count`       | Called when this actor is healed.<br>`amount` is the raw heal value. |
| "onShieldBreak" | `actor, stack_count`            | Called when this actor loses all their shield. |
| "onInteract" | `actor, interactable, stack_count` | Called when this actor uses an interactable. |
| "onEquipmentUse" | `actor, equipment, stack_count` | Called when this actor uses an equipment item. |
| "onStep"     | `actor, stack_count`           | Called every frame. |
| "onDraw"     | `actor, stack_count`           | Called every frame (for drawing). |