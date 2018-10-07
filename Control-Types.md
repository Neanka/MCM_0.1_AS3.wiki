# MCM Control Types
The following control types are available:
- [Spacer](#spacer)
- [Section](#section)
- [Text](#text)
- [Switcher](#switcher)
- [HiddenSwitcher](#hiddenswitcher)
- [Button](#button)
- [Slider](#slider)
- [Stepper](#stepper)
- [Dropdown](#dropdown)
- [Hotkey](#hotkey)
- [Image](#image)
- Positioner
- Textinput

# Spacer
The spacer control type is used to add empty space to a configuration menu.  
_`numLines`_: (Optional) The number of lines of space to add.  
_`height`_: (Optional) The height, in pixels, of space to add.  
```
{
  "type": "spacer",
  "numLines": 3,      // Optional - use either numLines or height - not both
  "height": 20        // Optional
}
```

# Section
Use a section control to display a header over logically related content.
```
{
  "text": "Main Section",
  "type": "section"
}
```

# Text
Text controls allow you to display text. You may also use a subset of HTML tags within text content.
## Simple Text
```
{
  "text": "My text here",
  "type": "text"
}
```
## HTML Text
```
{
  "text": "This is <b>bold</b> text. <i>This is in italics</i>. This word is <u>underlined</u>.",
  "type": "text",
  "html": true
}
```

# Switcher
A switcher is a two-state ON/OFF control.
```
{
  "text": "Mod Enabled",
  "type": "switcher",
  "help": "Controls whether the mod is enabled."
}
```

# HiddenSwitcher
A hiddenSwitcher is a two-state ON/OFF control, but invisible from the menu. You can use it to have the value of a global variable or script property be a groupControl. You may need to call MCM.RefreshMenu() in an OnMCMOpen() event in order to ensure the menu is updated based on the values of your script properties.
```
{
  "type": "hiddenSwitcher",
  "text": "Invisible switcher control, this will not be displayed",
  "groupControl": 2,
  "valueOptions": 
  {
    "sourceType": "PropertyValueInt",
    "sourceForm": "MCM_Demo.esp|800",
    "propertyName": "pShouldDisplayGroup2"
  }
}
```

# Button
A button performs an action when clicked.

Action types:
- CallFunction: Calls a Papyrus function on the specified form.
- CallGlobalFunction: Calls a global Papyrus function on the specified script.

## Example
```
{
  "text": "Demo Button",
  "type": "button",
  "help": "This button sets the intensity to 50.",
  "action": {
    "type": "CallFunction",
    "form": "MCM_Demo.esp|800",
    "scriptName": "MyScript",     // Optional. Only required if the specified form has multiple scripts attached.
    "function": "SetIntensity",
    "params": [50.0]
  }
},
{
  "text": "Another Demo Button",
  "type": "button",
  "help": "Displays a messagebox via a CallGlobalFunction action.",
  "action": {
    "type": "CallGlobalFunction",
    "script": "Debug",
    "function": "MessageBox",
    "params": ["Hello world!"]
  }
}
```
The `form` field accepts the plugin name and the form ID of the form that you want to call the function on. In most cases, this form is a Quest.

For example, if your quest has the formID 0000173E, then you would specify "MyMod.esp|173E" as the form parameter. This tells the MCM where the function is located in.

# Slider
Sliders accept numerical values within a specified range.
```
{
  "text": "Demo Slider",
  "type": "slider",
  "help": "A standard slider with constraints. Range: 0-1, Step: 0.01.",
  "valueOptions": {
    "min": 0,
    "max": 1,
    "step": 0.01
  }
}
```

# Stepper
A stepper allows a single selection from multiple choices. One choice is viewable at a time.
```
{
  "text": "Demo Stepper",
  "type": "stepper",
  "help": "A stepper allows a single selection from multiple choices. One choice is viewable at a time.",
  "valueOptions": {
    "options": ["Ballistic", "Fire", "Ice", "Radiation"]
  }
}
```

# Dropdown
A dropdown allows a single selection from multiple choices. All choices may be viewed at once.
```
{
  "text": "Demo Dropdown",
  "type": "dropdown",
  "help": "A dropdown allows a single selection from multiple choices. All choices may be viewed at once.",
  "valueOptions": {
    "options": ["Option 1", "Option 2", "Option 3", "Option 4", "Option 5"]
  }
}
```

# Hotkey
Hotkeys are a powerful feature of the MCM that allows you to execute a mod action when a key is pressed.
All hotkeys must be defined in `keybinds.json`. See [[Hotkeys|Hotkeys]].

`id`: The hotkey identifier. This must match the keybind definition in `keybinds.json`.  
_`allowModifierKeys`_: (Optional) Determines whether modifier keys (Ctrl, Shift, Alt) are allowed when assigning a keybind. Defaults to true if not specified.

```
{
  "id": "demo_hotkey",
  "text": "Demo Hotkey",
  "type": "hotkey",
  "help": "This hotkey does something cool.",
  "valueOptions": {
    "allowModifierKeys": true      // Optional. Defaults to true.
  }
}
```

# Image
An image control displays a Flash vector asset.  

`libName`: Folder name in `MCM\Config\libName\lib.swf`. Same as modName unless using a shared resource.  
`className`: The AS3 export linkage for the image.  
_`width`_: (Optional) The desired width of the image, in pixels.  
_`height`_: (Optional) The desired height of the image, in pixels.
  
Note that images must be in vector format. Bitmaps may not be loaded into an image control.  
```
{
  "type": "image",
  "libName": "MCM_Demo",
  "className": "MyImage",
  "width": 300,            // optional
  "height": 300            // optional
}
```