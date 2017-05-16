## UltimateChat - Phynix Commands
Below are the commands for this plugin. Some commands live under multiple aliases, specified by you or by default in the config.

| Command | Description | Permission |
----------|-------------|------------|
| /ch \<channel\> | Join the channel with the name or alias [channel] |uchat.channel.[channel].send OR uchat.channel.[channel]
| /\<channel\> \<message\> | Send a message to [channel] without joining it | channel.[channel].send |
| /tell \<player\> | Lock/Unlock a private channel with a player | uchat.cmd.tell |
| /tell \<player\> \<message\> | Send private message to player | uchat.cmd.tell |
| /r \<msg\> | Respond to a player | uchat.cmd.tell |
| /ubroad \<message\> [hover:[message]] | Announce a message to everyone on the server with an optional hover message. | uchat.cmd.broadcast |
| /umsg \<player\> \<message] | Send a direct message to a player. | uchat.cmd.msg |
| /chat clear | Clear your chat window. | uchat.cmd.clear |
| /chat clear-all | Clear all players' chat windows. | uchat.cmd.clear-all |
| /chat spy | Turn on/off spy for private and local chats. | uchat.cmd.spy |
| /chat mute \<player\> [channel] | Mute/unmute a player in all channels, or only one. | uchat.cmd.mute |
| /chat ignore player \<player\> | Ignore/un-ignore a player | uchat.cmd.ignore.player |
| /chat ignore channel \<channel\> | Ignore/un-ignore a channel | uchat.cmd.ignore.channel && uchat.admin.ignoreoverride.[channel] |
| /chat reload | Reload the config and translators. | uchat.cmd.reload |
| /chat create \<channel\> \<alias\> \<color\> | Creates a new channel. | uchat.cmd.create |
