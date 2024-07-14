![zenarchist](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/8fd7024a-c2eb-4ef4-8996-17f1a0e9c3f1)

# ZenModPack - What is this?

This is a mod pack containing all of Zenarchist's stable and up-to-date mods.

Currently it contains 36+ of my mods.

These mods either don't affect game mechanics in a major way (ie. ZenSleep & ZenVirus are not included), or if the mod _does_ affect game mechanics then it comes with a server-side config to turn them on or off as desired in `%server_profile/Zenarchist/ZenModPack.json`

This pack contains the latest versions of my best mods, with all bugfixes/improvements applied.

These improvements may or may not be applied to the standalone versions of my mods due to lack of time to maintain everything, so if you use a lot of my mods then I recommended using this modpack instead of the individual repacked mods and just turn off the mods you don't want active in the [Master Config](https://github.com/ZenarchistCode/ZenModPack/wiki/Master-Config). 

This is another reason why I made this modpack - to keep all my mods organized and in one place. This modpack is designed to be as efficient as possible, so even if you only enable half the mods in this pack it should not impact client or server performance much at all.

This modpack also includes a `#define ZENMODPACK` so you can use `#ifdef ZENMODPACK` to detect/override things if required, or if you know what you're doing as a modder you can just modify the source code and repack my mod.

I recommend installing this mod on a fresh wipe given the size of content and features, but that's not a requirement. Removing this mod "may" require a wipe - in my testing it didn't cause any issues, but again, given the complexity I recommend waiting for your routine server wipe before adding or removing this pack just to be safe.

If you do decide to add or remove this mod mid-wipe, make sure to backup your server's persistent storage folder first typically found in `%server_root%/mpmissions/dayzOffline.map/storage_1` so you can restore it if any major problems occur.

# This wiki is a work-in-progress