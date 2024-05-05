# What Is This?

This mod adds music cassettes to the game, along with a boombox, a walkman, and the ability to play music in cars.

My modpack comes with a few copyright-free classical music tracks, but you will have to add your own music cassettes if you want to expand the list.

The good news is this is pretty easy to do - there is a guide below.

# ZenMusic.json Config

`%server_profile/Zenarchist/ZenMusic.json`

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">{</span>
<span class="line_wrapper">    "CONFIG_VERSION": "1",</span>
<span class="line_wrapper">    "AllowCarInventory": 0, // Turn on/off the ability to open inventory while in cars to switch tapes</span>
<span class="line_wrapper">    "StaticBoomboxAutoPlay": 0, // Turn on/off any static boomboxes you place in the world automatically playing</span>
<span class="line_wrapper">    "StaticBoomboxSongs": [ // Cassette list for static boomboxes (server will auto-spawn them and play)</span>
<span class="line_wrapper">        "Zen_Cassette_Zen1",</span>
<span class="line_wrapper">        "Zen_Cassette_Zen2"</span>
<span class="line_wrapper">    ],</span>
<span class="line_wrapper">    "StaticBoomboxTurnsOffInvisibleRange": 10, // Complex to explain - check mod wiki for info</span>
<span class="line_wrapper">    "StaticBoomboxTurnsOnInvisibleRange": 10, // Complex to explain - check mod wiki for info</span>
<span class="line_wrapper">    "StaticInvisibleBoomboxAutoPlay": 1, // Complex to explain - check mod wiki for info</span>
<span class="line_wrapper">    "StaticInvisibleBoomboxSongs": [ // Complex to explain - check mod wiki for info</span>
<span class="line_wrapper">        "Zen_Cassette_Trader1",</span>
<span class="line_wrapper">        "Zen_Cassette_Trader2",</span>
<span class="line_wrapper">        "Zen_Cassette_Trader3"</span>
<span class="line_wrapper">    ]</span>
<span class="line_wrapper">}</span></pre>

# Static Boombox

The static boombox is a boombox that can be placed at the trader/safe zones/etc which players can interact with (play/pause/next song/volume up/down), but cannot move the boombox or take the cassette or place any cassette inside. The song list is randomly selected based on the cassette types listed in `StaticBoomboxSongs`.

The invisible boombox is exactly the same thing, but invisible and can't be interacted with.

It's a feature most servers won't need.

I made it so that I could set an Expansion NPC to play guitar in my trader safezone and I spawn the invisible boombox on top of the NPC to play fingerstyle guitar songs, but most people probably won't want something like that unless you're running a roleplay server or something, so you can ignore this config.

Basically it's an invisible static boombox works like a visible one but it's invisible and can be placed anywhere - so if you have a music machine, a guitar playing NPC etc, you might want to play around with this feature. Set `"StaticInvisibleBoomboxAutoPlay": 1` to force the invisible boombox to start playing automatically upon spawn.

# Adding New Music

Adding new music/audio cassettes is fairly easy, you just need to export the audio file you want to play as a `.ogg` file (I use the free program Audacity) and pack it into the `ZenMusic.pbo` file or any other cassette music file. Here is an example config of how to do this:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">class CfgPatches</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    class ZenMusic</span>
<span class="line_wrapper">    {</span>
<span class="line_wrapper">        requiredVersion = 0.1;</span>
<span class="line_wrapper">        requiredAddons[] =</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "DZ_Data",</span>
<span class="line_wrapper">            "ZenModPack"</span>
<span class="line_wrapper">        };</span>
<span class="line_wrapper">    }</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgVehicles</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    class Zen_Cassette_Base;</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">    // Trader guitar music</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1 : Zen_Cassette_Base</span>
<span class="line_wrapper">    {</span>
<span class="line_wrapper">        scope = 2;</span>
<span class="line_wrapper">        displayName = "Un Dia En Granada - Vendla";</span>
<span class="line_wrapper">        descriptionShort = "Un Dia En Granada - Vendla";</span>
<span class="line_wrapper">        playSeconds = 192; // Set this to how many seconds the track plays (required for syncing playback to all clients)</span>
<span class="line_wrapper">        //isMusic = 0;</span>
<span class="line_wrapper">        //copyrighted = 1;</span>
<span class="line_wrapper">    }</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgSoundShaders</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    class Zen_Cassette_SoundShader_Base;</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">    // Trader music - NOTE: SoundShader classname must match CfgVehicles classname (Zen_Cassette_Trader1 etc)</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1_SoundShader : Zen_Cassette_SoundShader_Base { samples[] = { { "ZenMusic\data\sounds\trader1", 1 } }; };</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgSoundSets</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    // Trader songs - NOTE: Make sure soundShader[] matches the cfg from above for each tape ^</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1_SoundSet { soundShaders[] = { "Zen_Cassette_Trader1_SoundShader" }; };</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span></pre>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgSoundShaders</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    class Zen_Cassette_SoundShader_Base;</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">    // Trader music</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1_SoundShader : Zen_Cassette_SoundShader_Base { samples[] = { { "ZenMusic\data\sounds\trader1", 1 } }; };</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgSoundSets</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    // Trader songs</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1_SoundSet { soundShaders[] = { "Zen_Cassette_Trader1_SoundShader" }; };</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span></pre>

The `isMusic = 0;` config option is to tell the mod whether or not a cassette is music (this is tied to the in-game client-side player settings for turning music on/off). 

For example, on my server all players spawn with a voiced cassette tape explaining the server mechanics to them and where to find the community hub in a roleplay style - if they have music turned off in the audio settings I still want this tape to play, so I set it to `isMusic = 0;` for that particular tape to make sure it is not treated as music.

`copyrighted = 1;` is for flagging certain cassettes as potential copyrighted. You should not use music in your modpack which is copyrighted anyway, but sometimes you might pay for music on a service like EpidemicSounds, and even though you have the right to use that music, Twitch streamers and YouTubers do not and they might get flagged for copyright infringement when the song is playing.

This makes it easy to flag certain music cassettes for potentially being triggered as copyright infringement by streamers - and these streamers can turn on/off copyrighted music in the game settings when playing on your server under the Audio Settings tab.

# Master Config

To disable this mod set `"ZenMusic": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`