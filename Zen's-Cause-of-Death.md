![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/136c62d5-3f63-4dc9-995a-cc1933fdae0a)

# What Is This?

This mod adds the ability to check other player's cause of death.

Simply walk up to a dead player and hold F on them to check for a cause of death.

The causes are configurable in the server-side json file (for changing the text/language).

# ZenCauseOfDeathConfig.json Config

`%server_profile/Zenarchist/ZenCauseOfDeathConfig.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "2", // Don't touch this</span>
<span class="line_wrapper">    "CauseOfDeathPrefix1": "It appears", // For language translations</span>
<span class="line_wrapper">    "DeadPlayerPrefix": "this", // For language translations</span>
<span class="line_wrapper">    "MaleGender": "man's", // For language translations</span>
<span class="line_wrapper">    "FemaleGender": "woman's", // For language translations</span>
<span class="line_wrapper">    "CauseOfDeathPrefix2": "cause of death was", // For language translations</span>
<span class="line_wrapper">    "CauseOfDeathDefs": [ // List of death causes based on 'ammo' type</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "AmmoType": "unknown", // Used when an ammo type can't be automatically detected</span>
<span class="line_wrapper">            "CauseMessage": "unknown"</span>
<span class="line_wrapper">        },</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "AmmoType": "zombie", // Cause message for zombie deaths. Same config template for all causes</span>
<span class="line_wrapper">            "CauseMessage": "probably the result of a zombie attack."</span>
<span class="line_wrapper">        }</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "DebugOn": 0 // Turn on/off debug mode (useful when adding new causes as it will display ammo type etc ingame)</span>
<span class="line_wrapper">}</span></pre>

# Master Config

To disable this mod set `"ZenCauseOfDeath": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`