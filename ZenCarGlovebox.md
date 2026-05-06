_**NOTE:** This mod is included in my modpack and can be enabled/disabled via `ZenCarGlovebox` in [ZenModPackConfig.json](https://github.com/ZenarchistCode/ZenModPack/wiki/Full-Mod-List-&-Descriptions)_

![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/fdaa89d7-608b-4fdd-b181-38d93917cf2b)

# What Is This?

This mod adds a small glovebox compartment inside vehicles (20 slots, 2x 10 rows).

It only adds them to vanilla cars (but to add them to modded cars there are examples below), and it can only be viewed while sitting in the front seat.

Only small items can be placed inside due to the inventory dimensions, so it's only really for storing tiny items (like you would in a real car).

_Note: enabling this mod will also enable accessing the inventory while in a car (only the player inventory - not the vehicle inventory, and you cannot view items on the ground outside of the car)._

# Adding Modded Cars

To add the glovebox to modded cars you'll need to add custom `cpp` config.

Here is an example `*.cpp` file config for adding it to an Expansion land rover:

```cpp
    // Expansion 
    class Expansion_Landrover_Base: CarScript
    {
        attachments[] += { "ZenCarGlovebox" };
        class GUIInventoryAttachmentsProps
        {
            class ZenCarGlovebox
            {
                name = "Glovebox";
                description = "Glovebox";
                icon = "missing";
                attachmentSlots[] = { "ZenCarGlovebox" };
            };
        };
    };
```