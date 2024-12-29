Actor objects are children of [`Instance`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#instance-methods) objects, and can use their instance methods.

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#static-methods)
  * [`Actor.add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#add_callback)
  * [`Actor.remove_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#remove_callback)
  * [`Actor.callback_exists`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#callback_exists)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#instance-methods)
  * [`actor:is_grounded`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#is_grounded)
  * [`actor:fire_bullet`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#fire_bullet)
  * [`actor:fire_explosion`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#fire_explosion)
  * [`actor:fire_explosion_local`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#fire_explosion_local)
  * [`actor:fire_direct`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#fire_direct)
  * [`actor:kill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#kill)
  * [`actor:heal`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#heal)
  * [`actor:add_barrier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#add_barrier)
  * [`actor:set_barrier`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#set_barrier)
  * [`actor:is_immune`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#is_immune)
  * [`actor:set_immune`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#set_immune)
  * [`actor:remove_immune`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#remove_immune)
  * [`actor:apply_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#apply_stun)
  * [`actor:apply_dot`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#apply_dot)
  * [`actor:item_give`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#item_give)
  * [`actor:item_remove`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#item_remove)
  * [`actor:item_stack_count`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#item_stack_count)
  * [`actor:buff_apply`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#buff_apply)
  * [`actor:buff_remove`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#buff_remove)
  * [`actor:buff_stack_count`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#buff_stack_count)
  * [`actor:get_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#get_skill)
  * [`actor:get_default_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#get_default_skill)
  * [`actor:get_active_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#get_active_skill)
  * [`actor:set_default_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#set_default_skill)
  * [`actor:add_skill_override`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#add_skill_override)
  * [`actor:remove_skill_override`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#remove_skill_override)
  * [`actor:refresh_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#refresh_skill)
  * [`actor:freeze_default_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#freeze_default_skill)
  * [`actor:freeze_active_skill`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#freeze_active_skill)
  * [`actor:freeze_other_overrides`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#freeze_other_overrides)
  * [`actor:override_default_skill_cooldown`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#override_default_skill_cooldown)
  * [`actor:override_active_skill_cooldown`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#override_active_skill_cooldown)
  * [`actor:enter_state`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#enter_state)

<br><br>

---

## Static Methods

<a name="add_callback"></a>
```lua
Actor.add_callback(callback, id, func, [skill]) -> nil
```

**[!] If you only need to target a specific instance, add an [Instance callback](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#add_callback) instead.**  
**These callbacks will loop over every actor.**  

**[!!] `onPreStep`, `onPostStep`, `onPreDraw`, and `onPostDraw` can be very laggy.**  
**Try to avoid using them.**

Registers a callback for all actors.  
Alternatively, you can add callbacks through the `:` syntax (e.g., `Actor:onStatRecalc`).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| `[skill]`     | number or Skill object | The skill to register for. <br>Used by the `onSkillUse` callback. |

**Callbacks:**  
**Callback** |            **Arguments**           | **Description** |
------------ | ---------------------------------- | --------------- |
`onPreStep` | `actor` | Called every frame.
`onPostStep` | `actor` | Called every frame.
`onPreDraw` | `actor` | Called every frame (for drawing).
`onPostDraw` | `actor` | Called every frame (for drawing).
`onStatRecalc` | `actor` | Called when this actor's stats are recalculated. <br>Use this to modify stats. |
`onPostStatRecalc` | `actor` | Called after all `onStatRecalc`s have been called. <br>Useful for multiplicative stat changes (e.g., Shaped Glass).
`onAttackCreate` | `actor, attack_info` | Called whenever an attack is created.
`onAttackCreateProc` | `actor, attack_info` | Called whenever a proccing attack is created.
`onAttackHit` | `actor, victim, hit_info` | Called whenever an attack hits a target.
`onAttackHandleEnd` | `actor, attack_info` | Called at the "end" of an attack.
`onAttackHandleEndProc` | `actor, attack_info` | Called at the "end" of a proccing attack.
`onHitProc` | `actor, victim, hit_info` | Called whenever a proccing attack hits a target.
`onKillProc` | `actor, victim` | Called whenever an attack kills a target.
`onDamagedProc` | `actor, attacker, hit_info` | Called when this actor takes damage.
`onDamageBlocked` | `actor, damage` | Called when this actor blocks/evades damage.
`onHeal` | `actor, heal_amount` | Called when this actor is healed. <br>**return** a number to modify `heal_amount`. <br>_Technical:_ Pre-hook of `actor_heal_networked`
`onShieldBreak` | `actor` | Called when this actor loses all their shield.
`onInteractableActivate` | `actor, interactable` | Called when this actor uses an interactable.
`onPickupCollected` | `actor, pickup_instance` | Called when this actor picks up a dropped item or equipment.
`onPrimaryUse` | `actor, active_skill` | Called whenever the primary skill is used.
`onSecondaryUse` | `actor, active_skill` | Called whenever the secondary skill is used.
`onUtilityUse` | `actor, active_skill` | Called whenever the utility skill is used.
`onSpecialUse` | `actor, active_skill` | Called whenever the special skill is used.
`onSkillUse` | `actor, active_skill` | Called whenever a specific skill is used.
`onEquipmentUse` | `actor, equipment, direction` | Called when this actor uses an equipment item.
`onStageStart` | `actor` | Called upon entering a new stage.

<br><br>

<a name="remove_callback"></a>
```lua
Actor.remove_callback(id) -> nil
```

Removes the callback with the given ID.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback to remove. |

<br><br>

<a name="callback_exists"></a>
```lua
Actor.callback_exists(id) -> nil
```

Returns `true` if a callback with that id exists. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback to check. |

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

<a name="fire_bullet"></a>
```lua
actor:fire_bullet(x, y, range, direction, damage, [pierce_multiplier], [hit_sprite], [tracer], [can_proc]) -> Instance object
```

Creates and returns a bullet attack instance.  
- `.attack_info` will return an Attack_Info object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number | The x position of the origin. |
| `y`           | number | The y position of the origin. |
| `range`       | number | The range of the bullet (in pixels). |
| `direction`   | number | The angle to fire the bullet in (in degrees). |
| `damage`      | number | The damage value of the bullet. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| `[pierce_multiplier]` | number | Remaining damage is multiplied by this value per pierce. <br>Leave as `nil` for no piercing. |
| `[hit_sprite]` | sprite | The sprite to use at the collision point of the attack. <br>`nil` by default (no sprite). |
| `[tracer]`    | number | The [`Attack_Info.TRACER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#TRACER) to use. <br>`Attack_Info.TRACER.none` by default. |
| `[can_proc]`  | bool   | If `false`, the attack will not proc. <br>`true` by default. |

<br><br>

<a name="fire_explosion"></a>
```lua
actor:fire_explosion(x, y, width, height, damage, [explosion_sprite], [sparks_sprite], [can_proc]) -> Instance object
```

Creates and returns an explosion attack instance.  
- `.attack_info` will return an Attack_Info object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number | The x position of the origin. |
| `y`           | number | The y position of the origin. |
| `width`       | number | The width of the explosion, centered at `x` (in pixels). |
| `height`      | number | The height of the explosion, centered at `y` (in pixels). |
| `damage`      | number | The damage value of the explosion. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| `[explosion_sprite]` | sprite | The sprite to use for the explosion. <br>`nil` by default (no sprite). |
| `[sparks_sprite]` | sprite | The sprite to use at the collision point of the attack. <br>`nil` by default (no sprite). |
| `[can_proc]`  | bool   | If `false`, the attack will not proc. <br>`true` by default. |

<br><br>

<a name="fire_explosion_local"></a>
```lua
actor:fire_explosion_local(x, y, width, height, damage, [explosion_sprite], [sparks_sprite], [can_proc]) -> Instance object
```

Creates and returns an _unsynced_ explosion attack instance.  
- `.attack_info` will return an Attack_Info object. 

This is used by the game to make some enemy attacks more fair (in terms of network latency).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number | The x position of the origin. |
| `y`           | number | The y position of the origin. |
| `width`       | number | The width of the explosion, centered at `x` (in pixels). |
| `height`      | number | The height of the explosion, centered at `y` (in pixels). |
| `damage`      | number | The damage value of the explosion. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| `[explosion_sprite]` | sprite | The sprite to use for the explosion. <br>`nil` by default (no sprite). |
| `[sparks_sprite]` | sprite | The sprite to use at the collision point of the attack. <br>`nil` by default (no sprite). |
| `[can_proc]`  | bool   | If `false`, the attack will not proc. <br>`true` by default. |

<br><br>

<a name="fire_direct"></a>
```lua
actor:fire_direct(target, damage, [direction], [x], [y], [hit_sprite], [can_proc]) -> Instance object
```

Creates and returns a direct attack instance.  
- `.attack_info` will return an Attack_Info object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `target`      | CInstance or Instance object | The actor to damage. |
| `damage`      | number   | The damage value. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| `[direction]` | number   | The angle of the attack (in degrees). <br>`0` by default (pointing right). |
| `[x]`         | number   | The x position. <br>`target.x` by default. |
| `[y]`         | number   | The y position. <br>`target.y` by default. |
| `[hit_sprite]` | sprite  | The sprite to use at the collision point of the attack. <br>`nil` by default (no sprite). |
| `[can_proc]`  | bool   | If `false`, the attack will not proc. <br>`true` by default. |

<br><br>

<a name="kill"></a>
```lua
actor:kill() -> nil
```

Kills the actor.

**Parameters:**  
None

<br><br>

<a name="heal"></a>
```lua
actor:heal(amount) -> nil
```

Heals the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The amount to heal. |

<br><br>

<a name="add_barrier"></a>
```lua
actor:add_barrier(amount) -> nil
```

Adds to the actor's barrier.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The amount to add. |

<br><br>

<a name="set_barrier"></a>
```lua
actor:set_barrier(amount) -> nil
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
actor:set_immune(amount) -> nil
```

Sets the actor's i-frames.  
Will not set a lower amount than the actor's current i-frames.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `amount`      | number   | The value (in frames) to set to. |

<br><br>

<a name="remove_immune"></a>
```lua
actor:remove_immune() -> nil
```

Removes the actor's invincibility.

**Parameters:**  
None

<br><br>

<a name="apply_stun"></a>
```lua
actor:apply_stun(kind, direction, duration) -> nil
```

Inflicts stun ("knockback") on the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `kind`        | number   | The [`kind`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#KNOCKBACK_KIND) of stun to apply. |
| `direction` | number | The [`knockback direction`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#KNOCKBACK_DIR) of the stun. |
| `duration` | number | The duration of the stun (in seconds). |

<br><br>

<a name="apply_dot"></a>
```lua
actor:apply_dot(damage, source, ticks, rate, [color], [use_raw_damage]) -> nil
```

Inflicts DoT (damage over time) to the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `damage`      | number   | The damage value per tick. <br>Will be treated as a damage coefficient if `source` is not `nil`. |
| `source`      | CInstance or Instance object | The source actor for the damage. <br>Leave as `nil` for no source. |
| `ticks`       | number   | The total number of damage ticks (instances of damage). |
| `rate`        | number   | The number of frames between ticks. <br>E.g., `6` = 10 ticks per second |
| `[color]`     | number   | The color of the damage number. <br>`Color.WHITE` by default. |
| `[use_raw_damage]` | bool | If `true`, `damage` will _not_ be treated as a damage coefficient if `source` is not `nil`. <br>`false` by default. |

<br><br>

<a name="item_give"></a>
```lua
actor:item_give(item, [count], [kind]) -> nil
```

Gives stacks of the specified item to the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item`        | number or Item object | The item to give. |
| `[count]`     | number   | The amount of stacks to give. <br>`1` by default. |
| `[kind]`      | number   | The [kind](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#STACK_KIND) of item to give. <br>`Item.STACK_KIND.normal` by default. |

<br><br>

<a name="item_remove"></a>
```lua
actor:item_remove(item, [count], [kind]) -> nil
```

Removes stacks of the specified item from the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item`        | number or Item object | The item to remove. |
| `[count]`     | number   | The amount of stacks to remove. <br>`1` by default. |
| `[kind]`      | number   | The [kind](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#STACK_KIND) of item to remove. <br>`Item.STACK_KIND.normal` by default. |

<br><br>

<a name="item_stack_count"></a>
```lua
actor:item_stack_count(item, [kind]) -> number
```

Returns the number of stacks of the specified item the actor has.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `item`        | number or Item object | The item to check. |
| `[kind]`      | number   | The [kind](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#STACK_KIND) of item to check. <br>`Item.STACK_KIND.any` by default. |

<br><br>

<a name="buff_apply"></a>
```lua
actor:buff_apply(buff, duration, [count]) -> nil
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
actor:buff_remove(buff, [count]) -> nil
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

<a name="get_default_skill"></a>
```lua
actor:get_default_skill(slot) -> struct
```

Returns the struct of the default skill in the specified slot.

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

<a name="get_active_skill"></a>
```lua
actor:get_active_skill(slot) -> struct
```

Returns the struct of the active skill in the specified slot.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to check. |

<br><br>

<a name="set_default_skill"></a>
```lua
actor:set_default_skill(slot, skill) -> nil
```

Sets the default skill for the specified slot.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to set. |
| `skill`       | number or Skill object | The skill to set. |

<br><br>

<a name="add_skill_override"></a>
```lua
actor:add_skill_override(slot, skill, [priority]) -> nil
```

Adds a skill override.  
If there are no other overrides, replaces `active_skill`.  
Otherwise only replaces if it has the highest priority.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to add to. |
| `skill`       | number or Skill object | The skill to add as an override. |
| `[priority]`  | number   | Higher values take priority over other overrides. <br>`0` by default. |

<br><br>

<a name="remove_skill_override"></a>
```lua
actor:remove_skill_override(slot, skill, [priority]) -> nil
```

Removes a skill override.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to remove from. |
| `skill`       | number or Skill object | The skill to remove from being an override. |
| `[priority]`  | number   | This doesn't seem to be required, but it is an optional argument anyway. |

<br><br>

<a name="refresh_skill"></a>
```lua
actor:refresh_skill(slot) -> nil
```

Instantly removes all cooldown from a skill.  
If the skill has multiple stocks, it will replenish one.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to refresh. |

<br><br>

<a name="freeze_default_skill"></a>
```lua
actor:freeze_default_skill(slot) -> nil
```

Freezes the cooldown of the default skill.  
This must be called _once per frame_.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to freeze. |

<br><br>

<a name="freeze_active_skill"></a>
```lua
actor:freeze_active_skill(slot) -> nil
```

Freezes the cooldown of the active skill.  
This must be called _once per frame_.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to freeze. |

<br><br>

<a name="freeze_other_overrides"></a>
```lua
actor:freeze_other_overrides(slot) -> nil
```

If multiple skill overrides exist for a slot, freezes the cooldowns of all non-active ones.  
This must be called _once per frame_.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to freeze. |

<br><br>

<a name="override_default_skill_cooldown"></a>
```lua
actor:override_default_skill_cooldown(slot, value) -> nil
```

Overrides the cooldown of the default skill.  
Intended to be called once at the start of a cooldown cycle.  
Does nothing if there is no current cooldown.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to override the cooldown of. |
| `value`       | number   | The new cooldown value (in frames). |

<br><br>

<a name="override_active_skill_cooldown"></a>
```lua
actor:override_active_skill_cooldown(slot, value) -> nil
```

Overrides the cooldown of the active skill.  
Intended to be called once at the start of a cooldown cycle.  
Does nothing if there is no current cooldown.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `slot`        | number   | The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) to override the cooldown of. |
| `value`       | number   | The new cooldown value (in frames). |

<br><br>

<a name="enter_state"></a>
```lua
actor:enter_state(state) -> nil
```

Sets a new state for the actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `state`       | number or State object | The [state](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/State) to enter. |