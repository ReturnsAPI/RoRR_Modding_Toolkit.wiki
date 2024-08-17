## Enums

```lua
Buff.PROPERTY = {
    show_icon               = 2,
    icon_sprite             = 3,
    icon_subimage           = 4,
    icon_frame_speed        = 5,
    icon_stack_subimage     = 6,
    draw_stack_number       = 7,
    stack_number_col        = 8,
    max_stack               = 9,
    is_timed                = 13,
    is_debuff               = 14,
    client_handles_removal  = 15
}
```

<br><br>

## General Functions

`Buff.find(namespace, [identifier]) -> number or nil`

Returns the buff ID (number) found in the global `class_buff` array, or `nil` if the buff does not exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace the buff is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-wormEye`). |
| [identifier]  | string   | The identifier of the buff. <br>Optional if provided in `namespace` already. |

<br><br>

`Buff.apply(actor, buff, time, [stack]) -> void`

Applies a buff to an actor.  
Applying the same buff while it is already active will set it to the new duration _if it is higher_, but will _not_ call "onApply" again.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The GameMaker instance of the actor. |
| buff          | number    | The buff ID. |
| time          | number    | The duration in frames. |
| [stack]       | number    | The number of stacks to add. <br>`1` by default. |

<br><br>

`Buff.remove(actor, buff, [stack]) -> void`

Removes a buff from an actor.  
Can specify to remove a certain number of stacks.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The GameMaker instance of the actor. |
| buff          | number    | The buff ID. |
| [stack]       | number    | The number of stacks to remove. <br>Removes all by default. |

<br><br>

`Buff.get_stack_count(actor, buff) -> number`

Returns the stack count of the specified buff an actor has.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The GameMaker instance of the actor. |
| buff          | number    | The buff ID. |

<br><br>

## Custom Buff Functions

`Buff.create(namespace, identifier) -> number or nil`

Creates a new buff with the given namespace and identifier if it does not already exist.  
Returns the buff ID, or `nil` if the buff already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace for the buff. |
| identifier    | string   | The identifier for the buff. |

<br><br>

`Buff.set_property(buff, property, value) -> void`

Sets a property of the buff to a given value.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| buff          | number   | The buff ID.    |
| property      | number   | The `Buff.PROPERTY` to set. |
| value         | any      | The value to set. |

**Properties:**  
|  **Property**  | **Type** | **Description** |
| -------------- | -------- | --------------- |
| show_icon      | bool     | Whether or not to show the buff icon. <br>`true` by default. |
| icon_sprite    | sprite   | The GameMaker sprite_index. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources). |
| icon_subimage  | number   | The image_index of the sprite to show. <br>`0` by default. |
| icon_frame_speed | number | The speed at which to animate the icon. <br>`0` by default. |
| icon_stack_subimage | number | Whether or not to increase the image_index per stack. <br>`true` by default. |
| draw_stack_number | bool  | Whether or not to display the stack number on the icon. <br>Cannot be `true` if `max_stack` is `-1`. <br>`false` by default. |
| stack_number_col | array  | An array of colors to display the stack number in. <br>This _must_ exist if `draw_stack_number` is `true`. <br>For custom buffs, defaults to a size 1 array with the color `16777215` (pure white). |
| max_stack      | number   | The maximum stack count. <br>Set to `-1` for infinite but separate stacks. <br>`1` by default. |
| is_timed       | bool     | If `false`, the buff will persist until manually removed. <br>`true` by default. |
| is_debuff      | bool     | If `true`, the buff is considered a debuff. <br>`false` by default. |
| client_handles_removal | bool | If `true`, the client handles removal instead of the server. <br>`false` by default. |

<br><br>

`Buff.get_property(buff, property) -> value`

Returns the value of a property of the buff.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| buff          | number   | The buff ID.    |
| property      | number   | The `Buff.PROPERTY` to get. |

<br><br>

`Buff.add_callback(buff, callback, func) -> void`

Registers a callback for a buff.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| buff          | number   | The buff ID.    |
| callback      | string   | The type of callback to register (listed below). |
| func          | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "onApply"    | `actor, stack_count`               | Called when stack(s) are applied. <br>`stack_count` is the amount after application. |
| "onRemove"   | `actor, stack_count`               | Called when the buff is removed completely. <br>`stack_count` is the amount before removal. |
| "onStep"     | `actor, stack_count`               | Called every frame. |
| "onDraw"     | `actor, stack_count`               | Called every frame (for drawing). |
| "onChange"   | `actor, to, stack_count`           | Called when the actor is transformed into a new actor instance. <br>(e.g., Lemurian rider being dismounted). <br>`to` is the new actor instance. |