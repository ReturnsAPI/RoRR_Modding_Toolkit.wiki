This is referred to as `attack_info` by the game.  
**[!]** Will be restructured at some point in time.  

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#enums)
  * [`Damager.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#KNOCKBACK_KIND)
  * [`Damager.KNOCKBACK_DIR`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#KNOCKBACK_DIR)
  * [`Damager.TRACER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#TRACER)
  * [`Damager.ATTACK_FLAG`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#ATTACK_FLAG)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#static-methods)
  * [`Damager.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#instance-methods)
  * [`damager:use_raw_damage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#use_raw_damage)
  * [`damager:add_offset`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#add_offset)
  * [`damager:set_color`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#set_color)
  * [`damager:set_critical`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#set_critical)
  * [`damager:set_proc`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#set_proc)
  * [`damager:allow_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#allow_stun)
  * [`damager:get_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#get_stun)
  * [`damager:set_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#set_stun)
  * [`damager:get_attack_flag`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#get_attack_flag)
  * [`damager:set_attack_flags`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#set_attack_flags)

* [**Variables**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#variables)

<br><br>

---

## Enums

<a name="KNOCKBACK_KIND"></a>
```lua
Damager.KNOCKBACK_KIND = {
    none        = 0,
    standard    = 1,
    freeze      = 2,
    deepfreeze  = 3,
    pull        = 4
}
```

<a name="KNOCKBACK_DIR"></a>
```lua
Damager.KNOCKBACK_DIR = {
    left    = -1,
    right   = 1
}
```

<a name="TRACER"></a>
```lua
Damager.TRACER = {
    none                    = 0,
    wispg                   = 1,
    wispg2                  = 2,
    pilot_raid              = 3,
    pilot_raid_boosted      = 4,
    pilot_primary           = 5,
    pilot_primary_strong    = 6,
    pilot_primary_alt       = 7,
    commando1               = 8,
    commando2               = 9,
    commando3               = 10,
    commando3_r             = 11,
    sniper1                 = 12,
    sniper2                 = 13,
    engi_turret             = 14,
    enforcer1               = 15,
    robomando1              = 16,
    robomando2              = 17,
    bandit1                 = 18,
    bandit2                 = 19,
    bandit2_r               = 20,
    bandit3                 = 21,
    bandit3_r               = 22,
    acrid                   = 23,
    no_sparks_on_miss       = 24,
    end_sparks_on_pierce    = 25,
    drill                   = 26,
    player_drone            = 27
}
```

<a name="ATTACK_FLAG"></a>
```lua
Damager.ATTACK_FLAG = {
    cd_reset_on_kill            = (1 << 0),
    inflict_poison_dot          = (1 << 1),
    chef_ignite                 = (1 << 2),
    stun_proc_ef                = (1 << 3),
    knockback_proc_ef           = (1 << 4), 
    spawn_lightning             = (1 << 5),
    sniper_bonus_60             = (1 << 6),
    sniper_bonus_30             = (1 << 7),
    hand_steam_1                = (1 << 8),
    hand_steam_5                = (1 << 9),
    drifter_scrap_bit1          = (1 << 10),
    drifter_scrap_bit2          = (1 << 11),
    drifter_execute             = (1 << 12),
    miner_heat                  = (1 << 13),
    commando_wound              = (1 << 14),
    commando_wound_damage       = (1 << 15),
    gain_skull_on_kill          = (1 << 16),
    gain_skull_boosted          = (1 << 17),
    chef_freeze                 = (1 << 18),
    chef_bigfreeze              = (1 << 19),
    chef_food                   = (1 << 20),
    inflict_armor_strip         = (1 << 21),
    inflict_flame_dot           = (1 << 22),
    merc_afterimage_nodamage    = (1 << 23),
    pilot_raid                  = (1 << 24),
    pilot_raid_boosted          = (1 << 25),
    pilot_mine                  = (1 << 26),
    inflict_arti_flame_dot      = (1 << 27),
    sawmerang                   = (1 << 28),
    force_proc                  = (1 << 29)
}
```

<br><br>

---

## Static Methods

<a name="wrap"></a>
```lua
Damager.wrap(damager) -> Damager object
```

Returns a Damager object from the given damager struct.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `damager`     | struct   | The damager ("attack_info") to wrap. |

<br><br>

---

## Instance Methods

<a name="use_raw_damage"></a>
```lua
damager:use_raw_damage() -> nil
```

If called, the damager's damage will be treated as a raw value, and not as a damage coefficient of the actor.  
(e.g., `1.0` damage will literally deal 1 damage, and not 100% damage.)

**Parameters:**  
None

<br><br>

<a name="add_offset"></a>
```lua
damager:add_offset(offset) -> nil
damager:add_offset(damager, [offset]) -> nil
```

Adds vertical offset to the damage number.  
A positive value means upwards.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `offset`      | number   | The amount of vertical offset to add.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `damager`     | struct   | The damager to base off of.
| `[offset]`    | number   | The amount of vertical offset to add from `damager`'s offset. <br>`10` by default.

<br><br>

<a name="set_color"></a>
```lua
damager:set_color(col) -> nil
damager:set_colour(col) -> nil
```

Sets the color for the damage number.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `col`         | number   | The color to set. |

<br><br>

<a name="set_critical"></a>
```lua
damager:set_critical(bool) -> nil
```

Sets the critical hit state of the damager.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - The attack will be a critical hit. <br>`false` - The attack will not be a critical hit. |

<br><br>

<a name="set_proc"></a>
```lua
damager:set_proc(bool) -> nil
```

Sets whether or not the damager can proc items.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | Allows proc or not. |

<br><br>

<a name="allow_stun"></a>
```lua
damager:allow_stun() -> nil
```

If called, the damager will be able to inflict stun even if `proc` is `false`.  

**Parameters:**  
None

<br><br>

<a name="get_stun"></a>
```lua
damager:get_stun() -> number
```

Returns the stun duration of the damager (in seconds).

**Parameters:**  
None

<br><br>

<a name="set_stun"></a>
```lua
damager:set_stun(seconds, [knockback_dir], [knockback_kind]) -> nil
```

Sets the stun duration of the damager (in seconds).  
This also calls `damager:allow_stun` automatically.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `seconds`     | number   | The duration to set (in seconds). |
| `[knockback_dir]` | number | The [`Damager.KNOCKBACK_DIR`ection](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#KNOCKBACK_DIR) of the stun. |
| `[knockback_kind]` | number | The [`Damager.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#KNOCKBACK_KIND) for the stun. |

<br><br>

<a name="get_attack_flag"></a>
```lua
damager:get_attack_flag(flag) -> bool
```

Returns `true` if the attack flag is active, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `flag`        | number   | The [flags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#ATTACK_FLAG) to check. |

<br><br>

<a name="set_attack_flags"></a>
```lua
damager:set_attack_flags(flags, state) -> nil
```

Sets attack flags for the damager. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `flags`       | table    | A table of [flags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Damager#ATTACK_FLAG) to modify. |
| `state`       | bool     | `true` - Enable flags <br>`false` - Disable flags |

<br><br>

---

<a name="variables"></a>
List of variables for attack damagers.

<br>

**`damager` struct:**  
| **Variable** |  **Type**  | **Description** |
| ------------ | ---------- | --------------- |
| attack_flags | number | Bit field for many attack properties (see table below). |
| climb | number | Damage number vertical offset (in pixels). <br>Positive values increase height.
| critical | bool | Whether or not the damager is a critical hit. <br>Setting this to `true` does _not_ double damage automatically. |
| damage | number | The actual damage value of the damager. |
| damage_color | number | The color of the damage number. <br>`16777215` is pure white. |
| damage_degrade | number | Remaining damage is reduced by this value as a percentage per pierce. <br>e.g., `0.25` means 25% damage loss per pierce. <br>Negative values will instead increase damage. <br>e.g., `-0.25` means 25% damage gain per pierce. |
| hit_number | number | The number of targets the damager has hit. <br>Only set `onPostAttack` (for custom items).
| kill_number | number | The number of targets the damager has killed. <br>Only set `onPostAttack` (for custom items).
| knockback_kind | number | `0` - No knockback <br>`1` - Standard <br>`2` - Freeze effect <br>`3` - Different freeze effect <br>`4` - Pull towards
| knockup | number | Causes the target(s) to be knocked upwards.
| parent | CInstance | The parent instance of the damage. <br>May not exist (e.g., if killed). |
| percent_hp | number | The target(s) loses this fraction of their <br>maximum health, between 0 and 1. |
| proc | bool | Whether or not this damager can proc items. |
| stun | number | The stun value of the damager (in increments of 1.5 seconds). <br>Only seems to work for `explosion` damagers, not `bullet`s. <br>Additionally, only works if `proc` is true (for some reason). |
| team | number | The team the damager belongs to. |
| tracer_kind | number | The tracer to use (for bullets; see table below). |
| x | number | The x coordinate of the starting position. |
| y | number | The y coordinate of the starting position. |
| add more here later

<br>

**`attack_flags`:**  
| **Flag** | **Effect** |
| -------- | ---------- |
| 1 << 0   | Reset cooldowns on kill
| 1 << 1   | Acrid poison
| 1 << 2   | CHEF ignite
| 1 << 3   | Concussion Grenade vfx
| 1 << 4   | Boxing Glove proc
| 1 << 5   | Ukelele proc (spawn lightning)
| 1 << 6   | Sniper perfect reload bonus damage (+60%)
| 1 << 7   | Sniper imperfect reload bonus damage (+30%)
| 1 << 8   | `hand_steam_1`
| 1 << 9   | `hand_steam_5`
| 1 << 10  | Generates scrap (Drifter resource)
| 1 << 11  | `drifter_scrap_bit2`
| 1 << 12  | `drifter_execute`
| 1 << 13  | `miner_heat`
| 1 << 14  | Commando Wound debuff
| 1 << 15  | `commando_wound_damage`
| 1 << 16  | `gain_skull_on_kill`
| 1 << 17  | `gain_skull_boosted`
| 1 << 18  | `chef_freeze`
| 1 << 19  | `chef_bigfreeze`
| 1 << 20  | `chef_food`
| 1 << 21  | Weird version of Shattering Justice debuff / `inflict_armor_strip`
| 1 << 22  | Artificer burn (Flamethrower) / `inflict_flame_dot`
| 1 << 23  | `merc_afterimage_nodamage`
| 1 << 24  | Pilot alternate special marking
| 1 << 25  | Pilot upgraded alternate special marking
| 1 << 26  | `pilot_mine`
| 1 << 27  | Artificer burn (Chakram) / `inflict_arti_flame_dot`
| 1 << 28  | `sawmerang`
| 1 << 29  | `force_proc`

<br>

**`tracer_kind`:**  
| **Number** | **Effect** |
| ---------- | ---------- |
| 0 | None
| 1 | wispg
| 2 | wispg2
| 3 | pilot_raid
| 4 | pilot_raid_boosted
| 5 | pilot_primary
| 6 | pilot_primary_strong
| 7 | pilot_primary_alt
| 8 | commando1
| 9 | commando2
| 10 | commando3
| 11 | commando3_r
| 12 | sniper1
| 13 | sniper2
| 14 | engi_turret
| 15 | enforcer1
| 16 | robomando1
| 17 | robomando2
| 18 | bandit1
| 19 | bandit2
| 20 | bandit2_r
| 21 | bandit3
| 22 | bandit3_r
| 23 | acrid
| 24 | no_sparks_on_miss
| 25 | end_sparks_on_pierce
| 26 | drill
| 27 | player_drone