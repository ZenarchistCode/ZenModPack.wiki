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

To disable the ability to craft this item, set `ZenCarWorkench` to 0 in the master ZenModPack.json config `%server_profile/Zenarchist/ZenModPack.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper"><span style="color:#008073; ">&lt;?</span><span style="color:#e66170; font-weight:bold; ">xml</span><span style="color:#008073; "> </span><span style="color:#008073; ">version</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#007d45; ">1.0</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">encoding</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">UTF-8</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">standalone</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#0f4d75; ">yes</span><span style="color:#02d045; ">"</span><span style="color:#008073; ">?&gt;</span></span>
<span class="line_wrapper"><span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">types</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#9999a9; ">&lt;!--</span><span style="color:#9999a9; "> Car Workbench </span><span style="color:#9999a9; ">--&gt;</span></span>
<span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">type</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Zen_CarWorkbench</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#ff8906; ">&gt;</span>1209600<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">flags</span> count_in_cargo<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_hoarder<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_map<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> count_in_player<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> crafted<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> deloot<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">type</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">type</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Zen_CarWorkbenchKit</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">nominal</span><span style="color:#ff8906; ">&gt;</span>2<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">nominal</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#ff8906; ">&gt;</span>14400<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">restock</span><span style="color:#ff8906; ">&gt;</span>0<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">restock</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">min</span><span style="color:#ff8906; ">&gt;</span>1<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">min</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">quantmin</span><span style="color:#ff8906; ">&gt;</span>-1<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">quantmin</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">quantmax</span><span style="color:#ff8906; ">&gt;</span>-1<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">quantmax</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">cost</span><span style="color:#ff8906; ">&gt;</span>100<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">cost</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">flags</span> count_in_cargo<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_hoarder<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_map<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> count_in_player<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> crafted<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> deloot<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">category</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">tools</span><span style="color:#02d045; ">"</span> <span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">tag</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">floor</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">usage</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Industrial</span><span style="color:#02d045; ">"</span> <span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">type</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper"><span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">types</span><span style="color:#fb8400; ">&gt;</span></span></pre>
