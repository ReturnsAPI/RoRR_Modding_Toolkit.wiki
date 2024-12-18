* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#enums)
  * [`Net.TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#TYPE)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#static-methods)
  * [`Net.get_type`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#get_type)
  * [`Net.is_single`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#is_single)
  * [`Net.is_host`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#is_host)
  * [`Net.is_client`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Net#is_client)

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

<br><br>

<a name="is_single"></a>
```lua
Net.is_single() -> bool
```

Returns `true` if in singleplayer.  
Equivalent to `Net.get_type() == Net.TYPE.single`

**Parameters:**  
None

<br><br>

<a name="is_host"></a>
```lua
Net.is_host() -> bool
```

Returns `true` if the host.  
Equivalent to `Net.get_type() == Net.TYPE.host`

**Parameters:**  
None

<br><br>

<a name="is_client"></a>
```lua
Net.is_client() -> bool
```

Returns `true` if a client.  
Equivalent to `Net.get_type() == Net.TYPE.client`

**Parameters:**  
None