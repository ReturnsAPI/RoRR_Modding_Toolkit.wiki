* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#static-methods)
  * [`Message.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#get_type)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#instance-methods)
  * [`message:write`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#write)
  * [`message:read`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#read)
  * [`message:send_to_all`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#send_to_all)
  * [`message:send_direct`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#send_direct)
  * [`message:send_exclude`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#send_exclude)
  * [`message:send_to_host`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Message#send_to_host)

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Message.new(packet, [buffer], [locked]) -> Message object
```

Creates and returns a new Message object.  
Called by `packet:message_begin()`.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `packet`      | number   | The packet ID.
| `[buffer]`    | buffer   | The message buffer. <br>If `nil`, `GM._mod_net_message_begin()` is run.
| `[locked]`    | bool     | If `true`, the buffer cannot be written to or sent.

<br><br>

---

## Instance Methods

<a name="write"></a>
```lua
message:write_byte(value)     -> Message object
message:write_string(value)   -> Message object
message:write_instance(value) -> Message object
message:write_short(value)    -> Message object
message:write_ushort(value)   -> Message object
message:write_half(value)     -> Message object
message:write_uhalf(value)    -> Message object
message:write_int(value)      -> Message object
message:write_uint(value)     -> Message object
message:write_float(value)    -> Message object
```

Writes a value to the message buffer.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `value`       |          | The value to write. |

<br><br>

<a name="read"></a>
```lua
message:read_byte()     -> value
message:read_string()   -> string
message:read_instance() -> Instance object
message:read_short()    -> number
message:read_ushort()   -> number
message:read_half()     -> number
message:read_uhalf()    -> number
message:read_int()      -> number
message:read_uint()     -> number
message:read_float()    -> number
```

Reads a value from the message buffer.  
Should be read in the same order as it was written to.

**Parameters:**  
None

<br><br>

<a name="send_to_all"></a>
```lua
message:send_to_all() -> nil
```

**[Host only]**  Sends the message to all clients.  
Sent messages can no longer be written to or re-sent.  

**Parameters:**  
None

<br><br>

<a name="send_direct"></a>
```lua
message:send_direct(specific_player) -> nil
```

**[Host only]**  Sends the message to a specific player.  
Sent messages can no longer be written to or re-sent.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `specific_player` |      | 

<br><br>

<a name="send_exclude"></a>
```lua
message:send_exclude(specific_player) -> nil
```

**[Host only]**  Sends the message to all clients except a specific player.  
Sent messages can no longer be written to or re-sent.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `specific_player` |      | 

<br><br>

<a name="send_to_host"></a>
```lua
message:send_to_host() -> nil
```

**[Client only]**  Sends the message to the host.  
Sent messages can no longer be written to or re-sent.  

**Parameters:**  
None