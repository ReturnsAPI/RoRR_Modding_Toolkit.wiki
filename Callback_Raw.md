These callbacks will return `self, other, result, args` as is (unwrapped) from a `callback_execute` post-hook.

<br><br>

---

## Static Methods

```lua
Callback_Raw.add(callback, id, func) -> nil
```

Registers a function under a callback used by the game.  
Replaces old callback with same ID if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | number or string | The [`Callback.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback#TYPE) to register. <br>e.g., `Callback.TYPE.onDeath` or `"onDeath"` |
| `id`          | string   | The identifier to register under. |
| `func`        | function | The function to register. <br>The arguments for it should be `self, other, result, args`. |

<br><br>

```lua
Callback_Raw.remove(id) -> nil
```

Removes the callback with the given ID.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `id`          | string   | The identifier of the callback(s) to remove. |