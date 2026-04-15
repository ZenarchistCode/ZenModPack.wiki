# ZenModPackConfig.json

When you start the server for the first time it will generate a shitload of JSON config files in the `profiles/Zenarchist/` folder.

A core modpack config will be generated in `profiles/Zenarchist/Core/ZenModPackConfig.json` where you can enable/disable mods individually.

This file generation will take a while to do its thing on the first startup, so be patient - it can take a few minutes. Once the config is generated for each mod the server startup will be much faster next time.

You can tweak each mod individually in their specific config JSON's, but to make it easier to turn mods on/off in one place I also included a master config which also syncs to the client where necessary.

This allows you to enable/disable certain crafting recipes etc, so you have full control over which mods to turn on or off.

The mod pack has been written to be as efficient as possible - so if you disable a mod, none of its code will run, so having disabled mods on the list shouldn't have any noticeable negative impact on server performance. 

Even if you only want to use a couple of my mods, I still recommend using this modpack over the individual mods as the versions included in this modpack are kept up-to-date and bug-free and I don't always have time to update the old standalone mods on the workshop.

There are two lists in this file:

`ModEnabled` and `ServerSideModEnabled`

`ModEnabled` lists all mods which require client syncronization, such as mods that have crafting recipes or actions that need to be checked client-side.

`ServerSideModEnabled` are all mods which don't require client sync and only run on the server. Set them to 1 or 0 to enable/disable.

All my mods now use Community Framework for item persistence, so the mods should be safe to add/remove mid-wipe (but always backup your storage folder first just in case!)

# Mods

[b]ZenAlcohol[/b]: Drinking too much alcohol makes the player sick.
[b]ZenAllowMapBagSlot[/b]: Allows placing map items on bag tool slot.
[b]ZenAntiCombatLogout[/b]: Prevents people logging out too soon after combat.
[b]ZenAutoConvertStash[/b]: Converts buried dirt stashes to snow texture on snow maps.
[b]ZenAutoRun[/b]: Enables players to auto-run in-game via hotkey.
[b]ZenAutoStackItems[/b]: Enables auto-stack of stackable looted items.
[b]ZenAutoWinterDetect[/b]: Prevents digging crops on winter modded maps.
[b]ZenBackwardsCaps[/b]: Enables players to turn baseball caps backwards.
[b]ZenBasebuildingConfig[/b]: Enables basebuilding config file features.
[b]ZenBatteryPASPersistence[/b]: Enables PA systems to save attached car battery on restarts.
[b]ZenBetterChatFont[/b]: Uses a better font style for game chat.
[b]ZenBloodDrips[/b]: Enables blood drops for wounded players and animals.
[b]ZenBrokenGlasses[/b]: Enables broken glass visual effect for damaged glasses/goggles.
[b]ZenBuildingDescription[/b]: Enables hold F to list building material requirements.
[b]ZenCampSites[/b]: Enables dynamic camp site spawns with fireplaces and loot in them.
[b]ZenCamoCamp[/b]: Enables crafting my custom camo net shelter kit.
[b]ZenCanteenTablets[/b]: Enables being able to attach chlorine tablets on canteens.
[b]ZenCarAttachments[/b]: Enables extra car attachments to place tools onto cars.
[b]ZenCarBatteryIcon[/b]: Enables the car battery's charge status as an LED light on HUD.
[b]ZenCarCompass[/b]: Enables attaching compass to dashboard of certain cars.
[b]ZenCarGlovebox[/b]: Enables a glovebox storage compartment only visible inside cars.
[b]ZenCarWorkbench[/b]: Enables crafting my custom car workbench storage item kit.
[b]ZenCarsCutDownTrees[/b]: Enables car crashes to knock down large trees & bushes.
[b]ZenCatchRain[/b]: Enables player to catch heavy rain in water containers.
[b]ZenCauseOfDeath[/b]: Enables players to check the cause of death of dead players.
[b]ZenChess[/b]: Enables crafting my custom chess board and chess pieces.
[b]ZenChickenCoops[/b]: Enables harvesting feathers from chicken coops.
[b]ZenChristmasTreeCraft[/b]: Enables crafting my custom Christmas tree kit.
[b]ZenComboLocks[/b]: Enables enhance vanilla combination lock functionality.
[b]ZenCombineJSON[/b]: Lets you specify which items can be combined via JSON config.
[b]ZenCraftRagHands[/b]: Enables player ability to craft rags from clothes with bare hands.
[b]ZenCraftingSounds[/b]: Enables my custom crafting sounds mod.
[b]ZenDoubleArmbands[/b]:
[b]ZenDropRuinedClothing[/b]:
[b]ZenDynamicZoneLoot[/b]:
[b]ZenEarPlugs[/b]:
[b]ZenFireFuel[/b]:
[b]ZenFireWood[/b]:
[b]ZenFireplaceStick[/b]:
[b]ZenFishingConfig[/b]:
[b]ZenFixCarAttachmentGUI[/b]:
[b]ZenGhillie[/b]:
[b]ZenGlovebox[/b]:
[b]ZenGraves[/b]:
[b]ZenGroundCleaning[/b]:
[b]ZenHideGearInCars[/b]:
[b]ZenHints[/b]:
[b]ZenHologram[/b]:
[b]ZenHologramControls[/b]:
[b]ZenImmersiveChatHUD[/b]:
[b]ZenImmersiveLogin[/b]:
[b]ZenInformWeaponStateBug[/b]:
[b]ZenInventoryAnimation[/b]:
[b]ZenItemTimestamp[/b]:
[b]ZenKnifeGardens[/b]:
[b]ZenLazyActions[/b]:
[b]ZenLeftovers[/b]:
[b]ZenLogPiles[/b]:
[b]ZenMagObfuscation[/b]:
[b]ZenMap[/b]:
[b]ZenModLogger[/b]:
[b]ZenMusic[/b]:
[b]ZenNightConfig[/b]:
[b]ZenNotes[/b]:
[b]ZenNotifications[/b]:
[b]ZenOpenCansRock[/b]:
[b]ZenPainting[/b]:
[b]ZenPersistentTrees[/b]:
[b]ZenPimpMyRide[/b]:
[b]ZenRadioPlugin[/b]:
[b]ZenRaidAlarm[/b]:
[b]ZenRebuildableWells[/b]:
[b]ZenRepairJSON[/b]:
[b]ZenRepairPumps[/b]:
[b]ZenRepairWells[/b]:
[b]ZenServerGUI[/b]:
[b]ZenShelterCargo[/b]:
[b]ZenShove[/b]:
[b]ZenSleep[/b]:
[b]ZenSplitUI[/b]:
[b]ZenStaminaSlope[/b]:
[b]ZenTerritories[/b]:
[b]ZenTimeBomb[/b]:
[b]ZenTireRack[/b]:
[b]ZenTreasure[/b]:
[b]ZenTreesplosions[/b]:
[b]ZenWeaponEngrave[/b]:
[b]ZenWoodHealth[/b]:
[b]ZenZombieConfig[/b]:
[b]ZenZombieController[/b]:
[b]ZenZombieDoors[/b]:

# Default Config

Here is an example of the default config (may change as mods are added over time):

```
{
    "ConfigVersion": "1.29.1",
    "ModEnabled": {
        "ZenAllowMapBagSlot": 1,
        "ZenInventoryAnimation": 1,
        "ZenMagObfuscation": 1,
        "ZenBasebuildingConfig": 1,
        "ZenRepairPumps": 1,
        "ZenWeaponEngrave": 1,
        "ZenShove": 1,
        "ZenBetterChatFont": 1,
        "ZenNotes": 1,
        "ZenBackwardsCaps": 1,
        "ZenGhillie": 1,
        "ZenGroundCleaning": 1,
        "ZenCarBatteryIcon": 1,
        "ZenImmersiveLogin": 1,
        "ZenAutoWinterDetect": 1,
        "ZenAntiCombatLogout": 1,
        "ZenFireplaceStick": 1,
        "ZenKnifeGardens": 1,
        "ZenBuildingDescription": 1,
        "ZenCombineJSON": 1,
        "ZenCauseOfDeath": 1,
        "ZenLazyActions": 1,
        "ZenSplitUI": 1,
        "ZenCamoCamp": 1,
        "ZenBrokenGlasses": 1,
        "ZenTireRack": 1,
        "ZenAutoStackItems": 1,
        "ZenFireFuel": 1,
        "ZenEarPlugs": 1,
        "ZenMap": 1,
        "ZenRaidAlarm": 1,
        "ZenPainting": 1,
        "ZenHideGearInCars": 1,
        "ZenChristmasTreeCraft": 1,
        "ZenServerGUI": 1,
        "ZenGlovebox": 1,
        "ZenComboLocks": 1,
        "ZenHints": 1,
        "ZenCarAttachments": 1,
        "ZenHologram": 1,
        "ZenFixCarAttachmentGUI": 1,
        "ZenCraftRagHands": 1,
        "ZenCatchRain": 1,
        "ZenAutoRun": 1,
        "ZenTimeBomb": 1,
        "ZenTerritories": 1,
        "ZenCanteenTablets": 1,
        "ZenRepairWells": 1,
        "ZenDoubleArmbands": 1,
        "ZenRepairJSON": 1,
        "ZenCarsCutDownTrees": 1,
        "ZenSleep": 0,
        "ZenCarGlovebox": 1,
        "ZenMusic": 1,
        "ZenChess": 1,
        "ZenCarCompass": 1,
        "ZenHologramControls": 1,
        "ZenCraftingSounds": 1,
        "ZenCarWorkbench": 1,
        "ZenImmersiveChatHUD": 1,
        "ZenPimpMyRide": 1,
        "ZenNotifications": 1,
        "ZenOpenCansRock": 1
    },
    "ServerSideModEnabled": {
        "ZenFireWood": 1,
        "ZenLeftovers": 1,
        "ZenShelterCargo": 1,
        "ZenLogPiles": 1,
        "ZenPersistentTrees": 1,
        "ZenNightConfig": 1,
        "ZenGraves": 1,
        "ZenFishingConfig": 1,
        "ZenCampSites": 1,
        "ZenAutoConvertStash": 1,
        "ZenDropRuinedClothing": 1,
        "ZenBatteryPASPersistence": 1,
        "ZenZombieDoors": 1,
        "ZenStaminaSlope": 1,
        "ZenWoodHealth": 1,
        "ZenAlcohol": 1,
        "ZenRadioPlugin": 1,
        "ZenZombieConfig": 1,
        "ZenBloodDrips": 1,
        "ZenChickenCoops": 1,
        "ZenZombieController": 1,
        "ZenDynamicZoneLoot": 1,
        "ZenInformWeaponStateBug": 1,
        "ZenTreasure": 1,
        "ZenItemTimestamp": 1,
        "ZenTreesplosions": 1,
        "ZenModLogger": 1,
        "ZenRebuildableWells": 1
    }
}
```