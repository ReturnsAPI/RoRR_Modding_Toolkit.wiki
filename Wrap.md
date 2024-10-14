```lua
Wrap.wrap(value) -> RMT object or input value
```

Returns a wrapped RMT object of the given value.  
This only applies to GameMaker Arrays and Instances;  
for anything else, this will simply return the input value back.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       | any      | The value to wrap. |

<br><br>

```lua
Wrap.unwrap(wrapper) -> value
```

Returns the raw `.value` from an RMT object.  
If the input is not an RMT object, this will simply return the input back.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `wrapper`     | table or any | The value to unwrap. |