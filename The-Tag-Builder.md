## The Tag Builder
The tag builder is used by this plugin to format each channel's output, transforming it from a plain message to a message with a host of different features and formattings. Each channel can have its own tag builder, specified in its config file in the channels folder, or it can use the default one in config.conf. The tag builder works like a set of building blocks, where the individual blocks are tags. Tags are not mutually exclusive; one tag can do the same thing as another. What this can allow for is a multitude of different configurations based on your needs.

### How to Use
Let's examine the default tag builder shipped with the plugin:
<BR><BR>
   `"world,ch-tags,prefix_group,nickname,suffix_group,message"`
<BR><BR>
Based on the default configuration of each tag:
<BR><BR>
    `ch-tags {<BR>
        click-cmd="ch {ch-alias}"<BR>
        format="{ch-color}[{ch-alias}]&r"<BR>
        hover-messages=[<BR>
            "&3Channel name: {ch-color}{ch-name}",<BR>
            "&bClick to join this channel"<BR>
        ]<BR>
    }<BR>
    message {<BR>
        format="{ch-color}{message}"<BR>
    }<BR>
    nickname {<BR>
        format=" {nickname}"<BR>
        hover-messages=[<BR>
            "&3Player: &f{playername}",<BR>
            "&3Money: &7{balance}"<BR>
        ]<BR>
    }<BR>
    prefix_group {<BR>
        format="{option_prefix}"<BR>
        hover-messages=[<BR>
            "&3Rank: &f{option_display_name}"<BR>
        ]<BR>
    }<BR>
    suffix_group {<BR>
        format="{option_suffix}"<BR>
    }<BR>
    world {<BR>
        format="&7[{world}]&r"<BR>
        hover-messages=[<BR>
            "&7Sent from world {world}"<BR>
        ]<BR>
    }`<BR>
<BR><BR>
This tag builder would print the following message to a channel if the 
In this case, each of these tags provides its own different piece of information to the message sent in the channel. The world tag, for instance, displays the world name as per in the world tag found in the config:
<BR><BR>
    `"&7[{world}]&r"`
<BR><BR>
Any text in curly braces indicates a replacer; see the Replacers page for more information on how this works. As discussed in the General Configuration page [here](https://github.com/MastaC729/UltimateChat/wiki/Installing-and-Configuring-UltimateChat---Phynix), Minecraft formatting tags can be used within these tags, as well as any character.

Note: Tags are order-specific; there is no hierarchy as to how they are arranged. You must specify the order in how you arrange them.

### Tag Settings
Each tag has a list of settings it can use:
* click-cmd: Provide a command here without the slash (/) to run a command when the player clicks on that part of the message.
* format: This is where the magic happens. Place text, formatting tags, spaces, and replacers here to create the tag that the tag builder will use to generate the transformed message.
* 
*
*
*