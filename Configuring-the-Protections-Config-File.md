## Configuring the Protections Config File
This config file contains a multitude of settings to moderate the chat messages. For some of these settings, DO NOT MESS WITH THEM UNLESS YOU KNOW WHAT YOU'RE DOING UNLESS YOU WOULD LIKE TO SCREW UP YOUR SERVER'S CHAT!!!

### Protections Config Settings
Any enable settings here correspond to enabling the section they are in. Bold settings are ones you definitely don't want to screw with unless you know what you're doing.
#### Anti-Flood
* enable
* whitelist-flood-characs: description coming soon

#### Anti-IP
* cancel-msg: The message sent to the player when an unwanted website or IP is found in their message.
* cancel-or-replace: Set to either cancel to cancel the message, or replace to replace the unwanted website or IP.
* check-for-words: URLS and IPs to check for.
* **custom-ip-regex:** Regular expression to process unwanted IP adresses.
* **custom-url-regex:** Regular expression to process unwanted URLs.
* enable
* punish: Contains settings on how to punish players for one or more offenses.
  * cmd-punish: The command to enter when a player hit the max number of Anti-IP offenses.
  * enable: Enables/disables the punishment.
  * max-attempts: Sets the max number of Anti-IP offenses allowed.
  * mute-duration: The mute duration in whole minutes.
  * mute-msg: Message to send to the player when they are punished by mute.
  * mute-or-cmd: Set to mute to make the punishment be a mute, or set to cmd to make the punishment be a command.
  * unmute-msg: Message to send to the player when their mute punishment is over.
* replace-by-word: Text to replace the unwanted URL or IP with.
* whitelist-words: Words that the Anti-IP filter will ignore.
#### Antispam
* cmd-action: Command to execute on the player when they are caught spamming
* cooldown-msg: Message to send when the player is on cooldown. 
* count-of-same-message: Max number of same messages
* enable
* time-between-messages: Minimum amount of time allowed between messages
* time-between-same-messages: Minimum amount of time allowed between same messages.
* wait-message: Message to send the player when they must wait to send the same message again.
#### Caps Filter
* enable
* minimum-length: Minimum length of caps allowed before the player's capital letters are all changed to lowercase.
#### Censor
* action: Action taken on player if they say a censored word.
  * cmd: Command to enter when a player swore.
  * only-on-channels: Channels to check censorship on.
  * partial-words: Set to true if partial censored words are to be blocked.
* by-symbol: Character to replace each word in the censored word(s) with.
* by-word: Word to replace the censored word with.
* enable
* replace-by-symbol: Set to true to replace by symbol, set to false to replace by word.
* replace-partial-word: Set to true to replace partial words
* replace-words: Custom censored words to replace.
#### Chat Enhancement
* enable
* end-with-dot: End each message with a dot.
* minimum-length: Minimum length of the message to apply end-with-dot to.