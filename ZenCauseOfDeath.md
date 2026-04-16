_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenCauseOfDeath` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/136c62d5-3f63-4dc9-995a-cc1933fdae0a)

# What Is This?

This mod adds the ability to check other player's cause of death.

Simply walk up to a dead player and hold F on them to check for a cause of death.

The causes are configurable in the server-side json file (for changing the text/language).

# Config

Config File: `%server_profile/Zenarchist/ZenCauseOfDeathConfig.json`

```
{
    "ConfigVersion": "1.29.1", // Don't touch
    "CauseOfDeathPrefix": "#STR_ZenCOD_Text0", // It appears this person's cause of death was
    "CauseOfDeathDefs": [ // List of ammo types and their text
        {
            "AmmoTypeCfg": "melee",
            "CauseMessage": "#STR_ZenCOD_Text3"
        }
```