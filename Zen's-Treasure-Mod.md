![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/8f38d121-6ef3-4c2d-871f-4d63c4fe5426)

# What Is This?

My treasure photo mod is inspired by [Hunterz' Treasure mod](https://steamcommunity.com/workshop/filedetails/?id=1982919196), but his mod lacked features I needed, so I made my own version of that same idea.

All of my code is original though so if you read this Hunterz, thanks for the amazing idea and inspiration but don't worry - I did not steal any of your code.

The main difference with my mod is that it's much easier to add new photos (using hidden selection textures and keeping all the position config directly inside the *.cpp file) and when a player reads the photo, it does not immediately spawn the stash.

Instead of spawning the stash immediately, the player is added to a Trigger stored in JSON format. Every time the server restarts, a trigger for each stash location is spawned, and when a player enters the area of the stash and they are on the 'treasure hunter' list (ie. they have read the photo associated with that location), the buried stash is then spawned. 

This prevents the problem of players learning the stash locations and farming them regardless of whether they were the ones who found the photo or not. 

In other words: only people who have found and read the photo's treasure message can actually spawn the stash when they go to dig it up. by default their position on the 'treasure hunter' list lasts 2 weeks before they can no longer activate the treasure stash spawn, but you can change that in the `%profiles/Zenarchist/ZenTreasure.json` config (more info below under the ZenTreasure.json heading).

# How To Add New Photos

All photos MUST be contained within `ZenTreasure.pbo`

You will need to modify my ZenTreasure.pbo file and re-pack it to add new photos. This is because the TreasurePhoto item uses a script to set its textures automatically based on the photo number. The file path looks like this: `SetObjectTexture(0, "ZenTreasure/data/photos/photo" + photoNumber + ".paa");`

So for example, the photo texture for `ZenTreasure_Photo01` would be placed in `ZenTreasure/data/photos/photo01.paa` and the mod will automatically assign that texture to the photo item without needing to mess with hidden selection textures etc anywhere else, it's all automatic.

I designed this mod so that it would be super, super fast to add new photos - just set a stash position, write a short text description, set a preset loot config type, and take a screenshot in-game and convert the image to `photo##.paa` or `photo##_winter.paa` for the actual photo texture. It only takes a couple minutes to add a new treasure photo.

On my server I swap between summer and winter each month, so I included 2 different versions of the same photo for each season in my mod config.

If you only use one season, then you can just set the `photo##.paa` texture up and ignore the `_winter.paa` version.

My server uses a custom `#ifdef WINTER` to tell if it's winter or summer so that I can just add/remove the winter define PBO whenever I swap between snow and 'vanilla'/summer, and this define triggers winter-specific code to be enabled/disabled based on the season.

This means that if you don't use the "#ifdef WINTER" on your own server and you aren't fussed about swapping seasons or having the photo change between a winter and summer version, then the mod will always use the default `photo01.paa`, `photo02.paa` etc texture for each photo.

Basically, when I swap between summer and winter, all photo textures will swap to the corresponding season without needing to spawn new photo items in or have a winter version of each item - but most of you won't need to worry about that unless you want to mimic my server's seasonal style.

I've included a Git repository for an example treasure config - [click here](https://github.com/ZenarchistCode/ZenModPackExamples/tree/ZenTreasureExample) to see it.

That means you can define new photos very quickly - here are some config examples (make sure to read the next section to learn how to set up loot config):

```
    //! LIVONIA PHOTO CONFIG:
    class ZenTreasure_Photo01 : ZenTreasure_PhotoBase
    {
        scope = 2;
        descriptionShort = "description #1";
        treasure_stash_x = 11579; // Karlin power plant
        treasure_stash_z = 6940;
    }
    class ZenTreasure_Photo02 : ZenTreasure_PhotoBase
    {
        scope = 2;
        descriptionShort = "description #2";
        treasure_stash_x = 10935; // Sitnik train cross intersection
        treasure_stash_z = 9490;
    }
    class ZenTreasure_Photo03 : ZenTreasure_PhotoBase
    {
        scope = 2;
        descriptionShort = "description #3";
        treasure_stash_x = 8891; // Wrzcczczc
        treasure_stash_z = 4464;
    }
```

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

You can use the keyword `TREASURETYPE` to specify what type of stash it is, based on the `ZenTreasureConfig.json`'s `Description` for the `TreasureTypes`.

Here's an example:

`descriptionShort = "If you're reading this, then I'm dead. I buried some TREASURETYPE supplies under a pile of tires near the power plant east of Karlin. There's an old caravan right next to the pile of tires. Take care survivor. I hope you have better luck than I did.";`

In that example, the keyword `TREASURETYPE` would be replaced with `valuable` (aka generic), `hunting`, `basebuilding`, `military` etc depending on which stash 'type' was chosen.

These entries MUST be placed inside `ZenTreasure.pbo's config.cpp` file in order to be handled appropriately by the scripting side of this mod, so some knowledge and experience of how to repack mods will be required to add new photos. If you're not experienced, find someone to help you in the [DayZ Modder's discord](https://discord.com/invite/NEX27Gx).

# ZenTreasureConfig.json

Inside your `%server_profile/Zenarchist` folder will be a config file called `ZenTreasure.json`. This is where you set up your loot config.

Here's a description of each setting:

`DebugTeleportToPhoto`: If enabled, when you read a photo it will automatically teleport you to the stash location (used for setting up new photos - don't leave this enabled on your live server!!)

`DebugAlwaysSpawnStashID`: Again for debug/making new stashes. This will force the stash type to be the specified index from `TreasureTypes` array list further down the file. For example, setting it to zero will force any photo you read to spawn the first loot config type in the list, 1 will be the second config, and so on.

`TreasurePersistenceSecs`: This sets how long the buried stash lasts once spawned. Remember, stashes are only spawned when a player enters the trigger near the spawn location. So by default this is set to 3600 secs (1 hour) - if the player leaves and doesn't dig up the stash then it will be cleaned up by the loot economy within an hour.

`IsWinterMap`: This is an alternative to my `#ifdef WINTER` system. If you don't want to use that system, but you want to swap between summer/winter, just remember to set this to `1` to force the mod to load the `photo##_winter.paa` version of your treasure photos.

`PredefinedTypes`: This is a list of predefined loot types - for example, gun configs that include attachments etc. The `ConfigName` is what you put into your loot config to include this predefined loot type. Here's a detailed explanation:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">PredefinedTypes</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#d2cd86; ">[</span></span>
<span class="line_wrapper">        <span style="color:#ffffff; background:#dd0000; ">{</span></span>
<span class="line_wrapper">            <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ConfigName</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Predef_SVD</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Config name for placing this into loot types later</span></span>
<span class="line_wrapper">            <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Item</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#ffffff; background:#dd0000; ">{</span></span>
<span class="line_wrapper">                <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ClassName</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">SVD</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Item classname</span></span>
<span class="line_wrapper">                <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MinQuantity</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Minimum quantity</span></span>
<span class="line_wrapper">                <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MaxQuantity</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Max quantity</span></span>
<span class="line_wrapper">                <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MinHealth</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">10</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Minimum health (max hp is 100%)</span></span>
<span class="line_wrapper">                <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">SpawnChance</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#009f00; ">1.0</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Chance to spawn if this is selected</span></span>
<span class="line_wrapper">                <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Attachments</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#d2cd86; ">[</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Mag_SVD_10Rnd</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Magazine attachment</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">PSO11Optic|h=0.01|c=0.5</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Optic attachment, h=0.01 is minimum health, c=0.5 is chance 50%</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Battery9V</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">AmmoBox_762x54Tracer_20Rnd|c=0.9</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// c=0.9 = 90% chance to spawn this attachment</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">AmmoBox_762x54Tracer_20Rnd|c=0.9</span><span style="color:#02d045; ">"</span></span>
<span class="line_wrapper">                <span style="color:#d2cd86; ">]</span></span>
<span class="line_wrapper">            <span style="color:#ffffff; background:#dd0000; ">}</span></span>
<span class="line_wrapper">        <span style="color:#ffffff; background:#dd0000; ">}</span><span style="color:#d2cd86; ">,</span></span></pre>

`TreasureTypes`: This is the actual list of treasure types/categories that will be spawned, containing all the different loot. For example you might want a basebuilding stash, a military stash, an ammo stash etc - this is where you set that up. Stashes are randomly selected with no weighting so keep them fairly generic.

The first two stash types `Generic_Small` and `Generic_Large` will spawn their loot completely random based on the loot included in ALL stashes. So it's just a random mashup of all possible loot types.

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">        <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">            <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ConfigName</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">HuntingLoot_Small</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Config name for your reference</span></span>
<span class="line_wrapper">            <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Description</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">hunting</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Description (is included in photo text)</span></span>
<span class="line_wrapper">            <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ContainerType</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ZenTreasure_WoodenCrate</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Container type (can be anything)</span></span>
<span class="line_wrapper">            <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Loot</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#d2cd86; ">[</span></span>
<span class="line_wrapper">                <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ClassName</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Predef_SVD</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// A predefined loot type from PredefinedTypes</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MinQuantity</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Minimum quantity</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MaxQuantity</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">1</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Maximum quantity</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MinHealth</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">10</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Minimum health %</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">SpawnChance</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#009f00; ">0</span><span style="color:#d2cd86; ">.</span><span style="color:#009f00; ">8999999761581421</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Chance to spawn</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Attachments</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#d2cd86; ">[</span><span style="color:#d2cd86; ">]</span></span>
<span class="line_wrapper">                <span style="color:#b060b0; ">}</span><span style="color:#d2cd86; ">,</span></span>
<span class="line_wrapper">                <span style="color:#b060b0; ">{</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">ClassName</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Ammo_762x54</span><span style="color:#02d045; ">"</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Classname of item</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MinQuantity</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">10</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Minimum quantity</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MaxQuantity</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">20</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Maximum quantity</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">MinHealth</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#008c00; ">10</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Minimum health %</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">SpawnChance</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#009f00; ">0</span><span style="color:#d2cd86; ">.</span><span style="color:#009f00; ">8999999761581421</span><span style="color:#d2cd86; ">,</span> <span style="color:#9999a9; ">// Chance to spawn</span></span>
<span class="line_wrapper">                    <span style="color:#02d045; ">"</span><span style="color:#00c4c4; ">Attachments</span><span style="color:#02d045; ">"</span><span style="color:#b060b0; ">:</span> <span style="color:#d2cd86; ">[</span><span style="color:#d2cd86; ">]</span> <span style="color:#9999a9; ">// List of potential attachments</span></span>
<span class="line_wrapper">                <span style="color:#b060b0; ">}</span></span></pre>

# Master Config

To disable this mod set `"ZenTreasure": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

`ZenTreasure_DebugShovel`: don't add this to your server types, but if you need to test your treasure photos you can spawn this tool in with admin tools and it will dig stashes up instantly.

Make sure to add each new photo you add to your types.xml - there is a default types config below to get you started.

If you have a lot of photos, I recommend not spawning all of them but instead have a few `ZenTreasure_RandomPhoto` items as SurvivorMissions or airdrop rewards/zombie loot etc. The `ZenTreasure_RandomPhoto` type will automatically turn into a different photo.

Do not add the `ZenTreasure_RandomPhoto` item as a spawn into the types.xml however, because it will continuously respawn since the item `ZenTreasure_RandomPhoto` actually deletes itself the moment it appears and converts into a different photo item, so the game will constantly respawn it if it's included in `types.xml`.

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;type name="ZenTreasure_Photo01"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo02"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo03"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo04"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">&lt;type name="ZenTreasure_Photo05"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo06"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo07"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo08"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo09"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo10"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo11"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo12"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo13"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo14"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo15"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo16"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo17"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo18"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo19"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo20"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo21"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo22"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo23"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo24"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenTreasure_Photo25"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;1&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;7200&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="1" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="food"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Coast"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>