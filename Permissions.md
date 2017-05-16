## UltimateChat Phynix Permissions
Listed here is every permission node checked by this plugin.

| Permission Node | Description |
----------|-------------|
| uchat.bypass-spam | Bypass the spam filter. |
| uchat.bypass-censor | Bypass the censor. |
| uchat.bypass-anti-ip | Bypass the Anti IP filter |
| uchat.bypass-enhancement | Bypass the chat enhancement feature. |
| uchat.admin.ignoreoverride.[channel] | Allows the user to ignore channel name [channel]. |
| uchat.cmd.tell | UChat's /tell and UChat's /r. |
| uchat.broadcast | UChat's /broadcast. |
| uchat.cmd.umsg | UChat's /umsg. |
| uchat.cmd.clear | /chat clear |
| uchat.cmd.clear-all | /chat clear-all |
| uchat.cmd.spy | /chat spy |
| uchat.cmd.mute | /chat mute \<player\> [message] |
| uchat.cmd.ignore.player | /chat ignore player \<player\> |
| uchat.cmd.ignore.channel | /chat ignore channel \<channel\> |
| uchat.cmd.reload | /chat reload |
| uchat.cmd.create | /chat create \<channel\> \<alias\> \<color\> |
| uchat.channel.[channel].send | Send messages to channel [channel]. |
| uchat.channel.[channel].receive | Receive messages from channel [channel]. (NOT WORKING YET) |
| uchat.channel.[channel] | Send and receive messages to and from channel [channel]. |
| uchat.admin | Grants permission for a variety of nodes, both from UltimateChat and from other plugins |
| any-name-perm.custom-tag | Used to grant permission to specific tags in the tag builder if a permission node is specified. This will be changed in the future to uchat.tag.[tag_name]. |

NOTE: uchat.admin grants the following permission nodes:
* bypass.cost
* chat.color
* chat.color.formats
* chat.color.magic (the &k formatter)
* chat.mention
* cmd.*
* channel.\*.\*
* uchat.*