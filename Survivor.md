This page is a work in progress. If you have any questions about using this, please contact @Umigatari on the modding discord for help.

[Survivor modding guide](https://gitlab.com/DixieDev/rorr-survivor-modding-guide) by DixiE

<br>

## Survivor Creation Process 

### Sprites

These can be imported from the mod's local files or taken directly from the game. You can use the `Resource` module for this. <br>
You will need 3 static sprites :
* A portrait sprite : `204x68` pixels, with a `68x68` portrait, a `41x40` cropped version and a `68x68` locked portrait, like this: <br>
![example sprite from FishMonger](https://github.com/BananaMoray/Fishmonger/blob/main/Sprites/sFishmongerPortrait.png)
* A small portrait sprite : `27x27` pixels
* A sprite for each skill (or a sprite sheet) : `24x24` pixels

## Static Methods

```lua
Survivor.new(namespace, identifier) -> survivor object
```

Creates a new survivor object with the specified namespace and identifier, or returns it if it already exists.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | number   | The `namespace of your survivor`, should be unique to your modding team. |
| identifier    | number   | The `identifier of your survivor`. `namespace-identifier` pairs should be unique. |

<br>

```lua
Survivor.find(namespace, identifier) -> survivor object
```
Returns a survivor object having the specified namespace and identifier or nil if it  doesn't exist.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | number   | The `namespace of the survivor`, should be unique to you. |
| identifier    | number   | The `identifier of the survivor` inside of the game. `namespace-identifier` pairs should be unique. |

<br>

```lua
Survivor.get_callback_count() -> number
```
Returns the total number of callbacks for survivors.

## Instance Methods (called on a Survivor object)

### Callbacks

```lua
survivor:onInit(func) -> nil
```
Registers a function under the OnInit callback of the Survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function you want to be called |

```lua
survivor:onStep(func) -> nil
```
Registers a function under the OnStep callback of the Survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function you want to be called |

```lua
survivor:onRemove(func) -> nil
```
Registers a function under the OnRemove callback of the Survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function you want to be called |

```lua
survivor:clear_callbacks() -> nil
```

Removes all callbacks associated with the Survivor. 


Example use
```lua
my_survivor = Survivor.new("RMT", "my_survivor")

my_survivor:onInit(function (inst)
	-- this code will execute when the player instance is initiliased
	-- inst is the player instance
end)
my_survivor:onStep(function (inst)
	-- this code will execute every frame
	-- inst is the player instance
end)
my_survivor:onRemove(function (inst)
	-- no idea what it does (probably when your survivor is removed)
	-- inst is the player instance
end)
```

---


### Skills

```lua
survivor:add_skill(skill, skill_family_index, achievement[optional]) -> nil
```
Adds the specified `Skill Object` as the next skill for the specified skill family index.  You can  specify an optional achievement object.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| skill         |skill object| A primary skill |
| skill_family_index|number| The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) slot to add it to. |
| achievement   |achievement object| The achievement which will unlock this skill. |

<br>

```lua
survivor:get_skill(skill_family_index, family_index) -> skill object
```
Returns the primary skill at the specified index inside of the skill family for the specified index.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| skill_family_index|number| The [`Skill.SLOT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Skill#SLOT) slot to get from. |
| family_index  | number   | The index of the skill inside of the `primary skill family` |

<br>

```lua
survivor:add_primary(skill, achievement[optional]) -> nil
```
Adds the specified `Skill Object` as the next primary skill. You can  specify an optional achievement object.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| skill         |skill object| A primary skill |
| achievement   |achievement object| The achievement which will unlock this skill. |

<br>

These functions work in the same way as add_primary but for `secondary`, `utility` and `special` skill slots.

```lua
survivor:add_secondary(skill, achievement[optional]) -> nil
survivor:add_utility(skill, achievement[optional]) -> nil
survivor:add_special(skill, achievement[optional]) -> nil
```

<br>

```lua
survivor:get_primary(family_index) -> skill object
```
Returns the primary skill at the specified index inside of the primary skill family.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| family_index  | number   | The index of the skill inside of the `primary skill family` |

These functions work in the same way as get_primary but for `secondary`, `utility` and `special` skill families.

```lua
survivor:get_secondary(family_index) -> skill object
survivor:get_utility(family_index) -> skill object
survivor:get_special(family_index) -> skill object
```

---

### Setting Survivor fields

```lua
survivor:set_animations(sprites) -> nil
```
Sets animations using a sprite table
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| sprites       | lua table| A table containing your survivor's sprites. |

Example usage:
```lua
-- load all of your sprites

-- setting all animations
my_survivor:set_animations({idle = idle_sprite, 
			    walk = walk_sprite, walk_last = walk_last_sprite,
			    jump = jump_sprite, jump_peak = jump_peak_sprite, 
			    fall = fall_sprite, 
			    climb = climb_sprite, climb_hurt = climb_hurt_sprite,
			    death = death_sprite, 
			    decoy = decoy_sprite,
			    drone_idle = drone_idle_sprite, drone_shoot = drone_shoot_sprite})

-- setting only a few animations
my_survivor:set_animations({idle = idle_sprite, walk = walk_sprite, jump = jump_sprite})
```

<br>

```lua
my_survivor:set_primary_color(r,g,b) -> nil
```
Sets the primary color of the survivor. This color is used for outlining the skills in the selection menu, as well as the stats screen.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| r             | number   | Red portion of the color, ranging from 0 to 255  |
| g             | number   | Green portion of the color, ranging from 0 to 255 |
| b             | number   | Blue portion of the color, ranging from 0 to 255 |

<br>

```lua
survivor:set_text(name, description, end_quote) -> nil
```
Sets the text fields of the survivor.  The description allows for color coding.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| name          | string   | The name of the survivor. Automatically gets converted for the uppercase version.  |
| description   | string   | The description of the survivor. |
| end_quote     | string   | The quote that gets displayed at the end of the run. |

Example usage:
```lua
my_survivor:set_text("My Survivor",
		     "My Survivor is an <y>example<w> survivor for this modding toolkit",
		     "My Survivor's ending quote")
```
<br>

```lua
survivor:set_stats_base({maxhp, damage, regen, armor, attack_speed, critical_chance, maxshield}) -> nil
```
Sets the base stats of the survivor.  
These should be encapsulated in a table.  

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| maxhp         | number   | The base max health points of the survivor. <br>`110` by default. |
| damage        | number   | The base damage of the survivor. <br>`12` by default. |
| regen         | number   | The base health regen per frame of the survivor. <br>`0.01` by default. |
| armor         | number   | The base armor of the survivor. <br>`0` by default. |
| attack_speed  | number   | The base attack speed of the survivor. <br>`1.0` by default. |
|critical_chance| number   | The base critical chance of the survivor. <br>`1` by default. |
| maxshield     | number   | The base max shield of the survivor. <br>`0` by default. |

**Example:**
```lua
mySurvivor:set_stats_base({
    maxhp  = 120,
    damage = 14,
    regen  = 0.01
})
```

<br>

```lua
survivor:set_stats_level({maxhp, damage, regen, armor, attack_speed, critical_chance}) -> nil
```
Sets the stats gained on level up of the survivor.  
These should be encapsulated in a table.  

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| maxhp         | number   | Gained max health points on level up. <br>`32` by default. |
| damage        | number   | Gained damage on level up. <br>`3` by default. |
| regen         | number   | Gained health regen per frame on level up. <br>`0.002` by default. |
| armor         | number   | Gained armor on level up. <br>`2` by default. |
| attack_speed  | number   | Gained attack speed on level up. <br>`0` by default. |
|critical_chance| number   | Gained critical chance on level up. <br>`0` by default. |

<br>

```lua
survivor:set_physics_base({hmax, vmax, gravity1, gravity2, accel}) -> nil
```
Sets the base physics properties of the survivor.  
These should be encapsulated in a table.  

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| hmax          | number   | The max horizontal speed of the survivor. <br>`2.8` by default. |
| vmax          | number   | The max vertical speed of the survivor. <br>`6.0` by default.  |
| gravity1      | number   | The gravity for a short jump. <br>`0.52` by default. |
| gravity2      | number   | The gravity for a held jump. <br>`0.36` by default. |
| accel         | number   | The acceleration of the survivor, how fast it can reach it's max horizontal/vertical speed. <br>`0.15` by default. |

<br>

```lua
survivor:set_scale(xscale, yscale) -> nil
```
Sets the vertical and horizontal scale of the survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| xscale        | number   | The horizontal scale of the survivor. Default is 1.0 |
| yscale        | number   | The vertical scale of the survivor. Default is 1.0 |

<br>

```lua
survivor:set_cape_offset(xoffset, yoffset, xoffset_rope, yoffset_rope) -> nil
```
Sets the position of the cape on the survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| xoffset        | number   | The x offset of the cape |
| yoffset        | number   | The y offset of the cape |
| xoffset_rope   | number   | The x offset of the cape on a rope, ladder or tree|
| yoffset_rope   | number   | The y offset of the cape on a rope, ladder or tree|

<br>

```lua
survivor:add_skin(name, skin_index, achievement) -> nil
```
Adds a new custom skin for the survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| name        | number   | The name of the skin |
| skin_index  | number   | Index of the skin inside of the palette sprite. Start at `1` for custom skins |
| achievement | achievement object| The achievement which will unlock this skin|


<br>

```lua
my_survivor:set_palettes(palette, portrait_palette, loadout_palette)
```
Sets the color palettes for the survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| palette       | number   | The sprite id of the palette sprite |
|portrait_palette| number  | The sprite id of the portrait palette sprite |
|loadout_palette| number   | The sprite id of the loadout palette sprite |