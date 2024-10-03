This module provides more compact sprite loading and error handling.

## Functions

<br>

`Resources.sprite_load(namespace, identifier, path, [img_num], [x_orig], [y_orig], [speed], [bbox_left], [bbox_top], [bbox_right], [bbox_bottom]) -> number`

Creates a new sprite from path and returns the sprite_id.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace for the asset.
| identifier    | string   | The identifier for the asset.
| path          | string   | The path of the sprite asset
| img_num       | number   | Use to indicate the number of sub-images. <br> `1` by default.
| remove_back   | bool     | Indicates whether to make all pixels with the background colour (left-bottom pixel) transparent. <br> `false` by default.
| smooth        | bool     |  	Indicates whether to smooth the edges if transparent. <br>`false` by default.
| x_orig        | number   |  	Indicates the x position of the origin in the sprite. <br>`0` by default.
| y_orig        | number   |  	Indicates the y position of the origin in the sprite. <br>`0` by default.
| speed         | number   |  	The animation speed of the sprite, in sprites/frame <br>`1` by default.

<br><br>

`Resources.sprite_duplicate = function(id, [x_offset], [y_offset], [speed]) -> number`

Duplicates an existing sprite and returns the sprite_id.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| id            | number   |    The id of the sprite asset |
| x_offset      | number   |  	Indicates the new x position of the origin in the sprite. <br> `the x_offset of the original sprite` by default |
| y_offset      | number   |  	Indicates the new y position of the origin in the sprite. <br> `the y_offset of the original sprite` by default |
| speed         | number   |  	The animation speed of the sprite, in sprites/frame <br> `the animation speed of the original sprite` by default |

<br><br>

`Resources.sfx_load(path) -> number`

Loads a sound file and returns the asset_id.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| path          | string   | The path of the sound asset |