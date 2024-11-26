* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#enums)
  * [`Buff.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#static-methods)
  * [`Buff.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#new)
  * [`Buff.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#find)
  * [`Buff.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#instance-methods)
  * [`buff:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#add_callback)
  * [`buff:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff-.33#clear_callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Buff.ARRAY = {
    namespace               = 0,
    identifier              = 1,
    show_icon               = 2,
    icon_sprite             = 3,
    icon_subimage           = 4,
    icon_frame_speed        = 5,
    icon_stack_subimage     = 6,
    draw_stack_number       = 7,
    stack_number_col        = 8,
    max_stack               = 9,  -- If this is -1, stacks will operate separately, and on(Post)StatRecalc will not work (for some reason).
    on_apply                = 10,
    on_remove               = 11,
    on_step                 = 12,
    is_timed                = 13,
    is_debuff               = 14,
    client_handles_removal  = 15,
    effect_display          = 16
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Buff.new(namespace, identifier) -> Buff object
```

Creates a new buff with the given namespace and identifier if it does not already exist.  
Returns the new Buff object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the buff. |
| `identifier`  | string   | The identifier for the buff. |

<br><br>

<a name="find"></a>
```lua
Buff.find(namespace, [identifier]) -> Buff object
```

Returns a Buff object of the buff to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the buff is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-wormEye`). |
| `[identifier]` | string  | The identifier of the buff. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Buff.wrap(buff_id) -> Buff object
```

Returns a Buff object from the given buff ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `buff_id`     | number   | The buff ID.    |

<br><br>

---

## Instance Methods

<a name="add_callback"></a>
```lua
buff:add_callback(callback, func) -> nil
```

Registers a callback for the buff.  
Alternatively, you can add callbacks through the `:` syntax (e.g., `buff:onApply`).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
**Callback** |            **Arguments**           | **Description** |
------------ | ---------------------------------- | --------------- |
`onApply` | `actor, stack` | Called when stack(s) are applied. <br>`stack` is the amount after application.
`onRemove` | `actor, stack` | Called when the buff is removed _completely_. <br>`stack` is the amount before removal.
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
`onTransform` | `actor, to, stack` | Called when the actor is transformed into a new actor instance. <br>(e.g., Lemurian rider being dismounted). <br>`to` is the new actor instance. <br>Useful if you need to transfer the buff.

<br><br>

<a name="clear_callbacks"></a>
```lua
buff:clear_callbacks() -> nil
```

Removes all callbacks associated with the buff. 

**Parameters:**  
None