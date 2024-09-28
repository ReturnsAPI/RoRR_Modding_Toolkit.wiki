# State

States are of great use to make skills, as well as other logic. You can add callbacks to entering or exiting a state, and each frame while in a specific state. You can check the example mod for usage of this.

## State Object

```lua
State Object fields {
    namespace,                   -- string,
    identifier,                  -- string,
    on_enter,                    -- number (callback_id)
    on_exit,                     -- number (callback_id)
    on_step,                     -- number (callback_id)
    on_get_interrupt_priority,   -- number (callback_id)
    callable_serialize,          -- ? Work in Progress
    callable_deserialize,        -- ? Work in Progress
    is_skill_state,              -- boolean
    is_climb_state,              -- boolean
    activity_flags               -- number
}
-- Work in progress
State.ACTIVITY_FLAG = { 
    none                = 0,
    allow_rope_cancel   = 1,
    allow_aim_turn      = 2
}

State.ACTOR_STATE_INTERRUPT_PRIORITY = {
    any                     = 0,
    skill_interrupt_period  = 1,
    skill                   = 2,
    priority_skill          = 3,
    legacy_activity_state   = 4,
    climb                   = 5,
    pain                    = 6,
    frozen                  = 7,
    charge                  = 8,
    vehicle                 = 9,
    burrowed                = 10,
    spawn                   = 11,
    teleport                = 12
}
```

## Static Methods


```lua
State.new(namespace, identifier) -> state object or nil
```

Creates a new state object with the specified namespace and identifier, or returns it if it already exists.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The `namespace of your state`, should be unique to your modding team. |
| identifier    | string   | The `identifier of your state`. `namespace-identifier` pairs should be unique. |

```lua
State.find(namespace, identifier) -> state object or nil
```
Returns the state object with the specified namespace and identifier, or nil if it doesn't exist.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| namespace     | string   | The namespace of the state |
| identifier    | string   | The identifier of the state |

## Instance methods

```lua
state:onEnter(func) -> nil
state:onExit(func) -> nil
state:onStep(func) -> nil
state:onGetInterruptPriority(func) -> nil
```
Adds a function call to the specific callback.
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| func          | function | The function that will get called on callback. <br>The arguments for the function are `actor, data`. <br>`data` is a struct that can be used to store arbitrary information for use <br>within the state, and persists after exiting. |

<br>

<a name="clear_callbacks"></a>
```lua
state:clear_callbacks() -> nil
```

Removes all callbacks associated with the state.  