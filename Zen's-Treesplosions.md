![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/0e6b570a-586b-42a9-8267-9bfe71540b3f)

# What Is This?

This mod makes explosives deadly to trees.

Grenades and M79 40mm explosives will knock down surrounding bushes and small trees, while Claymores, Plastic Explosives and Improvised Explosives will knock down large trees as well as small ones.

They don't drop any logs or sticks, they just fall over, making the explosion just a little bit more satisfying.

There is a JSON config that allows you to specify the blast radius and what trees/bushes it destroys for each explosive.

# ZenTreesplosions.json Config

`%server_profile/Zenarchist/ZenTreesplosions.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">        {</span>
<span class="line_wrapper">            "ExplosiveType": "M67Grenade", // Explosive classname</span>
<span class="line_wrapper">            "Radius": 10, // Explosion radius in meters</span>
<span class="line_wrapper">            "CutTreeSoft": 1, // Cut down soft/small trees</span>
<span class="line_wrapper">            "CutTreeHard": 0, // Cut down hard/large trees</span>
<span class="line_wrapper">            "CutBushSoft": 1, // Cut down soft/small bushes</span>
<span class="line_wrapper">            "CutBushHard": 1 // Cut down hard/large bushes</span>
<span class="line_wrapper">        }</span></pre>

# Master Config

To disable this mod set `"ZenTreesplosions": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`