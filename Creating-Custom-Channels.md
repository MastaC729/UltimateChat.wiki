## Creating Custom Channels
Creating your own channels can be done through two ways:
1. The command /chat create [name] [alias] [color] . This method fills in some information for you.
2. By copying an existing channel config, then renaming the file and reconfiguring its contents.

NOTE: Any erroneous behavior you have with your custom channels may come from the act of copying an existing file. Take good care to not let the following happen when you configure the options described further on:
1. DO NOT CREATE A CHANNEL THAT HAS THE SAME NAME AS ANOTHER CHANNEL. This may sound like a no-brainer, but if you forget to set the name option (described below), this could create some odd behavior when the plugin tries to load your custom channel.
2. DO NOT CREATE AN ALIAS THAT ANOTHER CHANNEL SHARES. Again, this may be obvious, but if you forget to set the alias option, good luck.
3. In general, think about what you're configuring. Some of these are obvious, but if you have any questions on what each setting does, refer to the list of settings below.

That taken care of, let's look at what settings are available to you and what they do
### Channel Settings
Settings listed in bold are absolutely required for your channel, and the whole plugin for that matter, to function. 

* **enabled: Set this to false to disable loading this channel config**
* **name: The name of the channel.**
* **alias: An alias for the channel.**
* across-worlds: Set this to true to allow this channel to send messages across all worlds. Setting this to false will only send messages to people in the sender's current world. Setting this to false also can make the channel local, in conjunction with setting a radius with the distance setting.
* distance: If across-worlds is false, this sets the distance to receive messages. A 0 radius means infinite distance, i.e. anywhere on the map.
* color: The color of channel's message text. You can not only use color tags here, but formatting tags as well. Take caution when setting this; the wrong input will break this setting.
* tag-builder: Refer to the Tag Builder page on how to configure this if you're planning on having this channel use its own tag builder (e.g. if you plan on setting use-this-builder to false)
* need-focus: If set to true, players must be focused on that channel in order to receive messages from it.
* canLock: When set to false, players cannot use /<channel> to send a message to that channel. (CURRENTLY BROKEN)
* receivers-message: Set this to true if, when no one is near the sender OR in the same world as the sender, you don't want the message to be sent. Set to false to allow messages to be sent regardless of people being in the channel. #foreveralone
* cost: The cost to use this channel if an economy plugin is installed to manage money.
* use-this-builder: Use the tag builder specified here when set to true. If false, it uses the default tag builder in the main config file.
* channelAlias: Provides settings for the execution of commands when a message is sent on this channel.
* enable: Setting this to true enables the command execution.
* sendAs: Set this to 'player' for the command to be sent by the player who sent the message, or set this to 'console' for the command to be sent by the console.
* cmd: Command to send every time this channel sends a message. Reminder: omit the slash (/) at the beginning of the command in this setting
* available-worlds: Worlds where this channel can be used and messages sent/received. If empty, all worlds are available.
* override-tag-builder: When set to true, overrides the tag builder, using the customPrefix setting instead. (DEVELOPMENT ONLY - DOES NOT WORK YET!!!)
* customPrefix: When override-tag-builder is set to true, this setting is used to build the tags before the message.(DEVELOPMENT ONLY - DOES NOT WORK YET!!!)
* leaveable: Whether or not players can ignore the channel by doing /chat ignore [channel]. This will only work if players-can-ignore-channels is set to true in the general config.

NOTE: the two DEVELOPMENT ONLY settings are an attempt to allow very simple tag building in cases where the server would like to keep their formatting out of the general config file. It does not work yet, and I have no clue why. 🤔 