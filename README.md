## OpenAction MPRIS plugin

An OpenAction ([OpenDeck](https://github.com/nekename/OpenDeck)) plugin for controlling media players on Linux using the MPRIS protocol

![Plugin showcase](actions.png)

#### Actions

- Play/Pause
- Stop
- Previous
- Next
- Repeat
- Shuffle
- Seek Backwards
- Seek Forwards
- Volume Up
- Volume Down

#### Player priority

By default, the plugin controls the first MPRIS player it finds. To change this, select any action of the plugin and edit its settings. The settings apply to all actions.

- **Player priority**: one player name on each line. The plugin controls the first player in the list that is running. Names do not depend on letter case, and `firefox` also matches `firefox.instance_1`. Run `playerctl -l` to see the names of the running players.
- **Only use listed players**: when set, the plugin ignores players that are not in the list. When clear, the plugin uses an unlisted player if no listed player is running.
