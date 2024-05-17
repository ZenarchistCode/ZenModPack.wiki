![modicon](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/cee3ceb3-d1bf-4d15-ae4e-06e2d7978a37)

# What Is This?

This mod adds everyone's favourite Irish whisky - Jameson.

It inherits from Vodka so any mods that use vodka to add alcohol effects etc should work with this item too.

There is an empty version of this bottle which can only hold water `Empty_ZenJameson`, intended for use with my [Leftover's mod](https://github.com/ZenarchistCode/ZenModPack/wiki/Zen's-Leftovers-Junk).

# Types.xml

<pre class="code_syntax" style="color:#000000;background:#ffffff;"><span class="line_wrapper">    &lt;!-- Jameson whisky --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenJameson"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;6&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;5&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="School"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Empty_ZenJameson"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>
