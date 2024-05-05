![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/861d98a9-0125-4cd3-8775-b1d41188c61b)

# What Is This?

This mod adds a craftable camo net improvised shelter.

Combine rope with 4 short sticks to make the kit, then add a camo net and 4 long sticks to place the shelter.

The shelter only has 40 storage slots but also has a bag slot and a weapon slot so you can store a backpack and a gun inside.

# Master Config

To disable this mod set `"ZenCamoCamp": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;</span>
<span class="line_wrapper">&lt;types&gt;</span>
<span class="line_wrapper">    &lt;!-- Camo net shelter --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ImprovisedShelter"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;1209600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CamoShelterKit"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">&lt;/types&gt;</span></pre>