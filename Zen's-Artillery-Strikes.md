![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/565a6411-22bf-4b53-9efa-6b6b01690680)

# What Is This?

This mod adds artillery strike signal grenades to the loot economy.

The grenades act as smoke grenades, but shortly after pulling the pin you will hear a distant artillery barage like when a regular artillery strike occurs.

A few seconds later several bombs will drop around the smoke grenade. The bombs can be configured by the server owner to make them more or less lethal to players and infected.

I recommend removing regular red & green smoke grenades from your loot table when using this mod, unless you want players to be able to spook each other!

# ZenArtilleryConfig.json Config

`%server_profile/Zenarchist/ZenArtilleryConfig.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "3", // Don't touch this </span>
<span class="line_wrapper">    "DestroyTrees": 1, // Enable/disable the destruction of trees (Treesplosions compatibility)</span>
<span class="line_wrapper">    "Player_Kill": 0, // Does bomb contact insta-kill players?</span>
<span class="line_wrapper">    "Player_BreakLegs": 1, // Does bomb contact break legs?</span>
<span class="line_wrapper">    "Player_CauseBleeds": 1, // Does bomb contact cause bleeds?</span>
<span class="line_wrapper">    "Player_ExtraDamage": 0.0, // Don't set this higher than 0.5 or it's basically certain death and you might as well turn Player_Kill=true</span>
<span class="line_wrapper">    "SafeUnderRoof": 1, // Is player &amp; DamageObjects/Car safe from bombs while under a roof? (Doesn't apply to zombies)</span>
<span class="line_wrapper">    "Zombie_Kill": 1, // Does bomb contact kill zombies?</span>
<span class="line_wrapper">    "Animal_Kill": 1, // Does bomb contact kill animals?</span>
<span class="line_wrapper">    "MinStrikeSecs": 10, // Minimum delay before playing artillery sound</span>
<span class="line_wrapper">    "MaxStrikeSecs": 20, // Max delay before playing artillery sound</span>
<span class="line_wrapper">    "MinBombSecs": 15, // Min delay AFTER playing artillery sound for bombs to drop</span>
<span class="line_wrapper">    "MaxBombSecs": 30, // Max delay AFTER playing artillery sound for bombs to drop</span>
<span class="line_wrapper">    "MinBombs": 9, // Minimum bombs to drop</span>
<span class="line_wrapper">    "MaxBombs": 12, // Maximum bombs to drop</span>
<span class="line_wrapper">    "MinChemBombs": 1, // Minimum chemical bombs to drop for ChemGas signal grenade</span>
<span class="line_wrapper">    "MaxChemBombs": 1, // Maximum chemical bombs to drop for ChemGas signal grenade</span>
<span class="line_wrapper">    "BombDropRadius": 30, // Bomb radius from smoke grenade position - bombs are dropped within this radius (meters)</span>
<span class="line_wrapper">    "BombDamageRadius": 30, // Bomb damage radius from explosions - any objects within this distance are affected by below settings (meters)</span>
<span class="line_wrapper">    "ChemStrikeDoesDamage": 1, // If disabled then chemical artillery strikes don't damage objects/cars, they only drop gas and affect players &amp; zeds</span>
<span class="line_wrapper">    "CarMinDamage": 100, // If a car is bombed, this defines how much damage to apply to a randomly selected car part from the below list</span>
<span class="line_wrapper">    "CarMaxDamage": 250, // If a car is bombed, this defines how much damage to apply to a randomly selected car part from the below list</span>
<span class="line_wrapper">    "DamageCarParts": [ // This array defines a list of car parts that can be damaged (can be attachment slot name, attachment classname, or vehicle damage zone)</span>
<span class="line_wrapper">        "Chassis",</span>
<span class="line_wrapper">        "Engine",</span>
<span class="line_wrapper">        "FuelTank",</span>
<span class="line_wrapper">        "Reflector_1_1",</span>
<span class="line_wrapper">        "Reflector_2_1",</span>
<span class="line_wrapper">        "CarRadiator",</span>
<span class="line_wrapper">        "SparkPlug",</span>
<span class="line_wrapper">        "GlowPlug",</span>
<span class="line_wrapper">        "Wheel",</span>
<span class="line_wrapper">        "Trunk",</span>
<span class="line_wrapper">        "Door",</span>
<span class="line_wrapper">        "Hood"</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "DamageObjects": [ // This array defines any other objects that are to be affected by bombs (eg. tents, storage items, whatever you like)</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "Type": "example_object_classname",</span>
<span class="line_wrapper">            "Damage": 1000</span>
<span class="line_wrapper">        }</span>
<span class="line_wrapper">    ]</span>
<span class="line_wrapper">}</span></pre>

# Master Config

There is no master config for this mod - simply don't add it (or remove it) from your `types.xml` to stop this item from spawning.

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Artillery strike grenade --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ArtillerySmokeGrenade"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;2&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;7200&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="1"/&gt;</span>
<span class="line_wrapper">        &lt;category name="weapons"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ArtillerySmokeGrenadeChem"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;2&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="weapons"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="ContaminatedArea"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>