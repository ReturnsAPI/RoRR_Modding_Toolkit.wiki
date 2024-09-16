You can create a folder called `"languages"` containing language json files (e.g., `english.json`), and they will automatically be loaded in with the base language file.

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