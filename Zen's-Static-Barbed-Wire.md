![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/a93ce4b0-a2f3-40bd-83a7-5bf805f5b0c4)

# What Is This?

_Note: this mod is disabled by default as it can have a negative impact on server performance on servers that aren't very beefy._

This mod makes non-player placed barbed wire (ie. static barbed wire) dangerous by adding Barbed Wire damage zones to them which act like player-placed barbed wire.

If a player walks into these 'static' barbed wire objects they will be cut and their clothes will be damaged.

Check out [this video](https://www.youtube.com/watch?v=VBx2pFZboXs) to see what I mean.

There is a JSON config that allows you to specify damage zones for various game objects, including how often they damage the player.

# ZenStaticBarbedWireConfig.json Config

`%server_profile/Zenarchist/ZenStaticBarbedWireConfig.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "3", // Don't touch this</span>
<span class="line_wrapper">    "TurnedOn": 1, // Enable/disable this mod</span>
<span class="line_wrapper">    "DumpObjects": 0, // Dump and save positions of all static "WireTypes" listed below</span>
<span class="line_wrapper">    "WireTypes": [</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "TypeName": "misc_barbedwire", // This is the static object you want to detect</span>
<span class="line_wrapper">            "TurnedOn": 1, // This enable/disables this particular object</span>
<span class="line_wrapper">            "MinExtents": "-2.2 -1 -1", // Sets the minimum trigger area extents (in meters)</span>
<span class="line_wrapper">            "MaxExtents": "2 1 1", // Sets the maximum trigger area extents (in meters)</span>
<span class="line_wrapper">            "AmmoName": "BarbedWireHit", // Sets the ammo type (for eg. you could make electric barbed wire)</span>
<span class="line_wrapper">            "LoopInterval": 2.0, // Not really sure - delay between checking for entities to damage?</span>
<span class="line_wrapper">            "DeferDuration": 0.5, // Not really sure - set to same value as Fireplace</span>
<span class="line_wrapper">            "DamageZones": [ // List of zones to damage/cut the player</span>
<span class="line_wrapper">                "Torso",</span>
<span class="line_wrapper">                "LeftHand",</span>
<span class="line_wrapper">                "RightHand",</span>
<span class="line_wrapper">                "RightLeg",</span>
<span class="line_wrapper">                "LeftLeg",</span>
<span class="line_wrapper">                "RightFoot",</span>
<span class="line_wrapper">                "LeftFoot"</span>
<span class="line_wrapper">            ]</span>
<span class="line_wrapper">        },</span></pre>

# Master Config

Note: this mod is disabled by default as it can have a negative impact on server performance on servers that aren't very beefy.

To enable this mod set `"ZenStaticBarbedWire": 1` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`

