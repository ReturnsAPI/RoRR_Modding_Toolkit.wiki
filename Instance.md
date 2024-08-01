## Tables

```lua
Instance.chests = {
    gm.constants.oChest1, gm.constants.oChest2, gm.constants.oChest5,
    gm.constants.oChestHealing1, gm.constants.oChestDamage1, gm.constants.oChestUtility1,
    gm.constants.oChestHealing2, gm.constants.oChestDamage2, gm.constants.oChestUtility2,
    gm.constants.oGunchest
}
```

```lua
Instance.shops = {
    gm.constants.oShop1, gm.constants.oShop2
}
```

```lua
Instance.teleporters = {
    gm.constants.oTeleporter, gm.constants.oTeleporterEpic
}
```

<br><br>

## Functions

`Instance.exists(inst) -> bool`

Returns `true` if the instance exists, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| inst          | CInstance | The GameMaker instance to check. |

<br><br>

`Instance.find(...) -> CInstance or nil`

Returns the first instance of the specified object_index(es), or `nil` if none exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| ...           | number(s) or table | A variable amount of GameMaker object_indexes to check. <br>Alternatively, a table containing them can be provided. |

<br><br>

`Instance.find_all(...) -> table, bool`

Returns a table of all instances of the specified object_index(es),  
and a boolean that is `true` if the table is _not_ empty, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| ...           | number(s) or table | A variable amount of GameMaker object_indexes to check. <br>Alternatively, a table containing them can be provided. |