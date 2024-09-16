wip

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#enums)
  * [`Actor.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Actor.KNOCKBACK_KIND)
  * [`Actor.KNOCKBACK_DIR`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Actor.KNOCKBACK_DIR)
  * [`Actor.DAMAGER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item#Actor.DAMAGER)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#static-methods)
  * `Actor.add_callback`

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#instance-methods)
  * `actor:is_grounded`
  * `actor:recalculate_stats`
  * `actor:fire_bullet`
  * `actor:fire_explosion`
  * `actor:take_damage`
  * `actor:heal`
  * `actor:add_barrier`
  * `actor:set_barrier`
  * `actor:is_immune`
  * `actor:set_immune`
  * `actor:remove_immune`
  * `actor:apply_knockback`
  * `actor:kill`
  * `actor:item_give`
  * `actor:item_remove`
  * `actor:item_stack_count`
  * `actor:buff_apply`
  * `actor:buff_remove`
  * `actor:buff_stack_count`
  * `actor:get_skill`

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#callbacks)

<br><br>

---

## Enums

<a name="Actor.KNOCKBACK_KIND"></a>
```lua
Actor.KNOCKBACK_KIND = {
    none        = 0,
    standard    = 1,
    freeze      = 2,
    deepfreeze  = 3,
    pull        = 4
}
```

<a name="Actor.KNOCKBACK_DIR"></a>
```lua
Actor.KNOCKBACK_DIR = {
    left    = -1,
    right   = 1
}
```

<a name="Actor.DAMAGER"></a>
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

<a name="Actor.add_callback"></a>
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
| `skill`       | number or Skill wrapper | The skill to register for. <br>Used by the onSkillUse callback. |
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

<a name="actor:is_grounded"></a>
```lua
actor:is_grounded() -> bool
```

Returns `true` if the actor is touching the ground.

**Parameters:**  
None

<br><br>

---

## Callbacks

Alternative to [`Actor.add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Actor#Actor.add_callback).  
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