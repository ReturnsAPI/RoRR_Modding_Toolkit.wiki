This module provides more compact sprite loading and error handling.

<br>

## Functions

<br>

```lua
Resources.sprite_load(namespace, identifier, path, [img_num], [x_orig], [y_orig], [speed], [bbox_left], [bbox_top], [bbox_right], [bbox_bottom]) -> number
```

Creates a new sprite from path and returns the sprite_id.  
Returns an existing sprite ID if it already exists with that nsid.  
Returns sprite_id `0` if the sprite could not be loaded.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the asset.
| `identifier`  | string   | The identifier for the asset.
| `path`        | string   | The path of the sprite asset
| `[img_num]`   | number   | Use to indicate the number of sub-images. <br> `1` by default.
| `[x_orig]`    | number   | Indicates the x position of the origin in the sprite. <br>`0` by default.
| `[y_orig]`    | number   | Indicates the y position of the origin in the sprite. <br>`0` by default.
| `[speed]`     | number   | The animation speed of the sprite, in sprites per frame. <br>`1` by default.
| `[bbox_left]` | number   | The left collision box, offset from `x_orig`. <br>If unspecified, the collision mask is automatically calculated based on empty pixel space.
| `[bbox_top]`  | number   | The top collision box, offset from `y_orig`.
| `[bbox_right]` | number  | The right collision box, offset from `x_orig`.
| `[bbox_bottom]` | number | The bottom collision box, offset from `y_orig`.

<br><br>

```lua
Resources.sfx_load(namespace, identifier, path) -> number
```

Loads a sound file and returns the asset_id.  
Returns an existing sound ID if it already exists with that nsid.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the asset.
| `identifier`  | string   | The identifier for the asset.
| `path`        | string   | The path of the sound asset.