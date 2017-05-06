## The Tag Builder
The tag builder is used by this plugin to format each channel's output, transforming it from a plain message to a message with a host of different features and formattings. Each channel can have its own tag builder, specified in its config file in the channels folder, or it can use the default one in config.conf. The tag builder works like a set of building blocks, where the individual blocks are tags. Tags are not mutually exclusive; one tag can do the same thing as another. What this can allow for is a multitude of different configurations based on your needs.

### How to Use
Let's examine the default tag builder shipped with the plugin:
<BR><BR>
   `"world,ch-tags,prefix_group,nickname,suffix_group,message"`
<BR><BR>
Based on the default configuration of each tag:
<BR><BR>
    `ch-tags {
        click-cmd="ch {ch-alias}"
        format="{ch-color}[{ch-alias}]&r"
        hover-messages=[
            "&3Channel name: {ch-color}{ch-name}",
            "&bClick to join this channel"
        ]
    }
    message {
        format="{ch-color}{message}"
    }
    nickname {
        format=" {nickname}"
        hover-messages=[
            "&3Player: &f{playername}",
            "&3Money: &7{balance}"
        ]
    }
    prefix_group {
        format="{option_prefix}"
        hover-messages=[
            "&3Rank: &f{option_display_name}"
        ]
    }
    suffix_group {
        format="{option_suffix}"
    }
    world {
        format="&7[{world}]&r"
        hover-messages=[
            "&7Sent from world {world}"
        ]
    }`
<BR><BR>
This tag builder would print the following message to a channel if the following was true: 
* The world the message was sent in was the overworld
* The channel was called trade with an alias of tr and a color of dark aqua
* The sender's group prefix was &r[&bMod&r]
* Their name was &2MastaC729 where the color tag came from a Nucleus nickname
* They had no suffix
* The message was "test"
<BR><BR>
    &7[world]&r&3[&tr&r]&r[&bMod&r] &2MastaC729: test
<BR><BR>
Obviously the color codes would be replaced with the correct color formatting, and {message} generates the colon and space(": ") before the message to be sent. The extra &r's shouldn't be omitted when creating tags to prevent bleedthrough of formatting. In this case, each of these tags provides its own different piece of information to the message sent in the channel. The world tag, for instance, displays the world name as per in the world tag found in the config:
<BR><BR>
    `"&7[{world}]&r"`
<BR><BR>
Any text in curly braces indicates a replacer; see the Replacers page for more information on how this works. As discussed in the General Configuration page [here](https://github.com/MastaC729/UltimateChat/wiki/Installing-and-Configuring-UltimateChat---Phynix), Minecraft formatting tags can be used within these tags, as well as any character.

Note: Tags are order-specific; there is no hierarchy as to how they are arranged. You must specify the order in how you arrange them.

### Tag Settings
Each tag has a list of settings it can use:
* click-cmd: Provide a command here without the slash (/) to run a command when the player clicks on that part of the message.
* format: This is where the magic happens. Place text, formatting tags, spaces, and replacers here to create the tag that the tag builder will use to generate the transformed message.
* hide-in-worlds: This tag will be hidden in the specified worlds, acting as a blacklist.
* hover-messages: Messages to be displayed when the player hovers over the tag.
* permission: Only players with the given permission node can see the tag.
* show-in-worlds: This tag will only show in the specified worlds, acting as a whitelist.