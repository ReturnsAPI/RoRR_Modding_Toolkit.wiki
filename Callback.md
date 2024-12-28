this page is currently being edited  
view [Callback_Raw](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback_Raw) page for 1.2.6 callback

## Enums

<a name="TYPE"></a>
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
Callback.add(callback, id, func) -> nil
```

Registers a function under a callback used by the game.  
Replaces old callback with same ID if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The [`Callback.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#TYPE) to register. |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it should be `(self, other, result, args)`. |

<br><br>

```lua
Callback.remove(id) -> nil
```

Removes the callback with the given ID.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback(s) to remove. |