_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenCombineJSON` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

# What Is This?

This mod allows you to specify which items can be combined together to restore their quantity bars, via JSON config.

# Config

Config file: `profiles/Zenarchist/ZenCombineViaJSONConfig.json`

```json
{
    "ConfigVersion": "1.29.1", // Don't touch
    "CanBeCombined": [ // List of items which the player can combine
        "EpoxyPutty",
        "ElectronicRepairKit",
        "WeaponCleaningKit",
        "SewingKit",
        "LeatherSewingKit",
        "TireRepairKit",
        "Rice",
        "PowderedMilk",
        "GardenLime",
        "DuctTape"
    ]
}
```