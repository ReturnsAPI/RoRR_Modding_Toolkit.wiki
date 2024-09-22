Actor RMT objects are children of [`Instance`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#instance-methods) objects, and can use their instance methods.

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#enums)
  * [`Actor.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#KNOCKBACK_KIND)
  * [`Actor.KNOCKBACK_DIR`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#KNOCKBACK_DIR)
  * [`Actor.DAMAGER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#DAMAGER)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#static-methods)
  * [`Actor.add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#add_callback)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#instance-methods)
  * [`actor:is_grounded`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#is_grounded)
  * [`actor:recalculate_stats`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#recalculate_stats)
  * [`actor:fire_bullet`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#fire_bullet)
  * [`actor:fire_explosion`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#fire_explosion)
  * [`actor:take_damage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#take_damage)
  * [`actor:kill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#kill)
  * [`actor:heal`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#heal)
  * [`actor:add_barrier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#add_barrier)
  * [`actor:set_barrier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#set_barrier)
  * [`actor:is_immune`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#is_immune)
  * [`actor:set_immune`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#set_immune)
  * [`actor:remove_immune`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#remove_immune)
  * [`actor:apply_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#apply_stun)
  * [`actor:item_give`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#item_give)
  * [`actor:item_remove`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#item_remove)
  * [`actor:item_stack_count`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#item_stack_count)
  * [`actor:buff_apply`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#buff_apply)
  * [`actor:buff_remove`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#buff_remove)
  * [`actor:buff_stack_count`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#buff_stack_count)
  * [`actor:get_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#get_skill)
  * [`actor:get_active_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#get_active_skill)
  * [`actor:default_active_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#default_active_skill)
  * [`actor:enter_state`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#enter_state)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#callbacks)

<br><br>

---

## Enums

<a name="KNOCKBACK_KIND"></a>
```lua
Actor.KNOCKBACK_KIND = {
    none        = 0,
    standard    = 1,
    freeze      = 2,
    deepfreeze  = 3,
    pull        = 4
}
```

<a name="KNOCKBACK_DIR"></a>
```lua
Actor.KNOCKBACK_DIR = {
    left    = -1,
    right   = 1
}
```

<a name="DAMAGER"></a>
```lua
Actor.DAMAGER = {
    no_proc     = 0,
    no_crit     = 1,
    can_proc    = 2,
    can_crit    = 3,
    allow_stun  = 4,
    raw_damage  = 5
}
```

<br><br>

---

## Static Methods

<a name="add_callback"></a>
```lua
Actor.add_callback(callback, func, [skill], [all_damage]) -> void
```

Registers a callback for all actors.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| `skill`       | number or Skill object | The skill to register for. <br>Used by the onSkillUse callback. |
| `[all_damage]` | function | Whether or not the callback should also be called by damagers whose `proc` is `false`. <br>Used by `onAttack`, `onPostAttack`, and `onHit`. |

**Callbacks:**  
You can view `damager` variables [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).
| **Callback** |        **Arguments**       | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onStatRecalc" | `actor, stack_count`     | Called when this actor's stats are recalculated. <br>Use this to modify stats. |
| "onPostStatRecalc" | `actor, stack_count` | Called after `onStatRecalc` has been called for all actors. <br>Useful for multiplicative stat changes (e.g., Shaped Glass). |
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
| "onPreStep"  | `actor`                    | Called every frame (pre-step). |
| "onPostStep" | `actor`                    | Called every frame (post-step). |
| "onDraw"     | `actor`                    | Called every frame (for drawing). |

<br><br>

---

## Instance Methods

<a name="is_grounded"></a>
```lua
actor:is_grounded() -> bool
```

Returns `true` if the actor is touching the ground.

**Parameters:**  
None

<br><br>

<a name="recalculate_stats"></a>
```lua
actor:recalculate_stats() -> void
```

Forces a stat recalculation for the actor.

**Parameters:**  
None

<br><br>

<a name="fire_bullet"></a>
```lua
actor:fire_bullet(x, y, range, direction, damage, pierce_multiplier, stun, color, hit_sprite, flags) -> damager
```

Creates and returns a bullet [damager](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).  
By default, the damager can proc, land critical hits, and allow stun application.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number | The x position of the origin. |
| `y`           | number | The y position of the origin. |
| `range`       | number | The range of the bullet (in pixels). |
| `direction`   | number | The angle to fire the bullet in (in degrees). |
| `damage`      | number | The damage value of the bullet. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. <br>Raw damage instead if the `Actor.DAMAGER.raw_damage` flag is active. |
| `[pierce_multiplier]` | number | Remaining damage is multiplied by this value per pierce. <br>Leave as `nil` for no piercing. |
| `[stun]`      | number | The amount of stun to apply (in increments of 1.5 seconds). |
| `[color]`     | number | The color of the damage number. <br>White by default. |
| `[hit_sprite]` | sprite | The sprite to use at the collision point of the damager. <br>`nil` by default (no sprite). |
| `[flags]`     | table  | A table containing [damager properties](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#DAMAGER) to apply to the damager. |

<br><br>

<a name="fire_explosion"></a>
```lua
actor:fire_explosion(x, y, width, height, damage, stun, color, explosion_sprite, sparks_sprite, flags) -> damager
```

Creates and returns an explosion [damager](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).  
By default, the damager can proc, land critical hits, and allow stun application.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number | The x position of the origin. |
| `y`           | number | The y position of the origin. |
| `width`       | number | The width of the explosion, centered at `x` (in pixels). |
| `height`      | number | The height of the explosion, centered at `y` (in pixels). |
| `damage`      | number | The damage value of the bullet. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. <br>Raw damage instead if the `Actor.DAMAGER.raw_damage` flag is active. |
| `[stun]`      | number | The amount of stun to apply (in increments of 1.5 seconds). |
| `[color]`     | number | The color of the damage number. <br>White by default. |
| `[explosion_sprite]` | sprite | The sprite to use for each actor hit by the explosion. <br>`nil` by default (no sprite). |
| `[sparks_sprite]` | sprite | `nil` by default (no sprite). |
| `[flags]`     | table  | A table containing [damager properties](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#DAMAGER) to apply to the damager. |

<br><br>

<a name="take_damage"></a>
```lua
actor:take_damage(damage, source, color, stun, kb_direction, hit_sprite, flags) -> damager
```

Deals direct damage to the actor from a source, and returns its [damager](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).  
By default, the damager cannot proc, cannot land critical hits, and prevents stun application.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `damage`      | number | The damage value of the bullet. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. <br>Raw damage instead if the `Actor.DAMAGER.raw_damage` flag is active. |
| `[source]`    | CInstance or Instance object | The source of the damage. <br>If `nil`, `source` will be the actor itself. |
| `[color]`     | number | The color of the damage number. <br>White by default. |
| `[stun]`      | number | The amount of stun to apply (in increments of 1.5 seconds). <br>Setting this value will automatically enable the flag `Actor.DAMAGER.allow_stun`. |
| `[kb_direction]` | number | The [knockback direction](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#KNOCKBACK_DIR) of the stun. <br>Leave as `nil` if no stun. |
| `[hit_sprite]` | sprite | The sprite to use at the collision point of the damager. <br>`nil` by default (no sprite). |
| `[flags]`     | table  | A table containing [damager properties](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#DAMAGER) to apply to the damager. |

<br><br>

<a name="kill"></a>
```lua
actor:kill() -> void
```

Kills the actor.

**Parameters:**  
None

<br><br>

<a name="heal"></a>
```lua
actor:heal(amount) -> void
```

Heals the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The amount to heal. |

<br><br>

<a name="add_barrier"></a>
```lua
actor:add_barrier(amount) -> void
```

Adds to the actor's barrier.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The amount to add. |

<br><br>

<a name="set_barrier"></a>
```lua
actor:set_barrier(amount) -> void
```

Sets the actor's barrier.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The value to set to. |

<br><br>

<a name="is_immune"></a>
```lua
actor:is_immune() -> bool
```

Returns `true` if the actor is currently invincible.

**Parameters:**  
None

<br><br>

<a name="set_immune"></a>
```lua
actor:set_immune(amount) -> void
```

Sets the actor's i-frames.  
Will not set a lower amount than the actor's current i-frames.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The value to set to. |

<br><br>

<a name="remove_immune"></a>
```lua
actor:remove_immune() -> void
```

Removes the actor's invincibility.

**Parameters:**  
None

<br><br>

<a name="apply_stun"></a>
```lua
actor:apply_stun(kind, direction, duration) -> void
```

Inflicts stun ("knockback") on the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `kind`        | number   | The [`kind`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#KNOCKBACK_KIND) of stun to apply. |
| `direction` | number | The [knockback direction](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#KNOCKBACK_DIR) of the stun. |
| `duration` | number | The duration of the stun (in seconds). |

<br><br>

<a name="item_give"></a>
```lua
actor:item_give(item, [count], [temp]) -> void
```

Gives stacks of the specified item to the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item`        | number or Item object | The item to give. |
| `[count]`     | number   | The amount of stacks to give. <br>`1` by default. |
| `[temp]`      | bool     | If `true`, temporary items will be given instead. <br>`false` by default. |

<br><br>

<a name="item_remove"></a>
```lua
actor:item_remove(item, [count], [temp]) -> void
```

Removes stacks of the specified item from the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item`        | number or Item object | The item to remove. |
| `[count]`     | number   | The amount of stacks to remove. <br>`1` by default. |
| `[temp]`      | bool     | If `true`, temporary items will be removed instead. <br>`false` by default. |

<br><br>

<a name="item_stack_count"></a>
```lua
actor:item_stack_count(item, [item_type]) -> number
```

Returns the number of stacks of the specified item the actor has.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item`        | number or Item object | The item to check. |
| `[item_type]` | number   | The [type](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Item.TYPE) of item to check. <br>If `nil`, returns the total sum of real and temporary stacks. |

<br><br>

<a name="buff_apply"></a>
```lua
actor:buff_apply(buff, duration, [count]) -> void
```

Applies stacks of the specified buff on the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `buff`        | number or Buff object | The buff to apply. |
| `duration`    | number   | The duration of the buff (in frames). |
| `[count]`     | number   | The amount of stacks to apply. <br>`1` by default. |

<br><br>

<a name="buff_remove"></a>
```lua
actor:buff_remove(buff, [count]) -> void
```

Removes stacks of the specified buff from the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `buff`        | number or Buff object | The buff to remove. |
| `[count]`     | number   | The amount of stacks to remove. <br>`1` by default. |

<br><br>

<a name="buff_stack_count"></a>
```lua
actor:buff_stack_count(buff) -> number
```

Returns the number of stacks of the specified buff the actor has.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `buff`        | number or Buff object | The buff to check. |

<br><br>

<a name="get_skill"></a>
```lua
actor:get_skill(slot) -> Skill object
```

Returns the Skill object of the currently active skill in the specified slot.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to check. |

<br><br>

<a name="get_active_skill"></a>
```lua
actor:get_active_skill(slot) -> struct
```

Returns the struct of the active skill in the specified slot.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to check. |

**Struct fields:**
|       **Field**       | **Type** | **Description** |
| --------------------- | -------- | --------------- |
| animation             | number   | 
| cooldown              | number   | The current cooldown of the skill. <br>Recalculated `onStatRecalc` (presumably).
| cooldown_base         | number   | The original cooldown (before items, etc).
| cooldown_reset_frame  | number   | 
| damage                | number   | The damage coefficient of the skill.
| description           | string   | The translation string for the description (e.g., `skill.banditX.description`).
| disable_stock_regen   | bool     | If `true`, stocks will not regenerate.
| max_stock             | number   | The maximum stock.
| name                  | string   | The translation string for the name (e.g., `skill.banditX.name`).
| skill_id              | number   | The ID of the skill.
| slot_index            | number   | The current [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) of the skill.
| sprite                | sprite   | The sprite to use for the skill icon.
| stock                 | number   | The current stock.
| subimage              | number   | The image_index of the sprite to use.
| use_next_frame        | number   | 

<br><br>

<a name="get_default_skill"></a>
```lua
actor:get_default_skill(slot) -> struct
```

Returns the struct of the default skill in the specified slot.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to check. |

<br><br>

<a name="enter_state"></a>
```lua
actor:enter_state(state) -> void
```

Sets a new state for the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `state`       | number or State object | The [state](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/State) to enter. |

<br><br>

---

## Callbacks

Alternative to [`Actor.add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#add_callback).  
(`func` parameters can be found there)  

`skill` : The skill to check the usage of.  
`all_damage` : If `true`, triggers on damagers whose `proc` is `false`.  

`Actor:onStatRecalc(func)`  
`Actor:onPostStatRecalc(func)`  
`Actor:onSkillUse(func, skill)`  
`Actor:onBasicUse(func)`  
`Actor:onAttack(func, all_damage)`  
`Actor:onPostAttack(func, all_damage)`  
`Actor:onHit(func, all_damage)`  
`Actor:onKill(func)`  
`Actor:onDamaged(func)`  
`Actor:onDamageBlocked(func)`  
`Actor:onHeal(func)`  
`Actor:onShieldBreak(func)`  
`Actor:onInteract(func)`  
`Actor:onEquipmentUse(func)`  
`Actor:onPreStep(func)`  
`Actor:onPostStep(func)`  
`Actor:onDraw(func)`  