![modicon](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/955a6ad9-a92b-4c53-a0ed-eff5773cbaa3)

# What Is This?

This mod adds random camp sites that spawn around the map for players to stumble across.

They're essentially just a random event intended to make exploration more interesting - spotting a distant campfire at night time can attract players towards it like a moth to flame.

By default the camp sites are just leather shelters with some hunting loot in them and a couple of hunter zombies that can spawn on them, but the mod comes with a completely customizable JSON config to spawn whatever objects, loot and creatures you like.

# How It Works

With the default settings, every X seconds (2700 by default, which is 45 minutes) a new camp site will spawn at a random location according to the list of locations in the config file.

The camp site just consists of a fireplace and a shelter filled with loot, and optionally you can spawn a random number of zombies nearby (0-2 by default).

The camps will despawn after a while if no one finds them.

# ZenCampSitesConfig.json

<pre class="code_syntax" style="color:#000000;background:#ffffff;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "1", // Don't touch this</span>
<span class="line_wrapper">    "LogsOn": 0, // Turns on/off server text logs (used for debugging etc)</span>
<span class="line_wrapper">    "DebugOn": 0, // Turns on/off debug mode (will display in-game messages + teleport player to camps when they spawn</span>
<span class="line_wrapper">    "SpawnSecs": 2700, // Seconds between spawning a new camp</span>
<span class="line_wrapper">    "PlayerDetectZone": 300, // If a player is detected inside this range (meters) no camp spawns</span>
<span class="line_wrapper">    "MinHealthPercent": 33, // Minimum health % of spawned loot</span>
<span class="line_wrapper">    "MaxHealthPercent": 100, // Maximum health % of spawned loot</span>
<span class="line_wrapper">    "MinFireDistance": 2.0, // Minimum radius distance the shelter spawns from the fire (meters)</span>
<span class="line_wrapper">    "MaxFireDistance": 3.0, // Maximum radius distance the shelter spawns from the fire (meters)</span>
<span class="line_wrapper">    "MinZombies": 0, // Global minimum zombies per camp site</span>
<span class="line_wrapper">    "MaxZombies": 2, // Global maximum zombies per camp site</span>
<span class="line_wrapper">    "ZombieTypes": [ // Zombies type list</span>
<span class="line_wrapper">        "ZmbM_HunterOld_Autumn",</span>
<span class="line_wrapper">        "ZmbM_HunterOld_Spring",</span>
<span class="line_wrapper">        "ZmbM_HunterOld_Summer"</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "PredefinedLoot": [ // Predefined loot config</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "ConfigName": "HuntingLoot", // Name for this preset</span>
<span class="line_wrapper">            "MinZombies": 0, // Minimum zombies (overrides global setting)</span>
<span class="line_wrapper">            "MaxZombies": 2, // Minimum zombies (overrides global setting - set to 0 to use global setting)</span>
<span class="line_wrapper">            "Loot": [ // Loot list for this predefined loot config</span>
<span class="line_wrapper">                {</span>
<span class="line_wrapper">                    "ClassName": "Mosin9130_Camo",</span>
<span class="line_wrapper">                    "MinQuantity": 1,</span>
<span class="line_wrapper">                    "MaxQuantity": 1,</span>
<span class="line_wrapper">                    "SpawnChance": 0.5</span>
<span class="line_wrapper">                },</span>
<span class="line_wrapper">                {</span>
<span class="line_wrapper">                    "ClassName": "PUScopeOptic",</span>
<span class="line_wrapper">                    "MinQuantity": 1,</span>
<span class="line_wrapper">                    "MaxQuantity": 1,</span>
<span class="line_wrapper">                    "SpawnChance": 0.5</span>
<span class="line_wrapper">                },</span>
<span class="line_wrapper">                {</span>
<span class="line_wrapper">                    "ClassName": "Ammo_762x54",</span>
<span class="line_wrapper">                    "MinQuantity": 10,</span>
<span class="line_wrapper">                    "MaxQuantity": 20,</span>
<span class="line_wrapper">                    "SpawnChance": 0.5</span>
<span class="line_wrapper">                }</span>
<span class="line_wrapper">            ]</span>
<span class="line_wrapper">        }</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "CampSites": [ // List of camp site positions</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "CampName": "HuntingCamp", // Name of this camp position</span>
<span class="line_wrapper">            "Location": [ // Vector location of this camp position (Y coord doesn't matter)</span>
<span class="line_wrapper">                620.97998046875,</span>
<span class="line_wrapper">                0.0,</span>
<span class="line_wrapper">                12031.560546875</span>
<span class="line_wrapper">            ],</span>
<span class="line_wrapper">            "TentType": "ZenCamps_ShelterLeather", // Tent classname object</span>
<span class="line_wrapper">            "PredefinedLoot": "HuntingLoot", // Predefined loot type</span>
<span class="line_wrapper">            "Loot": [] // Specific loot list (works like predefined loot, but can be used to make a specific loot list for this camp)</span>
<span class="line_wrapper">        },</span></pre>

# Master Config

To disable this mod set `"ZenCampSites": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`