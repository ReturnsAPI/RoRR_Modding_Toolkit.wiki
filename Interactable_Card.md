**Available in v1.1.10**

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Card#enums)
  * [`Interactable_Card.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Card#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Card#static-methods)
  * [`Interactable_Card.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Card#new)
  * [`Interactable_Card.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Card#find)
  * [`Interactable_Card.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Card#wrap)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Interactable_Card.ARRAY = {
    namespace                       = 0,
    identifier                      = 1,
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
Interactable_Card.new(namespace, identifier) -> Interactable_Card object
```

Creates a new interactable card with the given namespace and identifier if it does not already exist.  
Returns the new Interactable_Card object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the card. |
| `identifier`  | string   | The identifier for the card. |

<br><br>

<a name="find"></a>
```lua
Interactable_Card.find(namespace, [identifier]) -> Interactable_Card object
```

Returns an Interactable_Card object of the interactable card to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the card is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-chest1`). |
| `[identifier]` | string  | The identifier of the card. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Interactable_Card.wrap(interactable_card_id) -> Interactable_Card object
```

Returns an Interactable_Card object from the given interactable card ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `interactable_card_id` | number | The card ID.