_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenTireRack` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

Disabling it in my master config simply prevents the crafting recipe from working.

![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/f1b0e0b7-8797-4043-af8e-86176f4e8820)

# What Is This?

This mod adds a craftable tire rack to the game. Use 30 nails on 1 sheet metal to make a tire rack.

The tire rack stores 8 wheels (all vanilla wheels except for double truck wheels as they're massive), a tire iron, a tire repair kit and a gasoline canister.

# Types.xml

```xml
<types>
    <!-- Tire rack -->
    <type name="Zen_TireRack">
        <lifetime>1209600</lifetime>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
    </type>
</types>
```