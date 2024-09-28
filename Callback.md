## Enums

```lua
Callback.TYPE
    onLoad, postLoad, onStep, preStep, postStep, 
    onDraw, preHUDDraw, onHUDDraw, postHUDDraw, camera_onViewCameraUpdate, 
    onScreenRefresh, onGameStart, onGameEnd, onDirectorPopulateSpawnArrays, 
    onStageStart, onSecond, onMinute, onAttackCreate, onAttackHit, onAttackHandleStart, 
    onAttackHandleEnd, onDamageBlocked, onEnemyInit, onEliteInit, onDeath, onPlayerInit, onPlayerStep, 
    prePlayerHUDDraw, onPlayerHUDDraw, onPlayerInventoryUpdate, onPlayerDeath, 
    onCheckpointRespawn, onInputPlayerDeviceUpdate, onPickupCollected, onPickupRoll, onEquipmentUse, postEquipmentUse, onInteractableActivate, 
    onHitProc, onDamagedProc, onKillProc, 
    net_message_onReceived, console_onCommand
```

<br><br>

---

## Static Methods

```lua
Callback.add(callback, id, func, [replace]) -> void
```

Registers a function under a callback used by the game.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The `Callback.TYPE` to register. |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it should be `(self, other, result, args)`. |
| `[replace]`   | bool     | Whether to replace an existing function with the same identifier. <br>`false` by default. |

<br><br>

```lua
Callback.add_pre(callback, id, func, [replace]) -> void
```

Registers a function under a callback used by the game.  
This callback executes in a `pre_script_hook`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The `Callback.TYPE` to register. |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it should be `(self, other, result, args)`. |
| `[replace]`   | bool     | Whether to replace an existing function with the same identifier. <br>`false` by default. |

<br><br>

<a name="remove_callback"></a>
```lua
Callback.remove(id) -> void
```

Removes the callback (from both post and pre, if applicable) with the given ID.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback(s) to remove. |