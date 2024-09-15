# Artifact

Utility for creating custom artifacts.


## Artifact Object

```lua
Artifact Object fields {
    namespace,                   -- string
    identifier,                  -- string
    token_name,                  -- string
    token_pickup_name,           -- string
    token_description,           -- string
    loadout_sprite_id,           -- number (id)
    pickup_sprite_id,            -- number (id)
    on_set_active,               -- number (callback id)
    active,                      -- boolean
    achievement_id               -- number (id)
}
```

## Artifact Methods


```lua
Artifact.new(namespace, identifier) -> artifact object or nil
```

Creates a new artifact object with the specified namespace and identifier, or returns it if it already exists.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace of your artifact, should be unique to your modding team. |
| identifier    | string   | The identifier of your artifact. `namespace-identifier` pairs should be unique. |

<br>

```lua
Artifact.find(namespace, identifier) -> artifact object or nil
```
Returns the artifact object with the specified namespace and identifier, or nil if it doesn't exist.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace of the artifact |
| identifier    | string   | The identifier of the artifact |



## Instance methods (called on an existing artifact object)

```lua
artifact:set_text(name, pickup_name, desc) -> nil
```
Sets the text properties of the artifact.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| name          | string   | The name of the artifact |
| pickup_name   | string   | The pickup name of the artifact |
| desc          | string   | The description of the artifact |

<br>

```lua
artifact:set_sprites(loadout, pickup) -> nil
```
Sets the sprites of the artifact.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| loadout       | number   | The sprite id of the loadout sprite (selection menu) |
| pickup        | number   | The sprite id of the pickup sprite |

<br>

```lua
artifact:onSetActive(func) ->  nil
artifact:onStep(func) ->  nil
artifact:preStep(func) ->  nil
artifact:postStep(func) ->  nil
artifact:onDirectorPopulateSpawnArrays(func) ->  nil
artifact:onStageStart(func) ->  nil
artifact:onSecond(func) ->  nil
artifact:onMinute(func) ->  nil
artifact:onAttackCreate(func) ->  nil
artifact:onAttackHit(func) ->  nil
artifact:onAttackHandleStart(func) ->  nil
artifact:onAttackHandleEnd(func) ->  nil
artifact:onDamageBlocked(func) ->  nil
artifact:onEnemyInit(func) ->  nil
artifact:onEliteInit(func) ->  nil
artifact:onDeath(func) ->  nil
artifact:onPlayerInit(func) ->  nil
artifact:onPlayerStep(func) ->  nil
artifact:prePlayerHUDDraw(func) ->  nil
artifact:onPlayerHUDDraw(func) ->  nil
artifact:onPlayerInventoryUpdate(func) ->  nil
artifact:onCheckpointRespawn(func) ->  nil
artifact:onPickupCollected(func) ->  nil
artifact:onPickupRoll(func) ->  nil
artifact:onEquipmentUse(func) ->  nil
artifact:postEquipmentUse(func) ->  nil
artifact:onInteractableActivate(func) ->  nil
artifact:onHitProc(func) ->  nil
artifact:onDamagedProc(func) ->  nil
artifact:onKillProc(func) ->  nil
```
Adds a function call to the specific callback.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function that will get called on callback|