## Functions

`Actor.fire_bullet(actor, x, y, direction, range, damage, [pierce_multiplier], [hit_sprite]) -> struct`

Creates and returns a bullet [damager](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance that owns the damager. |
| x             | number | The x position of the origin. |
| y             | number | The y position of the origin. |
| direction     | number | The angle to fire the bullet in (in degrees). |
| range         | number | The range of the bullet (in pixels). |
| damage        | number | The damage value of the bullet. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| [pierce_multiplier] | number | Remaining damage is multiplied by this value per pierce. <br>Leave as `nil` for no piercing. |
| [hit_sprite]  | sprite | The sprite_index to use at the collision point of the damager. <br>`nil` by default (no sprite). |

<br><br>

`Actor.fire_explosion(actor, x, y, x_radius, y_radius, damage, [stun], [hit_sprite]) -> struct`

Creates and returns an explosion [damager](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance that owns the damager. |
| x             | number | The x position of the origin. |
| y             | number | The y position of the origin. |
| x_radius      | number | The horizontal "radius" of the rectangle hitbox (in pixels). |
| y_radius      | number | The vertical "radius" of the rectangle hitbox (in pixels). |
| damage        | number | The damage value of the explosion. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| [stun]        | number | Stun time for the explosion (in seconds?). <br>Leave as `nil` for no stun. |
| [hit_sprite]  | sprite | The sprite_index to use for each actor hit by the explosion. <br>`nil` by default (no sprite). |

<br><br>

`Actor.damage(actor, source, damage, x, y, [color], [crit_sfx]) -> void`

Deals damage to an actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance to inflict damage on. |
| source        | CInstance | The source instance of the damage. <br>If the player is killed, this actor will appear as the cause of death. <br>Leaving as `nil` will display "???". |
| damage        | number | The damage value of the bullet. <br>This is the actual damage value, and _not_ scaled off of `source`. |
| x             | number | The x position of the actor to damage. <br>(This may be removed in the future if it is not actually needed.) |
| y             | number | The y position of the actor to damage. |
| [color]       | number | The color of the damage number. <br>`16777215` (pure white) by default. |
| [crit_sfx]    | bool   | Whether or not to play the critical hit sound and add an "!" to the damage number. <br>Setting this to `true` will _not_ double `damage` automatically. <br>`false` by default. |

<br><br>

`Actor.heal(actor, amount) -> void`

Heals an actor.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance to heal. |
| amount        | number    | The amount of heal. |

<br><br>

`Actor.add_barrier(actor, amount) -> void`

Adds to an actor's barrier value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance to grant barrier to. |
| amount        | number    | The amount of barrier to grant. |

<br><br>

`Actor.set_barrier(actor, amount) -> void`

Sets an actor's barrier value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance to set the barrier of. |
| amount        | number    | The value to set barrier to. |

<br><br>

`Actor.find_skill_id(namespace, [identifier]) -> number or nil`

Returns the skill ID (number) found in the global `class_skill` array, or `nil` if the skill does not exist.  
**NOTE:** Do not call this very often, or memory usage will go up.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace the skill is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-commandoX`). |
| [identifier]  | string   | The identifier of the skill. <br>Optional if provided in `namespace` already. |

<br><br>

`Actor.add_callback(callback, func, [skill_id]) -> void`

Registers a callback for all actors.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| callback      | string   | The type of callback to register (listed below). |
| func          | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| [skill_id]    | number   | The skill to register for. <br>Used by the `onSkillUse` callback. |

**Callbacks:**  
You can view `damager` variables [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).
| **Callback** |        **Arguments**       | **Description** |
| ------------ | ---------------------------------- | --------------- |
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