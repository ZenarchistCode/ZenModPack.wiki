![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/21664f45-7dfb-4d7e-8b68-2d597e3e3e95)

# What Is This?

This mod adds a craftable and fully functional chess board to the game.

Craft a chessboard by using a saw on a wooden plank.

Craft black pieces by using a knife on dark oak bark.

Craft white pieces by using a knife on light birch bark.

You play chess by moving the pieces on attachment slots, but there's nothing to stop you from cheating. So don't leave your opponent unobserved if you don't trust them not to cheat!

Server admins can place the `Zen_ChessBoard_Static` item to create a static chessboard that cannot be moved or taken by players. This board also spawns in all of its parts and will not allow players to remove pieces from the board. The idea behind this board is to be placed in communal areas like trader zones etc so that players can hang out and have a game at any time.

To place this static board use DayZ Editor or other admin tools (don't forget to add the `types.xml` entry if you want persistence so that games don't reset on server restarts).

Credit to Mass for his [MassManyItemOverhaul](https://steamcommunity.com/sharedfiles/filedetails/?id=1566911166) mod which is where I first saw a functional chessboard in DayZ. I stumbled across a chess 3D model on Sketchfab and wanted to make my own standalone chess mod for my server, but the inspiration to know it was possible came from Mass's work. Go check out his mod if you want a lot more than just a chess set.

# Installation Instructions:

Make sure to merge the `types.xml` into your server types and adjust the item's lifetime, or the racks will despawn on server restart and/or if no players are around. The `types.xml` file is in the mod folder and listed below.

# 3D Model Credits:

The chess model was free on Sketchfab under the CC Attribution license. The only modification I made was to separate all of the pieces.

Original Model: [https://sketchfab.com/3d-models/wooden-chess-set-90151fb0fb294e56b45e52b001a884db](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fsketchfab.com%2F3d-models%2Fwooden-chess-set-90151fb0fb294e56b45e52b001a884db)

# Master Config

To disable this mod's crafting recipes set `"ZenChess": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Chess --&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBoard"&gt;</span>
<span class="line_wrapper">        &lt;nominal&gt;3&lt;/nominal&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;604800&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;restock&gt;0&lt;/restock&gt;</span>
<span class="line_wrapper">        &lt;min&gt;1&lt;/min&gt;</span>
<span class="line_wrapper">        &lt;quantmin&gt;-1&lt;/quantmin&gt;</span>
<span class="line_wrapper">        &lt;quantmax&gt;-1&lt;/quantmax&gt;</span>
<span class="line_wrapper">        &lt;cost&gt;100&lt;/cost&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="0" deloot="0"/&gt;</span>
<span class="line_wrapper">        &lt;category name="clothes"/&gt;</span>
<span class="line_wrapper">        &lt;tag name="shelves"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Town"/&gt;</span>
<span class="line_wrapper">        &lt;usage name="Village"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBoard_Static"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;9999999&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessWhitePawn"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBlackPawn"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessWhiteBishop"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBlackBishop"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessWhiteKing"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBlackKing"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessWhiteKnight"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBlackKnight"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessWhiteQueen"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBlackQueen"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessWhiteRook"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span>
<span class="line_wrapper">    &lt;type name="Zen_ChessBlackRook"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;3600&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>