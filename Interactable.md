**[!] This class will be changed or deprecated at some point in the future.**

Interactable RMT objects are children of [`Object`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#instance-methods) objects, and can use their instance methods,  
as well as getting and setting [`Object.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#ARRAY) values.

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#enums)
  * [`Interactable.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#static-methods)
  * [`Interactable.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#new)
  * [`Interactable.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#instance-methods)
  * [`interactable:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#add_callback)
  * [`interactable:get_card`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#get_card)
  * [`interactable:add_to_stage`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#add_to_stage)

* [**Instance Methods (Interactable Instance)**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#instance-methods-interactable-instance)
  * [`interactable:get_state`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#get_state)
  * [`interactable:set_state`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#set_state)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Interactable.ARRAY = {
    spawn_cost                      = 2,
    spawn_weight                    = 3,
    object_id                       = 4,
    required_tile_space             = 5,
    spawn_with_sacrifice            = 6,
    is_new_interactable             = 7,
    default_spawn_rarity_override   = 8,
    decrease_weight_on_spawn        = 9
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Interactable.new(namespace, identifier) -> Interactable object
```

Creates a new interactable with the given namespace and identifier if it does not already exist.  
Returns the new Interactable object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the interactable. |
| `identifier`  | string   | The identifier for the interactable. |

<br><br>

<a name="wrap"></a>
```lua
Interactable.wrap(interactable_id) -> Interactable object
```

Returns an Interactable object from the given interactable ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `interactable_id` | number | The interactable ID. |

<br><br>

---

## Instance Methods

<a name="add_callback"></a>
```lua
interactable:add_callback(callback, func, [state]) -> nil
```

Registers a callback for the interactable.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#callbacks).  
You can also register [Object callbacks](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#add_callback).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |
| `[state]`     | number   | The state to register. <br>Used by `onStateStep` and `onStateDraw`. |

**Callbacks:**  
You can view `damager` variables [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/damager).
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onActivate" | `interactable, actor`              | Called when an actor activates the interactable. |
| "onStateStep" | `actor`                           | Called every frame while in the specified state. |
| "onStateDraw" | `actor`                           | Called every frame (for drawing) while in the specified state. |

<br><br>

<a name="get_card"></a>
```lua
interactable:get_card() -> Array object, number
```

Returns the Array object of the interactable's card  
and the ID of the card (as found in `Class.INTERACTABLE_CARD`).

**Parameters:**  
None

<br><br>

<a name="add_to_stage"></a>
```lua
interactable:add_to_stage(namespace, [identifier]) -> nil
```

Adds the interactable's card to a stage's card pool.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace of the stage. <br>Alternatively, you can provide both arguments as one (e.g., `ror-desolateForest`). |
| `[identifier]` | string  | The identifier of the stage. <br>Optional if provided in `namespace` already. |

<br><br>

---

## Instance Methods (Interactable Instance)

These are for spawned versions of interactables, which are children of [`Instance`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Instance#instance-methods) and can use their instance methods.  

The "state" referred to below is called `.active` in the GameMaker instance's variables.

<br>

<a name="get_state"></a>
```lua
interactable:get_state() -> number
```

Returns the current state of the interactable.  
The interactable can only be activated if state is `0`.

**Parameters:**  
None

<br><br>

<a name="set_state"></a>
```lua
interactable:set_state(state) -> nil
```

Sets the state of the interactable.  
The interactable can only be activated if state is `0`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `state`       | number   | The state to set. |

<br><br>

---

## Callbacks

Alternative to [`interactable:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable#add_callback).  
(`func` parameters can be found there)  

`interactable:onActivate(func)`  
`interactable:onStateStep(func, state)`  
`interactable:onStateDraw(func, state)`  