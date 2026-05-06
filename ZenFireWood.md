_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenFireWood` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/fed437f6-f157-43c5-a0b7-c8351daf48da)

# What Is This?

This mod adds the ability to harvest firewood from static wood piles and reserves.

You can harvest firewood with your hands, but it takes longer and has the chance to cut you if you're not wearing gloves.

Using a tool like an axe or hatchet is much faster, doesn't have a chance to cut you, but will damage your tool over time.

Wood piles have a limited supply that can be configured by server owners. Once that supply is exhausted, the wood pile cannot be harvested anymore.

# How It Works:

The mod spawns invisible objects on every wood pile on the map based on the objects you define in the json config.

By default the mod will automatically detect the static object types that contain these words in their classname: _woodreserve, _woodpile_forest, _woodpile1, _woodpile2

For each wood pile object type you can configure the chance of bleeding, the minimum & maximum wood quantity you can harvest before the pile turns rotten, the damage done to gloves and the damage done to tools (axes etc). You can also configure the message sent to players when the wood pile is exhausted (so you can translate it to other languages).

Note: When you run your server for the first time after installing the mod, the mod will take some time to automatically detect all the hooked objects and saves them to the json DB located in `mpmissions/map_name/storage_1/zenarchist/hookspawnerdb/XXX_DB.json`

Depending on the map and how many wood piles are on it, I recommend waiting at least a couple of minutes for the json config to update. Once it has updated, you may want to restart your server one more time as the server seems to lag out for a while after detecting all the objects initially.

Once the mod has analyzed the map and detected all the firewood piles it will save their locations to the json config and the next restart will not lag at all. Set DebugOn to 1 in the json config to see the firewood objects visually - by default they spawn invisible, but changing this to 1 will spawn them in as red rectangles so you can confirm they are working.

If you add new wood piles or have some other reason to want to re-scan the map for wood piles, set DumpObjectLocations to 1 in the json config file. And if you want to temporarily disable the wood piles for any reason, set SpawnFirewoodObjects to 0.

It works with the vanilla static objects and any bldr_ objects placed with the DayZ Editor or spawned in with the json/init.c/etc methods.

This means you can place fire wood piles out on the ice on Namalsk for example, and you can create fires out of wood piles at military bases etc.

So check out the source code if you're wanting to add dynamic interactions to other static objects other than fire wood piles.

# Config

Config file: `profiles/Zenarchist/ZenFirewoodPilesConfig.json`

```json
{
    "ConfigVersion": "1.29.1", // Don't touch
    "DumpAllObjects": 0, // Set to 1 to force a new object scan & position dump
    "SpawnMapGroupPosXML": 0, // Set to 1 to spawn a mapgrouppos_new_entries.xml file in the profiles root folder
    "SpawnObjects": 1, // Set to 0 to disable spawning the invisible wood piles (ie. disable the mod)
    "SpawnHooks": [], // A list of static objects to scan and hook onto
    "DebugOn": 0, // Set to 1 to enable debug mode (lets you see the invisible wood pile objects in-game)
    "NoWoodLeftMessage": "#STR_ZenWoodPileWetRotten", // The text message sent to players when wood is all gone
    "WoodTypes": [] // Wood pile config for specific wood pile types
}
```
