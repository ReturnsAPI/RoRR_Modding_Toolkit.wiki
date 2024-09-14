## Functions

`Player.get_client() -> CInstance or nil`

Returns the player instance of this game client, or `nil` if it does not exist.

**Parameters:**  
None

<br><br>

`Player.get_host() -> CInstance or nil`

Returns the player instance of the lobby host, or `nil` if it does not exist.  
Returns `nil` if not online.

**Parameters:**  
None

<br><br>

`Player.get_from_name(name) -> CInstance or nil`

Returns the player instance with the given name (for `oP` instances, the variable is `user_name`),  
or `nil` if they do not exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| name          | string   | The name of the player to search for. |