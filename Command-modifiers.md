# Commands placeholders 💎
You'll find information actions available for formats.\
PlaceholderAPI is available in all of them except the ones related to SOUNDS.\
\
Actions for AlonsoJoin allow certain placeholders:
### {PLAYER}
- Replaced with player name
### {UUID}
- Replaced with player uuid
### {WORLD}
- Replaced with world name
### {WORLD_UUID}
- Replaced with world uuid
### {X}
- Replaced with player location (X axis, double)
### {Y}
- Replaced with player location (Y axis, double)
### {Z}
- Replaced with player location (Z axis, double)

It also allows you to use different modifiers for performing the commands:\
The modifier goes at the beginning of the command like:
### `[MODIFIER]thecommand`

# Command modifiers 💎
Available modifiers are:
### [PLAYER]
- Default one, if not specified, command will be run as player.
### [CONSOLE]
- Run command as console. CAUTION!
### [CHAT]
- Makes the player send a message. If command starts with slash, it will be taken as a command.\
Not recommended to use slash, use [PLAYER] instead.
### [OP]
- Run command as player (having OP). Not recommended to use!
### [MESSAGE]
- Send message directly to the player.
### [MESSAGE_BROADCAST]
- Broadcast message for all online players.
### [MESSAGE_WORLD_BROADCAST]
- Broadcast message for all players in player world.
### [SOUND]
- Send sound to the player. Format: `[SOUND]THE_SOUND,volume,pitch`\
**Example:** `[SOUND]LEVEL_UP,1,1`
### [SOUND_BROADCAST]
- Send sound to all online players. Format: `[SOUND]THE_SOUND,volume,pitch`\
**Example:** `[SOUND]LEVEL_UP,1,1`
### [SOUND_WORLD_BROADCAST]
- Send sound to all players in player's world. Format: `[SOUND]THE_SOUND,volume,pitch`\
**Example:** `[SOUND]LEVEL_UP,1,1`
### [TITLE]
- Send title/subtitle to the player. Format: `[TITLE]TITLE<SEPARATOR>SUBTITLE`\
### [TITLE_BROADCAST]
- Send title/subtitle to all online players. Format: `[TITLE]TITLE<SEPARATOR>SUBTITLE`\
### [TITLE_WORLD_BROADCAST]
- Send title/subtitle to all players in player world. Format: `[TITLE]TITLE<SEPARATOR>SUBTITLE`\
### [ACTION_BAR]
- Send action bar directly to the player. (If available, for 1.8.x requires ProtocolLib)
### [ACTION_BAR_BROADCAST]
- Broadcast action bar for all online players. (If available, for 1.8.x requires ProtocolLib)
### [ACTION_BAR_WORLD_BROADCAST]
- Broadcast action bar for all players in player world. (If available, for 1.8.x requires ProtocolLib)
### [BOOK]
- Opens the specified book for the player. (1.8 - 1.13 requires ProtocolLib, 1.14+ no) NBTAPI IS MANDATORY.\
Create books [here](), generate the book command and [paste here](https://links.alonsoaliaga.com/AlonsoJoin/book-parser) ONLY the content inside { and }\
**Example:** `"[BOOK]{pages:['{\"text\":\"Book example!\",\"bold\":true,\"color\":\"dark_red\"}'],title:\"Book!\",author:\"http://alonsoaliaga.com/discord\"}"`\
:warning: Remember to use `"` and not `'`.

# Connection modifiers 💎
These modifiers goes AT THEE BEGINNING of the command line.\
Example: `[CONNECTION-MODIFIER][COMMAND-MODIFIER]command`
### [FIRST_JOIN]
- Only run the "command" if player has joined the server for the first time (spigot based).
### [KNOWN_PLAYER]
- Only run the "commmand" if player is NOT NEW in the server (spigot based).
### [NORMAL]
- By default, if specified [NORMAL] or not specified it will run every time the player joins.

## ⚠️ Make sure you test your commands BEFORE using it with players.