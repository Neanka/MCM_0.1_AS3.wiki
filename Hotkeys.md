# About Hotkeys
Hotkeys are a powerful feature of the MCM that allows for the execution of a mod action when a key is pressed.

Conflict detection is built-in - users will be asked whether to replace a key already bound to another mod action. Attempting to bind a key to an existing in-game function will result in a warning message.

All registered MCM hotkeys will also be displayed in the Hotkey Manager page for centralized management.

# Defining Hotkeys
All hotkeys that a mod provides must be defined in `MCM\Config\ModName\keybinds.json`.

A hotkey must have an ID, a short description (for conflict resolution purposes), and an associated action.

## Action Types
### 1. CallFunction
Calls a Papyrus function on the specified form.

### 2. CallGlobalFunction
Calls a global Papyrus function on the specified script.

### 3. SendEvent
Sends the `OnControlDown`/`OnControlUp` event to the specified form with the keybind's ID as the control name.  
This action type can be used to determine whether a key is currently being held down.  
Note that `OnControlUp` is only applicable for single-key hotkeys. The event will not be dispatched for hotkeys with modifiers (e.g. `Ctrl-Shift-T`)

### 4. RunConsoleCommand
Runs the specified console command. This will also log the command to the command console.

# Example
```
{
  "modName": "MCM_Demo",
  "keybinds": [
    {
      "id": "demoHotkey1",
      "desc": "Display Messagebox via CallFunction",
      "action": {
        "type": "CallFunction",
        "form": "MCM_Demo.esp|800",
        "function": "ShowMessageBox",
        "params": ["Hello world!"]
      }
    },
    {
      "id": "demoHotkey2",
      "desc": "Display Messagebox via CallGlobalFunction",
      "action": {
        "type": "CallGlobalFunction",
        "script": "Debug",
        "function": "Messagebox",
        "params": ["Hello world! (via global function)"]
      }
    },
    {
      "id": "demoHotkey3",
      "desc": "Toggle Menu Display",
      "action": {
        "type": "RunConsoleCommand",
        "command": "ToggleMenus"
      }
    },
    {
      "id": "demoHotkey4",
      "desc": "Notification Demo",
      "action": {
        "type": "SendEvent",
        "form": "MCM_Demo.esp|800"
      }
    }
  ]
}
```
The `form` field accepts the plugin name and the form ID of the form that you want to call a function on. In most cases, this form is a Quest.

For example, if your quest has the formID 0000173E, then you would specify "MyMod.esp|173E" as the form parameter. This tells the MCM where the function is located in.