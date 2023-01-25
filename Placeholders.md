# Placeholders
Available placeholders for PlaceholdersAPI.
### %alonsojoin_developer%
+ Returns plugin developer.\
**Example:** AlonsoAliaga
### %alonsojoin_version%
+ Returns plugin version.\
**Example:** 0.1-BETA
### %alonsojoin_format_identifier%
+ Returns format identifier for the player based on permissions.\
**Example:** `owner` or `none` (if none is selected)\
⚠️ Warning: This shouldn't be used to display it for players. Only developers.
### %alonsojoin_restoreall_PLACEHOLDER%
+ Returns the original string before colors were parsed. HEX colors are included.\
**Example:** If placeholder returns `§cColor red` then it will convert it to `&cColor red`\
⚠️ This is extremely useful if a placeholder you have make weird things with colors.
### %alonsojoin_restorehex_PLACEHOLDER%
+ Returns the original string before HEX colors were parsed.\
This was added to allow you to use hex messages/placeholders from different plugins.\
**Example:** If placeholder returns `§x§a§b§c§d§e§fColor red` then it will convert it to `&#abcdefColor red`\
⚠️ This is extremely useful if a placeholder you have make weird things with hex colors.