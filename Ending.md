**Available in v1.1.11**

This class is still being figured out, and is just a property wrapper for now.  

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Ending#enums)
  * [`Ending.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Ending#ARRAY)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Ending#static-methods)
  * [`Ending.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Ending#new)
  * [`Ending.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Ending#find)
  * [`Ending.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Ending#wrap)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Ending.ARRAY = {
    namespace                       = 0,
    identifier                      = 1,
    primary_color                   = 2,
    is_victory                      = 3
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Ending.new(namespace, identifier) -> Ending object
```

Creates a new ending with the given namespace and identifier if it does not already exist.  
Returns the new Ending object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the ending. |
| `identifier`  | string   | The identifier for the ending. |

<br><br>

<a name="find"></a>
```lua
Ending.find(namespace, [identifier]) -> Ending object
```

Returns a Ending object of the ending to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the ending is in. <br>Alternatively, you can provide both arguments as one (e.g., `<TO ADD>`). |
| `[identifier]` | string  | The identifier of the ending. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Ending.wrap(ending_id) -> Ending object
```

Returns a Ending object from the given ending ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `ending_id`   | number   | The ending ID.  |