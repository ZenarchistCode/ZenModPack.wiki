![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/83df565b-cf50-4aab-acef-ef51df21b453)

# What Is This?

This mod makes it possible to craft a ghillie suit and attachments out of a camo net.

It doesn't have as high insulation as a regular ghillie and it's also significantly more fragile, so it's not a 1:1 replacement for the real ghillie suit, just an easy alternative for anyone who needs to be sneaky and adds some more use to the camo net especially for servers that lack base-building.

# Recipes

`Camo Net Strips`:
Knife + Camo Net

`Camo Net Bushrag`:
2 Netting
4 Camo Net Strip

`Camo Net Gun Attachment`:
1 Netting
2 Camo Net Strip

`Camo Net Hood`:
1 Netting
2 Camo Net Strip

`Camo Net Suit`:
4 Netting
10 Camo Net Strip

`Camo Net Top`:
3 Netting
6 Camo Net Strip

# Master Config

To disable this mod set `"ZenGhillie": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;</span>
<span class="line_wrapper">&lt;types&gt;    </span>
<span class="line_wrapper">    &lt;!-- Camonet ghillie --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CamoNet_GhillieSuit"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;0&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;28800&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;0&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CamoNet_GhillieHood"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;0&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;28800&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;0&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CamoNet_GhillieTop"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;0&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;28800&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;0&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CamoNet_GhillieAtt"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;0&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;28800&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;3600&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;0&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Military"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CamoNet_Strip"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">&lt;/types&gt;</span></pre>