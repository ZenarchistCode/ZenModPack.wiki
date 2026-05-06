_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenCamoCamp` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/861d98a9-0125-4cd3-8775-b1d41188c61b)

# What Is This?

This mod adds a craftable camo net improvised shelter.

Combine rope with 4 short sticks to make the kit, then add a camo net and 4 long sticks to place the shelter.

The shelter only has 40 storage slots but also has a bag slot and a weapon slot so you can store a backpack and a gun inside.

# Types.xml

```xml
    <!-- Camo net shelter -->
    <type name="Zen_ImprovisedShelter">
        <lifetime>1209600</lifetime>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
    </type>
    <type name="Zen_CamoShelterKit">
        <lifetime>14400</lifetime>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
    </type>
```