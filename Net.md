**[!] This class will be changed in the next update.**

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#enums)
  * [`Net.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#TYPE)
  * [`Net.TARGET`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#TARGET)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#static-methods)
  * [`Net.get_type`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#get_type)
  * [`Net.register`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#register)
  * [`Net.send`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#send)

<br><br>

---

## Enums

<a name="TYPE"></a>
```lua
Net.TYPE = {
    single      = 0,
    host        = 1,
    client      = 2
}
```

<a name="TARGET"></a>
```lua
Net.TARGET = {
    all         = 0,
    only        = 1,
    exclude     = 2
}
```

<br><br>

---

## Static Methods

<a name="get_type"></a>
```lua
Net.get_type() -> number
```

Returns the corresponding [`Net.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#TYPE) based on the current network status.

**Parameters:**  
None

<br><br>

<a name="register"></a>
```lua
Net.register(func_id, func, [replace]) -> nil
```

Registers a function under a provided identifier.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `func_id`     | string   | The identifier to register under. |
| `func`        | function | The function to register. |
| `[replace]`   | bool     | Whether to replace an existing function with the same identifier. <br>`false` by default. |

<br><br>

<a name="send"></a>
```lua
Net.send(func_id, target, player_name, ...) -> nil
```

Sends a signal to other players to call a function with the given arguments.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `func_id`     | string   | The registered function to call. |
| `target`      | number   | The [`Net.TARGET`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#TARGET) for the signal. <br>`all` by default. |
| `player_name` | string   | The name of the player to include/exclude. <br>Provide `nil` if target is `all`. |
| `...`         | bool, number, string, table | A variable amount of arguments to send. <br>These will be passed into the function when called. |