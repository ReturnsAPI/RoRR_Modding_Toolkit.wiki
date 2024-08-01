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

## Functions

`Callback.add(callback, id, func, [replace]) -> void`

Registers a function under a callback used by the game.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| callback      | string   | The type of callback to register. |
| id            | string   | The identifier to register under. |
| func          | function | The function to register. <br>The arguments for it should be `(self, other, result, args)`. |
| [replace]     | bool     | Whether to replace an existing function with the same identifier. <br>`false` by default. |