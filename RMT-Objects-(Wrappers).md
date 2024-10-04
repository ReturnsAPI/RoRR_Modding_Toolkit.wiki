Many RMT methods will wrap values in a lua table, allowing methods to be called on them using the `:` syntax (e.g., `item:create()`).  
These wrappers will be referred to as "objects" or "RMT objects" throughout the docs.

<br>

Many of these objects have properties, which you can see in the `ARRAY` enums on their documentation pages.  
You can get and set these properties directly.   
E.g.,
```lua
skill = Skill.find("ror-commandoX")
skill.max_stock = 3
```
If there is a dedicated method for setting a property, it is advised to use that instead.  

<br>

For Instance objects, getting variables that hold an Instance or GameMaker Array (e.g., `instance.parent`) will automatically wrap them.  
You can also set wrapped values to a variable directly, and they will automatically unwrap.  
This also applies to wrapped GameMaker Arrays and DS Lists.

<br>

Each RMT object also has two immutable variables (can only get, not set):  
`value` - Holds the original value that is being wrapped.  
`RMT_object` - The type of this wrapper (as a string) (e.g., `Instance`, `Actor`, etc.)  

<br>

If you have a value that you wish to convert into an RMT object, you can call its respective `.wrap()` method.  
(e.g., `Item.wrap(item_id)`)  

You can also unwrap a value by doing `x = x.value` or `x = Wrap.unwrap(x)`.  
Calling `gm` functions will require you to do this, since they will not recognize RMT objects.  