List of variables for attack damagers.

<br>

**`damager` struct:**  
| **Variable** |  **Type**  | **Description** |
| ------------ | ---------- | --------------- |
| attack_flags | number | Bit field for many attack properties (see table below). |
| critical | bool | Whether or not the damager is a critical hit. <br>Setting this to `true` does _not_ double damage automatically. |
| damage | number | The actual damage value of the damager. |
| damage_color | number | The color of the damage number. <br>`16777215` is pure white. |
| damage_degrade | number | Remaining damage is reduced by this value as a percentage per pierce. <br>e.g., `0.25` means 25% damage loss per pierce. |
| hit_number | number | The number of targets the damager has hit. <br>Only set `onPostAttack` (for custom items).
| kill_number | number | The number of targets the damager has killed. <br>Only set `onPostAttack` (for custom items).
| knockback_kind | number | `0` - No knockback <br>`1` - Standard <br>`2` - Freeze effect <br>`3` - Different freeze effect <br>`4` - Pull towards
| knockup | number | Causes the target(s) to be knocked upwards.
| parent | CInstance | The parent instance of the damage. <br>May not exist (e.g., if killed). |
| percent_hp | number | The target(s) loses this fraction of their <br>maximum health, between 0 and 1. |
| proc | bool | Whether or not this damager can proc items. |
| stun | number | The stun value of the damager. <br>Only seems to work for `explosion` damagers, not `bullet`s. |
| team | number | The team the damager belongs to. |
| x | number | The x coordinate of the starting position. |
| y | number | The y coordinate of the starting position. |
| add more here later

<br>

**`attack_flags`:**  
Empty Effect spaces mean that the effect is unknown.
| **Flag** | **Effect** |
| -------- | ---------- |
| 1 << 0   | 
| 1 << 1   | Acrid poison
| 1 << 2   | 
| 1 << 3   | Different hit sprite (I don't know which)
| 1 << 4   | Boxing Glove proc
| 1 << 5   | Ukelele proc
| 1 << 6   | Sniper perfect reload bonus damage
| 1 << 7   | Sniper imperfect reload bonus damage
| 1 << 8   | 
| 1 << 9   | 
| 1 << 10  | Generates scrap (Drifter resource)
| 1 << 11  | 
| 1 << 12  | 
| 1 << 13  | 
| 1 << 14  | Commando Wound debuff
| 1 << 15  | 
| 1 << 16  | 
| 1 << 17  | 
| 1 << 18  | 
| 1 << 19  | 
| 1 << 20  | 
| 1 << 21  | Weird version of Shattering Justice debuff
| 1 << 22  | Artificer burn (Flamethrower)
| 1 << 23  | 
| 1 << 24  | Pilot alternate special marking
| 1 << 25  | Pilot upgraded alternate special marking
| 1 << 26  | 
| 1 << 27  | Artificer burn (Chakram)
| 1 << 28 to 63  | 