![static](https://github.com/user-attachments/assets/3adc3fc7-1b05-4080-a970-98640f9105dd)

This modpack includes a bunch of static objects for placement with DayZ Editor or other admin tools.

Here is a list of items, updated 12th December 2025:

```
// Ice sheet for covering lakes and ponds on winter maps
Land_IceSheet 

// Static car workbenches & tire racks which spawn attachments
Zen_CarWorkbench_Static
Zen_TireRack_Static

// Some treehouses and climbable ladders
Land_ZenTreeHouse_Ladder
Land_ZenTreeHouse_Bare
Land_ZenLadder_SmallWood
ZenLadder_1
ZenLadder_2
ZenLadder_3

// A bunch of static sleeping bags
ZenSleepingBagStatic_Black 
ZenSleepingBagStatic_Blue
ZenSleepingBagStatic_Grey
ZenSleepingBagStatic_Red
ZenSleepingBagStatic_Green

// A bunch of lights for placing on static objects
Zen_SpotlightObject
Zen_StreetLight
Zen_InteriorLight
Zen_InteriorLightDim

// Some static music players (see Music page for more info)
Zen_BoomBox_Static
Zen_BoomBox_Invisible_Static

// A fireplace that burns forever
Zen_EternalFireplace

// A vanilla christmas tree with no music/loot spawns
Zen_ChristmasTree_Green

// A mural decal from 28 days later
Zen_Decal_Mural_Repent
```

To create your own murals/decals, you need a 2D image texture and add it to your config.cpp like so:

```cpp
class Zen_Decal_Mural_Base;
class Zen_Decal_Mural_Repent: Zen_Decal_Mural_Base
{
	scope=1;
	hiddenSelections[]={"texture"};
	hiddenSelectionsTextures[]={"your_mod_folder/your_texture.paa"};
};
```

# Static Car Workbenches & Tire Racks

The mod also includes some static car workbenches & tire rack models which can be placed with the DayZ Editor (or in-game admin tools).

These are the classnames:

```
Zen_CarWorkbench_Static
Zen_TireRack_Static
```

Once placed, they are persistent - so they only need to be spawned ONCE on your server! Once they spawn in-game on your server they cannot be interacted with by players except to place & take attachments from them, and the items that spawn on them are dictated by the JSON config found here:

```
These server cfg files will auto-generate whenever a Zen_CarWorkbench_Static or Zen_TireRack_Static spawns in-game:

profiles/Zenarchist/ZenStaticCarWorkbenchConfig.json
profiles/Zenarchist/ZenStaticTireRackConfig
```

The best method for adding these is to place them with the DayZ editor and use the `init.c` spawning method (google it or ask ChatGPT).

Here is my list of spawn locations for Chernarus and Livonia - note: THESE SHOULD ONLY SPAWN ONCE! So add this code to your `init.c` spawn code and then COMMENT IT OUT after the server boots up successfully and spawns all the objects - otherwise the server will continuously spawn the objects on each startup and you'll get a bunch of error log spam on each server startup when the mod detects multiple objects and auto-deletes them.

# CHERNARUS SPAWN CONFIG

```c
	// Chernarus spawn code
	SpawnObject("Zen_CarWorkbench_Static", "7714.907227 360.984497 14826.354492", "-88.199959 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "4961.850586 9.514892 2431.284180", "-41.399979 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "5859.120117 9.029982 2211.353271", "71.999977 -0.000000 -0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "4938.337402 9.514892 2423.366455", "-131.399887 0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "5860.148926 277.655670 10113.945313", "-41.399971 0.000000 0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "2479.751465 193.469742 5084.879883", "-122.399979 0.000000 -0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "11862.679688 139.990692 12454.926758", "-66.599976 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "299.400238 295.086853 9392.390625", "-59.399975 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "2476.940674 193.347672 5086.761719", "-32.399986 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "10449.487305 223.094849 8883.919922", "-30.599991 0.000000 0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "4945.932129 334.313416 10469.301758", "66.599976 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "1125.274658 5.578488 2418.887451", "64.799980 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "11886.128906 140.094803 12440.992188", "27.000000 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "4945.125488 334.313416 10471.507813", "64.799980 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "2698.148438 210.969986 5595.512695", "-82.799980 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "10751.575195 144.425598 10786.041016", "27.000000 -0.000000 -0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "1539.478638 452.973053 14101.306641", "32.399986 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "3002.923584 342.363190 7478.861328", "35.999985 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "10130.007813 229.681854 5190.243164", "-32.399986 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "13368.969727 4.300574 6615.145508", "-18.000000 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "1542.987915 452.973053 14099.185547", "32.399986 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "3030.408691 209.473434 12649.494141", "0.000000 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "13570.415039 34.242996 13303.990234", "-44.999992 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "4346.775391 176.798264 13084.493164", "43.199993 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "3665.543457 311.518524 9004.521484", "-50.399994 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "12978.218750 6.021889 10075.857422", "9.000000 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "7468.143555 120.998413 12656.789063", "43.199986 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "9519.714844 5.533469 2007.489868", "3.599999 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "6872.020508 7.250000 3092.342041", "50.399994 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "7724.070801 360.984497 14814.393555", "0.000000 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "4729.373535 281.682465 6387.701172", "-19.799997 0.000000 0.000000", 1);
```

# LIVONIA SPAWN CONFIG

```c
	// Livonia spawn code
	SpawnObject("Zen_CarWorkbench_Static", "1970.470581 206.977448 7370.503418", "-14.399999 0.000000 0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "1087.804321 196.906708 7257.991699", "-71.999977 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "4063.178223 238.129425 10144.175781", "43.199993 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "3329.085938 487.259979 2045.121216", "3.599999 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "2012.310913 208.159027 7367.212891", "-18.000000 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "6257.176758 382.518707 3941.457520", "44.999992 -0.000000 -0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "7849.281250 246.492371 5875.073242", "-32.399986 0.000000 0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "4054.610107 238.129425 10138.513672", "43.199993 -0.000000 -0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "10224.162109 242.685944 2163.068359", "-32.399986 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "11534.086914 181.255386 9460.225586", "-28.799994 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "7839.983887 246.512558 5893.470215", "-30.599991 0.000000 0.000000", 1);
	SpawnObject("Zen_TireRack_Static", "6385.849121 174.720993 11000.710938", "-3.599930 0.000000 0.000000", 1);
	SpawnObject("Zen_CarWorkbench_Static", "6082.093750 387.772614 4079.222412", "-140.399857 0.000000 -0.000000", 1);
```