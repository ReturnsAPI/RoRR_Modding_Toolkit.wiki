* [**Tables**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#tables)
  * [`Instance.chests`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#chests)
  * [`Instance.shops`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#shops)
  * [`Instance.teleporters`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#teleporters)
  * [`Instance.projectiles`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#projectiles)
  * [`Instance.worm_bodies`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#worm_bodies)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-methods)
  * [`Instance.exists()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-exists)
  * [`Instance.is()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#is)
  * [`Instance.destroy()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-destroy)
  * [`Instance.find()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#find)
  * [`Instance.find_all()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#find_all)
  * [`Instance.count()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#count)
  * [`Instance.get_CInstance()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#get_CInstance)
  * [`Instance.wrap()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#wrap)
  * [`Instance.wrap_invalid()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#wrap_invalid)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#instance-methods)
  * [`instance:exists()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#exists)
  * [`instance:destroy()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#destroy)
  * [`instance:same()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#same)
  * [`instance:get_data()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#get_data)
  * [`instance:is_colliding()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#is_colliding)
  * [`instance:get_collisions()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#get_collisions)
  * [`instance:draw_collision()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#draw_collision)
  * [`instance:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#add_callback)
  * [`instance:remove_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#remove_callback)
  * [`instance:callback_exists()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#callback_exists)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#callbacks)

<br><br>

---

## Tables

<a name="chests"></a>
```lua
Instance.chests = {
    gm.constants.oChest1, gm.constants.oChest2, gm.constants.oChest5,
    gm.constants.oChestHealing1, gm.constants.oChestDamage1, gm.constants.oChestUtility1,
    gm.constants.oChestHealing2, gm.constants.oChestDamage2, gm.constants.oChestUtility2,
    gm.constants.oGunchest
}
```

<a name="shops"></a>
```lua
Instance.shops = {
    gm.constants.oShop1, gm.constants.oShop2
}
```

<a name="teleporters"></a>
```lua
Instance.teleporters = {
    gm.constants.oTeleporter, gm.constants.oTeleporterEpic
}
```

<a name="projectiles"></a>
```lua
-- Hostile projectiles*
Instance.projectiles = {
    gm.constants.oJellyMissile,
    gm.constants.oWurmMissile,
    gm.constants.oShamBMissile,
    gm.constants.oTurtleMissile,
    gm.constants.oBrambleBullet,
    gm.constants.oLizardRSpear,
    gm.constants.oEfMissileEnemy,
    gm.constants.oSpiderBulletNoSync, gm.constants.oSpiderBullet,
    gm.constants.oGuardBulletNoSync, gm.constants.oGuardBullet,
    gm.constants.oBugBulletNoSync, gm.constants.oBugBullet,
    gm.constants.oScavengerBulletNoSync, gm.constants.oScavengerBullet
}
```

<a name="worm_bodies"></a>
```lua
Instance.worm_bodies = {
    gm.constants.oWormBody,
    gm.constants.oWurmBody
}
```

<br><br>

---

## Static Methods

<a name="static-exists"></a>
```lua
Instance.exists(inst) -> bool
```

Returns `true` if the instance exists, and `false` otherwise.  
Also exists as an [instance method](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#exists).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `inst`        | Instance or Instance object | The instance to check. |

**Example(s):**
```lua
local player = Player.get_client()
if Instance.exists(player) then
    -- Run code if the local player exists
end
```

<br><br>

<a name="is"></a>
```lua
Instance.is(value) -> bool
```

Returns `true` if `value` is a `sol.CInstance`, and `false` otherwise.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       |          | The value to check. |

**Example(s):**
```lua
local player = Player.get_client()
if Instance.exists(player) then
    -- Run code if the local player exists
end
```

<br><br>

<a name="static-destroy"></a>
```lua
Instance.destroy(inst) -> nil
```

Destroys the specified instance.  
Also exists as an [instance method](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#destroy).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `inst`        | Instance or Instance object | The instance to destroy. |

**Example(s):**
```lua
local tp = Instance.find(Object.find("ror-teleporter"))
Instance.destroy(tp)    -- Destroys the teleporter
```

<br><br>

<a name="find"></a>
```lua
Instance.find(...) -> Instance object
```

Returns the first Instance object of the specified object_index(es), or an invalid Instance object. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number(s), Object object(s), or table | A variable amount of objects to check. <br>Alternatively, a table containing them can be provided. |

**Example(s):**
```lua
local lem = Instance.find(Object.find("ror-lizard"))    -- Returns an Instance object of the first Lemurian found
local chest = Instance.find(Instance.chests)            -- Returns an Instance object of the first chest found (checks all object_indexes in Instance.chests)

-- If no Lemurian exists
local lem = Instance.find(Object.find("ror-lizard"))    -- Returns an invalid Instance object
log.info(lem:exists())                                  -- false
```

<br><br>

<a name="find_all"></a>
```lua
Instance.find_all(...) -> table, bool
```

Returns a table of all Instance objects of the specified object_index(es),  
and a boolean that is `true` if the table is _not_ empty.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number(s), Object object(s), or table | A variable amount of objects to check. <br>Alternatively, a table containing them can be provided. |

**Example(s):**
```lua
local chests, exist = Instance.find(Instance.chests)    -- Returns a table of Instance objects of all chests, and a bool
if exist then
    -- Run code if at least one chest exists
end
```

<br><br>

<a name="count"></a>
```lua
Instance.count(obj) -> table, bool
```

Returns the instance count of the specified object_index.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `obj`         | number or Object object | The object to check. |

**Example(s):**
```lua
local count = Instance.count(Object.find("ror-golem"))
log.info(count)    -- Prints the number of existing Rock Golems to the terminal
```

<br><br>

<a name="get_CInstance"></a>
```lua
Instance.get_CInstance(id) -> Instance object
```

Returns an Instance object from a numerical instance ID, or an invalid Instance object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id `         | number   | The numerical instance ID. |

<br><br>

<a name="wrap"></a>
```lua
Instance.wrap(inst) -> Instance object
```

Returns an Instance object from the given instance reference.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `inst`        | number   | The instance to wrap. |

<br><br>

<a name="wrap_invalid"></a>
```lua
Instance.wrap_invalid() -> Instance object
```

Returns an Instance object containing a non-existent instance (specifically, the value `-4`).

**Parameters:**  
None

<br><br>

---

## Instance Methods

<a name="exists"></a>
```lua
instance:exists() -> bool
```

Returns `true` if the instance exists, and `false` otherwise.  
Also exists as a [static method](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-exists).  

**Parameters:**  
None

**Example(s):**
```lua
local player = Player.get_client()
if player:exists() then
    -- Run code if the local player exists
end
```

<br><br>

<a name="destroy"></a>
```lua
instance:destroy() -> nil
```

Destroys the instance.  
Also exists as a [static method](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-destroy).  

**Parameters:**  
None

**Example(s):**
```lua
local tp = Instance.find(Object.find("ror-teleporter"))
tp:destroy()    -- Destroys the teleporter
```

<br><br>

<a name="same"></a>
```lua
instance:same(other) -> bool
```

Returns `true` if this instance is the same one as `other`, and `false` otherwise.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `other`       | Instance or Instance object | The other instance to check. |

**Example(s):**
```lua
local player = Player.get_client()
local small_chest = Instance.find(Object.find("ror-chest1"))

log.info(player:same(player))         -- true
log.info(player:same(small_chest))    -- false
```

<br><br>

<a name="get_data"></a>
```lua
instance:get_data([subtable], [mod_id]) -> table
```

Returns a table unique to each GameMaker instance (will be initially empty) and unique to each mod calling this.  
(e.g., Given an instance `inst` and two mods `A` and `B`, `A` calling `inst:get_data()` will return a different table to `B` calling `inst:get_data()`).  

This table is useful for storing lua data (such as tables) in instances, which cannot be done with normal instance variables.  
It is automatically deleted upon the instance's destruction.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[subtable]`  | string   | If specified, returns a table within the main table using `subtable` as an ID. <br>Useful for organization and preventing variable name conflicts within a mod itself. <br>This string can be whatever you wish. |
| `[mod_id]`    | string   | If specified, pulls tables from another mod with the ID `mod_id`. |

**Example(s):**
```lua
local player = Player.get_client()
if player:exists() then
    local playerData = player:get_data()
    playerData.some_variable = 123                -- This variable will remain in the get_data table until the player instance is destroyed
    playerData.some_variable_2 = {1, 2, "three"}

    local pData2 = player:get_data("subtable")    -- This is a different table from playerData; useful for organization
end
```

<br><br>

<a name="is_colliding"></a>
```lua
instance:is_colliding(obj, [x], [y]) -> bool
```

Returns `true` if the instance is colliding with _any_ instance of the specified object_index.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `obj`         | number or Object object | The object to check. |
| `[x]`         | number   | The x position to check at. <br>Uses the instance's current position by default. |
| `[y]`         | number   | The y position to check at. <br>Uses the instance's current position by default. |

**Example(s):**
```lua
local player = Player.get_client()
local obj_lem = Object.find("ror-lizard")

if player:is_colliding(obj_lem) then
    -- Run code if the local player is colliding with any Lemurian
end

if player:is_colliding(obj_lem, 100, 100) then
    -- Run code if the local player is colliding with any Lemurian at position (100, 100)
end
```

<br><br>

<a name="get_collisions"></a>
```lua
instance:get_collisions(...) -> table, bool
```

Returns a table of all Instance objects of the specified object_index(es) that this instance is colliding with,  
and a boolean that is `true` if the table is _not_ empty.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number(s) or Object object(s) | A variable amount of objects to check. <br>Alternatively, a table containing them can be provided. |

**Example(s):**
```lua
local player = Player.get_client()
local obj_lem = Object.find("ror-lizard")

local lems, bool = player:get_collisions(obj_lem)    -- Returns a table of all Lemurians the local player is currently colliding with
if bool then
    -- Run code if colliding with at least one Lemurian
end
```

<br><br>

<a name="draw_collision"></a>
```lua
instance:draw_collision() -> nil
```

Draws this instance's collision box as a white rectangular outline.  
You must place this within a Draw event to work.  

**Parameters:**  
None

<br><br>

<a name="add_callback"></a>
```lua
instance:add_callback(callback, id, func, [skill], [all_damage]) -> nil
```

Registers a callback for the instance.  
Callbacks are removed on the instance's destruction.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| `skill`       | number or Skill object | The skill to register for. <br>Used by the onSkillUse callback. |
| `[all_damage]` | function | Whether or not the callback should also be called by <br>damagers whose `proc` is `false`. <br>Used by `onAttack`, `onPostAttack`, and `onHit`. |

**Instance Callbacks:**  
| **Callback** |        **Arguments**       | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onPreStep"  | `inst`                     | Called every frame (pre-step). |
| "onPostStep" | `inst`                     | Called every frame (post-step). |
| "onDraw"     | `inst`                     | Called every frame (for drawing). |

**Actor-specific Callbacks:**  
`damager` is a [`Damager object`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager).
| **Callback** |        **Arguments**       | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onStatRecalc" | `actor`                  | Called when this actor's stats are recalculated. <br>Use this to modify stats. |
| "onPostStatRecalc" | `actor`              | Called after `onStatRecalc` has been called for all actors. <br>Useful for multiplicative stat changes (e.g., Shaped Glass). |
| "onSkillUse" | `actor`                    | Called whenever the skill passed in `skill_id` is used. |
| "onBasicUse" | `actor`                    | Called whenever the primary skill is used. |
| "onAttack"   | `actor, damager`           | Called whenever an attack damager that can proc is created. |
| "onPostAttack" | `actor, damager`         | Called after an attack damager that can proc finishes. <br>The damager variable `kill_number` is set before this is called. |
| "onHit"      | `actor, victim, damager`   | Called whenever an attack damager that can proc hits a target. |
| "onKill"     | `actor, victim`            | Called when this actor kills a target. |
| "onDamaged"  | `actor, damager`           | Called when this actor takes damage. |
| "onDamageBlocked" | `actor, damager`      | Called when this actor blocks damage. |
| "onHeal"     | `actor, amount`            | Called when this actor is healed.<br>`amount` is the raw heal value. |
| "onShieldBreak" | `actor`                 | Called when this actor loses all their shield. |
| "onInteract" | `actor, interactable`      | Called when this actor uses an interactable. |
| "onEquipmentUse" | `actor, equipment`     | Called when this actor uses an equipment item. |

<br><br>

<a name="remove_callback"></a>
```lua
instance:remove_callback(id) -> nil
```

Removes the callback with the given ID.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback to remove. |

<br><br>

<a name="callback_exists"></a>
```lua
instance:callback_exists(id) -> nil
```

Returns `true` if a callback with that id exists. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback to check. |

<br><br>

---

## Callbacks

Alternative to [`instance:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#add_callback).  
(`func` parameters can be found there)  

`skill` : The skill to check the usage of.  
`all_damage` : If `true`, triggers on damagers whose `proc` is `false`.  

**Instance Callbacks:**  
`instance:onPreStep(id, func)`  
`instance:onPostStep(id, func)`  
`instance:onDraw(id, func)`  

**Actor-specific Callbacks:**  
`actor:onStatRecalc(id, func)`  
`actor:onPostStatRecalc(id, func)`  
`actor:onSkillUse(id, func, skill)`  
`actor:onBasicUse(id, func)`  
`actor:onAttack(id, func, all_damage)`  
`actor:onPostAttack(id, func, all_damage)`  
`actor:onHit(id, func, all_damage)`  
`actor:onKill(id, func)`  
`actor:onDamaged(id, func)`  
`actor:onDamageBlocked(id, func)`  
`actor:onHeal(id, func)`  
`actor:onShieldBreak(id, func)`  
`actor:onInteract(id, func)`  
`actor:onEquipmentUse(id, func)`  