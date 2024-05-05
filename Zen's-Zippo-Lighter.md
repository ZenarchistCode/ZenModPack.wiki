![zippo](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/edf70583-2075-4ad1-8d8f-890a89ab5472)

# What Is This?

This mod adds a refillable Zippo lighter to the game, complete with a flame and light source.

The Zippo can be refilled using gasoline from bottles and jerry cans.

It will slowly damage over time, so eventually players will need to find a new one.

It also converts the vanilla petrol lighter into essentially a non-refillable Zippo, with the flame and light source.

A petrol lighter lasts for about 15 minutes of continuous use, while a Zippo lasts half an hour (when full).

# Instructions

This mod comes with some custom item types, make sure to merge the `types.xml` entries listed below.

# Master Config

To disable this mod set `"ZenZippo": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

If enabled, then all vanilla petrol lighters `PetrolLighter` will automatically be converted into my custom version of the vanilla lighter `ZenPetrolLighter`. This version acts like the zippo and must be 'turned on' before it can be used.

If disabled, then all my `ZenPetrolLighter` items will automatically be converted back into the vanilla `PetrolLighter`.

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Zippo --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenZippoLighter"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;2&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;20&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;100&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Hunting"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenZippoLighter_Peace"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;2&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;20&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;100&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Hunting"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenZippoLighter_Anarchy"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;2&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;20&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;100&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Hunting"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenZippoLighter_Zenarchist"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;1800&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;20&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;100&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Hunting"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">        &lt;value name="Tier3"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenPetrolLighter"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;9&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;6&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;20&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;100&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>