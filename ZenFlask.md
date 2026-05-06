This mod adds a flask of whisky to the game.

When a player consumes all the whisky, it turns into an "empty" flask which can be filled with water and used like a canteen.

Works like `ZenJameson` - if players drink too much too quickly and `ZenAlcohol` is enabled in `ZenModPackConfig` then they can get sick.

# Types

```xml
	<type name="ZenFlask">
        <nominal>12</nominal>
        <lifetime>14400</lifetime>
        <restock>0</restock>
        <min>10</min>
        <quantmin>-1</quantmin>
        <quantmax>-1</quantmax>
        <cost>100</cost>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/>
        <category name="food"/>
        <tag name="shelves"/>
        <usage name="Hunting"/>
		<usage name="Military"/>
    </type>
	<type name="Empty_ZenFlask">
        <nominal>0</nominal>
        <lifetime>14400</lifetime>
        <restock>0</restock>
        <min>0</min>
        <quantmin>-1</quantmin>
        <quantmax>-1</quantmax>
        <cost>100</cost>
        <flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/>
        <category name="food"/>
        <tag name="shelves"/>
        <usage name="Village"/>
    </type>
```