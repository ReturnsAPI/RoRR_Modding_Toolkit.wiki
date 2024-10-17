# Skills


## Skill Object

```lua
Skill Object fields {
    namespace                   -- string
    identifier                  -- string
    token_name                  -- string
    token_description           -- string
    sprite                      -- number (reference id)
    subimage                    -- number
    cooldown                    -- number
    damage                      -- number
    max_stock                   -- number
    start_with_stock            -- bool
    auto_restock                -- bool
    required_stock              -- bool
    require_key_press           -- bool
    allow_buffered_input        -- bool
    use_delay                   -- bool
    animation                   -- number (reference id)
    is_utility                  -- bool
    is_primary                  -- bool
    required_interrupt_priority -- bool
    hold_facing_direction       -- bool
    override_strafe_direction   -- bool
    ignore_aim_direction        -- bool
    disable_aim_stall           -- bool
    does_change_activity_state  -- bool
    on_can_activate             -- callback
    on_activate                 -- callback
    on_step                     -- callback
    on_equipped                 -- callback
    on_unequipped               -- callback
    upgrade_skill               -- upgrade skill
}
```

<a name="SLOT"></a>
```lua
Skill.SLOT = {
    primary     = 0,
    secondary   = 1,
    utility     = 2,
    special     = 3
}
```

## Static Methods


```lua
Skill.new(namespace, identifier) -> skill object
```

Creates a new skill object with the specified namespace and identifier, or returns it if it already exists.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The `namespace of your skill`, should be unique to your modding team. |
| identifier    | string   | The `identifier of your skill`. `namespace-identifier` pairs should be unique. |
| cooldown      | number   | The cooldown of your skill. |
| damage        | number   | The damage of your skill. This is multiplicative with base survivor damage. |
| sprite_id     | number   | The sprite_id of your sprite containing your skill icons. |
|sprite_subimage| number   | The sub_image index for this specific skill's icon. |
| animation     | number   | The `namespace of your skill`, should be unique to your modding team. |
| is_primary    | bool     | If true, the skill doesn't display it's cooldown. |
| is_utility    | bool     | Set this to true for a utility skill. |

<br>

```lua
Skill.newEmpty(namespace, identifier) -> skill object
```
Creates a new empty/unusable skill object, can be used with survivors who have less than 4 skills.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The `namespace of your skill`, should be unique to your modding team. |
| identifier    | string   | The `identifier of your skill`. `namespace-identifier` pairs should be unique. |


<br>

```lua
Skill.find(namespace, identifier)  -> skill object
```

Returns the skill object with the specified namespace and identifier, or nil if it doesn't exist.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace of the skill you are trying to find. |
| identifier    | string   | The identifier of your skill. |

<br>

## Instance Methods (called on a skill object)

### Callbacks

```lua
skill:onCanActivate(func) -> nil
skill:onActivate(func) -> nil
skill:onPreStep(func) -> nil
skill:onPostStep(func) -> nil
skill:onEquipped(func) -> nil
skill:onUnequipped(func) -> nil
```

Adds a function to  the specific callback of the skill.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | This function will be called when the callback is triggered. <br>The arguments for the function are `actor, struct, index`. <br>`struct` in this case is an ActorSkill struct (use `Skill.wrap(struct.skill_id)` to get the Skill object). |

<br>

<a name="clear_callbacks"></a>
```lua
skill:clear_callbacks() -> nil
```

Removes all callbacks associated with the skill. 

<br>

### Skill properties

```lua
skill.set_skill(name, desc, sprite, subimage, damage, cooldown) -> nil
```
Sets the base properties of the skill.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| name          | string   | The display name of the skill. |
| description   | string   | The displayed description of the skill. |
| sprite        | number   | The sprite_id of your sprite containing your skill icons. |
| subimage      | number   | The sub_image index for this specific skill's icon. |
| damage        | number   | The damage multiplier of the skill. |
| cooldown      | number   | The cooldown of the skill (in frames). |

These next 2 function let you set skill properties separately

```lua
skill.set_skill_icon(sprite, subimage) -> nil
skill.set_skill_properties(damage, cooldown) -> nil
```

<br>

```lua
skill.set_skill_stock(max_stock, start_stock, auto_restock, required_stock) -> nil
```
Sets all the stock related properties of the skill.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| max_stock     | number   | The max number of stocks the skill can have.|
| start_stock   | number   | The amount of stock the skill starts with. |
| auto_restock  | boolean  | If this skill can gain stock on it's own. |
|required_stock | boolean  | The amount of stock needed to use the skill. |

<br>

```lua
skill.set_skill_primary() -> nil
```
Sets the skill is_primary property to true and is_utility to false.

<br>

```lua
skill.set_skill_utility() -> nil
```
Sets the skill is_utility property to true and is_primary to false.

<br>

```lua
skill.set_skill_animation(animation) -> nil
```
Sets the animation property for the skill.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| animation     | number   | The sprite_id of the animation. |

<br>

```lua
skill.set_skill_settings(allow_buffered_input, use_delay, required_interrupt_priority,
                         hold_facing_direction, override_strafe_direction, 
                         ignore_aim_direction, disable_aim_stall, 
                         does_change_activity_state) -> nil
```
Sets a bunch of properties.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| allow_buffered_input            | boolean  | If the skill can be buffered. |
| use_delay                       | boolean  | If the skill uses delay. |
| required_interrupt_priority     | boolean  | Not sure what that does. |
| hold_facing_direction           | boolean  | If the skill locks your facing direction. |
| override_strafe_direction       | boolean  | If the skill overrides your strafes direction. |
| ignore_aim_direction            | boolean  | If the aim direction doesn't matter. |
| disable_aim_stall               | boolean  | Not sure what that does. |
| does_change_activity_state      | boolean  | If the skill changes the activity state. <br> Check the `State` section of the wiki. |

<br>

```lua
skill.set_skill_upgrade(upgraded_skill) -> nil
```
Sets the upgraded version of the skill when getting *Ancient Scepter*.
Sets the animation property for the skill.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
|upgraded_skill |skill object| The upgraded skill replacing this skill. |

<br>

```lua
skill:is_unlocked() -> bool
```

Returns `true` if the skill is unlocked, or has no unlock achievement.

**Parameters:**  
None

<br>

```lua
skill:add_achievement([progress_req], [single_run]) -> nil
```

Creates an achievement for the skill.  
The skill will be locked until it is completed.  

NOTE: The skill must be added to the survivor's loadout first.  
(i.e., `Survivor.find(<survivor>):add_skill(skill, <slot>)`)

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[progress_req]` | number | The amount of progress required to gain the achievement. <br>`1` by default. |
| `[single_run]` | bool | If `true`, progress will reset on a new run. <br>`false` by default. |

<br>

```lua
skill:progress_achievement([amount]) -> nil
```

Adds progress towards the skill's achievement.  
The skill will be unlocked when the progress requirement is reached.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[amount]`    | number | The amount of progress to add. <br>`1` by default. |