Recreates a custom alarm system, since the GameMaker alarm system is too restrictive in this modding environment.

<br><br>

---

```lua
Alarm.create(func, time, args) -> table
```

Creates an alarm which will call the given function with custom parameters after a certain amount of frames.  
Returns the alarm's table.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `func`        | function | The function you want to call
| `time`        | number   | The number of frames before the function is called
| `args`        | additional arguments of any type | The arguments you want to pass to function

<br>

**Example:**
```lua
local function myFunc(arg1, arg2)
    -- your code here will execute in 10 frames
end

Alarm.create(myFunc, 10, arg1, arg2)
```

<br><br>

```lua
Alarm.destroy(alarm) -> nil
```

Destroys the given alarm.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `alarm`       | table    | The alarm table from `create`.