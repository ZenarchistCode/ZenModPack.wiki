![zenarchist](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/8fd7024a-c2eb-4ef4-8996-17f1a0e9c3f1)

# This wiki is a constant work-in-progress: check back regularly if needed. To contact me you can send me a message on here to get in touch: https://buymeacoffee.com/zenarchist - I get an insane amount of messages so it's the best way for me to filter out the noise and focus on people who are willing to support my work with a coffee first.

# ZenModPack - What is this?

This is a mod pack containing 50+ of Zenarchist's stable and up-to-date mods.

[Click here](https://github.com/ZenarchistCode/ZenModPack/archive/refs/heads/main.zip) to download the source code for this modpack. 

_Note: the giant modpack's source code might not always be up-to-date as I have begun the process of de-merging all of the individual mods since this vanilla bug has finally been fixed:_ https://feedback.bistudio.com/T176938

_That bug was the entire reason I created this merged modpack in the first place. So I've begun moving my bigger mods back into their own pbo structures to make maintenance easier - so check my GitHub repos for the latest individual mod source code, and if it doesn't exist, then feel free to decompile the .pbo using Mikero tools etc. to get the code. All my mods are 100% open source and free to do what you want with._

These mods in my modpack either don't affect game mechanics in a major way, or if the mod _does_ affect game mechanics (eg. ZenSleep) then it comes with a server-side config to turn them on or off as desired in the master config found in `%server_profile/Zenarchist/Utilities/ZenModPack.json`

This pack contains the latest versions of my best mods, with all bugfixes/improvements applied.

These improvements may or may not be applied to the standalone versions of my mods due to lack of time to maintain everything, so if you use a lot of my mods then I recommended using this modpack instead of the individual repacked mods and just turn off the mods you don't want active in the [Master Config](https://github.com/ZenarchistCode/ZenModPack/wiki/Master-Config). 

This is another reason why I made this modpack - to keep all my mods organized and in one place. This modpack is designed to be as efficient as possible, so even if you only enable half the mods in this pack it should not impact client or server performance much at all.

This modpack also includes a `#define ZENMODPACK` so you can use `#ifdef ZENMODPACK` to detect/override things if required, or if you know what you're doing as a modder you can just modify the source code and repack my mod.

I recommend installing this mod on a fresh wipe given the size of content and features, but that's not a requirement. Removing this mod "may" require a wipe - in my testing it didn't cause any issues, but again, given the complexity I recommend waiting for your routine server wipe before adding or removing this pack just to be safe.

If you do decide to add or remove this mod mid-wipe, make sure to backup your server's persistent storage folder first typically found in `%server_root%/mpmissions/dayzOffline.map/storage_1` so you can restore it if any major problems occur.

# Credit:
- This pack also includes [ViewInventory](https://steamcommunity.com/sharedfiles/filedetails/?id=2833363308) mod made by affenb3rt, modified to hard-code client-only config.
- And [WeatherPresets](https://steamcommunity.com/sharedfiles/filedetails/?id=2844108808) also by affenb3rt, modified to add weighted chance.
- EarPlugs & AutoRun is based on code originally written by [Daemonforge](https://github.com/DaemonForge).
- My treasure photo mod is inspired by [Hunterz mod](https://steamcommunity.com/workshop/filedetails/?id=1982919196), but his mod lacked features I needed, so I made my own version of that same idea.
- Credit to [SpaceCat](https://steamcommunity.com/id/spacecatboy/myworkshopfiles/?appid=221100) for some ideas and bugfixing suggestions over the past few months (and ~~players~~ guinea pigs on [my server](https://hardcoredayz.com)).
- Credit to [Expansion team](https://steamcommunity.com/sharedfiles/filedetails/?id=2572331007) and [Syberia Project](https://steamcommunity.com/sharedfiles/filedetails/?id=2569522069) team and [Daemonforge](https://github.com/DaemonForge) - I learned a lot from studying their code.
- Credit to any 3D model authors - check individual mods for specific credit and links to their work/licenses.
- Credit to the DayZ modding community as a whole - learned everything I know from studying other people's open-source mods and Discord discussions.