Recreates a custom alarm system, since the GameMaker alarm system is too restrictive in this modding environment.

`Alarm.create(func, time, args) -> nil`

Creates an alarm which will call the given function with custom parameters after a certain amount of frames

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function you want to call|
| time          | number   | The number of frames before the function is called|
| args          | additional arguments of any type | The arguments you want to pass to function|

<br>

Example usage

```lua
local function myFunc(inst, arg2, arg3)
    -- your code here will execute in 10 frames
end

Alarm.create(myFunc, 10, arg2, arg3)
```


