![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/f1b0e0b7-8797-4043-af8e-86176f4e8820)

# What Is This?

This mod adds a craftable tire rack to the game. Use 30 nails on 1 sheet metal to make a tire rack.

The tire rack stores 8 wheels (all vanilla wheels except for double truck wheels as they're massive), a tire iron, a tire repair kit and a gasoline canister.

# Master Config

To disable this mod's crafting recipe set `"ZenTireRack": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">&lt;?xml version="1.0" encoding="UTF-8" standalone="yes"?&gt;</span>
<span class="line_wrapper">&lt;types&gt;</span>
<span class="line_wrapper">    &lt;!-- Tire rack --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_TireRack"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;1209600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">&lt;/types&gt;</span></pre>