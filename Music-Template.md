```
/*
My Addon Builder Included File List:
*.emat;*.edds;*.ptc;*.c;*.imageset;*.layout;*.ogg;*.paa;*.fnt;*.tga;*.xml;*.csv;*.rvmat;*.map;*.html
*/

class CfgPatches
{
	class ZenMusicYouTube
	{
		requiredVersion = 0.1;
		requiredAddons[] =
		{
			"DZ_Data",
			"ZenMusicBase"
		};
	};
};

class CfgVehicles
{
	class Zen_Cassette_Base;

	class Your_Cassette_Song1 : Zen_Cassette_Base
	{
		scope = 2;
		displayName = "Example Song";
		descriptionShort = "Example song for YouTube video.";
		playSeconds = 184;
	};
	class Your_Cassette_Song2 : Zen_Cassette_Base
	{
		scope = 2;
		displayName = "Second Example Song";
		descriptionShort = "Another example song for YouTube video.";
		playSeconds = 60;
	};

};

class CfgSoundShaders
{
        class Zen_Cassette_SoundShader_Base;

        class Zen_Cassette_Song1_SoundShader  : Zen_Cassette_SoundShader_Base { samples[] = { { "ZenMusicYouTube\data\song1", 1 } }; };
        class Zen_Cassette_Song2_SoundShader  : Zen_Cassette_SoundShader_Base { samples[] = { { "ZenMusicYouTube\data\song2", 1 } }; };
};

class CfgSoundSets
{
	class Zen_Cassette_Song1_SoundSet  { soundShaders[] = { "Zen_Cassette_Song1_SoundShader"  }; };
	class Zen_Cassette_Song2_SoundSet  { soundShaders[] = { "Zen_Cassette_Song2_SoundShader"  }; };
};
```