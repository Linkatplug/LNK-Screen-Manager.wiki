# Command line

All options work from a shortcut, a script, a Stream Deck button, a scheduled task, etc.

| Command | What it does |
|---|---|
| `"LNK Screen Manager.exe"` | Opens the window (or brings back the one already running). |
| `"LNK Screen Manager.exe" --tray` | Starts minimized next to the clock (used by *Start with Windows*). |
| `"LNK Screen Manager.exe" --profile "Gaming"` | Applies a profile without opening the window. |
| `"LNK Screen Manager.exe" --play "steam:1091500"` | Turns HDR on, starts the game, turns HDR back off when it closes. |
| `"LNK Screen Manager.exe" --all-on` | Turns all screens back on. |
| `"LNK Screen Manager.exe" --list > screens.txt` | Writes the screens and their state to a file (for scripts). |

## Notes
- Profile names are not case-sensitive.
- Game keys for `--play` look like `steam:<appid>`, `epic:<AppName>` or `exe:<path>`. The easiest way to get one is to right-click a game → **“Play in HDR” desktop shortcut**, then look at the shortcut's target.
- If the app is already running next to the clock, it refreshes itself after a command.
- If a display ends up in a bad state: **Win + P → Extend** turns all screens back on.
