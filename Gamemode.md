This class is still being figured out, and is just a property wrapper for now.  
** Removed from sidebar for now.

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Gamemode#enums)
  * [`Gamemode.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Gamemode#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Gamemode#static-methods)
  * [`Gamemode.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Gamemode#new)
  * [`Gamemode.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Gamemode#find)
  * [`Gamemode.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Gamemode#wrap)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Gamemode.ARRAY = {
    namespace                       = 0,
    identifier                      = 1,
    count_normal_unlocks            = 2,
    count_towards_games_played      = 3
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Gamemode.new(namespace, identifier, [count_normal_unlocks], [count_towards_games_played]) -> Gamemode object
```

Creates a new gamemode with the given namespace and identifier if it does not already exist.  
Returns the new Gamemode object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the gamemode. |
| `identifier`  | string   | The identifier for the gamemode. |
| `[count_normal_unlocks]` | bool | |
| `[count_towards_games_played]` | bool | |

<br><br>

<a name="find"></a>
```lua
Gamemode.find(namespace, [identifier]) -> Gamemode object
```

Returns a Gamemode object of the gamemode to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the gamemode is in. <br>Alternatively, you can provide both arguments as one (e.g., `<TO ADD>`). |
| `[identifier]` | string  | The identifier of the gamemode. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Gamemode.wrap(gamemode_id) -> Gamemode object
```

Returns a Gamemode object from the given gamemode ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `gamemode_id` | number   | The gamemode ID. |