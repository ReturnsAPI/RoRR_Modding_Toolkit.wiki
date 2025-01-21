* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#enums)
  * [`Object.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#ARRAY)
  * [`Object.PARENT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#PARENT)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#static-methods)
  * [`Object.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#new)
  * [`Object.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#find)
  * [`Object.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#instance-methods)
  * [`object:create`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#create)
  * [`object:add_callback`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#add_callback)
  * [`object:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#clear_callbacks)
  * [`object:get_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#get_sprite)
  * [`object:set_sprite`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#set_sprite)
  * [`object:get_depth`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#get_depth)
  * [`object:set_depth`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#set_depth)
  * [`object:allow_cognant`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#allow_cognant)

* [**Callbacks**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#callbacks)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Object.ARRAY = {
    base        = 0,
    obj_depth   = 1,
    obj_sprite  = 2,
    identifier  = 3,
    namespace   = 4,
    on_create   = 5,
    on_destroy  = 6,
    on_step     = 7,
    on_draw     = 8
}
```

<a name="PARENT"></a>
```lua
Object.PARENT = {
    actor               = gm.constants.pActor,
    enemyClassic        = gm.constants.pEnemyClassic,
    enemyFlying         = gm.constants.pEnemyFlying,
    boss                = gm.constants.pBoss,
    bossClassic         = gm.constants.pBossClassic,
    pickupItem          = gm.constants.pPickupItem,
    pickupEquipment     = gm.constants.pPickupEquipment,
    drone               = gm.constants.pDrone,
    mapObjects          = gm.constants.pMapObjects,
    interactable        = gm.constants.pInteractable,
    interactableChest   = gm.constants.pInteractableChest,
    interactableCrate   = gm.constants.pInteractableCrate,
    interactableDrone   = gm.constants.pInteractableDrone
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Object.new(namespace, identifier, [parent]) -> Object object
```

Creates a new custom object with the given namespace and identifier if it does not already exist.  
Returns the new Object object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the custom object. |
| `identifier`  | string   | The identifier for the custom object. |
| `[parent]`    | number   | The [`Object.PARENT`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#PARENT) of the custom object. |

<br><br>

<a name="find"></a>
```lua
Object.find(namespace, [identifier]) -> Object object
```

Returns an Object object of the object to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the object is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-lizard`). |
| `[identifier]` | string  | The identifier of the object. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Object.wrap(object_id) -> Object object
```

Returns an Object object from the given object ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `object_id`   | number   | The object ID.  |

<br><br>

---

## Instance Methods

<a name="create"></a>
```lua
object:create(x, y) -> Instance object
```

Spawns and returns an instance of the object. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x spawn coordinate. |
| `y`           | number   | The y spawn coordinate. |

<br><br>

<a name="add_callback"></a>
```lua
object:add_callback(callback, func) -> nil
```

Registers a callback for the **custom** object.  
Alternatively, you can add callbacks through [`callback methods`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#callbacks).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `callback`    | string   | The type of callback to register (listed below). |
| `func`        | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** | **Arguments** | **Description** |
| ------------ | ------------- | --------------- |
| "onCreate"   | `inst`        | Called after the instance is created. |
| "onDestroy"  | `inst`        | Called before the instance is destroyed. |
| "onStep"     | `inst`        | Called every frame. |
| "onDraw"     | `inst`        | Called every frame (for drawing). |
| "onSerialize" | `inst, msg`  | Called when the instance's variables need to be sent over the network. |
| "onDeserialize" | `inst, msg`| Called when the instance's variables need to be read from the network. |

<br><br>

<a name="clear_callbacks"></a>
```lua
object:clear_callbacks() -> nil
```

Removes all callbacks associated with the custom object. 

**Parameters:**  
None

<br><br>

<a name="get_sprite"></a>
```lua
object:get_sprite(sprite) -> sprite
```

Returns the sprite of the object.

**Parameters:**  
None

<br><br>

<a name="set_sprite"></a>
```lua
object:set_sprite(sprite) -> nil
```

Sets the sprite of the object.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `sprite`      | sprite   | The GameMaker sprite resource. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources).

<br><br>

<a name="get_depth"></a>
```lua
object:get_depth() -> number
```

Returns the depth of the object.  
RoRR seems to use a separate object depth system than the GameMaker one.  

**Parameters:**  
None

<br><br>

<a name="set_depth"></a>
```lua
object:set_depth(depth) -> nil
```

Sets the depth of the object.  
Does not retroactively apply to already created instances.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `depth`       | number   | The depth to set. |

<br><br>

<a name="allow_cognant"></a>
```lua
object:allow_cognant(bool) -> nil
```

Set whether or not a clone of the actor is to be spawned on death if artifact of Cognition is active.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - A clone may spawn. <br>`false` - A clone may not spawn. |

<br><br>

---

## Callbacks

Alternative to [`object:add_callback()`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#add_callback).  
(`func` parameters can be found there)    

`object:onCreate(func)`  
`object:onDestroy(func)`  
`object:onStep(func)`  
`object:onDraw(func)`  
`object:onSerialize(func, msg)`  
`object:onDeserialize(func, msg)`  