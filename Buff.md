* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#enums)
  * [`Buff.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#static-methods)
  * [`Buff.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#new)
  * [`Buff.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#find)
  * [`Buff.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#instance-methods)
  * [`buff:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#add_callback)
  * [`buff:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#clear_callbacks)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Buff.ARRAY = {
    namespace               = 0,
    identifier              = 1,
    show_icon               = 2,
    icon_sprite             = 3,
    icon_subimage           = 4,
    icon_frame_speed        = 5,
    icon_stack_subimage     = 6,
    draw_stack_number       = 7,
    stack_number_col        = 8,
    max_stack               = 9,  -- If this is -1, stacks will operate separately, and on(Post)StatRecalc will not work (for some reason).
    on_apply                = 10,
    on_remove               = 11,
    on_step                 = 12,
    is_timed                = 13,
    is_debuff               = 14,
    client_handles_removal  = 15,
    effect_display          = 16
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Buff.new(namespace, identifier) -> Buff object
```

Creates a new buff with the given namespace and identifier if it does not already exist.  
Returns the new Buff object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the buff. |
| `identifier`  | string   | The identifier for the buff. |

<br><br>

<a name="find"></a>
```lua
Buff.find(namespace, [identifier]) -> Buff object
```

Returns a Buff object of the buff to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the buff is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-wormEye`). |
| `[identifier]` | string  | The identifier of the buff. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Buff.wrap(buff_id) -> Buff object
```

Returns a Buff object from the given buff ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `buff_id`     | number   | The buff ID.    |

<br><br>

---

## Instance Methods

<a name="add_callback"></a>
```lua
buff:add_callback(callback, func) -> nil
```

Registers a callback for the buff.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onApply"    | `actor, stack_count`               | Called when stack(s) are applied. <br>`stack_count` is the amount after application. |
| "onRemove"   | `actor, stack_count`               | Called when the buff is removed _completely_. <br>`stack_count` is the amount before removal. |
| "onStatRecalc" | `actor, stack_count`             | Called when this actor's stats are recalculated. <br>Use this for buffs that modify stats. |
| "onPostStatRecalc" | `actor, stack_count`         | Called after `onStatRecalc` has been called for all items. <br>Useful for multiplicative stat changes (e.g., Shaped Glass). |
| "onStep"     | `actor, stack_count`               | Called every frame. |
| "onPreDraw"  | `actor, stack_count`               | Called every frame (for drawing). |
| "onDraw"     | `actor, stack_count`               | Called every frame (for drawing). |
| "onChange"   | `actor, to, stack_count`           | Called when the actor is transformed into a new actor instance. <br>(e.g., Lemurian rider being dismounted). <br>`to` is the new actor instance. |

<br><br>

<a name="clear_callbacks"></a>
```lua
buff:clear_callbacks() -> nil
```

Removes all callbacks associated with the buff. 

**Parameters:**  
None

<br><br>

---

## Callbacks

Alternative to [`buff:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Buff#add_callback).  
(`func` parameters can be found there)  

`buff:onApply(func)`  
`buff:onRemove(func)`  
`buff:onStatRecalc(func)`  
`buff:onPostStatRecalc(func)`   
`buff:onStep(func)`  
`buff:onDraw(func)`  
`buff:onChange(func)`  