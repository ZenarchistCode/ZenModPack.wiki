![workbench](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/4c2c24d1-f64c-4b48-9b4b-b5054ffbcb46)

# What Is This?

This mod adds a craftable vehicle toolbench storage item to the game.

# Recipe:

Use 60 Nails on 5 Sheet Metal to craft the kit. 

Use a screwdriver to de-craft the workbench back into a kit.

# Storage:

* 50 slots
* 1 tire iron
* 1 tire repair kit
* 1 gasoline canister
* 1 car radiator
* 1 car battery
* 1 truck battery
* 1 sledgehammer
* 2 spark plugs
* 1 glow plug
* 6 rags
* 1 pliers
* 1 screwdriver
* 1 wrench
* 2 spraypaint

# 3D Model Credits:

The 3D models were free on Sketchfab under the CC Attribution license.

* Original Bench Model: [https://sketchfab.com/3d-models/toolbox-7cbe6ce8acc4422dbdd2c00ae5f6d370](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fsketchfab.com%2F3d-models%2Ftoolbox-7cbe6ce8acc4422dbdd2c00ae5f6d370)
* Original Kit Model: [https://sketchfab.com/3d-models/cardboard-box-1bcef93a72c74e9683720788716ed9a6](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fsketchfab.com%2F3d-models%2Fcardboard-box-1bcef93a72c74e9683720788716ed9a6)

# Master Config

To disable this mod set `"ZenCarWorkbench": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Car Workbench --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CarWorkbench"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;1209600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_CarWorkbenchKit"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;2&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;14400&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="tools" /&gt;</span>
<span class="line_wrapper">        &lt;tag name="floor"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Industrial" /&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>
