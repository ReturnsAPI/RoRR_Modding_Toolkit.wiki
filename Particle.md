* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#enums)
  * [`Particle.SYSTEM`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#SYSTEM)
  * [`Particle.SHAPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#SHAPE)

* [**Static Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#static-methods)
  * [`Particle.new`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#new)
  * [`Particle.find`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#find)
  * [`Particle.find_all`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#find_all)
  * [`Particle.wrap`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#wrap)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#instance-methods)
  * [`particle:create`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#create)
  * [`particle:create_color`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#create_color)
  * [`particle:set_...`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#set_...)

<br><br>

---

## Enums

<a name="SYSTEM"></a>
```lua
Particle.SYSTEM = {
    above           = 0,
    below           = 1,
    middle          = 2,
    background      = 3,
    veryAbove       = 4,
    damage          = 5,
    damage_above    = 6
}
```

<a name="SHAPE"></a>
```lua
Particle.SHAPE = {
    pixel       = 0,
    disk        = 1,
    square      = 2,
    line        = 3,
    star        = 4,
    circle      = 5,
    ring        = 6,
    sphere      = 7,
    flare       = 8,
    spark       = 9,
    explosion   = 10,
    cloud       = 11,
    smoke       = 12,
    snow        = 13
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Particle.new(namespace, identifier) -> Particle object
```

Creates a new particle type with the given namespace and identifier if it does not already exist.  
Returns the new Particle object, or the existing one if it already exists.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the particle type. |
| `identifier`  | string   | The identifier for the particle type. |

<br><br>

<a name="find"></a>
```lua
Particle.find(namespace, [identifier]) -> Particle object
```

Returns a Particle object of the particle type to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the particle is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-Rain`). |
| `[identifier]` | string  | The identifier of the particle. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="find_all"></a>
```lua
Particle.find_all(namespace) -> table, bool
```

Returns a table of Particle objects within the given namespace,  
and a boolean that is `true` if the table is not empty.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace to search through. |

<br><br>

<a name="wrap"></a>
```lua
Particle.wrap(part_id) -> Particle object
```

Returns a Particle object from the given particle type ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `part_id`     | number   | The particle ID. |

<br><br>

---

## Instance Methods

<a name="create"></a>
```lua
particle:create(x, y, [count], [system]) -> nil
```

Spawns particles at a location. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x spawn coordinate. |
| `y`           | number   | The y spawn coordinate. |
| `[count]`     | number   | The number of particles to spawn. <br>`1` by default. |
| `[system]`    | number   | The [particle system](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#SYSTEM) to spawn them within. <br>`Particle.SYSTEM.above` by default. |

<br><br>

<a name="create_color"></a>
```lua
particle:create_color(x, y, color, [count], [system]) -> nil
particle:create_colour(x, y, colour, [count], [system]) -> nil
```

Spawns colored particles at a location. 

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The x spawn coordinate. |
| `y`           | number   | The y spawn coordinate. |
| `color`       | number   | The color to use. |
| `[count]`     | number   | The number of particles to spawn. <br>`1` by default. |
| `[system]`    | number   | The [particle system](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Particle#SYSTEM) to spawn them within. <br>`Particle.SYSTEM.above` by default. |

<br><br>

<a name="set_..."></a>
```lua
particle:set_shape
particle:set_sprite
particle:set_subimage

particle:set_size
particle:set_size_x
particle:set_size_y
particle:set_scale

particle:set_speed
particle:set_direction
particle:set_gravity
particle:set_orientation

particle:set_color_mix
particle:set_color_rgb
particle:set_color_hsv
particle:set_color1
particle:set_color2
particle:set_color3
particle:set_alpha1
particle:set_alpha2
particle:set_alpha3
particle:set_blend

particle:set_life
particle:set_step
particle:set_death
```

Duplicate of [GML particle type](https://manual.gamemaker.io/beta/en/GameMaker_Language/GML_Reference/Drawing/Particles/Particle_Types/Particle_Types.htm) functions.