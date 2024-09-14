## General Functions

`Equipment.find(namespace, [identifier]) -> number or nil`

Returns the equipment ID (number) found in the global `class_equipment` array, or `nil` if the equipment does not exist.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace the equipment is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-snowglobe`). |
| [identifier]  | string   | The identifier of the equipment. <br>Optional if provided in `namespace` already. |

<br><br>

`Equipment.toggle_loot(equipment, enabled) -> void`

Toggles whether or not the equipment can drop as loot.  
It does so by adding/removing from its loot pools.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| enabled       | bool     | `true` - The equipment can appear as loot. <br>`false` - The equipment cannot appear as loot. |

<br><br>

## Custom Equipment Functions

`Equipment.create(namespace, identifier) -> number or nil`

Creates a new equipment item with the given namespace and identifier if it does not already exist.   
Returns the equipment ID, or `nil` if the item already exists.  

The equipment has a default cooldown of 45 seconds.  
The equipment item log will appear after all the vanilla ones.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace for the equipment. |
| identifier    | string   | The identifier for the equipment. |

<br><br>

`Equipment.set_sprite(equipment, sprite) -> void`

Sets the sprite of an equipment item and its log.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| sprite        | sprite   | The GameMaker sprite resource. <br>A new one can be added via [`Resources.sprite_load`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Resources). |

<br><br>

`Equipment.set_cooldown(equipment, cooldown) -> void`

Sets the cooldown of an equipment item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| cooldown      | number   | The cooldown to set (in seconds). |

<br><br>

`Equipment.set_loot_tags(item, ...) -> void`

Sets the loot tags of an equipment item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| ...           | number   | A variable amount of [`Item.LOOT_TAGS`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Item) to add. |

<br><br>

`Equipment.add_achievement(equipment, [progress_req], [single_run]) -> void`

Creates an achievement for the equipment item.  
The equipment will be locked until it is completed.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| [progress_req] | number  | The amount of progress required to gain the achievement. <br>`1` by default. |
| [single_run]  | bool     | If `true`, progress will reset on a new run. <br>`false` by default. |

<br><br>

`Equipment.progress_achievement(equipment, [amount]) -> void`

Adds progress towards an equipment achievement.  
The equipment will be unlocked when the progress requirement is reached.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| [amount]      | number   | The amount of progress to add. <br>`1` by default. |

<br><br>

`Equipment.add_callback(equipment, callback, func) -> void`

Registers a callback for an equipment item.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| equipment     | number   | The equipment ID. |
| callback      | string   | The type of callback to register (listed below). |
| func          | function | The function to register. <br>The arguments for it are callback-dependent (listed below). |

**Callbacks:**  
| **Callback** |      **Arguments**      | **Description** |
| ------------ | ----------------------- | --------------- |
| "onUse"      | `actor`                 | Called when this actor uses the equipment. |
