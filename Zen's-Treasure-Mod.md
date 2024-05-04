# What Is This?

My treasure photo mod is inspired by [Hunterz' Treasure mod](https://steamcommunity.com/workshop/filedetails/?id=1982919196), but his mod lacked features I needed, so I made my own version of that same idea.

All of my code is original though so if you read this Hunterz, thanks for the amazing idea and inspiration but don't worry - I did not steal any of your code.

The main difference with my mod is that it's much easier to add new photos (using hidden selection textures and keeping all the position config directly inside the *.cpp file) and when a player reads the photo, it does not immediately spawn the stash.

Instead of spawning the stash immediately, the player is added to a Trigger. When they enter the area of the stash the buried stash is then spawned. This prevents the problem of players learning the stash locations and farming them regardless of whether they were the ones who found the photo or not.

As a server admin you don't really need to know any of this though - all you need to know is how to add new photos or modify the existing ones.

# How To Add New Photos

All photos MUST be contained within ZenTreasure.pbo

You will need to modify my ZenTreasure.pbo file and re-pack it to add new photos. This is because the TreasurePhoto item uses a script to set its textures automatically based on the photo number.

I designed this mod so that it would be super, super fast to add new photos - just set a stash position, write a short text description, set a preset loot config type, and take a screenshot in-game and convert it "photo##_summer.paa" or "photo##_winter.paa" for the actual photo. It only takes a couple minutes to add a new treasure photo.

However, on my server I swap between summer and winter, so I included 2 different versions of the same photo for each season.

If you only use one season however, you can just set the `photo##.paa` texture up and ignore the `_winter.paa` version.

My server uses a custom `#ifdef WINTER` to tell if it's winter or summer so that I can just add/remove the winter define PBO whenever I swap between snow and 'vanilla'/summer, and this define triggers winter-specific code to execute (or not execute if it's missing).

This means that if you don't have the "#ifdef WINTER" and aren't fussed about swapping seasons, the mod will always use the default `photo01.paa`, `photo02.paa` etc texture for each photo.

So that means you can define new photos very quickly - here are some config examples:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    <span style="color:#9999a9; ">//! LIVONIA PHOTO CONFIG:</span></span>
<span class="line_wrapper">    <span style="color:#e66170; font-weight:bold; ">class</span> ZenTreasure_Photo01 <span style="color:#b060b0; ">:</span> ZenTreasure_PhotoBase</span>
<span class="line_wrapper">    <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">        scope <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">2</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">        descriptionShort <span style="color:#d2cd86; ">=</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">description #1</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">        treasure_stash_x <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">11579</span><span style="color:#b060b0; ">;</span> <span style="color:#9999a9; ">// Karlin power plant</span></span>
<span class="line_wrapper">        treasure_stash_z <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">6940</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">    <span style="color:#b060b0; ">}</span></span>
<span class="line_wrapper">    <span style="color:#e66170; font-weight:bold; ">class</span> ZenTreasure_Photo02 <span style="color:#b060b0; ">:</span> ZenTreasure_PhotoBase</span>
<span class="line_wrapper">    <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">        scope <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">2</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">        descriptionShort <span style="color:#d2cd86; ">=</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">description #2</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">        treasure_stash_x <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">10935</span><span style="color:#b060b0; ">;</span> <span style="color:#9999a9; ">// Sitnik train cross intersection</span></span>
<span class="line_wrapper">        treasure_stash_z <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">9490</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">    <span style="color:#b060b0; ">}</span></span>
<span class="line_wrapper">    <span style="color:#e66170; font-weight:bold; ">class</span> ZenTreasure_Photo03 <span style="color:#b060b0; ">:</span> ZenTreasure_PhotoBase</span>
<span class="line_wrapper">    <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">        scope <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">2</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">        descriptionShort <span style="color:#d2cd86; ">=</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">description #3</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">        treasure_stash_x <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">8891</span><span style="color:#b060b0; ">;</span> <span style="color:#9999a9; ">// Wrzcczczc</span></span>
<span class="line_wrapper">        treasure_stash_z <span style="color:#d2cd86; ">=</span> <span style="color:#008c00; ">4464</span><span style="color:#b060b0; ">;</span></span>
<span class="line_wrapper">    <span style="color:#b060b0; ">}</span></span></pre>

Just make sure your photo number is unique and the mod will take care of the rest.

# Types.xml

`ZenTreasure_DebugShovel` don't add this to your server types, but if you need to test your treasure photos you can spawn this tool in with admin tools and it will dig stashes up instantly.

Make sure to add each new photo you add to your types.xml - here is a default config to get you started.

If you have a lot of photos, I recommend not spawning all of them but instead have a few `ZenTreasure_RandomPhoto` items as SurvivorMissions or airdrop rewards/zombie loot etc. The `ZenTreasure_RandomPhoto` type will automatically turn into a different photo.

Do not add the `ZenTreasure_RandomPhoto` item as a spawn into the types.xml however, because it will continuously respawn since the item `ZenTreasure_RandomPhoto` actually deletes itself the moment it appears and converts into a different photo item, so the game will constantly respawn it if it's included in `types.xml`.

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper"><span style="color:#008073; ">&lt;?</span><span style="color:#e66170; font-weight:bold; ">xml</span><span style="color:#008073; "> </span><span style="color:#008073; ">version</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#007d45; ">1.0</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">encoding</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">utf-8</span><span style="color:#02d045; ">"</span><span style="color:#008073; "> </span><span style="color:#008073; ">standalone</span><span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#0f4d75; ">yes</span><span style="color:#02d045; ">"</span><span style="color:#008073; ">?&gt;</span></span>
<span class="line_wrapper"><span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">types</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">type</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTreasure_UndergroundStash</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#ff8906; ">&gt;</span>2419200<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">type</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">    <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">type</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTreasure_RandomPhoto</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">nominal</span><span style="color:#ff8906; ">&gt;</span>20<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">nominal</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#ff8906; ">&gt;</span>7200<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">lifetime</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">restock</span><span style="color:#ff8906; ">&gt;</span>0<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">restock</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">min</span><span style="color:#ff8906; ">&gt;</span>15<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">min</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">quantmin</span><span style="color:#ff8906; ">&gt;</span>-1<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">quantmin</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">quantmax</span><span style="color:#ff8906; ">&gt;</span>-1<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">quantmax</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">cost</span><span style="color:#ff8906; ">&gt;</span>100<span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">cost</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">flags</span> count_in_cargo<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_hoarder<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> count_in_map<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> count_in_player<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">1</span><span style="color:#02d045; ">"</span> crafted<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span> deloot<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">0</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">category</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">food</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">tag</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">shelves</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">usage</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Coast</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">usage</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Village</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">        <span style="color:#ff8906; ">&lt;</span><span style="color:#f6c1d0; ">usage</span> name<span style="color:#d2cd86; ">=</span><span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Town</span><span style="color:#02d045; ">"</span><span style="color:#ff8906; ">/&gt;</span></span>
<span class="line_wrapper">    <span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">type</span><span style="color:#fb8400; ">&gt;</span></span>
<span class="line_wrapper"><span style="color:#fb8400; ">&lt;/</span><span style="color:#f6c1d0; ">types</span><span style="color:#fb8400; ">&gt;</span></span></pre>