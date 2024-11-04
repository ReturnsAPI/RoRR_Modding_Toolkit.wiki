Contains references to the global class arrays.  

Each reference is wrapped as an [Array object](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Array), so you can get/set to them using lua syntax  
(e.g., `Class.ITEM[3].sprite_id = new_sprite` or `Class.ITEM:get(2).sprite_id = new_sprite`).  

Although some may not have a page in the documentation, all of the below have `.find()` and `.wrap()` methods.  

<br>

```lua
Class.ACHIEVEMENT
Class.ACTOR_SKIN
Class.ACTOR_STATE
Class.ARTIFACT
Class.BUFF
Class.CALLBACK
Class.DIFFICULTY
Class.ELITE
Class.ENDING_TYPE
Class.ENVIRONMENT_LOG
Class.EQUIPMENT
Class.GAME_MODE
Class.INTERACTABLE_CARD
Class.ITEM
Class.ITEM_LOG
Class.MONSTER_CARD
Class.MONSTER_LOG 
Class.SKILL
Class.STAGE
Class.SURVIVOR
Class.SURVIVOR_LOG
```