This is just general information, and _not_ for anything specific (e.g., "How to add a new item").

## Setup
1. Install **r2modman** if you haven't already ([Thunderstore](https://thunderstore.io/c/risk-of-rain-returns/p/ebkr/r2modman/), [GitHub](https://github.com/ebkr/r2modmanPlus/releases)).  

2. Download the mod template [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/blob/main/MyName-MyMod.zip).  
You can import it through r2modman Settings:  
![r2mm](https://github.com/user-attachments/assets/37a1a251-ecbe-4bc7-ac34-98a0348216eb)

3. Lastly, download and import both **GlobalExtensions** and **ObjectBrowser** from [here](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/tree/main/_ObjectBrowser).  
These will be useful for viewing the game's internals.  
Make sure the author and mod name are correct (case-sensitive) when importing  
(e.g., `ReturnOfModding` and `GlobalExtensions`/`ObjectBrowser`).  

<br>

## Modding
* Use ObjectBrowser to view instances, functions, etc. in the game.
* Feel free to reference existing mods.
* [Info on "wrappers"](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/RMT-Objects-(Wrappers))
* [Specific modding info](https://github.com/RoRRModdingToolkit/RoRR_Modding_Toolkit/wiki/Specific-Modding-Info)

<br>

## Uploading
1. Verify that all your files and manifest.json are correct.

2. Create a .zip using whatever program of your choice.  
Do not zip the folder, but rather the files themselves:  
![zip](https://github.com/user-attachments/assets/e7029316-84fc-43f5-ab6d-630beb040015)  

3. Upload it on [Thunderstore](https://thunderstore.io/c/risk-of-rain-returns/create/).  
Make sure to select **Risk of Rain Returns** (and not Risk of Rain 2 accidentally!)  

<br>

## `manifest.json` template

```lua
{
    "name": "MyMod",
    "version_number": "1.0.0",
    "website_url": "",
    "description": "This is a mod for Risk of Rain Returns.",
    "dependencies": [
        "ReturnOfModding-ReturnOfModding-1.0.56",
        "RoRRModdingToolkit-RoRR_Modding_Toolkit-1.2.6"
    ]
}
```