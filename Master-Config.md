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

All my mods now use [Community Framework](https://steamcommunity.com/workshop/filedetails/?id=1559212036) for vanilla item data persistence.

This means you can safely enable/disable mods within this master config whenever you want. 

As for removing my modpack from your server mid-wipe - only do this if you have not enabled spawning of custom gear, because if a player has a modded item in their inventory when you remove the corresponding mod, it might corrupt their character. So always backup your storage folder before adding/removing mods (or PBO files from your server's custom modpack) just in case!

# Mods

Here is a list of mods which can be enabled/disabled via `ZenModPackConfig.json` and a brief description of what each mod does - check their corresponding wiki for more specific information and setup/config instructions.

| Mod | Description |
|-----|------------|
| **ZenAlcohol** | Drinking too much alcohol makes the player sick. |
| **ZenAllowMapBagSlot** | Allows placing map items on bag tool slot. |
| **ZenAntiCombatLogout** | Prevents people logging out too soon after combat. |
| **ZenAutoConvertStash** | Converts buried dirt stashes to snow texture on snow maps. |
| **ZenAutoRun** | Enables players to auto-run in-game via hotkey. |
| **ZenAutoStackItems** | Enables auto-stack of stackable looted items. |
| **ZenAutoWinterDetect** | Prevents digging crops on winter modded maps. |
| **ZenBackwardsCaps** | Enables players to turn baseball caps backwards. |
| **ZenBasebuildingConfig** | Enables basebuilding config file features. |
| **ZenBatteryPASPersistence** | Enables PA systems to save attached car battery on restarts. |
| **ZenBetterChatFont** | Uses a better font style for game chat. |
| **ZenBloodDrips** | Enables blood drops for wounded players and animals. |
| **ZenBrokenGlasses** | Enables broken glass visual effect for damaged glasses/goggles. |
| **ZenBuildingDescription** | Enables hold F to list building material requirements. |
| **ZenCampSites** | Enables dynamic camp site spawns with fireplaces and loot in them. |
| **ZenCamoCamp** | Enables crafting my custom camo net shelter kit. |
| **ZenCanteenTablets** | Enables being able to attach chlorine tablets on canteens. |
| **ZenCarAttachments** | Enables extra car attachments to place tools onto cars. |
| **ZenCarBatteryIcon** | Enables the car battery's charge status as an LED light on HUD. |
| **ZenCarCompass** | Enables attaching compass to dashboard of certain cars. |
| **ZenCarGlovebox** | Enables a glovebox storage compartment only visible inside cars. |
| **ZenCarWorkbench** | Enables crafting my custom car workbench storage item kit. |
| **ZenCarsCutDownTrees** | Enables car crashes to knock down large trees & bushes. |
| **ZenCatchRain** | Enables player to catch heavy rain in water containers. |
| **ZenCauseOfDeath** | Enables players to check the cause of death of dead players. |
| **ZenChess** | Enables crafting my custom chess board and chess pieces. |
| **ZenChickenCoops** | Enables harvesting feathers from chicken coops. |
| **ZenChristmasTreeCraft** | Enables crafting my custom Christmas tree kit. |
| **ZenComboLocks** | Enables enhance vanilla combination lock functionality. |
| **ZenCombineJSON** | Lets you specify which items can be combined via JSON config. |
| **ZenCraftRagHands** | Enables player ability to craft rags from clothes with bare hands. |
| **ZenCraftingSounds** | Enables my custom crafting sounds mod. |
| **ZenDoubleArmbands** | Enables crafting double-armbands. |
| **ZenDropRuinedClothing** | Player gear which is ruined drops to the ground automatically. |
| **ZenDynamicZoneLoot** | Allows specifying custom loot to spawn in artillery gas zones. |
| **ZenEarPlugs** | Enables players to use the ear plugs hotkey. |
| **ZenFireFuel** | Enables pouring fuel onto fires to make them last longer. |
| **ZenFireWood** | Enables players to harvest firewood from static wood piles. |
| **ZenFireplaceStick** | Enables players to place sharp sticks at fires to cook with. |
| **ZenFishingConfig** | Enables overriding vanilla fishing config via JSON file. |
| **ZenFixCarAttachmentGUI** | Fixes nullpointer spam when adding too many attachments to GUIInventoryAttachmentsProps |
| **ZenGhillie** | Enables crafting ghillies out of camo nets. |
| **ZenGraves** | Enables player stash graves to spawn if their corpse despawns with gear. |
| **ZenGroundCleaning** | Enables players to delete clutter objects like rocks & tree stumps. |
| **ZenHideGearInCars** | Hides 1PP items on player's shoulders when they get into driver seat. |
| **ZenHints** | Enables customized game loading screen hints config. |
| **ZenHologram** | Enables all objects to be auto-hologrammed when deploying them. |
| **ZenHologramControls** | Enables players to use CTRL + mouse wheel to move deployment holograms. |
| **ZenImmersiveChatHUD** | Enables in-game chat to appear above the player's head MMORPG style. |
| **ZenImmersiveLogin** | Makes the player login with a black screen and using lying down sleep emote. |
| **ZenInformWeaponStateBug** | Informs the player if their gun is likely to have ghost bullets. |
| **ZenInventoryAnimation** | Enables the search inventory animation when player inventory is open. |
| **ZenKnifeGardens** | Allows players to dig greenhouse gardens using a knife or screwdriver. |
| **ZenLazyActions** | Allows players to hold CTRL + left click to auto-hold for actions. |
| **ZenLeftovers** | Enables players dropping empty junk items when food/meds are consumed. |
| **ZenLogPiles** | Enables players to harvest logs from static log piles using saws. |
| **ZenMagObfuscation** | Enables magazine obfuscation to hide bullet count. |
| **ZenMap** | Enables my custom map enhancements for vanilla DayZ in-game map. |
| **ZenMusic** | Enables my music mod features. |
| **ZenNightConfig** | Enables setting night time darkness settings via JSON config. |
| **ZenNotes** | Enables writing persistent notes on paper using a pen. |
| **ZenNotifications** | Enables customized notification GUI settings and chat message hooks via JSON. |
| **ZenOpenCansRock** | Enables players to open cans by smashing them on rocks (spilling most). |
| **ZenPainting** | Enables my custom painting mod JSON config. |
| **ZenPersistentTrees** | Enables cut-down trees and bushes to be persistent across restarts. |
| **ZenPimpMyRide** | Enables players to attach glowsticks to the underside of their cars. |
| **ZenRadioPlugin** | Enables custom soundsets to play across all the in-game transceivers. |
| **ZenRaidAlarm** | Enables crafting my Discord raid alarm station for base raiding notifications. |
| **ZenRebuildableWells** | Enables defunct wells to be rebuildable if players find the materials required. |
| **ZenRepairJSON** | Enables repairable items JSON - specify which items can be repaired by what via JSON. |
| **ZenRepairPumps** | Enables fuel pumps to break and require repairing with a wrench. |
| **ZenRepairWells** | Enables wells to break and require repairing with a wrench. |
| **ZenServerGUI** | Enables my custom server information panel GUI. |
| **ZenShelterCargo** | Enables crafted shelters to have varying cargo sizes based on difficulty to craft. |
| **ZenShove** | Enables players to shove restrained players in the direction they're facing without harm. |
| **ZenSleep** | Enables my immersive sleeping mod. |
| **ZenSplitUI** | Enables players to hold CTRL + left click to specify item split quantities. |
| **ZenStaminaSlope** | Makes players lose stamina much faster when running up steep hills. |
| **ZenTerritories** | Enables my custom territory mod (based on Basic Territories). |
| **ZenTimeBomb** | Enables players to attach grenades to alarm clocks to make time bombs. |
| **ZenTireRack** | Enables crafting my custom tire rack storage item. |
| **ZenTreasure** | Enables my treasure photo mod. |
| **ZenTreesplosions** | Enables large explosions to cut down nearby trees and bushes. |
| **ZenWeaponEngrave** | Enables players to engrave their names into firearms. |
| **ZenWoodHealth** | Enables harvested wood to inherit the health of the tool used. |
| **ZenZombieConfig** | Enables customized zombie config and loot via JSON file. |
| **ZenZombieController** | Enables custom zombie controller - see ZenZombieControllerConfig.json for settings. |
| **ZenZombieDoors** | Enables zombies to be able to bash open closed doors. |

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