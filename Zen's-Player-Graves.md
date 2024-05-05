![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/796badb5-2337-4a64-bf83-5ab12fdb047f)

# What Is This?

This mod spawns graves on dead player bodies on server restarts.

Basically, when a player dies, if their character is older (in minutes) than the time specified in the config described below, then there is a random chance that a grave might spawn on their dead body location on the next server restart.

I made it this way so that there's an element of randomness to this mechanic. I like the idea of stumbling across a grave deep in the woods in the middle of nowhere, and digging it up to see what random loot is inside.

The loot is based on what the player had in their inventory at the time of their corpse despawning.

So if the body despawns due to no one being nearby, or it despawns during the server shutdown process, there is a random chance that a grave will be spawned at that location on the next server startup.

# Master Config

`%server_profile/Zenarchist/ZenGravesConfig.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "1", // Don't touch this</span>
<span class="line_wrapper">    "DebugOn": 1, // Turns on/off debug text log printing</span>
<span class="line_wrapper">    "DateFormat": 6, // This formats the grave date (uses the same format style as ZenNotes)</span>
<span class="line_wrapper">    "MinPlayerAgeMinutes": 90, // Minimum player character age in minutes to qualify for potential grave</span>
<span class="line_wrapper">    "MinDistanceBetweenCrosses": 10.0, // Minimum distance a grave can be spawned near another grave</span>
<span class="line_wrapper">    "ShowPlayerInfoOnCross": 1, // Enable/disable the player's info (name/cause/date), to make them anonymous set to 0</span>
<span class="line_wrapper">    "ShowPlayerName": 1, // Enable/disable displaying the player's character name</span>
<span class="line_wrapper">    "ShowPlayerAge": 1, // Enable/disable displaying the player's age (in minutes/hours)</span>
<span class="line_wrapper">    "BurySkeleton": 1, // Enable/disable creating a buried skeleton with loot on it, or just have the cross with no loot</span>
<span class="line_wrapper">    "DeleteCrossOnDig": 1, // Enable/disable deleting the cross when it's dug up (recommend leaving this on)</span>
<span class="line_wrapper">    "ChanceOfGrave": 0.8999999761581421, // Global chance of a grave appearing when a player dies (and meets minimum age requirement)</span>
<span class="line_wrapper">    "ChanceOfSkeletonClothing": 0.8999999761581421, // Chance of each of the player's clothing attachments carrying over to the skeleton</span>
<span class="line_wrapper">    "ChanceOfSkeletonItems": 0.33000001311302187, // Chance of each item contained in the player's loot spawning on the skeleton</span>
<span class="line_wrapper">    "SkeletonItemHealthModifier": 0.5, // Sets health to this % of its current health</span>
<span class="line_wrapper">    "Prefix": "RIP", // Prefix, appears before name (eg. RIP Player Name)</span>
<span class="line_wrapper">    "UnknownPerson": "unknown", // Text to display whenever the name is unknown (or ShowPlayerName is 0)</span>
<span class="line_wrapper">    "Description": "Here lies #name, who died #date #age", // Text description - #name, #date and #age are all replaced with real values</span>
<span class="line_wrapper">    "AgeText": "aged", // This is the text placed before #age (for language translations etc)</span>
<span class="line_wrapper">    "Minutes": "minutes,", // This is for language translations etc</span>
<span class="line_wrapper">    "Days": "days,", // This is for language translations etc</span>
<span class="line_wrapper">    "Weeks": "weeks,", // This is for language translations etc</span>
<span class="line_wrapper">    "Hours": "hours,", // This is for language translations etc</span>
<span class="line_wrapper">    "CauseOfDeath": "from", // This is for language translations etc</span>
<span class="line_wrapper">    "ShowCauseOfDeath": 1, // Enable/disable displaying what the player died from</span>
<span class="line_wrapper">    "IgnoreSteamIDs": [</span>
<span class="line_wrapper">        "76696969696969696" // A list of steam IDs to ignore (recommended to put your admin accounts in here)</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "NoCrossZones": [ // List of zones to NOT spawn crosses in (eg. safezones)</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "Name": "Example", // Zone cfg name</span>
<span class="line_wrapper">            "Position": [ // World position</span>
<span class="line_wrapper">                0.0,</span>
<span class="line_wrapper">                0.0,</span>
<span class="line_wrapper">                0.0</span>
<span class="line_wrapper">            ],</span>
<span class="line_wrapper">            "Distance": 100 // Radius in meters to make this zone effective</span>
<span class="line_wrapper">        }</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "CrossCauseOfDeath": [], // Text config for cause of death (the same as my Cause of Death mod)</span>
<span class="line_wrapper">    "DeadPlayers": [] // Don't touch this - this is for saving the list of dead players and loot between server restarts</span>
<span class="line_wrapper">}</span></pre>

# Master Config

To disable this mod set `"ZenGraves": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`