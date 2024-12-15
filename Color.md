This module provides helper color functions


* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#static-methods)
  * [`Color.from_rgb`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#FRGB)
  * [`Color.from_hex`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#FHEX)
  * [`Color.to_hex`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#TOHEX)
  * [`Color.to_rgb`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#TORGB)
  * [`Color.to_hsv`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#TOHSV)
  * [`Color.hsv_to_rgb`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#HSVRGB)
  * [`Color.rgb_to_hsv`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Color#RGBHSV)

## Enums

```lua
Color.AQUA
Color.BLACK
Color.BLUE
Color.DKGRAY
Color.DKGREY
Color.FUCHSIA
Color.GRAY
Color.GREEN
Color.LIME
Color.LTGRAY
Color.LTGREY
Color.MAROON
Color.NAVY
Color.OLIVE
Color.ORANGE
Color.PURPLE
Color.RED
Color.SILVER
Color.TEAL
Color.WHITE
Color.YELLOW
--  item  colors
Color.ITEM_WHITE
Color.ITEM_GREEN
Color.ITEM_RED
Color.ITEM_YELLOW
Color.ITEM_ORANGE
Color.ITEM_PURPLE
Color.ITEM_GRAY
Color.ITEM_GREY
--  text  colors
Color.TEXT_YELLOW
Color.TEXT_BLUE
Color.TEXT_GREEN
Color.TEXT_RED
Color.TEXT_LTGRAY
Color.TEXT_LTGREY
Color.TEXT_DKGRAY
Color.TEXT_DKGREY
```

## Static Methods

### Creating a new color

<a name="FRGB"></a>
```lua
Color.from_rgb(r,g,b) -> number
```
Returns a Gamemaker color from rgb values.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| r             | number   | Red portion of the color, ranging from 0 to 255  |
| g             | number   | Green portion of the color, ranging from 0 to 255 |
| b             | number   | Blue portion of the color, ranging from 0 to 255 |


<br>

<a name="FHEX"></a>
```lua
Color.from_hex(hex) -> number
Color(hex) -> number
```
Returns a Gamemaker color from a lua hexadecimal number.

| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| hex           |hex number| The hex color code in lua syntax  |

Example usage :

```lua
my_colour = Color.from_hex(0xff00ff) --magenta
my_colour_2 = Color(0xff0000) --red
```

<br>

<a name="FHSV"></a>
```lua
Color.from_hsv(h,s,v) -> number
```

Returns a calculated Gamemaker color from hsv values.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| h             | number   | Hue of the color, ranging from 0 to 360  |
| s             | number   | Saturation of the color, ranging from 0 to 100 |
| v             | number   | Value of the color, ranging from 0 to 100 |

### Getting the values of an existing color

<a name="TOHEX"></a>
```lua
Color.to_hex(col) -> number
```
Returns the hex value of an existing Gamemaker color
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| col           | gm color | A Gamemaker color |

<br>

<a name="TORGB"></a>
```lua
Color.to_rgb(col) -> r,g,b
```

Returns the Red, Green, Blue values of an existing Gamemaker color
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| col           | gm color | A Gamemaker color |

<br>

<a name="TOHSV"></a>
```lua
Color.to_hsv(col) -> h,s,v
```

Returns calculated Hue, Saturation and Values of an existing Gamemaker color
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| col           | gm color | A Gamemaker color |

 ---
 
### Color conversion 

<a name="HSVRGB"></a>
```lua
Color.hsv_to_rgb(h,s,v) -> r,g,b
```
Returns calculated Red, Green and Blue values from a hsv color
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| h             | number   | Hue of the color, ranging from 0 to 360  |
| s             | number   | Saturation of the color, ranging from 0 to 100 |
| v             | number   | Value of the color, ranging from 0 to 100 |

<br>

<a name="RGBHSV"></a>
```lua
Color.rgb_to_hsv(r,g,b) -> h,s,v
```
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| r             | number   | Red portion of the color, ranging from 0 to 255  |
| g             | number   | Green portion of the color, ranging from 0 to 255 |
| b             | number   | Blue portion of the color, ranging from 0 to 255 |

---

### Added information dump

All functions from and to hsv will not be exact because of the way it's calculated. Gamemaker has an implementation of hsv but it uses a `0 to 255` range for the Hue, Saturation, and Value fields which I didn't like.

You can use `Colour` instead of `Color` if you prefer.

Gamemaker colors  are `24bit unsigned integers` (values from 0 to 16777216) with each portion of 8bits (0 to 255) respectively coding the the Blue, Green and Red components of the color.

All of these functions are defined entirely in lua, with the purpose of reducing the number of gm calls (and also it was fun).