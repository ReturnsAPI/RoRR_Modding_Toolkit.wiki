This is not a true implementation using an `oCustomObject`, but rather creates a custom item and pretends that it is a new object via overrides.  
It functions effectively as a custom object but is standalone and cannot be used for vanilla functions related to objects.  

Because the vanilla Step event is overridden, the built-in GameMaker hitbox does not update its position. Instead, several hitbox-related functions have been provided below.  

## General Functions

`Object.find(namespace, identifier) -> number or nil`

Returns the object ID (number) of a custom object, or `nil` if the item does not exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace the item is in. |
| identifier    | string   | The identifier of the item. |

<br><br>

`Object.spawn(object, x, y) -> CInstance`

Spawns and returns a custom object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| object        | number   | The object ID.  |
| x             | number   | The x position of creation. |
| y             | number   | The y position of creation. |

<br><br>

`Object.is_colliding(instance, other) -> bool`

Returns `true` if the custom object `instance` is colliding with the `other` instance, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| instance      | CInstance | The custom object instance to check.  |
| other         | CInstance | The other instance. <br>**As of now, this can only be vanilla instances**; this will be changed in the future. |

<br><br>

`Object.get_collisions(instance, index) -> table, bool`

Returns a table of all instances of the specified object_index(es) that the custom object instance is colliding with,  
and a boolean that is `true` if the table is _not_ empty, and `false` otherwise.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| instance      | CInstance | The custom object instance to check.  |
| index         | number   | The GameMaker object_index to search for. <br>**As of now, this can only be vanilla objects**; this will be changed in the future. |

<br><br>

`Object.get_collision_box(instance) -> table`

Returns the coordinates of the custom object instance's collision rectangle at its _current position_.  
The table contains the following variables: `left`, `top`, `right`, `bottom`.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| instance      | CInstance | The custom object instance to check.  |

<br><br>

## Custom Object Functions

`Object.create(namespace, identifier) -> number or nil`

Creates a new custom object with the given namespace and identifier if it does not already exist.  
Returns the object ID, or `nil` if the object already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace for the object. |
| identifier    | string   | The identifier for the object. |

<br><br>

`Object.set_hitbox(object, left, top, right, bottom) -> void`

Sets the rectangular hitbox of a custom object.

Example: `Object.set_hitbox(myObject, -8, -8, 8, 8)` will set the hitbox to a 16x16 size, with the object origin in the center.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| object        | number   | The object ID.  |
| left          | number   | Left edge offset from x position/origin.   |
| top           | number   | Top edge offset from y position/origin.    |
| right         | number   | Right edge offset from x position/origin.  |
| bottom        | number   | Bottom edge offset from y position/origin. |

<br><br>

`Object.add_callback(object, callback, func) -> void`

Registers a callback for a custom object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| object        | number   | The object ID.  |
| callback      | string   | The type of callback to register (listed below). |
| func          | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** |            **Arguments**           | **Description** |
| ------------ | ---------------------------------- | --------------- |
| "Init"       | `self`                             | Called when an instance of the object is created. |
| "Step"       | `self`                             | Called every frame. |
| "Draw"       | `self`                             | Called every frame (for drawing). |