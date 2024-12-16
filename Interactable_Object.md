Interactable_Object objects are children of [`Object`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#instance-methods) objects, and can use their instance methods,  
as well as getting and setting [`Object.ARRAY`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Object#ARRAY) values.

* [**Enums**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Object#enums)
  * [`Interactable_Object.COST_TYPE`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Object#COST_TYPE)

* [**Instance Methods**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Object#instance-methods)
  * [`interactable_object:clear_callbacks`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Object#clear_callbacks)
  * [`interactable_object:onCheckCost`](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Object#onCheckCost)

* [**Example**](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Interactable_Object#example)

<br><br>

---

## Enums

<a name="COST_TYPE"></a>
```lua
Interactable_Object.COST_TYPE = {
    gold        = 0,
    hp          = 1,
    percent_hp  = 2
}
```

<br><br>

---

## Instance Methods

<a name="clear_callbacks"></a>
```lua
interactable_object:clear_callbacks() -> nil
```

_Override of_ `object:clear_callbacks`  

Removes all callbacks associated with the custom object.

**Parameters:**  
None

<br><br>

<a name="onCheckCost"></a>
```lua
interactable_object:onCheckCost(func) -> nil
```

Registers an `onCheckCost` callback for this custom object.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `func`        | function | The function to register. <br>The arguments for it are `inst, actor, cost, cost_type, can_activate`. <br>**return** a boolean to modify `can_activate`. <br>_Technical:_ Post-hook of `interactable_check_cost` |

<br><br>

---

## Example

Notable variables:
* `active` - The current active state of the interactable.
* `activator` - The user of the interactable (`-4` when unused).

Internally, `active == 0` is uninteracted/ready for use, and `active == 2` is when the interactable is finished being used.  
`active == 1` varies; for example, it happens instantaneously for `.interactable`, but for `.interactableCrate` it is when the item UI is open.  
EDIT: `.interactableCrate`s seem to skip `active == 2`, and vanish at `active == 3`.  

```lua
-- Create Object
local obj = Object.new("myMod", "myInteractable", Object.PARENT.interactable)
obj.obj_sprite  = <sprite>
obj.obj_depth   = 1

-- Create Interactable Card
-- These are the values for a small chest
local card = Interactable_Card.new("myMod", "myInteractable")
card.object_id                      = obj
card.required_tile_space            = 0
card.spawn_cost                     = 50
card.spawn_weight                   = 8
card.default_spawn_rarity_override  = 1

-- Add Interactable Card to stages
local stages = Stage.find_all()
for _, stage in ipairs(stages) do
    stage:add_interactable(card)
end

-- Heal the activator for 10 health
obj:onStep(function(inst)
    if active == 1 then
        local actor = inst.activator
        actor:heal(10)
    end
end)
```