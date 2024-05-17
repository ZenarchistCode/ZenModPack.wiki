![modicon](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/2d2e1839-93dc-4197-8651-ec30dc2f3bbf)

# What Is This?

This mod adds sleeping bags to the game.

There is no functionality involved with them - they're intended to be used with my Sleeping Mod (not included in this modpack) or someone else's sleeping system, like Syberia.

This mod just includes some sleeping bag objects in packed form that spawn in the world and you can deploy them.

You can use the Lie Down action by pressing F on them - but again, unless this is integrated with another mod like ZenSleep, it's purely for roleplay purposes and has no underlying sleep mechanic associated with it.

# Types.xml

<pre class="code_syntax" style="color:#000000;background:#ffffff;"><span class="line_wrapper">    &lt;!-- Sleeping bags --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagBlack_Packed"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;5&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;min&gt;4&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="0" deloot="0" /&gt;</span>
<span class="line_wrapper">        &lt;usage /&gt;</span>
<span class="line_wrapper">        &lt;value /&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagBlue_Packed"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;5&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;min&gt;4&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="0" deloot="0" /&gt;</span>
<span class="line_wrapper">        &lt;usage /&gt;</span>
<span class="line_wrapper">        &lt;value /&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagGrey_Packed"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;5&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;min&gt;4&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="0" deloot="0" /&gt;</span>
<span class="line_wrapper">        &lt;usage /&gt;</span>
<span class="line_wrapper">        &lt;value /&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagRed_Packed"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;5&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;min&gt;4&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="0" deloot="0" /&gt;</span>
<span class="line_wrapper">        &lt;usage /&gt;</span>
<span class="line_wrapper">        &lt;value /&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagGreen_Packed"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;5&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;min&gt;4&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="0" deloot="0" /&gt;</span>
<span class="line_wrapper">        &lt;usage /&gt;</span>
<span class="line_wrapper">        &lt;value /&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    </span>
<span class="line_wrapper">    &lt;!-- Deployed --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagBlack_Deployed"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;604800&lt;/lifetime&gt; &lt;!-- 1 week --&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="1" deloot="0" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagBlue_Deployed"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;604800&lt;/lifetime&gt; &lt;!-- 1 week --&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="1" deloot="0" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagGrey_Deployed"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;604800&lt;/lifetime&gt; &lt;!-- 1 week --&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="1" deloot="0" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagRed_Deployed"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;604800&lt;/lifetime&gt; &lt;!-- 1 week --&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="1" deloot="0" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenSleepingBagGreen_Deployed"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;604800&lt;/lifetime&gt; &lt;!-- 1 week --&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_map="1" count_in_hoarder="0" count_in_cargo="0" count_in_player="0" crafted="1" deloot="0" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>