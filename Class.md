Contains references to the global class arrays.  

Each reference is wrapped as an [Array object](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array), so you can get/set to them using lua syntax  
(e.g., `Class.ITEM[3].sprite_id = new_sprite` or `Class.ITEM:get(2).sprite_id = new_sprite`).  

```lua
Class.ACHIEVEMENT            -- Achievement
Class.ACTOR_SKIN             -- Skin
Class.ACTOR_STATE            -- State
Class.ARTIFACT               -- Artifact
Class.BUFF                   -- Buff
Class.CALLBACK               -- Callback
Class.DIFFICULTY             -- Difficulty
Class.ELITE                  -- Elite
Class.ENDING_TYPE            -- Ending
Class.ENVIRONMENT_LOG        -- Environment_Log
Class.EQUIPMENT              -- Equipment
Class.GAME_MODE              -- Gamemode
Class.INTERACTABLE_CARD      -- Interactable_Card
Class.ITEM                   -- Item
Class.ITEM_LOG               -- Item_Log
Class.MONSTER_CARD           -- Monster_Card
Class.MONSTER_LOG            -- Monster_Log
Class.SKILL                  -- Skill
Class.STAGE                  -- Stage
Class.SURVIVOR               -- Survivor
Class.SURVIVOR_LOG           -- Survivor_Log
```

<br>

---

Each class has `find`, `find_all`, and `wrap` methods.

<br><br>

```lua
<Class>.find(namespace, [identifier]) -> <Class> object
```

Returns a(n) \<Class\> object of the thing to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace to search in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-infusion`). |
| `[identifier]` | string  | The identifier to search for. <br>Optional if provided in `namespace` already. |

<br><br>

```lua
<Class>.find_all([filter], [property]) -> table, bool
```

Returns a table of \<Class\> objects matching the specified filter,  
and a boolean that is `true` if the table is not empty.  
If no filter is specified, returns everything in the class array.  

If left blank, `[property]` defaults to `.namespace`.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[filter]`    |          | The value to filter by. <br>If empty, returns everything. |
| `[property]`  | number   | The class property to check. <br>`<Class>.ARRAY.namespace` by default. |

**Example(s):**
```lua
-- Find all vanilla buffs
local buffs = Buff.find_all("ror")

-- Find all uncommon items
local items = Item.find_all(Item.TIER.uncommon, Item.ARRAY.tier)
```

<br><br>

```lua
<Class>.wrap(value) -> <Class> object
```

Returns a(n) \<Class\> object from the given item ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | number   | The ID to wrap. |