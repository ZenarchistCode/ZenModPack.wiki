_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenWeaponEngraving` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

# What Is This?

This mod adds the ability to engrave weapons with your player name using a knife.

# How It Works:

Use a knife on a firearm and your player name (Steam profile name) will be permanently attached to the weapon.

Once a weapon is engraved, it cannot be re-engraved, so once you claim an item as your own it will bare your name forever.

To change the name that gets engraved (eg. for Syberia) you will need to override `ActionEngraveWeapon.c` and change the player name function to reference Syberia's `CharProfile` name (or whatever other name you want to override with).