wip

* [**Tables**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#tables)
  * [`Instance.chests`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#chests)
  * [`Instance.shops`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#shops)
  * [`Instance.teleporters`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#teleporters)
  * [`Instance.projectiles`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#projectiles)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-methods)
  * [`Instance.exists()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-exists)
  * [`Instance.destroy()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#static-destroy)
  * [`Instance.find()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#find)
  * [`Instance.find_all()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#find_all)
  * [`Instance.count()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#count)
  * [`Instance.wrap()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#wrap)
  * [`Instance.wrap_invalid()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#wrap_invalid)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#instance-methods)
  * [`instance:exists()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#exists)
  * [`instance:destroy()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#destroy)
  * [`instance:same()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#same)
  * [`instance:get_data()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#get_data)
  * [`instance:is_colliding()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#is_colliding)
  * [`instance:get_collisions()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#get_collisions)
  * [`instance:draw_collision()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#draw_collisions)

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

<br><br>

---

## Static Methods

<a name="static-exists"></a>
```lua
Instance.exists(inst) -> bool
```

Returns `true` if the instance exists, and `false` otherwise.  
Also exists as an instance method.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `inst`        | Instance or Instance object | The instance to check. |

<br><br>

<a name="static-destroy"></a>
```lua
Instance.destroy(inst) -> void
```

Destroys the specified instance.  
Also exists as an instance method.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `inst`        | Instance or Instance object | The instance to destroy. |

<br><br>

<a name="find"></a>
```lua
Instance.find(...) -> Instance object or nil
```

Returns the first Instance object of the specified object_index(es), or `nil` if none exist. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | number(s), Object object(s), or table | A variable amount of GameMaker object IDs to check. <br>Alternatively, a table containing them can be provided. |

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
| `...`         | number(s), Object object(s), or table | A variable amount of GameMaker object IDs to check. <br>Alternatively, a table containing them can be provided. |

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

Returns an Instance object containing a non-existent instance.

**Parameters:**  
None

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

<a name=""></a>
```lua
actor:get_skill(slot) -> Skill object
```

Returns the Skill object of the currently active skill in the specified slot.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| slot          | number   | The [skill slot](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#SKILL) to check. |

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