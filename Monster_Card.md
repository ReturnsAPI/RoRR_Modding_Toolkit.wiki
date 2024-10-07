**Available in v1.1.10**

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Monster_Card#enums)
  * [`Monster_Card.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Monster_Card#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Monster_Card#static-methods)
  * [`Monster_Card.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Monster_Card#new)
  * [`Monster_Card.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Monster_Card#find)
  * [`Monster_Card.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Monster_Card#wrap)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Monster_Card.ARRAY = {
    namespace                       = 0,
    identifier                      = 1,
    spawn_type                      = 2,
    spawn_cost                      = 3,
    object_id                       = 4,
    is_boss                         = 5,
    is_new_enemy                    = 6,
    elite_list                      = 7,
    can_be_blighted                 = 8
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Monster_Card.new(namespace, identifier) -> Monster_Card object
```

Creates a new monster card with the given namespace and identifier if it does not already exist.  
Returns the new Monster_Card object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the card. |
| `identifier`  | string   | The identifier for the card. |

<br><br>

<a name="find"></a>
```lua
Monster_Card.find(namespace, [identifier]) -> Monster_Card object
```

Returns an Monster_Card object of the monster card to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the card is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-lemurian`). |
| `[identifier]` | string  | The identifier of the card. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Monster_Card.wrap(monster_card_id) -> Monster_Card object
```

Returns an Monster_Card object from the given monster card ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `monster_card_id` | number | The card ID.