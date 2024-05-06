![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/a10a8d39-8467-484a-92b1-b56c05c154d7)

# What Is This?

This mod adds a non-lethal concussion grenade to the game.

It's basically just a simple re-textured flashbang that deals 100% shock damage and knocks players unconscious. The grenade also shares all the same characteristics of the flashbang including sound & flash effects and it can be attached to tripwires.

Just another option for those survivors out there who prefer to take their opponents alive...

# ZenConcussionGrenadeConfig.json Config

`%server_profile/Zenarchist/ZenConcussionGrenadeConfig.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "ConfigVersion": "1", // Don't touch this</span>
<span class="line_wrapper">    "UnconMinTime": 5, // Minimum seconds uncon</span>
<span class="line_wrapper">    "UnconMaxTime": 10 // Maximum seconds uncon (selected randomly between these two values)</span>
<span class="line_wrapper">}</span></pre>

# Master Config

There is no master config for this mod - simply don't add it (or remove it) from your `types.xml` to stop this item from spawning.

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Concussion grenade --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ConcussionGrenade"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;10&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;5&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="explosives"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>