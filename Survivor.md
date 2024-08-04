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

To set all of these values, use the function `Survivor.setup_survivor()`.

## Functions

```lua
Survivor.setup_survivor(namespace, identifier, name, description, end_quote,
                        loadout_sprite, portrait_sprite, portraitsmall_sprite, palette_sprite,
                        walk_sprite, idle_sprite, death_sprite, jump_sprite, jump_peak_sprite, jumpfall_sprite, climb_sprite,
                        colour, cape_array) -> Survivor object, Survivor id
```

This function is supposed to let you set of your survivor's mandatory fields in one go, but might be refactored soon as it is clumsy.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace of your survivor, should be unique to you. |
| identifier    | string   | The identifier of the survivor inside of the game. `namespace-identifier` should be unique. |
| name          | string   | The name of the survivor, as displayed inside the game. Also sets the uppercase name automatically. |
| description   | string   | The description of the survivor, as displayed inside the game. |
| end_quote     | string   | The quote displayed at the end of game with this survivor. |
| |
| walk_sprite   | number   | The sprite id of your walk cycle sprite |
| walk_sprite   | number   | The sprite id of your walk cycle sprite |




