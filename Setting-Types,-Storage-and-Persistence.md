The MCM offers three mechanisms for modders to store mod settings.
1. Papyrus
2. Mod Settings
3. Global Values

The following MCM controls accept values:

| Control Type | Value Type |
|--------------|------------|
| Switcher     | Bool, Int  |
| Slider       | Float, Int |
| Stepper      | Int        |
| Dropdown     | Int        |

To specify a value source type, set `sourceType` in the control's `valueOptions`.

Valid options for `sourceType` are:
- PropertyValueBool _(added in v1.10 - version code 2)_
- PropertyValueInt _(added in v1.10 - version code 2)_
- PropertyValueFloat _(added in v1.10 - version code 2)_
- ModSettingBool
- ModSettingInt
- ModSettingFloat
- GlobalValue

# Papyrus
The MCM can read and write to Papyrus script properties.

To ensure your Papyrus Properties are accessible to the MCM, ensure that they are declared as Auto Properties.

Note that Papyrus properties was added as a source type in MCM v1.10 (version code 2). Ensure that `minMcmVersion` in your `config.json` is set to at least `2` to make use of this feature.

## Example
Example property declarations in a Papyrus script:
```
int Property MyIntProperty = 4 Auto
float Property MyFloatProperty = 1.5 Auto
bool Property MyBooleanProperty = True Auto
```
A dropdown control retrieving its value from MyIntProperty on the `MCM_Demo.esp|80E` quest:
```
{
  "text": "Dropdown Demo",
  "type": "dropdown",
  "help": "Dropdown demo with four options.",
  "valueOptions": {
    "options": ["Option 1", "Option 2", "Option 3", "Option 4"],
    "sourceType": "PropertyValueInt",
    "sourceForm": "MCM_Demo.esp|80E",
    "propertyName": "MyIntProperty"
  }
}
```
The `sourceForm` field accepts the plugin name and the form ID of the form that the Property resides in. In most cases, this form is a Quest.

For example, if your quest has the formID 0000173E, then you would specify "MyMod.esp|173E" as the form parameter. This tells the MCM where the property is located in.

# Introducing ModSettings
ModSettings are a new storage mechanism for mod settings that mods can use to store data.

All mod settings must be defined in `MCM\Config\ModName\settings.ini`.

User settings live in `MCM\Settings\ModName.ini`. This file is automatically created and updated by the MCM.

ModSettings are recommended if the setting should persist for the game installation, and if it is desirable for users to share configuration files with others.

## Example
```
{
  "id": "fSliderValue:Main",
  "text": "Demo Slider",
  "type": "slider",
  "help": "A standard slider with constraints. Range: 1-100, Step: 1.",
  "valueOptions": {
    "min": 1,
    "max": 100,
    "step": 1,
    "sourceType": "ModSettingFloat"
  }
}
```

The following Papyrus functions are available for retrieving and setting ModSettings.
```
; Obtains the value of a mod setting.
int Function GetModSettingInt(string asModName, string asSetting) native global
bool Function GetModSettingBool(string asModName, string asSetting) native global
float Function GetModSettingFloat(string asModName, string asSetting) native global
string Function GetModSettingString(string asModName, string asSetting) native global

; Sets the value of a mod setting.
Function SetModSettingInt(string asModName, string asSettingName, int aiValue) native global
Function SetModSettingBool(string asModName, string asSettingName, bool abValue) native global
Function SetModSettingFloat(string asModName, string asSettingName, float afValue) native global
Function SetModSettingString(string asModName, string asSettingName, string asValue) native global
```

# Global Values
Settings can be stored as floats via the existing GlobalValue system. If a setting type is specified as a GlobalValue in the menu's JSON descriptor, the value of the setting is retrieved from the specified GlobalValue form from the game. Value changes in the menu will update the GlobalValue accordingly.

GlobalValues are stored internally as floats. They can also be used for integers and boolean values, but modders should note that large integers stored in floats will suffer from precision loss.

GlobalValues are recommended if the setting should be saved with the savegame/character or is not suitable for storage outside the savegame.

## Example
```
{
  "text": "Game Hour",
  "type": "slider",
  "help": "This slider controls the current time of day. Range: 0-23",
  "valueOptions": {
    "min": 0,
    "max": 23,
    "step": 1,
    "sourceType": "GlobalValue",
    "sourceForm": "Fallout4.esm|38"
  }
}
```

# Advanced Papyrus Integration

Scripts can be informed when the value of a control changes by doing one of the following:
- Adding a Papyrus action to a MCM control to pass values to a specified function when they are changed.
- Registering for a setting-changed event that the MCM dispatches whenever the user changes a setting.

## Control Action
Use the `{value}` keyword to substitute the value of a control in a Papyrus function call.
Note that the data type of the parameter will match the value type of the control. (See top of page for the table)  

When passing a constant value to a function, the desired data type can be specified by prefixing `{i}/{b}/{f}/{s}` to the value. This casts the value to an int, bool, float or string, respectively.  
e.g. `"{i}42"`
```
{
  ...
  "action": {
    "type": "CallFunction",
    "form": "MCM_Demo.esp|800",
    "function": "OnSliderValueChanged",
    "params": ["{value}"]
  }
}
```

## Event Registration
Register for the `OnMCMOpen` event to be notified when the user opens the MCM menu. NOTE: the menu will be rendered by the time your Papyrus script is run, so if you want to make changes that will affect the menu, call MCM.RefreshMenu() in your OnMCMOpen function.
Register for the `OnMCMSettingChange` event to be notified when the user changes a setting. To receive events from a specified mod only, use the pipe symbol (|) followed by the mod name. Otherwise, the calling script will receive setting change events from all MCM menus.

```
Event OnQuestInit()
    playerref = Game.GetPlayer()
    RegisterForRemoteEvent(playerref, "OnPlayerLoadGame")
    RegisterCustomEvents()
    Update()
EndEvent

Event Actor.OnPlayerLoadGame(Actor akSender)
    RegisterCustomEvents()
    Update()
EndEvent

Function RegisterCustomEvents()
    RegisterForExternalEvent("OnMCMOpen", "OnMCMOpen");
    RegisterForExternalEvent("OnMCMSettingChange|MCM_Demo", "OnMCMSettingChange")
EndFunction

Function Update()
    ;update whatever variables and properties that are needed by MCM:
    ;(1) when the user loads a saved game, or
    ;(2) when MCM changes your global variables or script properties via controls
EndFunction

Function OnMCMOpen()
    Update()
    MCM.RefreshMenu()
    Debug.Notification("MCM Menu was opened")
EndFunction

Function OnMCMSettingChange(string modName, string id)
    If (modName == "MCM_Demo") ; if you registered with OnMCMSettingChange|MCM_Demo this should always be true
        If (id == "control_id")
            Debug.Notification("control_id value was changed!")
        EndIf
    EndIf
EndFunction

; Can be added to the config.json as an action/CallFunction to update internal properties and variables after MCM changes any of them
Function MCMApply()
    Update()
EndFunction
```