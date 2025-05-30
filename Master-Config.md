# ZenModPackConfig.json

When you start the server for the first time it will generate a shitload of JSON config files in the `%server_profiles/Zenarchist` folder.

This will take a while to do its thing on the first startup, so be patient - it can take a few minutes. Once the config is generated for each mod the server startup will be much faster next time.

You can tweak each mod individually in their specific config JSON's, but to make it easier to turn mods on/off in one place I also included a master config which also syncs to the client where necessary.

This allows you to enable/disable certain crafting recipes etc, so you have full control over which mods to turn on or off.

The mod pack has been written to be as efficient as possible - so if you disable a mod, none of its code will run, so having disabled mods on the list shouldn't have any noticeable negative impact on server performance. 

Even if you only want to use a couple of my mods, I still recommend using this modpack over the individual mods as the versions included in this modpack are kept up-to-date and bug-free and I don't always have time to update the old standalone mods on the workshop.

There are two lists in this file:

`ModEnabled` and `ServerSideModEnabled`

`ModEnabled` lists all mods which require client syncronization, such as mods that have crafting recipes or actions that need to be checked client-side.

`ServerSideModEnabled` are all mods which don't require client sync and only run on the server. Set them to 1 or 0 to enable/disable.

`PersistentModEnabled` are all mods which require a wipe before enabling/disabling. All these mods are disabled by default. It's recommended to only enable or disable these mods after a fresh server database wipe to avoid corruption issues as these mods save data directly onto items and/or players in the game's database files.

# Default Config

Here is an example of the default config (may change as mods are added over time):

```
{
    "ModEnabled": {
        "ZenInventoryAnimation": 1,
        "ZenNotes": 1,
        "ZenBasebuildingConfig": 1,
        "ZenRepairPumps": 0,
        "ZenShove": 1,
        "ZenTireRack": 0,
        "ZenBackwardsCaps": 1,
        "ZenGhillie": 1,
        "ZenServerGUI": 1,
        "ZenImmersiveLogin": 1,
        "ZenAntiCombatLogout": 1,
        "ZenMap": 1,
        "ZenCauseOfDeath": 1,
        "ZenSplitUI": 1,
        "ZenCamoCamp": 1,
        "ZenBrokenGlasses": 1,
        "ZenBasebuldingConfig": 1,
        "ZenFireFuel": 1,
        "ZenEarPlugs": 1,
        "ZenRaidAlarm": 1,
        "ZenPainting": 1,
        "ZenSaneHatchet": 1,
        "ZenGlovebox": 1,
        "ZenHologram": 1,
        "ZenCatchRain": 1,
        "ZenAutoRun": 1,
        "ZenTimeBomb": 1,
        "ZenTerritories": 1,
        "ZenCanteenTablets": 1,
        "ZenRepairWells": 0,
        "ZenMusic": 1,
        "ZenChess": 1,
        "ZenCraftingSounds": 1,
        "ZenCarWorkbench": 0,
        "ZenImmersiveChatHUD": 1,
        "ZenPimpMyRide": 1,
        "ZenOpenCansRock": 1
    },
    "ServerSideModEnabled": {
        "ZenFireWood": 1,
        "ZenLeftovers": 1,
        "ZenStaticBarbedWire": 0,
        "ZenPersistentTrees": 0,
        "ZenModLogger": 1,
        "ZenGraves": 0,
        "ZenZombieConfig": 1,
        "ZenBloodDrips": 0,
        "ZenChickenCoops": 1,
        "ZenDynamicZoneLoot": 1,
        "ZenShelterCargo": 1,
        "ZenCampSites": 0,
        "ZenNightConfig": 1,
        "ZenTreesplosions": 1,
        "ZenZombieDoors": 1,
        "ZenTreasure": 1
    },
    "PersistentModEnabled": {
        "ZenComboLocks": 1,
        "ZenSleep": 1,
        "ZenWeaponEngrave": 1,
        "ZenAlcohol": 1
    }
}
```