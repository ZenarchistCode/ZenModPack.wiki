![download (1)](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/864fb02c-7d87-490d-bb75-aa8618017ae9)

# What Is This?

This is another notes mod.

The main difference with this one is that it's open-source and I allow repacking so you have full control over it as a server admin, and it also allows you to select from several different font styles and colors (and you can easily add your own).

It also allows you to blacklist certain words that you don't want on your server. It will log all player notes to a logs folder including player names, Bohemia UIDs and note locations to make it easy to moderate.

It doesn't use the vanilla note system, it uses a custom-made GUI system which allows for a lot more customization and removes some bugs with the other notes mods (such as your character freezing after reading a note). The disadvantage is that it may contain bugs I haven't experienced on my servers, so please report any issues you encounter - or feel free to fix them yourself and repack.

# Video Guides

Here is a video showing how the notes work: https://youtu.be/UiiRnS5Zehs

And here's a video guide on how to add/change fonts: https://youtu.be/KSwArPgOcwA

# Master Config

To disable this mod set `"ZenNotes": 0` in `%server_profile/Zenarchist/ZenModPackConfig.json`

# Types.xml

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    &lt;!-- Written notes --&gt;</span>
<span class="line_wrapper">    &lt;type name="ZenNote"&gt;</span>
<span class="line_wrapper">        &lt;lifetime&gt;5260000&lt;/lifetime&gt;</span>
<span class="line_wrapper">        &lt;flags count_in_cargo="0" count_in_hoarder="0" count_in_map="1" count_in_player="0" crafted="1" deloot="0"/&gt;</span>
<span class="line_wrapper">    &lt;/type&gt;</span></pre>
