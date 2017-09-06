Configuration menus are defined in `MCM\Config\ModName\config.json`.

This file is written in [JSON](http://www.json.org/) - a lightweight, human-readable format.

[[MCM controls|Control Types]] - such as sliders, buttons and text - are used to build up a menu.

# JSON File Layout
```
{
  "modName": "MyAwesomeMod",          // Your plugin name, without the extension.
  "displayName": "My Awesome Mod",    // The name to be displayed in the MCM menu.
  "minMCMVersion": 1,                 // (Optional) The minimum required MCM versioncode.
  "pluginRequirements": [...],        // (Optional) A list of required plugins.
  "content": [...],                   // The contents of the mod configuration menu.
  "pages": [{                         // (Optional) Subpages of the config menu.
    "pageDisplayName": "Main Page",   // The display name of the page.
    "content": [...]                  // The contents of the page.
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

## pluginRequirements (optional)
This is a list of required plugins for the configuration menu. If the user does not have a required plugin installed and enabled, they will be notified which plugins are missing.

### Example
```
{
  "pluginRequirements": ["SomeMod.esp", "AnotherMod.esp"]
}
```

## content (required)
Your MCM menu layout goes here. Use [[MCM controls|Control Types]] to build your menu. Menus are laid out from top-to-bottom.

For a full list of the available MCM controls, check out the [[MCM Controls|Control Types]] wiki page.

Here is a simple example that displays a header titled "Hello World!" with a text control below it.
```
{
  ...
  "content": [
    {
      "text": "Hello World!",
      "type": "section"
    },
    {
      "text": "Welcome to the Fallout 4 Mod Configuration Menu!",
      "type": "text"
    }
  ]
}
```

## pages (optional)
A configuration menu can have multiple sub-pages to group related settings. To create a page, add a new entry to the pages array. A page must have a display name (`pageDisplayName`) - this specifies the page label that will be shown in the left panel. Page content follows the same format as the top-level [content](#content-required) array.

### Example:
```
{
  ...
  "pages": [
    {
      "pageDisplayName": "Page 1",
      "content": [
        {
          "text": "This text is on page 1.",
          "type": "text"
        }
      ]
    },
    {
      "pageDisplayName": "Page 2",
      "content": [
        {
          "text": "This text is on page 2.",
          "type": "text"
        }
      ]
    }
  ]
}
```