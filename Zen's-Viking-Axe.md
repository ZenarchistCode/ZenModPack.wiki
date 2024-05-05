![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/c49f54b0-4f31-4ded-baf9-7fed10c38021)

# What Is This?

This mod just adds an alternative to the hatchet, a viking axe.

Has double the health/durability of a hatchet, but otherwise is identical.

# Master Config

There is no master config for this mod - simply don't add it (or remove it) from your types.xml to stop this item from spawning.

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Viking axe --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_VikingAxe"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;20&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;12&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="floor"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Farm"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>