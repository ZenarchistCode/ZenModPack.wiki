![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/f6d36191-1d8d-4aba-a5c2-f66189c2ca5d)

# What Is This?

This is a modified version of affenb3rt's [PresetWeather mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2844108808).

Obviously a huge shout-out to affenb3rt for releasing his mods open-source and allowing modders like myself to modify and redistribute his code.

My version of this mod has only one major difference: the weather config in the JSON file is randomized using weighted chance rather than simply picking a random array element.

This means you can have thunderstorms/blizzards/etc weather events be more rare than regular rain/snow/clear weather etc.

There is more info on how the mod works in the form of comments inside the actual source code for those who know how to read it - check out `ZenModPack/scripts/4_world/Plugins/PluginBase/PluginZenWeatherConfig.c`

But for most server owners all you really need to know is how to configure the weather config which I'll explain below.

# ZenWeather.json Config

This mod is disabled by default since it affects the weather system which is a core element of any server. Many server owners probably do not want to override their vanilla game weather with this config, so if you want to use this mod you'll need to enable it in the Master Config (instructions below).

When you run your server for the first time with this mod enabled it will generate a JSON file in your mission folder for tweaking the weather. 

This is the file path:

`%server_root/profiles/Zenarchist/ZenWeather.json`

The mod will automatically generate a `ZenWeather.json` config file with some preset settings in it, but these will need to be tweaked as they have not been tested thoroughly and were just provided as an example template. 

My server alternates between summer/winter so my weather config is a bit more complex than most servers will require, so I did not include my server's config as a template.

But to add your own presets is fairly easy, just set the transition and duration time to 2-3 minutes per preset and set `"DebugOn": 1` in the config to test weather configs and see text messages in-game and in your server's script logs explaining what the weather system is doing.

Here is a description of each config setting:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">[</span>
<span class="line_wrapper">    {</span>
<span class="line_wrapper">        "name": "Hurricane", // Weather preset name (for your reference)</span>
<span class="line_wrapper">        "chance": 20.0, // Weighted chance of this weather being selected</span>
<span class="line_wrapper">        "transition_minutes_min": 10.0, // Minimum minutes of transition between next selected weather preset</span>
<span class="line_wrapper">        "transition_minutes_max": 20.0, // Maximum minutes of transition between next selected weather preset</span>
<span class="line_wrapper">        "duration_minutes_min": 10.0, // Minimum duration of this weather preset AFTER transition to it</span>
<span class="line_wrapper">        "duration_minutes_max": 30.0, // Maximum duration of this weather preset AFTER transition to it</span>
<span class="line_wrapper">        "overcast_min": 0.8, // Minimum % setting of this weather element (eg. 0.8 = 80% overcast)</span>
<span class="line_wrapper">        "overcast_max": 1.0, // Maximum % setting of this weather element (eg. 1.0 = 100% overcast)</span>
<span class="line_wrapper">        "fog_min": 0.9, // Minimum fog %</span>
<span class="line_wrapper">        "fog_max": 1.0, // Maximum fog %</span>
<span class="line_wrapper">        "wind_min": 0.7, // Minimum wind strength %</span>
<span class="line_wrapper">        "wind_max": 1.0, // Maximum wind strength %</span>
<span class="line_wrapper">        "rain_min": 0.9, // Minimum rain %</span>
<span class="line_wrapper">        "rain_max": 1.0, // Maximum rain %</span>
<span class="line_wrapper">        "storm": 1, // 1/0 to enable/disable thunder</span>
<span class="line_wrapper">        "thunder_timeout": 10.0 // Minimum time between thunder strikes</span>
<span class="line_wrapper">    },</span>
<span class="line_wrapper">    {</span>
<span class="line_wrapper">        "name": "Clear Skies",</span>
<span class="line_wrapper">        "chance": 200.0, // Much higher weighted chance than above preset, so will be selected more often</span>
<span class="line_wrapper">        "transition_minutes_min": 15.0,</span>
<span class="line_wrapper">        "transition_minutes_max": 30.0,</span>
<span class="line_wrapper">        "duration_minutes_min": 30.0,</span>
<span class="line_wrapper">        "duration_minutes_max": 90.0,</span>
<span class="line_wrapper">        "overcast_min": 0.0,</span>
<span class="line_wrapper">        "overcast_max": 0.30000001192092898,</span>
<span class="line_wrapper">        "fog_min": 0.0,</span>
<span class="line_wrapper">        "fog_max": 0.0,</span>
<span class="line_wrapper">        "wind_min": 0.0,</span>
<span class="line_wrapper">        "wind_max": 0.10000000149011612,</span>
<span class="line_wrapper">        "rain_min": 0.0,</span>
<span class="line_wrapper">        "rain_max": 0.0,</span>
<span class="line_wrapper">        "storm": 0,</span>
<span class="line_wrapper">        "thunder_timeout": 0.0</span>
<span class="line_wrapper">    }</span>
<span class="line_wrapper">]</span></pre>

# Weather.bin

While using this mod the weather's persistent data is saved to a `.bin` file and reloaded on each server restart.

This ensure the weather stays persistent between restarts, so if your server is mid-transition to a storm for example, then on the next restart it will continue the transition where it left off.

This also makes it easy to reset your weather. Simply delete the `weather.bin` file and your weather will be reset on the next restart.

The bin file is saved here:

`%server_root/mpmissions/map_name/storage_1/data/weather.bin`

Be careful deleting any other files in this folder as this folder stores all of your server's persistence (bases, stashes, player loot etc).

# Master Config

To disable this mod set `"ZenAutoRun": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`
