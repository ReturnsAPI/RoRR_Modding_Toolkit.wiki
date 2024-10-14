```lua
Initialize(func, [post]) -> nil
```

Registers a function to be run for one-time initialization of content, called after the game is finished loading.  
This function will not be run again until the game is restarted, even if the mod is hot reloaded.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `func`        | function | The function to register. |
| `[post]`      | bool     | If `true`, this function will run after all mods' initialize (e.g., "post initialize"). |