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

# Default Config

Here is an example of the default config (may change as mods are added over time):

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper"><span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ConfigVersion</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ModEnabled</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTimeBomb</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenWolfMask</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenLeftovers</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenEarPlugs</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenAntiCombatLogout</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenGhillie</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenGraves</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenRepairPumps</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenImmersiveLogin</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenCauseOfDeath</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenChess</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenRepairWells</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenCamoCamp</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenNotes</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenBrokenGlasses</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTreasure</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTireRack</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenAutoRun</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenCarWorkench</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenFireFuel</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenCatchRain</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenOpenCansRock</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span></span>
<span class="line_wrapper">    <span style="color:#b060b0; ">}</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ServerSideModEnabled</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenFireWood</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenChickenCoops</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenZippo</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenWeatherConfig</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">0</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTreesplosions</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenPersistentTrees</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">        <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenZombieDoors</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span></span>
<span class="line_wrapper">    <span style="color:#b060b0; ">}</span></span>
<span class="line_wrapper"><span style="color:#b060b0; ">}</span></span></pre>