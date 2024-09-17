# Survivor_log

Utility for creating custom Survivor Logs.

## Survivor_Log Methods

```lua
Survivor_Log.new(survivor, portrait_id, portrait_index) -> Survivor_Log object
```

Creates a new Survivor_Log object for the specified survivor, or returns it if it already exists. It uses the namespace and identifier of the survivor.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| survivor      |Survivor Object| The survivor you want to create the Log for.|
| portrait_id   | number   | The portrait sprite of the survivor. |
| portrait_index| number   | The BIG portrait sprite for the log. |

<br>

```lua
Survivor_Log.find(namespace, identifier) -> Survivor_Log object or nil
```
Returns the Survivor_Log object with the specified namespace and identifier, or nil if it doesn't exist.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace of the survivor |
| identifier    | string   | The identifier of the survivor |

<br>

## Survivor_Log Object

```lua
Survivor_Log Object fields {
    namespace                   -- string
    identifier                  -- string
    token_name                  -- string
    token_story                 -- string
    token_id                    -- string
    token_departed              -- string
    token_arrival               -- string
    sprite_icon_id              -- number (id)
    sprite_id                   -- number (id)
    portrait_id                 -- number (id)
    portrait_index              -- number (id)
    stat_hp_base                -- number
    stat_hp_level               -- number
    stat_damage_base            -- number
    stat_damage_level           -- number
    stat_regen_base             -- number
    stat_regen_level            -- number
    stat_armor_base             -- number
    stat_armor_level            -- number
    survivor_id                 -- number (id)
}
```