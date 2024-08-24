You can create a (non-local) function called `__initialize` for one-time initialization of content, called after the game is finished loading.  
This function will not be run again until the game is restarted, even if the mod is hot reloaded.

There is also `__post_initialize`, which is called after all mods' `__initialize`.