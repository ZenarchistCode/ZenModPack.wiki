![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/e5fb59ad-13f3-42e0-b03e-b9436acc25e8)

# What Is This?

This mod adds a craftable and wearable wolf head-dress.

It's best used in conjunction with the [GDZ-AnimalHeads](https://steamcommunity.com/sharedfiles/filedetails/?id=2530618460) mod, but if you don't use that mod then that's fine - my mod will automatically detect whether or not GDZ's animal heads mod is installed and if it's not found then you can craft the head-dress using a wolf pelt.

To craft the wolf mask, use a knife on the wolf head (or pelt if you're not using the animal head mod). The pelt recipe only works if GDZ Animal Heads is not installed.

# Master Config

To disable this mod's crafting recipe altogether, set `"ZenWolfMask": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper"><span style="color:#008073; ">&lt;?</span><span style="color:#e66170; font-weight:bold; ">xml</span><span style="color:#008073; "> </span><span style="color:#008073; ">version</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#007d45; ">1.0</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">encoding</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">UTF-8</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">standalone</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#0f4d75; ">yes</span><span style="color:#02d045; ">"</span><span style="color:#008073; ">?&gt;</span></span>
<span class="line_wrapper"><span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">types</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#9999a9; ">&lt;!--</span><span style="color:#9999a9; "> Wolf mask </span><span style="color:#9999a9; ">--&gt;</span></span>
<span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">type</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenWolfMask</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#ff8906; ">&gt;</span>28800<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">flags</span> count_in_cargo<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_hoarder<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_map<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> count_in_player<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> crafted<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> deloot<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">type</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper"><span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">types</span><span style="color:#fb8400; ">&gt;</span></span></pre>