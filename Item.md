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

## Functions

`Item.find(namespace, identifier) -> number or nil`

Returns the item ID (number) found in the global `class_item` array, or `nil` if the item does not exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace the item is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-infusion`). |
| identifier    | string   | The identifier of the item. Optional if providing in `namespace` already. |

<br><br>

`Item.get_stack_count(actor, item) -> number`

Returns the total number of stacks (both real and temporary) of the specified item an actor has.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The GameMaker instance of the actor. |
| item          | number    | The item ID. |