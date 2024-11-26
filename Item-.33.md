* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#enums)
  * [`Item.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#ARRAY)
  * [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#TIER)
  * [`Item.LOOT_TAG`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#LOOT_TAG)
  * [`Item.STACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#STACK_KIND)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#static-methods)
  * [`Item.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#new)
  * [`Item.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#find)
  * [`Item.find_all`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#find_all)
  * [`Item.get_random`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#get_random)
  * [`Item.spawn_crate`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#spawn_crate)
  * [`Item.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#instance-methods)
  * [`item:create`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#create)
  * [`item:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#add_callback)
  * [`item:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#clear_callbacks)
  * [`item:set_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#set_sprite)
  * [`item:set_tier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#set_tier)
  * [`item:set_loot_tags`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#set_loot_tags)
  * [`item:is_unlocked`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#is_unlocked)
  * [`item:add_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#add_achievement)
  * [`item:progress_achievement`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#progress_achievement)
  * [`item:is_loot`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#is_loot)
  * [`item:toggle_loot`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#toggle_loot)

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

<a name="STACK_KIND"></a>
```lua
Item.STACK_KIND = {
    normal          = 0,
    temporary_blue  = 1,
    temporary_red   = 2,
    any             = 3,
    temporary_any   = 4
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
| `filter`      | string or number | Namespace (e.g., `ror`) or [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#TIER) |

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
| `...`         | number   | A variable amount of [tiers](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#TIER). <br>If unspecified, picks from all items. |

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
| `tier`        | number   | The [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#TIER) of the crate. <br>Determines appearance and default contents.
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
item:add_callback(callback, func) -> nil
```

Registers a callback for the item.  
Alternatively, you can add callbacks through the `:` syntax (e.g., `item:onAcquire`).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
**Callback** |            **Arguments**           | **Description** |
------------ | ---------------------------------- | --------------- |
`onAcquire` | `actor, stack` | Called when a stack is added. <br>`stack` is the amount after pickup.
`onRemove` | `actor, stack` | Called when a stack is removed. <br>`stack` is the amount before removal.
`onPreStep` | `actor, stack` | Called every frame.
`onPostStep` | `actor, stack` | Called every frame.
`onPreDraw` | `actor, stack` | Called every frame (for drawing).
`onPostDraw` | `actor, stack` | Called every frame (for drawing).
`onStatRecalc` | `actor, stack` | Called when this actor's stats are recalculated. <br>Use this to modify stats. |
`onPostStatRecalc` | `actor, stack` | Called after all `onStatRecalc`s have been called. <br>Useful for multiplicative stat changes (e.g., Shaped Glass).
`onAttackCreate` | `actor, stack, attack_info` | Called whenever an attack is created.
`onAttackCreateProc` | `actor, stack, attack_info` | Called whenever a proccing attack is created.
`onAttackHit` | `actor, victim, stack, hit_info` | Called whenever an attack hits a target.
`onAttackHandleEnd` | `actor, stack, attack_info` | Called at the "end" of an attack.
`onAttackHandleEndProc` | `actor, stack, attack_info` | Called at the "end" of a proccing attack.
`onDamageCalculate` | `actor, victim, stack, damage, hit_info` | Called whenever an attack hits a target, before `onHitProc` and `onAttackHit`. <br>**return** a number to modify `damage`. <br>_Technical:_ Pre-hook of `damager_calculate_damage`; `hit_info` is not finalized at this point.
`onDamageCalculateProc` | `actor, victim, stack, damage, hit_info` | Called whenever a proccing attack hits a target, before `onHitProc` and `onAttackHit`. <br>**return** a number to modify `damage`. <br>_Technical:_ Pre-hook of `damager_calculate_damage`; `hit_info` is not finalized at this point.
`onHitProc` | `actor, victim, stack, hit_info` | Called whenever a proccing attack hits a target.
`onKillProc` | `actor, victim, stack` | Called whenever an attack kills a target.
`onDamagedProc` | `actor, attacker, stack, hit_info` | Called when this actor takes damage.
`onDamageBlocked` | `actor, stack, source` | Called when this actor blocks/evades damage. <br>`source` is an Instance object, and has a `.attack_info`.
`onHeal` | `actor, stack, heal_amount` | Called when this actor is healed. <br>**return** a number to modify `heal_amount`. <br>_Technical:_ Pre-hook of `actor_heal_networked`
`onShieldBreak` | `actor, stack` | Called when this actor loses all their shield.
`onInteractableActivate` | `actor, stack, interactable` | Called when this actor uses an interactable.
`onPickupCollected` | `actor, stack, pickup_object` | Called when this actor picks up a dropped item or equipment.
`onPrimaryUse` | `actor, stack, active_skill` | Called whenever the primary skill is used.
`onSecondaryUse` | `actor, stack, active_skill` | Called whenever the secondary skill is used.
`onUtilityUse` | `actor, stack, active_skill` | Called whenever the utility skill is used.
`onSpecialUse` | `actor, stack, active_skill` | Called whenever the special skill is used.
`onEquipmentUse` | `actor, stack, equipment, direction` | Called when this actor uses an equipment item.
`onStageStart` | `actor, stack` | Called upon entering a new stage.

**Example(s):**
```lua
local item = Item.new("myMod", "myItem")

item:add_callback("onAcquire", function(actor, stack)
    -- Heals the actor by 10 health on pickup
    actor:heal(10)
end)

item:onAttackCreateProc(function(actor, stack, attack_info)
    -- Increases skill attack damage by a flat 10
    attack_info:set_damage(attack_info:get_damage_nocrit() + 10)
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
| `tier`        | number   | The [tier](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#TIER) to set it to.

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
| `...`         | number(s) | A variable amount of [`Item.LOOT_TAG`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item-.33#LOOT_TAG)s to add.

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

<a name="is_loot"></a>
```lua
item:is_loot() -> bool
```

Returns `true` if the item is in any loot pool,  
and `false` otherwise. 

**Parameters:**  
None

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