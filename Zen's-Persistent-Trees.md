![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/445ad6eb-8f53-42ac-b275-5e3c032bc6ba)

# What Is This?

This small and simple mod adds persistent trees to DayZ.

Requires [Community Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) mod to work.

# How Does It Work?

Whenever a player cuts down a tree or bush, the server will save that info to a JSON config file when the server shuts down.

Upon the next restart, the script will cut down any trees that were cut down on the previous session.

You can specify how long a tree or bush takes to respawn (in seconds) in the JSON config. By default it's set to 3 real-life days.

Depending on your server type and population, you might want to increase or decrease this respawn period if the JSON file gets too large and you experience issues like slow shut-downs/start-ups when the mod is saving or loading the config file. I run a 1 week respawn on my servers without any issues.

You can also specify whether or not to save hard trees, soft trees, hard bushes and/or soft bushes.

The mod saves the "health" of each tree/bush, so for example, if a tree gives out 2 logs and a player cuts 1 log, the tree will be saved as 50% health. Then if a player cuts the tree before the respawn time is reached (3 days by default), they will only get 1 log before the tree falls down.

If a tree or bush is cut down completely, then on the next restart it will be cut down again.

When the server starts up it checks the timer for each saved tree, and if the timer has expired, it removes the entry from the config file and the tree will not be touched (essentially "respawning" it).

This mod is intended for hardcore servers, it makes basebuilding and survival a little more challenging and interesting by not being able to farm all the trees around your base after each restart making logs, planks and firewood a more valuable resources in some circumstances. And just makes the world feel more "lived in" across server restarts.

Only catch is you can no longer use cut-down trees or bushes to track players, but if a player leaves sticks/logs/firewood behind then you know it was cut down recently as these do not spawn when my mod cuts down the trees.

# ZenTreesConfig.json Config

You can modify the config for this mod in `%server_profile/Zenarchist/ZenTreesConfig.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "2", // Don't touch</span>
<span class="line_wrapper">    "TimeToRespawn": 259200, // Time in seconds until a tree respawns</span>
<span class="line_wrapper">    "TreeHard": 1, // 0/1 turns off/on large trees</span>
<span class="line_wrapper">    "TreeSoft": 1, // 0/1 turns off/on small trees</span>
<span class="line_wrapper">    "BushHard": 1, // 0/1 turns off/on heavy bushes</span>
<span class="line_wrapper">    "BushSoft": 1  // 0/1 turns off/on light bushes</span>
<span class="line_wrapper">}</span></pre>

# Master Config

To disable this mod set `"ZenPersistentTrees": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`