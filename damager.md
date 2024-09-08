List of variables for attack damagers.

<br>

**`damager` struct:**  
| **Variable** |  **Type**  | **Description** |
| ------------ | ---------- | --------------- |
| attack_flags | number | Bit field for many attack properties (see table below). |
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
| stun | number | The stun value of the damager (in seconds?). <br>Only seems to work for `explosion` damagers, not `bullet`s. <br>Additionally, only works if `proc` is true (for some reason). |
| team | number | The team the damager belongs to. |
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