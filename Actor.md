## Functions

`Actor.fire_bullet(actor, x, y, direction, range, damage, [pierce_multiplier], [hit_sprite]) -> struct`

Creates a bullet damager.  
Returns the damager.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| actor         | CInstance | The actor instance that owns the damager. |
| x             | number | The x position of the origin. |
| y             | number | The y position of the origin. |
| direction     | number | The angle to fire the bullet in (in degrees). |
| range         | number | The range of the bullet (in pixels). |
| damage        | number | The damage value of the bullet. <br>This is a scaling value of the `actor`'s base damage. <br>`1.0` is 100% damage. |
| [pierce_multiplier] | number | Remaining damage is multiplied by this value per pierce. <br>Leave as `nil` for no piercing. |
| [hit_sprite]  | sprite | The sprite_index to use at the collision point of the damager. <br>`nil` by default (no sprite). |

<br><br>

