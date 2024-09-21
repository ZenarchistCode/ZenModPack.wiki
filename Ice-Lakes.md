This mod is a somewhat experimental mod.

I'm using it on my live server, but it's a bit of a niche mod and not for everyone's taste.

The reason it's included in my mod pack is because it has a tiny file size and minimal code, so why not.

Its mechanics are completely disabled by default, but for anyone running Winter maps I'll explain how to set it up if you're interested.

It's also now a standalone mod on the DayZ workshop, so if you came here from there, ignore any of the mod pack related information on this page.

# What Is This?

This mod adds frozen ice planes over the top of lakes and ponds in-game.

It does not do this automatically - you must go into the DayZ Editor and set some of this up yourself. It takes time - it took me about 2 hours to do all of Livonia (I'll include my Winter Livonia config below).

Once an "ice plane" is spawned over a lake, players cannot fish, drink or collect water from that lake UNLESS they cut a hole in it using a pickaxe or iceaxe.

Here is an example of an ice lake on Livonia:

![iceplanes](https://github.com/user-attachments/assets/2814a0d2-d01a-4285-8856-4491c65f6e1e)

And here is an example of a hole cut in it for drinking/fishing through:

![iceplanes-hole](https://github.com/user-attachments/assets/6af8d8d2-b649-4bfe-9694-f6f9aa87460b)

# Setup

This mod requires a fair amount of setup by server admins if you're running this on a map other than Winter Livonia.

My server runs Winter Livonia, and as such I've completed the entire map's lakes and ponds config and that default config is included in this mod.

But to add a new map like Winter Chernarus or any modded maps like Namalsk etc, you or someone else will need to do the work as I unfortunately don't have time.

Here is a video guide explaining how to set up an ice lake:

https://youtu.be/Y6QIpjKFc14

Basically, after adding this mod (or modpack) to your server, 

```
SpawnIcePlanes("1378.12 / 11758.98", "1478.52 / 11756.64", "1381.25 / 11690.23", "1483.59 / 11686.33", 324.6);
```

Notice that you don't need to edit the copied coordinates at all - the "/" will be converted into the height coordinate provided at the end of the function (in this case `324.6`)

Once you've copied your 4 corners for the lake you want to cover with ice, you need to go in-game preferably using DayZ Editor with my `ZenModPack.pbo` included in your client modlist and place the object called `Land_ZenIceSheet_4x4_Hole` over the lake you're covering with ice.

You want the water to be visible through the ice hole in a realistic kind of way. Once you've placed that object where you want it, copy the Height coordinate (Y coord) into the function above - and you're done!

Here's an example of me working on a small frozen pond - all I did was place the hole correctly, copy the height coordinate and then copy out the 4 corners on izurvive into my function:

![icelakes](https://github.com/user-attachments/assets/168cc2f2-e663-437c-ab02-872ed44eb25d)

Some lakes are awkwardly shaped or have dam walls built into them - the grid system will usually not match the shape of these lakes.

Sometimes the ice sheets will spawn inside the dam walls and look weird, or spawn on low ground areas surrounding the lake and likewise look weird.

To fix this, you need to go in-game using admin tools and copy the positions of the offending lakes and add them to this array BEFORE spawning the lakes:

```
	// Flag specific ice planes to NOT spawn in the grid (useful for awkward shaped lakes or lakes with dam walls etc)
	IGNORE_ICE_PLANE_POSITIONS.Insert("11542.952148 261.838989 1974.800049");
```

I'll provide my full Winter Livonia config for my server's `init.c` below which covers every reasonably-sized lake on the map (it doesn't cover the massive ones like the ones near Grabin which would require a stupid amount of objects).

It's a bit of a process, but well worth it if you like adding hardcore survival elements like this to your Winter server.

# Master Config

To enable this mod set `"ZenIceLakes": 1` in `%server_profile/Zenarchist/ZenModPackConfig.json` (it's disabled by default).