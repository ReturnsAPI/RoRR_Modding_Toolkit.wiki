## Enums

```lua
Item.TIER = {
    common      = 0,
    uncommon    = 1,
    rare        = 2,
    equipment   = 3,
    boss        = 4,
    special     = 5,
    food        = 6,
    notier      = 7
}
```

```lua
Item.LOOT_TAG = {
    category_damage                 = 1,
    category_healing                = 2,
    category_utility                = 4,
    equipment_blacklist_enigma      = 8,
    equipment_blacklist_chaos       = 16,
    equipment_blacklist_activator   = 32,
    item_blacklist_engi_turrets     = 64,
    item_blacklist_vendor           = 128,
    item_blacklist_infuser          = 256
}
```

```lua
Item.TYPE = {
    all         = 0,
    real        = 1,
    temporary   = 2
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
| [identifier]  | string   | The identifier of the buff. Optional if provided in `namespace` already. |

<br><br>

`Buff.apply(actor, buff, time, [stack])`

Applies a buff to the an actor.  
Applying the same buff while it is already active will set it to the new duration.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The GameMaker instance of the actor. |
| buff          | number    | The buff ID. |
| time          | number    | The duration in frames. |
| [stack]       | number    | The stack count. <br>`1` by default. |

<br><br>

`Buff.get_stack(actor, buff) -> number`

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

`Buff.set_max_stack(buff, max) -> void`

Sets the maximum stack count for a buff.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| buff          | number   | The buff ID.    |
| max           | number   | The maximum stack count. |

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
| "onRemove"   | `actor, stack_count`               | Called when stack(s) are removed. <br>`stack_count` is the amount before removal. |
| "onStep"     | `actor, stack_count`               | Called every frame. |