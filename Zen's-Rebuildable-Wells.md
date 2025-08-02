# Before & After:

<img width="642" height="457" alt="rebuildable-well" src="https://github.com/user-attachments/assets/2dec2137-abc8-48c0-a215-c12afdb7be61" />

<img width="420" height="420" alt="well" src="https://github.com/user-attachments/assets/ef7434a8-6c35-4aff-a081-2d6afee6b643" />

# What Is This?

This mod adds the ability to rebuild defunct wells. It requires all the attached materials + a sledgehammer or pickaxe to build, and is persistent.

The wells are the ones screenshotted above, usually found in remote areas, great for building an off-grid home!

The server config allows admins to specify how long the wells last for once rebuilt.

This mod uses the same method as my firewood piles + chicken coops mods - when the server starts up for the first time after installation, it may lag for a couple of minutes as it scans the entire map for the target static well object locations (misc_well.p3d) - it then spawns an invisible proxy object over the well with the required material attachments for building. This process only happens once (unless forced by JSON config).

There are 3 steps to the mod's functionality, it's complicated to explain in plain English but it's not really that complex:

1. The mod scans the map for the broken static well objects and spawns a persistent invisible proxy on them (`Zen_RebuildableWell`) with a default lifetime of 999999 unless a `types.xml` entry is specified to override its lifetime. Usually you'd want this "rebuildable" invisible proxy to stay for an entire server wipe cycle, so 999999 is fine and you do not need to do anything if you're happy with this setup.

2. Once the player "builds" the well by attaching all the required materials + using a sledgehammer/pickaxe on `Zen_RebuildableWell`, that invisible object is deleted and replaced with a different invisible object which will spawn a regular vanilla well on top of it _inside_ of the static well object on every server startup. This new invisible proxy object is called `Zen_RebuiltWell_Spawn` and is persistent. So, to set how long a rebuilt well lasts for, you can add a `types.xml` entry. By default the `Zen_RebuiltWell_Spawn` entity's lifetime is also forced to 999999 within the mod's code **unless** it's specified in your `types.xml`, which means with the default setup and not touching anything in your server config, a rebuilt well lasts forever until the server is wiped or an admin deletes it.

3. If the well despawns for any reason, the `Zen_RebuildableWell` invisible buildable proxy respawns back on the well and players will need to rebuild it to use it again. So if you want wells to "break" after a certain period of time, add a `types.xml` entry for `Zen_RebuiltWell_Spawn` and specify how long the well should last before requiring rebuilding.

Here's an example using the lifetime config of a vanilla Fence (which means a nearby territory flag WILL keep it alive):

```
    <type name="Zen_RebuildableWell">
        <nominal>0</nominal>
        <lifetime>3888000</lifetime>
        <restock>0</restock>
        <min>0</min>
        <quantmin>-1</quantmin>
        <quantmax>-1</quantmax>
        <cost>100</cost>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
        <category name="tools"/>
    </type>
```

# JSON Config

```
{
    "ConfigVersion": "1", // Don't touch
    "DamageTool": 100, // Absolute damage to deal to tool (Sledge = 300hp, pickaxe = 250hp)
    "RespawnRebuildableWells": 0, // Turn this on to respawn fresh rebuildable wells (best done AFTER running server with DeleteRebuildableWells: 1
    "DeleteRebuildableWells": 0 // Deletes all built wells (clears all Zen_RebuiltWell_Spawn objects)
}
```

# Master Config

To disable this mod set `"ZenRebuildableWells": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`
