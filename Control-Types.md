Documentation for JSON format goes here.

Brief overview of JSON format and basics of format (conventions, etc).

Types of JSON documents needed (config.json, keybindings.json, etc).

Explain and show examples of "minMCMVersion", "displayName", and  "modName"

Need to display examples for each of the different types of options available.

# MCM Control Types
The following control types are available:
- Empty
- Section
- Text
- Switcher
- Button
- Slider
- Stepper
- Dropdown
- Hotkey

# Empty
The empty control type is a spacer element.
```
{
  "type": "empty"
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
  "help": "Displays a messagebox via a CallGlobalFunction action.",
  "action": {
    "type": "CallGlobalFunction",
    "script": "Debug",
    "function": "MessageBox",
    "params": ["Hello world!"]
  }
},
{
  "text": "Another Demo Button",
  "type": "button",
  "help": "This button sets the slider value to 50.",
  "action": {
    "type": "CallFunction",
    "form": "MCM_Demo.esp|800",
    "function": "SetSliderValue",
    "params": [50.0]
  }
}
```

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
All hotkeys must be defined in `keybinds.json`.
```
{
  "id": "demo_hotkey",
  "text": "Demo Hotkey",
  "type": "hotkey",
  "help": "This hotkey does something cool."
}
```