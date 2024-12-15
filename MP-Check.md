RMT will disable the "Play Online" button if any RMT-dependent incompatible mods are loaded.  
To mark your mod as "MP safe", pass in `true` to the `.auto()` line.  

i.e.,
```lua
mods["RoRRModdingToolkit-RoRR_Modding_Toolkit"].auto(true)
```