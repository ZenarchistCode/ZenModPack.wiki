_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenMusic` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

![music](https://github.com/user-attachments/assets/fae5e386-25a4-4574-bd63-d75bc10ff662)

# What Is This?

This mod adds music cassettes to the game, along with a boombox, a walkman, and the ability to play music in cars.

Video Guide for Adding Your Own Music: https://youtu.be/nJ3ZXizvkaI

My modpack comes with a few copyright-free classical music tracks, but you will have to add your own music cassettes if you want to expand the list.

The good news is this is pretty easy to do - there is a guide below.

Playing music will sync to all clients (so if you drive up to a player or a player logs in mid-song, they'll hear what you're hearing).

# Config

Config file: `profiles/Zenarchist/ZenMusic.json`

```
{
    "CONFIG_VERSION": "1",
    "AllowCarInventory": 0, // Turn on/off the ability to open inventory while in cars to switch tapes
    "StaticBoomboxAutoPlay": 0, // Turn on/off any static boomboxes you place in the world automatically playing
    "StaticBoomboxSongs": [ // Cassette list for static boomboxes (server will auto-spawn them and play)
        "Zen_Cassette_Zen1",
        "Zen_Cassette_Zen2"
    ],
    "StaticBoomboxTurnsOffInvisibleRange": 10, // Complex to explain - check mod wiki for info
    "StaticBoomboxTurnsOnInvisibleRange": 10, // Complex to explain - check mod wiki for info
    "StaticInvisibleBoomboxAutoPlay": 1, // Complex to explain - check mod wiki for info
    "StaticInvisibleBoomboxSongs": [ // Complex to explain - check mod wiki for info
        "Zen_Cassette_Trader1",
        "Zen_Cassette_Trader2",
        "Zen_Cassette_Trader3"
    ],
    "RadioBoomboxAutoPlay": 0, // Makes static radio boomboxes auto-play the radio
    "RadioAllowed": [ // List of devices which allow radio
        "CarScript",
        "Zen_BoomBox",
        "Zen_BoomBox_Radio"
    ],
    "RadioSongs": [ // A list of CASSETTES which randomly get played on the radio
        "Zen_Cassette_Classical1",
        "Zen_Cassette_Classical2",
        "Zen_Cassette_Classical3",
        "Zen_Cassette_Classical4"
    ],
    "RadioIntermissionSongs": [ // A list of CASSETTES which randomly get played between songs
        "Zen_RadioIntermission"
    ],
    "DebugSongDurationOverride": 0 // Purely for debug: settings this > 0 forces songs to play for X seconds
}
```

_Note: enabling the optional `AllowCarInventory` setting will enable accessing the inventory while in a car (only the player inventory - not the vehicle inventory, and you cannot view items on the ground outside of the car). This allows players to swap cassettes while in a vehicle._

# Static Boombox

The static boombox is a boombox that can be placed at the trader/safe zones/etc which players can interact with (play/pause/next song/volume up/down), but cannot move the boombox or take the cassette or place any cassette inside. The song list is randomly selected based on the cassette types listed in `StaticBoomboxSongs`.

The invisible boombox is exactly the same thing, but invisible and can't be interacted with.

It's a feature most servers won't need.

I made it so that I could set an Expansion NPC to play guitar in my trader safezone and I spawn the invisible boombox on top of the NPC to play fingerstyle guitar songs, but most people probably won't want something like that unless you're running a roleplay server or something, so you can ignore this config.

Basically it's an invisible static boombox works like a visible one but it's invisible and can be placed anywhere - so if you have a music machine, a guitar playing NPC etc, you might want to play around with this feature. Set `"StaticInvisibleBoomboxAutoPlay": 1` to force the invisible boombox to start playing automatically upon spawn.

# Adding New Music

Adding new music/audio cassettes is fairly easy, you just need to export the audio file you want to play as a `.ogg` file (I use the free program [Audacity](https://www.audacityteam.org/) to import and convert audio files to `.ogg` format) and pack it into a `ZenMusicAudio.pbo` mod file then add it to your server modpack. Note: you can name this audio mod pack pbo file anything you like - just make sure it has `requiredAddons` set correctly as per below.

I've included a Git repository for an example config - [click here](https://github.com/ZenarchistCode/ZenModPackExamples/tree/ZenMusicExample) to see it.

Here is an example config of how to do this in raw `*.cpp` code, but check the ZenMusic.pbo file in my official Steam workshop modpack for a more detailed example:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">class CfgPatches</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    class ZenMusic</span>
<span class="line_wrapper">    {</span>
<span class="line_wrapper">        requiredVersion = 0.1;</span>
<span class="line_wrapper">        requiredAddons[] =</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            "DZ_Data",</span>
<span class="line_wrapper">            "ZenModPack" // Note: if using my standalone ZenMusic mod, this should be "ZenMusicBase"</span>
<span class="line_wrapper">        };</span>
<span class="line_wrapper">    }</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgVehicles</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    class Zen_Cassette_Base;</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">    // Trader guitar music - NOTE: This is the physical cassette item config that players find in-game as loot.</span>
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
<span class="line_wrapper">    // Trader music - NOTE: SoundShader classname must match CfgVehicles classname (Zen_Cassette_Trader1 etc) - my mod automatically finds the right shader based on the cassette classname</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1_SoundShader : Zen_Cassette_SoundShader_Base { samples[] = { { "ZenMusic\data\sounds\trader1", 1 } }; };</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span>
<span class="line_wrapper">class CfgSoundSets</span>
<span class="line_wrapper">{</span>
<span class="line_wrapper">    // Trader songs - NOTE: Make sure soundShader[] matches the cfg from above for each tape ^</span>
<span class="line_wrapper">    class Zen_Cassette_Trader1_SoundSet { soundShaders[] = { "Zen_Cassette_Trader1_SoundShader" }; };</span>
<span class="line_wrapper">}</span>
<span class="line_wrapper"></span></pre>

The `isMusic = 0;` config option is to tell the mod whether or not a cassette is music (this is tied to the in-game client-side player settings for turning music on/off). 

For example, on my server all players spawn with a voiced cassette tape explaining the server mechanics to them and where to find the community hub in a roleplay style - if they have music turned off in the audio settings I still want this tape to play, so I set it to `isMusic = 0;` for that particular tape to make sure it is not treated as music.

`copyrighted = 1;` is for flagging certain cassettes as potential copyrighted. You should not use music in your modpack which is copyrighted anyway, but sometimes you might pay for music on a service like EpidemicSounds, and even though you have the right to use that music, Twitch streamers and YouTubers do not and they might get flagged for copyright infringement when the song is playing.

This makes it easy to flag certain music cassettes for potentially being triggered as copyright infringement by streamers - and these streamers can turn on/off copyrighted music in the game settings when playing on your server under the Audio Settings tab.

If you are using the standalone version of my music mod these features do not work - this feature is only for the ZenModPack.pbo version.

# Master Config

To disable this mod set `"ZenMusic": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`