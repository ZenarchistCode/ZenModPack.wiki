![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/f1b0e0b7-8797-4043-af8e-86176f4e8820)

# What Is This?

This mod adds a craftable tire rack to the game. Use 30 nails on 1 sheet metal to make a tire rack.

The tire rack stores 8 wheels (all vanilla wheels except for double truck wheels as they're massive), a tire iron, a tire repair kit and a gasoline canister.

# Master Config

To disable this mod's crafting recipe set `"ZenTireRack": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper"><span style="color:#008073; ">&lt;?</span><span style="color:#e66170; font-weight:bold; ">xml</span><span style="color:#008073; "> </span><span style="color:#008073; ">version</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#007d45; ">1.0</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">encoding</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">UTF-8</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">standalone</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#0f4d75; ">yes</span><span style="color:#02d045; ">"</span><span style="color:#008073; ">?&gt;</span></span>
<span class="line_wrapper"><span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">types</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#9999a9; ">&lt;!--</span><span style="color:#9999a9; "> Tire rack </span><span style="color:#9999a9; ">--&gt;</span></span>
<span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">type</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Zen_TireRack</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#ff8906; ">&gt;</span>1209600<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">flags</span> count_in_cargo<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_hoarder<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_map<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> count_in_player<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> crafted<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> deloot<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">type</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper"><span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">types</span><span style="color:#fb8400; ">&gt;</span></span></pre>