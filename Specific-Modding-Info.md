* Do not use lua syntax to get/set to GameMaker arrays directly (e.g, `array[3]`); this will cause a memory leak!
  * If you want to do this, wrap the array first (i.e., `array = Array.wrap(array)`).
* Do not use `pre_code_execute` or `post_code_execute`, as they loop over every instance and eventually become very laggy.
  * Add a [Callback](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Callback) instead.
  * **[!]** As of recent, you *can* use these by passing in the event you want to execute (string) as a first argument.
    * e.g., ```lua
gm.post_code_execute("gml_Object_oInit_Draw_73", function(self, other)
    -- Code here
end)
```