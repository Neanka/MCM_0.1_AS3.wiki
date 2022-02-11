To provide translations for a configuration menu, replace all visible text in your config file with placeholders prefixed with `$` (e.g. `$mySectionTitle`) and add translation files in `Data/Interface/Translations/` (one for each language).

The translation files are TXT files and must be named after your mod name (the value of `"modName"` in your config.json) followed by an underscore (`_`) and the two-letter code for the language; e.g. "MyMod_en.TXT" for English, "MyMod_fr.TXT" for French, "MyMod_ru.TXT" for Russian.  
The TXT files need to be encoded as UTF-16 LE (Little Endian), otherwise they will not be loaded.

The translation file contains one placeholder-translation pair per line, with the key and translation separated by a tab.  
Each line would look like this:  
`$placeholder	Translation for this placeholder`

# Example

`.../Data/MCM/Config/MyInternationalMod/config.json`

```
{
	"modName": "MyInternationalMod",
	"displayName": "My International Mod",
	"minMcmVersion": 1,
	"content": [
		{
			"type": "section",
			"text": "$generalSettings"
		},
		{
			"id": "bIsEnabled:general",
			"text": "$isEnabled",
			"type": "switcher",
			"help": "$isEnabled_help",
			"valueOptions": {
				"sourceType": "ModSettingBool"
			}
		}
	]
}
```

`.../Data/Interface/Translations/MyInternationalMod_en.TXT`

```
$generalSettings	General Settings
$isEnabled	Enable My International Mod
$isEnabled_help	Turn this off to disable My International Mod
```