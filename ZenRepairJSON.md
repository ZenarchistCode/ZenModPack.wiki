_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenRepairJSON` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

# What is this?

This mod adds the ability for server admins to configure what items can be repaired by what tools via a JSON file.

# Config

Config file: `profiles/Zenarchist/ZenRepairViaJSONConfig.json`

```json
{
    "ConfigVersion": "1.29.1", // Don't touch
    "RepairConfig": {
        "AviatorGlasses": { // Item to repair
            "RepairKitConsumeQuantity": {
                "ElectronicRepairKit": 30.0 // Repair kit type + quantity usage
            }
        },
        "Canteen": {
            "RepairKitConsumeQuantity": {
                "EpoxyPutty": 30.0
            }
        },
        "FieldShovel": {
            "RepairKitConsumeQuantity": {
                "Blowtorch": 30.0
            }
        }
    }
}
```