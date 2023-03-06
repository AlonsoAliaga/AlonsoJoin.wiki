## Commands
There is only one command: **/alonsojoin**\
\
**Aliases available are:**\
/ajoin

## Sub commands
### /alonsojoin testjoin \<player>
**Description:** Show (to you) how the message would look like on player join. This doesn't run actions.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin testquit \<player>
**Description:** Show (to you) how the message would look like on player quit. This doesn't run actions.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin broadcastjoin \<player> [delay in ticks]
**Description:** Run join message broadcast for the server. This RUNS actions.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin broadcastquit \<player>
**Description:** Run quit message broadcast for the server. This RUNS actions.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin testexceptions [player]
**Description:** Test if you (or target) will be recognized as vanished by the plugin.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin fakejoin
**Description:** Run join message ignoring vanish or delay.\
**Permission:** alonsojoin.fake-join (Configurable)

### /alonsojoin fakejoin \<player>
**Description:** Run join message for target ignoring vanish or delay.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin fakeleave
**Description:** Run quit message ignoring vanish or delay.\
**Permission:** alonsojoin.fake-leave (Configurable)

### /alonsojoin fakeleave \<player>
**Description:** Run quit message for target ignoring vanish or delay.\
**Permission:** alonsojoin.admin (Configurable)

### /alonsojoin reload
**Description:** Reload some checks.\
**Permission:** alonsojoin.admin (Configurable)