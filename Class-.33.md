Contains references to the global class arrays.  

Each reference is wrapped as an [Array object](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array), so you can get/set to them using lua syntax  
(e.g., `Class.ITEM[3].sprite_id = new_sprite` or `Class.ITEM:get(2).sprite_id = new_sprite`).  

Although some may not have a page in the documentation, all of the below have `.find()` and `.wrap()` methods.  
The class names for these are listed on the right (e.g., `State.find()`).  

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