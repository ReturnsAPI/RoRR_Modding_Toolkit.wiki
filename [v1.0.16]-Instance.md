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

```lua
Instance.projectiles = {
    gm.constants.oJellyMissile,
    gm.constants.oWurmMissile,
    gm.constants.oShamBMissile,
    gm.constants.oTurtleMissile,
    gm.constants.oBrambleBullet,
    gm.constants.oLizardRSpear,
    gm.constants.oEfMissileEnemy,
    gm.constants.oSpiderBulletNoSync, gm.constants.oSpiderBullet,
    gm.constants.oGuardBulletNoSync, gm.constants.oGuardBullet,
    gm.constants.oBugBulletNoSync, gm.constants.oBugBullet,
    gm.constants.oScavengerBulletNoSync, gm.constants.oScavengerBullet
}
```
* These are only the hostile projectiles.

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

<br><br>

`Instance.number(index) -> number`

Returns the instance count of the specified object_index.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| index         | number   | The GameMaker object_index to check. |

<br><br>

`Instance.spawn_crate(x, y, tier, [items], [depth]) -> CInstance`

Spawns a command crate on the ground below the given position.  
The contents of the crate can be replaced with an array of `class_item` IDs.  

In online multiplayer, spawning as host will automatically sync spawning with clients.  
**[ ! ]** Do not manually spawn as client.  

Returns the spawned instance.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| x             | number   | The x position to spawn at. |
| y             | number   | The y position to spawn at. <br>Will spawn on the ground if in the air. |
| tier          | number   | The [`Item.TIER`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item) of the crate. <br>Determines appearance and base item pool. |
| [items]       | table    | The contents to replace the base item pool with. <br>Pass `nil` if you wish to set `depth` only. |
| [depth]       | number   | The depth to spawn the crate at. <br>`0` by default. |