# Requirements

This modpack requires [Community Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=1559212036) mod to work.

# General Setup Guide

[Click here](https://github.com/ZenarchistCode/ZenModPack/wiki/XMLs-and-JSON-Examples) for a guide on how my modpack's JSON and XML config works.

The first thing I recommend doing is setting up a custom `types.xml` folder structure to keep all my mod entries separate from other mods and vanilla config.

The way to do this is easy, just open this file:

`%server_folder/mpmissions/map_name/cfgeconomycore.xml`

And add this code to it underneath the `</defaults>` tag:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">ce</span> folder<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">db/CustomTypes/Zenarchist</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">file</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">types.xml</span><span style="color:#02d045; ">"</span> type<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">types</span><span style="color:#02d045; ">"</span> <span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">file</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">events.xml</span><span style="color:#02d045; ">"</span> type<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">events</span><span style="color:#02d045; ">"</span> <span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">file</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">cfgspawnabletypes.xml</span><span style="color:#02d045; ">"</span> type<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">spawnabletypes</span><span style="color:#02d045; ">"</span> <span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">ce</span><span style="color:#fb8400; ">&gt;</span></span></pre>

Then create this folder structure: `%server_folder/mpmissions/map_name/db/CustomTypes/Zenarchist`

And either paste in the XML files from this [example XML config](https://github.com/ZenarchistCode/ZenModPackExamples/tree/XML), or create these two text files and add the types in separately for each mod you plan to use:

`%server_folder/mpmissions/map_name/db/CustomTypes/Zenarchist/types.xml`

`%server_folder/mpmissions/map_name/db/CustomTypes/Zenarchist/cfgspawnabletypes.xml`

This will keep all my mod's types entries separate from other mods + the vanilla XMLs.

For those new to server admin, you can do this for any mod's `types.xml` and you can even split up the vanilla types.xml to separate food/ammo/weapons etc to keep things better organized.

# JSON Config:

The JSON config files for each mod will be automatically generated the first time you start your server with my modpack installed.

You can view my personal server's JSON config setup by [clicking here](https://github.com/ZenarchistCode/ZenModPackExamples/tree/JSON/Zenarchist) if you want to use them for reference or just copy & paste my server config.

There's a lot to learn and tweak with these mods, but I've made them as auto-pilot as possible and configuring them individually is mostly optional - but I highly recommend looking through my example files to get an idea of how the mods work and how to tweak their settings.

# Templates & Examples

Inside the mod folder from the Steam Workshop of this packed mod, you will find a bunch of example templates & config copied directly from my server at HardcoreDayZ.com

This is probably the best resource for learning how everything works particularly with my `types.xml` config and the more complex mods with JSON config, like my Treasure mod in particular which has a bunch of loot categories and pre-defined loot config etc.