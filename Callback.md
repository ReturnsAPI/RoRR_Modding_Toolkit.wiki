* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#enums)
  * [`Callback.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#TYPE)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#static-methods)
  * [`Callback.add`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#add)
  * [`Callback.remove`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#remove)

<br><br>

---

## Enums

<a name="TYPE"></a>
```lua
Callback.TYPE = {
    onLoad                          = 0,
    postLoad                        = 1,
    onStep                          = 2,
    preStep                         = 3,
    postStep                        = 4,
    onDraw                          = 5,
    preHUDDraw                      = 6,
    onHUDDraw                       = 7,
    postHUDDraw                     = 8,
    camera_onViewCameraUpdate       = 9,
    onScreenRefresh                 = 10,
    onGameStart                     = 11,
    onGameEnd                       = 12,
    onDirectorPopulateSpawnArrays   = 13,
    onStageStart                    = 14,
    onSecond                        = 15,
    onMinute                        = 16,
    onAttackCreate                  = 17,
    onAttackHit                     = 18,
    onAttackHandleStart             = 19,
    onAttackHandleEnd               = 20,
    onDamageBlocked                 = 21,
    onEnemyInit                     = 22,
    onEliteInit                     = 23,
    onDeath                         = 24,
    onPlayerInit                    = 25,
    onPlayerStep                    = 26,
    prePlayerHUDDraw                = 27,
    onPlayerHUDDraw                 = 28,
    onPlayerInventoryUpdate         = 29,
    onPlayerDeath                   = 30,
    onCheckpointRespawn             = 31,
    onInputPlayerDeviceUpdate       = 32,
    onPickupCollected               = 33,
    onPickupRoll                    = 34,
    onEquipmentUse                  = 35,
    postEquipmentUse                = 36,
    onInteractableActivate          = 37,
    onHitProc                       = 38,
    onDamagedProc                   = 39,
    onKillProc                      = 40,
    net_message_onReceived          = 41,
    console_onCommand               = 42
}
```

<br><br>

---

## Static Methods

<a name="add"></a>
```lua
Callback.add(callback, id, func) -> nil
```

Registers a function under a callback used by the game.  
Replaces old callback with same ID if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | number or string | The [`Callback.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#TYPE) to register. <br>e.g., `Callback.TYPE.onDeath` or `"onDeath"` |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
Arguments are listed in order for each callback.  
**[*]** If you figure out what the unknown args are, please ping **@Klehrik**.  
**Callback** | **Arguments**
------------ | -------------
`onLoad` | None
`postLoad` | None
`onStep` | None
`preStep` | None
`postStep` | None
`onDraw` | None
`preHUDDraw` | None
`onHUDDraw` | None
`postHUDDraw` | None
`camera_onViewCameraUpdate` | None
`onScreenRefresh` | None
`onGameStart` | None
`onGameEnd` | None
`onDirectorPopulateSpawnArrays` | None
`onStageStart` | None
`onSecond` | `minute` (number) - Current minute on the timer <br>`second` (number) - Current second on the timer
`onMinute` | `minute` (number) - Current minute on the timer <br>`second` (number) - Current second on the timer
`onAttackCreate` | `attack_info` (Attack_Info)
`onAttackHit` | `hit_info` (Hit_Info)
`onAttackHandleStart` | `attack_info` (Attack_Info)
`onAttackHandleEnd` | `attack_info` (Attack_Info)
`onDamageBlocked` | `player` (Player) <br>`damage_block_type` (??) - Unknown <br>`damage` (number) - Amount of damage blocked
`onEnemyInit` | `actor` (Actor)
`onEliteInit` | `actor` (Actor)
`onDeath` | `actor` (Actor) <br>`out_of_bounds` (bool) - `true` if the actor died by falling out of bounds
`onPlayerInit` | `player` (Player)
`onPlayerStep` | `player` (Player)
`prePlayerHUDDraw` | `player` (Player) <br>`hud_x` (number) <br>`hud_y` (number)
`onPlayerHUDDraw` | `player` (Player) <br>`hud_x` (number) <br>`hud_y` (number)
`onPlayerInventoryUpdate` | `player` (Player)
`onPlayerDeath` | `player` (Player)
`onCheckpointRespawn` | `player` (Player)
`onInputPlayerDeviceUpdate` | `arg1` (number) - Unknown
`onPickupCollected` | `pickup_instance` (Instance) <br>`player` (Player)
`onPickupRoll` | `pickup` (??) - Unknown
`onEquipmentUse` | `player` (Player) <br>`equipment` (Equipment) <br>`embryo` (bool) - Beating Embryo double effect <br>`direction` (number) - Either `1` or `-1`
`postEquipmentUse` | `player` (Player) <br>`equipment` (Equipment) <br>`embryo` (bool) - Beating Embryo double effect <br>`direction` (number) - Either `1` or `-1`
`onInteractableActivate` | `interactable` (Instance) <br>`player` (Player)
`onHitProc` | `actor` (Actor) <br>`victim` (Actor) <br>`hit_info` (Hit_Info)
`onDamagedProc` | `actor` (Actor) <br>`hit_info` (Hit_Info)
`onKillProc` | `victim` (Actor) <br>`actor` (Actor) - The attacking actor
`net_message_onReceived` | `packet` (Packet) <br>`message` (Message) <br>`buffer_pos` (number) <br>`sending_player` (Player)
`console_onCommand` | `string` (String)

<br><br>

<a name="remove"></a>
```lua
Callback.remove(id) -> nil
```

Removes the callback with the given ID.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback(s) to remove. |