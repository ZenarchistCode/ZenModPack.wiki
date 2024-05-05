# What Is This?

This is not really a mod, just a handful of quality-of-life functions and features to assist in my own mod functionality.

For example there is some advanced logging features that allows me to log text with timestamps to various files in folders organized by date based on their gameplay category.

It does come with some config however, so this wiki will explain what the various config does.

# ZenUtilities.json

This modpack will create a default `ZenUtilities` config file in your profiles folder `%server_root/profiles/Zenarchist/ZenUtilities.json`

Here is a description of what each setting does:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "CONFIG_VERSION": "1", // Don't touch this</span>
<span class="line_wrapper">    "ShouldLogPVP": 1, // If enabled, the mod will log PVP activities to the PVP text file</span>
<span class="line_wrapper">    "ShouldLogDeathGear": 1, // If enabled, the mod will log all of a player's inventory items upon death</span>
<span class="line_wrapper">    "ShouldDeleteGhostItems": 1, // If enabled, the mod will delete any items spawned at coords 0 0 0</span>
<span class="line_wrapper">    "ShouldLogItemCount": 1, // If enabled, the mod will log the number of items on your server listed in the below cfg</span>
<span class="line_wrapper">    "ItemTextContains": 1, // If disabled, the items below must match their item classnames EXACTLY or they won't be counted</span>
<span class="line_wrapper">    "LogItemTypes": [</span>
<span class="line_wrapper">        "Plastic_Explosive", // List of items to log the count of (saved into the profile/Zenarchist/Logs folder)</span>
<span class="line_wrapper">        "ExpansionSatchel"</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "ShouldLogRaids": 0, // If enabled, the mod will log player raid activity when ammo damage is detected on a Basebuilding object</span>
<span class="line_wrapper">    "RaidAmmo": [</span>
<span class="line_wrapper">        "ExpansionC4_Ammo", // A list of 'ammo types' to trigger the base raid logs</span>
<span class="line_wrapper">        "Plastic_Explosive_Ammo"</span>
<span class="line_wrapper">    ]</span>
<span class="line_wrapper">}</span></pre>

'Ghost Items' can occur when some mods don't handle hologram placement correctly. It's rare, but I've seen situations where sometimes there are dozens if not hundreds of objects spawned at 0 0 0 (vector.Zero) coordinates on my server due to bad hologram placement checks. Enabling `ShouldDeleteGhostItems` will delete any objects found at 0 0 0 and log them into the text logs for further investigation.

# Master Config

To disable all server logs, set `"ZenModLogger": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`