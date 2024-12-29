* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Packet#static-methods)
  * [`Packet.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Packet#get_type)
  * [`Packet.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Packet#register)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Packet#instance-methods)
  * [`packet:message_begin`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Packet#message_begin)
  * [`packet:onReceived`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Packet#onReceived)

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Packet.new() -> Packet object
```

Creates and returns a new Packet object.  
**[!]** This should be run during or after Initialize.  

**Parameters:**  
None

<br><br>

<a name="wrap"></a>
```lua
Packet.wrap(packet_id) -> Packet object
```

Returns a Packet object from the given packet ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `packet_id`   | number   | The packet ID.  |

<br><br>

---

## Instance Methods

<a name="message_begin"></a>
```lua
packet:message_begin() -> Message object
```

Creates and returns a new Message object bound to this packet.  

**Parameters:**  
None

<br><br>

<a name="onReceived"></a>
```lua
packet:onReceived(func) -> nil
```

Sets the function to be run when a message corresponding to this packet is received.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `func`        | function | The function to register. <br>The arguments for it are `message, player`. <br>(`player` is an invalid instance (`.value` of `-4`) for clients.) |