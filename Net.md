* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#enums)
  * [`Net.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#TYPE)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#static-methods)
  * [`Net.get_type`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#get_type)

<br><br>

---

## Enums

<a name="TYPE"></a>
```lua
Net.TYPE = {
    single      = 0,  -- Offline
    host        = 1,
    client      = 2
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

**Example(s):**
```lua
if Net.get_type() == Net.TYPE.host then
    -- Run host-only code
end
```