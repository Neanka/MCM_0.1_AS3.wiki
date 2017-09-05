Configuration menus are defined in `MCM\Config\ModName\config.json`.

This file is written in [JSON](http://www.json.org/) - a lightweight, human-readable format.

MCM controls - such as sliders, buttons and text - are used to build up a menu.

# JSON File Layout
```
{
  "modName": "MyAwesomeMod",           // Your plugin name, without the extension.
  "displayName": "My Awesome Mod",     // The name to be displayed in the MCM menu.
  "minMCMVersion": 1,                  // The minimum required MCM versioncode. Optional.
  "content": [...],                    // The contents of the mod configuration menu.
  "pages": [{
    "pageDisplayName": "Main Page",    // The display name of the page.
    "content": [...]                   // The contents of the page.
  }]
}
```

# Top-level properties
## modName (required)
`modName` is the primary identifier for your mod in the MCM. This value should be set to your plugin name, without the file extension. This value must be unique and must match your directory name `MCM\Config\ModName\`.

e.g. For a mod named `MyAwesomeMod.esp`, `modName` should be `MyAwesomeMod` and all MCM config files should be placed in `Data\MCM\Config\MyAwesomeMod\`.

## displayName (required)
`displayName` is the name that will be displayed in the left panel in the MCM.

## minMCMVersion (optional)
`minMCMVersion ` is the minimum MCM version-code that your menu requires. If the user has an older version of MCM installed, they will be asked to update the MCM before they can access the menu.

## content (required)
todo