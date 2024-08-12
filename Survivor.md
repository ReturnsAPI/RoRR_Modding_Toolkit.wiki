This page is a work in progress. If you have any questions about using this, please contact @Miguelito on the modding discord for help.

<br>

This module provides a lot of utility for Survivor/Skill creation, still lacking a lot of features.

## Survivor Creation Process 

### Sprites

These can be imported from the mod's local files or taken directly from the game. You can use the `Resource` module for this. <br>
You will need 3 static sprites :
* A portrait sprite : `68x68` pixels
* A small portrait sprite : `27x27` pixels
* A sprite for each skill (or a sprite sheet) : `24x24` pixels

You will also need **at least** 4 sprite animations (sprite sheets):
* `Idle` animation
* `Walk` animation
* `Jump` animation
* `Death` animation

To set all of these values, use the function [`Survivor.setup_survivor()`](#foo).

## Functions

```lua
Survivor.setup_survivor(namespace, identifier, name, description, end_quote,
                        loadout_sprite, portrait_sprite, portraitsmall_sprite, palette_sprite,
                        walk_sprite, idle_sprite, death_sprite, jump_sprite, jump_peak_sprite, jumpfall_sprite, climb_sprite,
                        colour, cape_array) -> Survivor object, Survivor id
```

This function is supposed to let you set of your survivor's mandatory fields in one go, but might be refactored soon as it is clumsy.

**Parameters:**  
|  **Parameter**      | **Type** | **Description** |
| -------------       | -------- | --------------- |
| namespace           | string   | The `namespace of your survivor`, should be unique to you. |
| identifier          | string   | The `identifier of the survivor` inside of the game. `namespace-identifier` should be unique. |
| name                | string   | The `name of the survivor`, as displayed inside the game. Also sets the uppercase name automatically. |
| description         | string   | The `description of the survivor`, as displayed inside the game. |
| end_quote           | string   | The `quote` displayed at the end of game with this survivor. |
| --------------------|----------|-------------------------------------------|
| loadout_sprite      | number   | The sprite id of your `loadout animation`. The loadout animation plays on the right of the screen when you select a survivor. |
| portrait_sprite     | number   | The sprite id of your `portrait sprite`. The portrait is used in the selection screen.|
| portraitsmall_sprite| number   | The sprite id of your `small portrait sprite`. The small portrait that is shown once you select a survivor.|
| palette_sprite      | number   | The sprite id of your `palette sprite`. **Palettes aren't functional yet in this toolkit, so set it to any other sprite id.** |
| --------------------|----------|-------------------------------------------|
| walk_sprite         | number   | The sprite id of your `walk cycle sprite animation`. |
| idle_sprite         | number   | The sprite id of your `idle cycle sprite animation`. |
| death_sprite        | number   | The sprite id of your `death sprite animation`. |
| jump_sprite         | number   | The sprite id of your `jump sprite animation`. |
| jump_peak_sprite    | number   | The sprite id of your `jump peak sprite animation`. <br> Use `nil` to default to the jump animation.|
| jumpfall_sprite     | number   | The sprite id of your `falling sprite animation`. <br> Use `nil` to default to the jump animation.|
| climb_sprite        | number   | The sprite id of your `climbing sprite animation`. <br> Use `nil` to default to the idle animation.|
| --------------------|----------|-------------------------------------------|
| colour              | table{r,g,b}| Table containing the `rgb values for your survivor's colour`. <br> This colour is used for outlining the skills in the selection menu, as well as the stats screen. |
| cape_array          | table{1,2,3}| Table containing the `x, y and z position of the Prophet's cape` on your survivor.  |

Usage
```lua
MySurvivor, MySurvivor_id = Survivor.setup_survivor(
        "MyNamespace", "My Survivor", "The Survivor", "The Survivor has a deep backstory. <y>Something in yellow.<y>.", "Endquote",
        loadout_sprite, portrait_sprite, portraitsmall_sprite, loadout_sprite,
        walk_sprite, idle_sprite, death_sprite, jump_sprite, jumpfall_sprite, jumpfall_sprite, nil,
        {["r"]=17, ["g"] = 26, ["b"] = 143}, {[1] = 0.0, [2] = -4.0, [3] = 3.0}
    )
```

<br><br>

```lua
Survivor.setup_stats(survivor_id, armor, attack_speed, movement_speed, critical_chance, damage, hp_regen, maxhp, maxbarrier, maxshield, maxhp_cap, jump_force) -> void
```

<br><br>

```lua
Survivor.setup_level_stats(survivor_id, armor_level, attack_speed_level, critical_chance_level, damage_level, hp_regen_level, maxhp_level) -> void
```

<br><br>

```lua
Survivor.setup_skill(skill_ref, name, description, 
            sprite, sprite_subimage,animation, 
            cooldown, damage, is_primary, skill_id)
```

<br><br>

```lua
Survivor.setup_empty_skill(skill_reference)
```
<br><br>

```lua
Survivor.add_callback(Survivor_id, callback_name, func)
```

## Classes 

```lua
survivor_setup.Survivor{

    namespace
    identifier

    token_name
    token_name_upper
    token_description
    token_end_quote
    
    skill_family_z
    skill_family_x
    skill_family_c
    skill_family_v
    skin_family
    all_loadout_families
    all_skill_families

    sprite_loadout
    sprite_title
    sprite_idle
    sprite_portrait
    sprite_portrait_small
    sprite_palette
    sprite_portrait_palette
    sprite_loadout_palette
    sprite_credits
    primary_color
    select_sound_id

    log_id

    achievement_id

    on_init
    on_step
    on_remove

    is_secret

    cape_offset
}
```

```lua
survivor_setup.Skill{
    namespace,
    identifier,
    token_name,
    token_description,
    sprite,
    subimage,
    cooldown,
    damage,
    max_stock,
    start_with_stock,
    auto_restock,
    required_stock,
    require_key_press,
    allow_buffered_input,
    use_delay,
    animation,
    is_utility,
    is_primary,
    required_interrupt_priority,
    hold_facing_direction,
    override_strafe_direction,
    ignore_aim_direction,
    disable_aim_stall,
    does_change_activity_state,
    --callbacks
    on_can_activate,
    on_activate,
    on_step,
    on_equipped,
    on_unequipped,
    
    upgrade_skill
}
```