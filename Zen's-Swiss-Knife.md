![modicon](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/2b929f52-89e4-4e50-b793-8606241637cd)

# What Is This?

This mod adds a multi-tool Swiss knife to the game.

The Swiss knife has the following tools built into it:

* Can Opener
* Small Knife
* Lockpick
* Scissors (sewing kit)
* Screwdriver
* Firewood Saw

# How Does It Work?

This item is designed to be spawned into the world using the base class `ZenSwissKnife`.

This base object contains several actions to extend the various tools. Each tool has twice as much HP as their vanilla/standard tool types.

Once a tool is extended, you can use it for its intended purpose, and once finished you can retract the tool to turn it back into its base item. 

Actions performed with this tool will take twice as long as its regular counterpart, and the wood saw can only be used to craft firewood, not planks.

This is intended to keep the tool from being too OP.

Over time each tool will become damaged, but most tools can be repaired (eg. knife with a sharpening stone).

Once a tool is ruined it cannot be used anymore - but the other tools can still be used, so each tool has its own health.

# Types.xml

<pre class="code_syntax" style="color:#000000;background:#ffffff;"><span class="line_wrapper">    &lt;!-- Swiss knife --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;3&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;2&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Hunting"/&gt;</span>
<span class="line_wrapper">        &lt;value name="Tier3"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife_CanOpener"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife_Knife"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife_Lockpick"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife_Scissors"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife_Screwdriver"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSwissKnife_SmallSaw"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>