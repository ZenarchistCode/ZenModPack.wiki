![modicon](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/cee3ceb3-d1bf-4d15-ae4e-06e2d7978a37)

# What Is This?

This mod adds everyone's favourite Irish whisky - Jameson.

It inherits from Vodka so any mods that use vodka to add alcohol effects etc should work with this item too.

There is an empty version of this bottle which can only hold water `Empty_ZenJameson`, intended for use with my [Leftover's mod](https://github.com/ZenarchistCode/ZenModPack/wiki/Zen's-Leftovers-Junk).

There is also a flask item added which contains whisky (`ZenFlask`) - when emptied it can be used to carry any liquid.

# Drunkenness

If a player drinks too much whisky they will get stomach illness and/or fall unconscious.

When a player consumes these alcoholic items, the alcohol accumulates in their system. It takes time for the alcohol to drain from their system. 

Having an alcohol accumulation of > 500mL will produce severe effects.

For example, drinking a full bottle of Jameson (750ml) will give them severe stomach illness and random unconsciousness for so long as the alcohol in their system remains above 500mL.

Alcohol drains at a rate of 25mL per minute, so a full bottle of Jameson = ~30 minutes until it is completely out of their system.

The point of this is to make it so if you are red thirsty but find some booze, sure, you can drink it - but be careful to sip it or you will make yourself sick. Just mixes up things a little bit by adding a new consumable with a drawback if the player isn't mindful of how they consume it.

To enable/disable these alcoholic items simply don't add their `types.xml` entries to your loot.

# Persistence

If you enable the persistence of this mod then the effect of the alcohol saves to the player between logouts.

Persistence is totally optional - the mod will behave the same without it enabled, however if the player logs out their alcohol level will reset so when they get sick from drinking too much they can just re-log.

It's recommended to only enable or disable mods in the Persistent mod category after a fresh server wipe to avoid data corruption issues which can occur when saving or loading brand new data to an existing character or item in the game's database which wasn't present from the start of the current server's wipe cycle.

To enable persistence for this mod set `"ZenAlcohol": 1` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`
