wip

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#enums)
  * [`Item.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.ARRAY)
  * [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.TIER)
  * [`Item.LOOT_TAG`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.LOOT_TAG)
  * [`Item.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.TYPE)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#static-methods)
  * [`Item.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.new)
  * [`Item.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.find)
  * `Item.find_all` (not implemented yet)
  * `Item.find_rarity` (not re-implemented yet)
  * [`Item.get_random`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.get_random)
  * [`Item.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#instance-methods)
  * [`item:create`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:create)
  * [`item:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:add_callback)
  * [`item:set_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:set_sprite)
  * [`item:set_tier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:set_tier)
  * [`item:set_loot_tags`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:set_loot_tags)
  * [`item:is_unlocked`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:is_unlocked)
  * [`item:add_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:add_achievement)
  * [`item:progress_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:progress_achievement)
  * `item:toggle_loot` (not re-implemented yet)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#callbacks)

<br><br>

---

## Enums

<a name="Item.ARRAY"></a>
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

<a name="Item.TIER"></a>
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

<a name="Item.LOOT_TAG"></a>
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

<a name="Item.TYPE"></a>
```lua
Item.TYPE = {
    all         = 0,
    real        = 1,
    temporary   = 2
}
```

<br><br>

---

## Static Methods

<a name="Item.new"></a>
```lua
Item.new(namespace, identifier, [no_log]) -> Item wrapper
```

Creates a new item with the given namespace and identifier if it does not already exist.  
Returns the Item wrapper, or `nil` if the item already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the item. |
| `identifier`  | string   | The identifier for the item. |
| `[no_log]`    | bool     | If `true`, an item log will not be created. <br>`false` by default. |

<br><br>

<a name="Item.find"></a>
```lua
Item.find(namespace, [identifier]) -> Item wrapper
```

Returns an Item wrapper of the item to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the item is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-infusion`). |
| `[identifier]` | string  | The identifier of the item. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="Item.get_random"></a>
```lua
Item.get_random(...) -> Item wrapper
```

Returns a random Item wrapper from the specified tier(s), or from all tiers if `...` is empty.  
There are no weightings between multiple tiers.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number   | A variable amount of [tiers](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.TIER). <br>If unspecified, picks from all items. |

<br><br>

<a name="Item.wrap"></a>
```lua
Item.wrap(item_id) -> Item wrapper
```

Returns an Item wrapper from the given item ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item_id`     | string   | The item ID.    |

<br><br>

---

## Instance Methods

<a name="item:create"></a>
```lua
item:create(x, y, [target]) -> Instance wrapper
```

Spawns and returns an item drop. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x spawn coordinate. |
| `y`           | number   | The y spawn coordinate. |
| `[target]`    | Instance | The target instance's position to move the item towards. <br>The position is determined on spawn, and does not follow the instance if they move. <br>If `nil`, will drop in a random direction around spawn location. |

<br><br>

<a name="item:add_callback"></a>
```lua
item:add_callback(callback, func, [all_damage]) -> void
```

Registers a callback for an item.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| `[all_damage]` | function | Whether or not the callback should also be called by damagers whose `proc` is `false`. <br>Used by `onAttack`, `onPostAttack`, and `onHit`. |

**Callbacks:**  
You can view `damager` variables [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onPickup"   | `actor, stack_count`               | Called when a stack is added. <br>`stack_count` is the amount after pickup. |
| "onRemove"   | `actor, stack_count`               | Called when a stack is removed. <br>`stack_count` is the amount before removal. |
| "onStatRecalc" | `actor, stack_count`             | Called when this actor's stats are recalculated. <br>Use this for items that modify stats. |
| "onPostStatRecalc" | `actor, stack_count`         | Called after `onStatRecalc` has been called for all items. <br>Useful for multiplicative stat changes (e.g., Shaped Glass). |
| "onBasicUse" | `actor, stack_count`               | Called whenever the primary skill is used. |
| "onAttack"   | `actor, damager, stack_count`      | Called whenever an attack damager that can proc is created. |
| "onPostAttack" | `actor, damager, stack_count`    | Called after an attack damager that can proc finishes. <br>The damager variable `kill_number` is set before this is called. |
| "onHit"      | `actor, victim, damager, stack_count` | Called whenever an attack damager that can proc hits a target. |
| "onKill"     | `actor, victim, stack_count`       | Called when this actor kills a target. |
| "onDamaged"  | `actor, damager, stack_count`      | Called when this actor takes damage. |
| "onDamageBlocked" | `actor, damager, stack_count` | Called when this actor blocks damage. |
| "onHeal"     | `actor, amount, stack_count`       | Called when this actor is healed.<br>`amount` is the raw heal value. |
| "onShieldBreak" | `actor, stack_count`            | Called when this actor loses all their shield. |
| "onInteract" | `actor, interactable, stack_count` | Called when this actor uses an interactable. |
| "onEquipmentUse" | `actor, equipment, stack_count` | Called when this actor uses an equipment item. |
| "onNewStage" | `actor, stack_count`           | Called upon entering a new stage. |
| "onStep"     | `actor, stack_count`           | Called every frame. |
| "onDraw"     | `actor, stack_count`           | Called every frame (for drawing). |

<br><br>

<a name="item:set_sprite"></a>
```lua
item:set_sprite(sprite) -> void
```

Sets the sprite of an item and its log (if it exists).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `sprite`      | sprite   | The GameMaker sprite resource. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources).

<br><br>

<a name="item:set_tier"></a>
```lua
item:set_tier(tier) -> void
```

Sets the tier of an item and performs relevant actions:
* Adds it to the corresponding loot pool (and removes it from its old one).
* Positions the log at the end of the correct tier group when viewing in Logs and Unlockables (if applicable).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `tier`        | sprite   | The [tier](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.TIER) to set it to.

<br><br>

<a name="item:set_loot_tags"></a>
```lua
item:set_loot_tags(...) -> void
```

Sets the loot tags of an item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | sprite   | A variable amount of [loot tags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.LOOT_TAG) to add.

<br><br>

<a name="item:is_unlocked"></a>
```lua
item:is_unlocked() -> bool
```

Returns `true` if the item is unlocked, or has no unlock achievement.

**Parameters:**  
None

<br><br>

<a name="item:add_achievement"></a>
```lua
item:add_achievement([progress_req], [single_run]) -> void
```

Creates an achievement for the item.  
The item will be locked until it is completed.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[progress_req]` | number | The amount of progress required to gain the achievement. <br>`1` by default. |
| `[single_run]` | bool | If `true`, progress will reset on a new run. <br>`false` by default. |

<br><br>

<a name="item:progress_achievement"></a>
```lua
item:progress_achievement([amount]) -> void
```

Adds progress towards an item achievement.  
The item will be unlocked when the progress requirement is reached.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[amount]`    | number | The amount of progress to add. <br>`1` by default. |

<br><br>

---

## Callbacks

Alternative to [`item:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#item:add_callback).  
(`func` parameters can be found there)  

`all_damage` : If `true`, triggers on damagers whose `proc` is `false`.  

`item:onPickup(func)`  
`item:onRemove(func)`  
`item:onStatRecalc(func)`  
`item:onPostStatRecalc(func)`  
`item:onBasicUse(func)`  
`item:onAttack(func, all_damage)`  
`item:onPostAttack(func, all_damage)`  
`item:onHit(func, all_damage)`  
`item:onKill(func)`  
`item:onDamaged(func)`  
`item:onDamageBlocked(func)`  
`item:onHeal(func)`  
`item:onShieldBreak(func)`  
`item:onInteract(func)`  
`item:onEquipmentUse(func)`  
`item:onNewStage(func)`  
`item:onStep(func)`  
`item:onDraw(func)`  