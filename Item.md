* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#enums)
  * [`Item.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#ARRAY)
  * [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#TIER)
  * [`Item.LOOT_TAG`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#LOOT_TAG)
  * [`Item.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#TYPE)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#static-methods)
  * [`Item.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#new)
  * [`Item.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#find)
  * [`Item.find_all`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#find_all)
  * [`Item.get_random`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#get_random)
  * [`Item.spawn_crate`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#spawn_crate)
  * [`Item.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#instance-methods)
  * [`item:create`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#create)
  * [`item:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#add_callback)
  * [`item:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#clear_callbacks)
  * [`item:set_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#set_sprite)
  * [`item:set_tier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#set_tier)
  * [`item:set_loot_tags`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#set_loot_tags)
  * [`item:is_unlocked`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#is_unlocked)
  * [`item:add_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#add_achievement)
  * [`item:progress_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#progress_achievement)
  * [`item:toggle_loot`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#toggle_loot)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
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

<a name="TIER"></a>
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

<a name="LOOT_TAG"></a>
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

<a name="TYPE"></a>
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

<a name="new"></a>
```lua
Item.new(namespace, identifier, [no_log]) -> Item object
```

Creates a new item with the given namespace and identifier if it does not already exist.  
Returns the new Item object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the item. |
| `identifier`  | string   | The identifier for the item. |
| `[no_log]`    | bool     | If `true`, an item log will not be created. <br>`false` by default. |

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")    -- Creates a new item
```

<br><br>

<a name="find"></a>
```lua
Item.find(namespace, [identifier]) -> Item object
```

Returns an Item object of the item to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the item is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-infusion`). |
| `[identifier]` | string  | The identifier of the item. <br>Optional if provided in `namespace` already. |

**Example(s):**
```lua
local item = Item.find("ror", "barbedWire")    -- Returns an Item object of Barbed Wire
local item2 = Item.find("ror-barbedWire")
```

<br><br>

<a name="find_all"></a>
```lua
Item.find_all(filter) -> table, bool
```

Returns a table of Item objects matching the specified filter,  
and a boolean that is `true` if the table is not empty.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `filter`      | string or number | Namespace (e.g., `ror`) or [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#TIER) |

**Example(s):**
```lua
local common = Item.find_all(Item.TIER.common)    -- Returns a table of Item objects of all common (white) items
local ror = Item.find_all("ror")                  -- Returns a table of Item objects of all vanilla items
```

<br><br>

<a name="get_random"></a>
```lua
Item.get_random(...) -> Item object
```

Returns a random Item object from the specified tier(s), or from all tiers if `...` is empty.  
There are no weightings between multiple tiers.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number   | A variable amount of [tiers](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#TIER). <br>If unspecified, picks from all items. |

<br><br>

<a name="spawn_crate"></a>
```lua
Item.spawn_crate(x, y, tier, [items]) -> Instance object
```

Spawns a command crate at the specified position.  
The contents of the crate can be replaced with an array of Item IDs/Item objects.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x position to spawn at.
| `y`           | number   | The y position to spawn at.
| `tier`        | number   | The [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#TIER) of the crate. <br>Determines appearance and default contents.
| `[items]`     | table    | The contents to replace the base item pool with.

<br><br>

<a name="wrap"></a>
```lua
Item.wrap(item_id) -> Item object
```

Returns an Item object from the given item ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item_id`     | number   | The item ID.    |

<br><br>

---

## Instance Methods

<a name="create"></a>
```lua
item:create(x, y, [target]) -> Instance object
```

Spawns and returns an item drop. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x spawn coordinate. |
| `y`           | number   | The y spawn coordinate. |
| `[target]`    | Instance | The target instance's position to move the drop towards. <br>The position is determined on spawn, and does not follow the instance if they move. <br>If `nil`, will drop in a random direction around spawn location. |

**Example(s):**
```lua
local player = Player.get_client()
local item = Item.find("ror-meatNugget")

local drop = item:create(100, 100, player)    -- Spawns a Meat Nugget item drop at position (100, 100) that flies towards the local player
```

<br><br>

<a name="add_callback"></a>
```lua
item:add_callback(callback, func, [all_damage]) -> nil
```

Registers a callback for the item.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| `[all_damage]` | function | Whether or not the callback should also be called by <br>damagers whose `proc` is `false`. <br>Used by `onAttack`, `onPostAttack`, and `onHit`. |

**Callbacks:**  
`damager` is a [`Damager object`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager).
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onPickup"   | `actor, stack_count`               | Called when a stack is added. <br>`stack_count` is the amount after pickup. |
| "onRemove"   | `actor, stack_count`               | Called when a stack is removed. <br>`stack_count` is the amount before removal. |
| "onStatRecalc" | `actor, stack_count`             | Called when this actor's stats are recalculated. <br>Use this for items that modify stats. |
| "onPostStatRecalc" | `actor, stack_count`         | Called after `onStatRecalc` has been called for all items. <br>Useful for multiplicative stat changes (e.g., Shaped Glass). |
| "onBasicUse" | `actor, stack_count`               | Called whenever the primary skill is used. |
| "onAttack"   | `actor, damager, stack_count`      | Called whenever an attack damager is created. |
| "onPostAttack" | `actor, damager, stack_count`    | Called after an attack damager finishes. <br>The damager variable `kill_number` is set before this is called. |
| "onHit"      | `actor, victim, damager, stack_count, hit_info` | Called whenever an attack damager that can proc hits a target. |
| "onKill"     | `actor, victim, stack_count`       | Called when this actor kills a target. |
| "onDamaged"  | `actor, damager, stack_count`      | Called when this actor takes damage. |
| "onDamageBlocked" | `actor, damager, stack_count` | Called when this actor blocks damage. |
| "onHeal"     | `actor, amount, stack_count`       | Called when this actor is healed.<br>`amount` is the raw heal value. |
| "onShieldBreak" | `actor, stack_count`            | Called when this actor loses all their shield. |
| "onInteract" | `actor, interactable, stack_count` | Called when this actor uses an interactable. |
| "onEquipmentUse" | `actor, equipment, stack_count` | Called when this actor uses an equipment item. |
| "onNewStage" | `actor, stack_count`           | Called upon entering a new stage. |
| "onPreStep"  | `actor, stack_count`           | Called every frame. |
| "onStep"     | `actor, stack_count`           | Called every frame. |
| "onPreDraw"  | `actor, stack_count`           | Called every frame (for drawing). |
| "onDraw"     | `actor, stack_count`           | Called every frame (for drawing). |

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")

item:add_callback("onPickup", function(actor, stack)
    -- Heals the actor by 10 health on pickup
    actor:heal(10)
end)

item:add_callback("onAttack", function(actor, damager, stack)
    -- Increases the attack's damage by a flat 10
    damager.damage = damager.damage + 10
end)
```

<br><br>

<a name="clear_callbacks"></a>
```lua
item:clear_callbacks() -> nil
```

Removes all callbacks associated with the item. 

**Parameters:**  
None

<br><br>

<a name="set_sprite"></a>
```lua
item:set_sprite(sprite) -> nil
```

Sets the sprite of the item and its log (if it exists).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `sprite`      | sprite   | The GameMaker sprite resource. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources).

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")

-- Set the item's sprite to a newly added one
local sprite = Resources.sprite_load("myMod", "myItem", <insert file_path here>, 1, 16, 16)
item:set_sprite(sprite)
```

<br><br>

<a name="set_tier"></a>
```lua
item:set_tier(tier) -> nil
```

Sets the tier of the item and performs relevant actions:
* Adds it to the corresponding loot pool (and removes it from its old one).
* Positions the log at the end of the correct tier group when viewing in Logs and Unlockables (if applicable).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `tier`        | number   | The [tier](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#TIER) to set it to.

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")

-- Set the item's tier to uncommon (green)
item:set_tier(Item.TIER.uncommon)
```

<br><br>

<a name="set_loot_tags"></a>
```lua
item:set_loot_tags(...) -> nil
```

Sets the loot tags of the item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number(s) | A variable amount of [loot tags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#LOOT_TAG) to add.

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")

-- Allows the item to spawn from both healing and utility chests
item:set_loot_tags(Item.LOOT_TAG.category_healing, Item.LOOT_TAG.category_utility)
```

<br><br>

<a name="is_unlocked"></a>
```lua
item:is_unlocked() -> bool
```

Returns `true` if the item is unlocked, or has no unlock achievement.

**Parameters:**  
None

<br><br>

<a name="add_achievement"></a>
```lua
item:add_achievement([progress_req], [single_run]) -> nil
```

Creates an achievement for the item.  
The item will be locked until it is completed.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[progress_req]` | number | The amount of progress required to gain the achievement. <br>`1` by default. |
| `[single_run]` | bool | If `true`, progress will reset on a new run. <br>`false` by default. |

<br><br>

<a name="progress_achievement"></a>
```lua
item:progress_achievement([amount]) -> nil
```

Adds progress towards the item's achievement.  
The item will be unlocked when the progress requirement is reached.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[amount]`    | number | The amount of progress to add. <br>`1` by default. |

<br><br>

<a name="toggle_loot"></a>
```lua
item:toggle_loot(enabled) -> nil
```

Toggles whether or not the item can drop as loot.  
It does so by adding/removing from its loot pools.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `enabled`     | bool     | `true` - The item can appear as loot. <br>`false` - The item cannot appear as loot. |

<br><br>

---

## Callbacks

Alternative to [`item:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#add_callback).  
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

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")

item:onPickup(function(actor, stack)
    -- Heals the actor by 10 health on pickup
    actor:heal(10)
end)

item:onAttack(function(actor, damager, stack)
    -- Increases the attack's damage by a flat 10
    damager.damage = damager.damage + 10
end)
```