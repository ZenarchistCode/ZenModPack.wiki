![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/38595fb9-5848-4cb2-b688-29680402c678)

# What Is This?

My modpack includes the great mod created by affenb3rt called [ViewInventoryAnimation](https://steamcommunity.com/sharedfiles/filedetails/?id=2833363308).

It adds an animation to make it obvious when another player is looking inside their inventory, making the player character 'search' their clothing.

I've stripped out most of the config, when you open your inventory your character preview screen is not animated - only other players can see the animation.

The delay is set to 2 seconds by default which I've found to be the perfect setting on my server. But if you want to change this, modify `ANIMATION_DELAY` in `ZenModPack/scripts/3_game/config/InventoryAnimation/VIASettings.c` and repack the mod.

# Master Config

To disable this mod set `"ZenInventoryAnimation": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`