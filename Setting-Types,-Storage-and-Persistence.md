The MCM offers three mechanisms for modders to store mod settings.
1. Mod Settings
2. Global Values
3. Papyrus

The following MCM controls accept values:

| Control Type | Value Type |
|--------------|------------|
| Switcher     | Bool, Int  |
| Slider       | Float, Int |
| Stepper      | Int        |
| Dropdown     | Int        |

To specify a value source type, set `sourceType` in the control's `valueOptions`.

Valid options for `sourceType` are:
- ModSettingBool
- ModSettingInt
- ModSettingFloat
- GlobalValue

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

# Papyrus
Modders can also store settings in their own Papyrus scripts.

There are two ways to do this:
- Adding a Papyrus action to a MCM control to pass values to a specified function when they are changed.
- Registering for a setting-changed event that the MCM dispatches whenever the user changes a setting.

## Control Action
Use the `{value}` keyword to substitute the value of a control in a Papyrus function call.
Note that the data type of the parameter will match the value type of the control. (See top of page for the table)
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
Register for the `OnMCMSettingChange` event to be notified when the user changes a setting.  
To receive events from a specified mod only, use the pipe symbol (|) followed by the mod name. Otherwise, the calling script will receive setting change events from all MCM menus.
```
Event OnInit()
    RegisterForExternalEvent("OnMCMSettingChange|MyModName", "OnMCMSettingChange")
EndEvent

Function OnMCMSettingChange(string modName, string id)
    If (modName == "MyModName")
        If (id == "MyControlID")
            Debug.Notification("MyControlID's value was changed!")
        EndIf
    EndIf
EndFunction
```