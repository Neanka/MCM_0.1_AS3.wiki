Configuration menus are defined in `MCM\Config\ModName\config.json`.

This file is written in [JSON](http://www.json.org/) - a lightweight, human-readable format.

MCM controls - such as sliders, buttons and text - are used to build up a menu.

# JSON File Layout
```
{
  // Required Properties
  "modName": "MyAwesomeMod",           // Your plugin name, without the extension.
  "displayName": "My Awesome Mod",  // The name to be displayed in the MCM menu.
  "content": [...],                 // The contents of your mod configuration menu
  
  // Optional Properties
  "minMCMVersion": 1                // The minimum required MCM versioncode
}
```

# Required top-level properties
## modName
`modName` is the primary identifier for your mod in the MCM. This value should be set to your plugin name, without the file extension. This value must be unique and must match your directory name `MCM\Config\ModName\`.

e.g. For a mod named `MyAwesomeMod.esp`, `modName` should be `MyAwesomeMod` and all MCM config files should be placed in `Data\MCM\Config\MyAwesomeMod\`.

## displayName
`displayName` is the name that will be displayed in the left panel in the MCM.
```
"displayName": "My Awesome Mod",
```

## content
todo