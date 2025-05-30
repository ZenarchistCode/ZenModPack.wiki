![download](https://github.com/ZenarchistCode/ZenModPack/assets/103560182/fdaa89d7-608b-4fdd-b181-38d93917cf2b)

# What Is This?

This mod adds a small glovebox compartment inside vehicles (20 slots, 2x 10 rows).

It only adds them to vanilla cars (but to add them to modded cars there are examples below), and it can only be viewed while sitting in the front seat.

Only small items can be placed inside due to the inventory dimensions, so it's only really for storing tiny items (like you would in a real car).

_Note: enabling this mod will also enable accessing the inventory while in a car (only the player inventory - not the vehicle inventory, and you cannot view items on the ground outside of the car)._

# Adding Modded Cars

To add the glovebox to modded cars you'll need to add custom `cpp` config.

Here is an example `*.cpp` file config for adding it to an Expansion land rover:

<pre class="code_syntax" style="color:#d1d1d1;background:#000000;"><span class="line_wrapper">    // Expansion </span>
<span class="line_wrapper">    class Expansion_Landrover_Base: CarScript</span>
<span class="line_wrapper">    {</span>
<span class="line_wrapper">        attachments[] += { "ZenCarGlovebox" };</span>
<span class="line_wrapper">        class GUIInventoryAttachmentsProps</span>
<span class="line_wrapper">        {</span>
<span class="line_wrapper">            class ZenCarGlovebox</span>
<span class="line_wrapper">            {</span>
<span class="line_wrapper">                name = "Glovebox";</span>
<span class="line_wrapper">                description = "Glovebox";</span>
<span class="line_wrapper">                icon = "missing";</span>
<span class="line_wrapper">                attachmentSlots[] = { "ZenCarGlovebox" };</span>
<span class="line_wrapper">            };</span>
<span class="line_wrapper">        };</span>
<span class="line_wrapper">    };</span></pre>

# Master Config

To disable this mod set `"ZenGlovebox": 0` in `%server_profile/Zenarchist/Utilities/ZenModPackConfig.json`