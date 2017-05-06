## Installing UltimateChat - Phynix

After downloading Nucleus, save it to your mods or plugins folder, depending on how you have configured Sponge. From there, do the following steps:

1. Run the plugin for the first time to ensure all necessary files have been created.
2. Once all the files have been created in the UltimateChat folder, you can either stop the server and configure the plugin, or perform the necessary configurations, save those files, and reload the plugin using /chat reload. Check the information about the reload command, in the Commands page, to see what the plugin is able to reload.

## Configuring the plugin

Configuration of this plugin is honestly pretty janky; sorry. But with the right knowledge, you can get this plugin to do some pretty cool schtuff with regards to chat channels, message formatting, and message automation that some of the other plugins are not (yet) able to do.

Note: Whenever this information refers to formatting settings, you are able to use formatting codes with the & symbol. (e.g. &1, &k, &m etc.)

### The main plugin file (config.conf)

This is where most of the plugin settings exist, and all tag settings for the tag builder are stored here as well. Here is a detailed list of what every configuration node in this plugin does:

#### Broadcast Settings

This plugin has some basic broadcast functionality, and these setting control this /broadcast command. (see the Commands page for more information on the command)

* aliases: This sets the aliases for the command to use. Additionally, it will overwrite any other broadcast commands that exist, including ones from Nucleus. The plugin, by default, will overwrite broadcast, broad, announce, say, action, all, anunciar, and todos (the last two are Spanish for announce and everyone, respectively)
* enable: Setting this to false will disable UltimateChat's broadcast command, as well as the override of other broadcast commands.
* on-click: Set this to a command to allow the player to automatically enter that command when the broadcast message is clicked.
* on-hover: Set this to a message to show when the player hovers over the broadcast message with his/her mouse.
* url: Set this to a URL to show a URL for the player to go to.

#### General Settings
* URL-template: What you specify here will show when a message tries to send out a URL.
* channel-cmd-aliases: Aliases for the /channel command (default: "channel, ch")
* console-tag: This will be appended to the beginning of messages whenever a console tries to send a message to a channel.
* default-channel: Set to global by default, but can be set to any valid channel name or alias.
* default-tag-builder: This is used when the plugin does not have its own custom tag builder. See the Tag Builder page for more information on how to use this.
* players-can-ignore-channels: Set to false by default, this setting was put in place to prevent players from ignoring channels. To reenable that functionality, set this to true. However, players will still need the uchat.admin.ignoreoverride.[channel name or alias] permission to ignore that channel (or uchat.admin.ignoreoverride to ignore all channels)
* remove-from-chat: Removes the string(s) specified in this setting from any chat message. Separate entries with commas, and surround each entry in double quotes like in the config.
* spy-format: Chat spy format for the social spy (see the Commands page for the function of the social spy)
* umsg-cmd-aliases: This sets the alias(es) for sending unformatted messages from the server to players.

#### Mention Settings
Functionality for this coming soon!
* color-template: 
* enable: Setting this to false will disable mentions.
* hover-message: 
* playsound: 

#### Tag Settings
See the Tag Builder page for more information on this part of the config.

#### Tell Settings
This plugin also has its own /tell command that, like the broadcast command, will override any existing tell commands. (see the Commands page for more information on the command)
* cmd-aliases: This sets the aliases for the command to use. Additionally, it will overwrite any other tell commands that exist, including ones from Nucleus. The plugin, by default, will overwrite tell, t, w, m, msg, private, and priv.
* enable: Setting this to false will disable UltimateChat's tell command, as well as the override of other tell commands.
* format: Since the suffix of the message is the message itself, you can provide formatting here if you wish to provide formatting before and after the message.
* hover-messages: You can provide a message here to show when the player hovers over the tell message with his/her mouse.
* prefix: This will set the prefix for the tell message.

#### Miscellaneous Settings
* "_config-version": Do not mess with this unless you would like your config to be deleted, ya dangus.
* debug-messages: Currently not in use, but this will in the future enable the plugin to print the debug messages placed throughout the code.
* hooks: Plugin hooks for each plugin UltimateChat supports can be enabled/disabled here. This will be removed in the future in favor of dynamic plugin hook loading.
* language: Set this to the language you would like to use with the plugin. Languages currently supported: EN-US, PT-BR, FR, and RU.