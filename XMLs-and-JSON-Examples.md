# JSON Config Example

Here is a full JSON config for my personal server which has been running for 2+ years now (this config is a bit out-dated but should give a good foundation to understand how to set up the files properly):

[JSON Example Config](https://github.com/ZenarchistCode/ZenModPackExamples/tree/JSON/Zenarchist)

# XMLs (types etc)

Here is a full `types.xml`, `cfgspawnabletypes.xml` and `mapgroupproto.xml` example config:

[XML Example Config](https://github.com/ZenarchistCode/ZenModPack/tree/main/types)

Note: you can create a new folder in your types folder called "Zenarchist" and merge these types with your vanilla types while keeping the files separate by modifying your `cfgeconomycore.xml` file to include the following code (`events.xml` is not currently used but I included it for example purposes):

```
	<ce folder="db/CustomTypes/Zenarchist">
		<file name="types.xml" type="types" />
		<file name="events.xml" type="events" />
		<file name="cfgspawnabletypes.xml" type="spawnabletypes" />
	</ce>
```


The [mapgroupproto.xml](https://github.com/ZenarchistCode/ZenModPackExamples/blob/XML/mapgroupproto.xml) additions are only if you want hunting loot to spawn in my static [treehouses](https://github.com/ZenarchistCode/ZenModPack/wiki/Zen's-Treehouse) (which must be placed using DayZ Editor or admin tools).