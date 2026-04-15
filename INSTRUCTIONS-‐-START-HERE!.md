This page lists the steps I recommend going through in order to set up my mods - click the titles to be taken to their respective guides:

# 1. [General Setup Guide](https://github.com/ZenarchistCode/ZenModPack/wiki/General-Setup)

Read through the general setup guide - especially the first part about mod requirements and the bottom part about `types.xml` config. My JSON files will auto-generate.

# 2. [Zen's Core Mod Guide](https://github.com/ZenarchistCode/ZenModPack/wiki/Zen's-Core-Mod-Guide)

This explains the optional settings for my core mod which is a dependency for many of my mods.

# 3. [ZenModPackConfig.json Guide](https://github.com/ZenarchistCode/ZenModPack/wiki/Master-Config)

If you are using my modpack, this config file will auto-generate itself in `profiles/Zenarchist/Core/ZenModPackConfig.json` and controls switching on/off all my mods individually.

# 4. [Mod Wiki](https://github.com/ZenarchistCode/ZenModPack/wiki)

Once you've set up the core mod, the XML files, and generated all the JSON files on your first server reboot after adding my modpack or any of my individual mods, now it's time to drill down into each specific mod wiki guide if you're interested in learning more about each mod.

Go to the [full mod list page](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions) for a list of all my mods contained in the modpack and a brief description of what each one does, complete with links to each wiki guide for the corresponding mod (or just look through the menu on the right).

# 5. Troubleshooting

If you encounter any issues with my mods, the first thing you should do is try deleting the corresponding `config.json` file related to the mod to see if a fresh regenerated config fixes the problem - I try to make my mods auto-update their own config files, but 99% of problems caused by incorrect configs or updates to the mod config structure can be fixed by doing this.