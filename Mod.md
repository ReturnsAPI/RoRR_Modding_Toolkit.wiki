**Available in v1.1.10**

```lua
Mod.find(mod_id) -> table or nil
```

Returns the `_ENV` table of the specified mod,  
or `nil` if the mod is not loaded.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `mod_id`      | string   | The mod identifier (e.g., `RoRRModdingToolkit-RoRR_Modding_Toolkit`). |