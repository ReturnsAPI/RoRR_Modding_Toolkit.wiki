* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#enums)
  * [`Difficulty.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#static-methods)
  * [`Difficulty.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#new)
  * [`Difficulty.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#find)
  * [`Difficulty.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#instance-methods)
  * [`difficulty:is_active`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#is_active)
  * [`difficulty:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#add_callback)
  * [`difficulty:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#clear_callbacks)
  * [`difficulty:set_text`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_text)
  * [`difficulty:set_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_sprite)
  * [`difficulty:set_primary_color`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_primary_color)
  * [`difficulty:set_sound`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_sound)
  * [`difficulty:set_scaling`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_scaling)
  * [`difficulty:set_monsoon_or_higher`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_monsoon_or_higher)
  * [`difficulty:set_allow_blight_spawns`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#set_allow_blight_spawns)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Difficulty.ARRAY = {
    namespace               = 0,
    identifier              = 1,
    token_name              = 2,
    token_description       = 3,
    sprite_id               = 4,
    sprite_loadout_id       = 5,
    primary_color           = 6,
    sound_id                = 7,
    diff_scale              = 8,
    general_scale           = 9,
    point_scale             = 10,
    is_monsoon_or_higher    = 11,
    allow_blight_spawns     = 12
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Difficulty.new(namespace, identifier) -> Difficulty object
```

Creates a new difficulty with the given namespace and identifier if it does not already exist.  
Returns the new Difficulty object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the difficulty. |
| `identifier`  | string   | The identifier for the difficulty. |

<br><br>

<a name="find"></a>
```lua
Difficulty.find(namespace, [identifier]) -> Difficulty object
```

Returns a Difficulty object of the object to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the difficulty is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-rainstorm`). |
| `[identifier]` | string  | The identifier of the difficulty. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Difficulty.wrap(difficulty_id) -> Difficulty object
```

Returns an Difficulty object from the given difficulty ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `difficulty_id` | number | The difficulty ID.  |

<br><br>

---

## Instance Methods

<a name="is_active"></a>
```lua
difficulty:is_active() -> bool
```

Returns `true` if the difficulty is active in the current run.

**Parameters:**  
None

<br><br>

<a name="add_callback"></a>
```lua
difficulty:add_callback(callback, func) -> nil
```

Registers a callback for the difficulty.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** | **Arguments** | **Description** |
| ------------ | ------------- | --------------- |
| "onActive"   | None          | Called when the difficulty is changed to this one. <br>Called at the start of a run, after stage initialization. |
| "onInactive" | None          | Called when the difficulty is changed to another one. <br>Called at the start of a run, after stage initialization. |
| "onStep"     | None          | Called every frame. |
| "onDraw"     | None          | Called every frame (for drawing). |

<br><br>

<a name="clear_callbacks"></a>
```lua
difficulty:clear_callbacks() -> nil
```

Removes all callbacks associated with the difficulty. 

**Parameters:**  
None

<br><br>

<a name="set_text"></a>
```lua
difficulty:set_text(name, description) -> nil
```

Directly sets the name and description for the difficulty.  
(However, it is recommended to use [language](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Language) files for localization swapping).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `name`        | string   | The name for the difficulty. |
| `description` | string   | The description for the difficulty. |

<br><br>

<a name="set_sprite"></a>
```lua
difficulty:set_sprite(small, large) -> nil
```

Sets the small and large icon sprites.  
These should be spritesheets of 5 images (25px x 19px) and 4 images (50px x 38px) respectively.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `small`       | sprite   | The sprite for the small icon. |
| `large`       | sprite   | The sprite for the large icon. |

<br><br>

<a name="set_primary_color"></a>
```lua
difficulty:set_primary_color(R, [G], [B]) -> nil
difficulty:set_primary_colour(R, [G], [B]) -> nil
```

Sets the difficulty color.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `R`           | number   | The red hex value. <br>You can alternatively supply a color directly (from [Color](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color) or otherwise). |
| `[G]`         | number   | The green hex value. |
| `[B]`         | number   | The blue hex value. |

<br><br>

<a name="set_sound"></a>
```lua
difficulty:set_sound(sound_id) -> nil
```

Sets the difficulty sound effect when selecting it.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `sound_id`    | number   | The ID of the sound asset to use.

<br><br>

<a name="set_scaling"></a>
```lua
difficulty:set_scaling(difficulty, general, point) -> nil
```

Sets the scaling factors for the difficulty.

`diff_scale` - Affects enemy stat scaling. // `0.06 (Drizzle), 0.12 (Rainstorm), 0.16 (Monsoon)`  
`general_scale` - Affects multiple values (timer, costs, stats, etc.) // `1.0 (Drizzle), 2.0 (Rainstorm), 3.0 (Monsoon)`  
`point_scale` - Affects director credit scaling. // `1.0 (Drizzle), 1.0 (Rainstorm), 1.7 (Monsoon)`  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `difficulty`  | number   | Sets `diff_scale`.
| `general`     | number   | Sets `general_scale`.
| `point`       | number   | Sets `point_scale`.

<br><br>

<a name="set_monsoon_or_higher"></a>
```lua
difficulty:set_monsoon_or_higher(monsoon_or_higher) -> nil
```

If `true`, the difficulty will be classified as being at least as hard as Monsoon.  
Affects some achievements.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `monsoon_or_higher` | bool | Sets `monsoon_or_higher`.

<br><br>

<a name="set_allow_blight_spawns"></a>
```lua
difficulty:set_allow_blight_spawns(allow_blight_spawns) -> nil
```

If `true`, Blighted elites will be able to spawn. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `allow_blight_spawns` | bool | Sets `allow_blight_spawns`.

<br><br>

---

## Callbacks

Alternative to [`difficulty:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Difficulty#add_callback).  
(`func` parameters can be found there)    

`difficulty:onActive(func)`  
`difficulty:onInactive(func)`  
`difficulty:onStep(func)`  
`difficulty:onDraw(func)`  