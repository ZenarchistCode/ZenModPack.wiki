![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/e5fb59ad-13f3-42e0-b03e-b9436acc25e8)

# What Is This?

This mod adds a craftable and wearable wolf head-dress.

It's best used in conjunction with the [GDZ-AnimalHeads](https://steamcommunity.com/sharedfiles/filedetails/?id=2530618460) mod, but if you don't use that mod then that's fine - my mod will automatically detect whether or not GDZ's animal heads mod is installed and if it's not found then you can craft the head-dress using a wolf pelt.

To craft the wolf mask, use a knife on the wolf head (or pelt if you're not using the animal head mod). The pelt recipe only works if GDZ Animal Heads is not installed.

# Master Config

To disable this mod's crafting recipe altogether, set `"ZenWolfMask": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Wolf mask --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenWolfMask"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;28800&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>