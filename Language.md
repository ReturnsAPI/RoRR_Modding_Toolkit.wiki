You can create a folder called `languages` containing language json files (e.g., `english.json`), and they will automatically be loaded in with the base language file.

Example:
```json
{
    "item" : {
        "myItem" : {
            "name" : "My Item",
            "pickup" : "This is my item!",
            "description" : "Does something really cool.",
            "destination" : "A place",
            "date" : "A time",
            "story" : "I found it on the ground.",
            "priority" : "Standard"
        }
    },

    "skill" : {
        "mySkill" : {
            "name" : "My Skill",
            "description" : "Pew pew"
        }
    }
}
```

<br><br>

<a name="translate_token"></a>
```lua
Language.translate_token(token) -> string or nil
```

Returns the actual text of the localization token in the current language.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `token`       | string   | The localization token (e.g., `item.barbedWire.name`)

<br><br>

<a name="translate_token"></a>
```lua
Language.register_autoload() -> nil
```

Registers this mod to autoload language files in a `languages` folder.  
This is automatically called if importing RMT with `.auto()`.  

**Parameters:**  
None