* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#enums)
  * [`Attack_Info.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#KNOCKBACK_KIND)
  * [`Attack_Info.KNOCKBACK_DIR`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#KNOCKBACK_DIR)
  * [`Attack_Info.TRACER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#TRACER)
  * [`Attack_Info.ATTACK_FLAG`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#ATTACK_FLAG)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#static-methods)
  * [`Attack_Info.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#instance-methods)
  * [`attack_info:use_raw_damage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#use_raw_damage)
  * [`attack_info:add_climb`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#add_climb)
  * [`attack_info:set_color`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#set_color)
  * [`attack_info:get_damage_nocrit`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#get_damage_nocrit)
  * [`attack_info:set_damage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#set_damage)
  * [`attack_info:set_critical`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#set_critical)
  * [`attack_info:allow_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#allow_stun)
  * [`attack_info:get_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#get_stun)
  * [`attack_info:set_stun`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#set_stun)
  * [`attack_info:get_attack_flag`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#get_attack_flag)
  * [`attack_info:set_attack_flags`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#set_attack_flags)

* [**Variables**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#variables)

<br><br>

---

## Enums

<a name="KNOCKBACK_KIND"></a>
```lua
Attack_Info.KNOCKBACK_KIND = {
    none        = 0,
    standard    = 1,
    freeze      = 2,
    deepfreeze  = 3,
    pull        = 4
}
```

<a name="KNOCKBACK_DIR"></a>
```lua
Attack_Info.KNOCKBACK_DIR = {
    left    = -1,
    right   = 1
}
```

<a name="TRACER"></a>
```lua
Attack_Info.TRACER = {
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
Attack_Info.ATTACK_FLAG = {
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
Attack_Info.wrap(value) -> Attack_Info object
```

Returns an Attack_Info object from the given `attack_info` struct.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | struct   | The `attack_info` struct to wrap. |

<br><br>

---

## Instance Methods

<a name="use_raw_damage"></a>
```lua
attack_info:use_raw_damage() -> nil
```

If called, the attack's damage will be treated as a raw value, and not as a damage coefficient of the actor.  
(e.g., `1.0` damage will literally deal 1 damage, and not 100% damage.)

**Parameters:**  
None

<br><br>

<a name="add_climb"></a>
```lua
attack_info:add_climb(offset) -> nil
attack_info:add_climb(attack_info, [offset]) -> nil
```

Adds vertical offset ("climb") to the damage number.  
A positive value means upwards.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `offset`      | number   | The amount of `climb` to add.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `attack_info` | struct or Attack_Info object | The `attack_info` to base off of.
| `[offset]`    | number   | The amount of `climb` to add from `attack_info`'s `climb`. <br>`10` by default.

<br><br>

<a name="set_color"></a>
```lua
attack_info:set_color(col) -> nil
attack_info:set_colour(col) -> nil
```

Sets the color for the damage number.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `col`         | number   | The color to set. |

<br><br>

<a name="get_damage_nocrit"></a>
```lua
attack_info:get_damage_nocrit(damage) -> nil
```

Returns the damage of the attack (before critical calculation).  

**Parameters:**  
None

<br><br>

<a name="set_damage"></a>
```lua
attack_info:set_damage(damage) -> nil
```

Sets the damage of the attack (before critical calculation).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `damage`      | number   | The damage value to set. |

<br><br>

<a name="set_critical"></a>
```lua
attack_info:set_critical(bool) -> nil
```

Sets the critical hit state of the attack.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - The attack will be a critical hit. <br>`false` - The attack will not be a critical hit. |

<br><br>

<a name="allow_stun"></a>
```lua
attack_info:allow_stun() -> nil
```

If called, the attack will be able to inflict stun even if `proc` is `false`.  

**Parameters:**  
None

<br><br>

<a name="get_stun"></a>
```lua
attack_info:get_stun() -> number
```

Returns the stun duration of the attack (in seconds).

**Parameters:**  
None

<br><br>

<a name="set_stun"></a>
```lua
attack_info:set_stun(seconds, [knockback_dir], [knockback_kind]) -> nil
```

Sets the stun duration of the attack (in seconds).  
This also calls `attack_info:allow_stun` automatically.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `seconds`     | number   | The duration to set (in seconds). |
| `[knockback_dir]` | number | The [`Attack_Info.KNOCKBACK_DIR`ection](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#KNOCKBACK_DIR) of the stun. |
| `[knockback_kind]` | number | The [`Attack_Info.KNOCKBACK_KIND`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#KNOCKBACK_KIND) for the stun. |

<br><br>

<a name="get_attack_flag"></a>
```lua
attack_info:get_attack_flag(flag) -> bool
```

Returns `true` if the attack flag is active, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `flag`        | number   | The [flag](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#ATTACK_FLAG) to check. |

<br><br>

<a name="set_attack_flags"></a>
```lua
attack_info:set_attack_flags(flags, state) -> nil
```

Sets `attack_flags` for the attack.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `flags`       | table    | A table of [flags](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Attack_Info#ATTACK_FLAG) to modify. |
| `state`       | bool     | `true` - Enable flags <br>`false` - Disable flags |

<br><br>

---

<a name="variables"></a>
List of variables in `attack_info` structs.

<br>

**`attack_info` struct:**  
| **Variable** |  **Type**  | **Description** |
| ------------ | ---------- | --------------- |
| attack_flags | number | Bit field for many attack properties (see table below). |
| climb | number | Damage number vertical offset (in pixels). <br>Positive values increase height.
| critical | bool | Whether or not the damager is a critical hit. <br>Setting this to `true` does _not_ double damage automatically. |
| damage | number | The actual damage value of the Attack_Info. |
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