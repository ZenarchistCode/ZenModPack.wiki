Source: https://github.com/ZenarchistCode/ZenTreesplosions

_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenTreesplosions` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/0e6b570a-586b-42a9-8267-9bfe71540b3f)

# What Is This?

This mod makes explosives deadly to trees.

Grenades and M79 40mm explosives will knock down surrounding bushes and small trees, while Claymores, Plastic Explosives and Improvised Explosives will knock down large trees as well as small ones.

They don't drop any logs or sticks, they just fall over, making the explosion just a little bit more satisfying.

There is a JSON config that allows you to specify the blast radius and what trees/bushes it destroys for each explosive.

# Config

Config file: `profiles/Zenarchist/ZenTreesplosionsConfig.json`

```json
        {
            "ExplosiveType": "M67Grenade", // Explosive classname
            "Radius": 10, // Explosion radius in meters
            "CutTreeSoft": 1, // Cut down soft/small trees
            "CutTreeHard": 0, // Cut down hard/large trees
            "CutBushSoft": 1, // Cut down soft/small bushes
            "CutBushHard": 1 // Cut down hard/large bushes
        }
```