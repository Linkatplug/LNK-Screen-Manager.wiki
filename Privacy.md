# Privacy

## What is stored, and where
Everything stays on your PC. By default the data folder is `%APPDATA%\LNK Screen Manager` (that is `C:\Users\<you>\AppData\Roaming\LNK Screen Manager`):

| File | Content |
|---|---|
| `settings.ini` | App settings |
| `profiles.txt` | Your profiles (which screens on, which with HDR) |
| `names.txt` | Custom screen names |
| `layout.txt` | Remembered position, resolution and refresh rate of each screen |
| `games.txt` | Your per-game choices and the cached HDR info |
| `hdr-auto.log` | Auto HDR log: games detected, HDR on / off, HDR info lookup |
| `hdr-sessions.txt` | Games in progress (temporary, so HDR is turned back off even after a restart) |

### Changing the location
*Settings → Actions → Data folder → Manage*:
- **Open folder** opens the current data folder.
- **Change location…** moves all the files to the folder you pick (a `LNK Screen Manager` subfolder is created inside it, unless the folder already has that name). The files are copied, checked, then removed from the old folder.
- **Back to the default location** moves them back to `%APPDATA%\LNK Screen Manager`.

If the chosen folder is unavailable (unplugged drive), the app uses the default location in the meantime.

### Registry
The app writes only two values in the registry, both in your user account (`HKCU`):
- `HKCU\Software\LNK Screen Manager` → `DataFolder`: the chosen data folder, only if you changed it;
- the Windows startup entry `HKCU\...\Run`, only if *Start with Windows* is on.

## Network
The app makes **one kind** of network request, and only if *Online HDR info* is on (Settings → Game HDR):
- for each game not looked up yet, it sends to `pcgamingwiki.com` the game's **public Steam ID** (Steam games) or its **title** (other stores), and reads the “HDR” field of the game's page;
- each game is looked up **once**, the result is cached in `games.txt`.

No account, no analytics, no telemetry, no update check. Turn *Online HDR info* off and the app never goes online.

## Games
The app reads which programs are installed (game store data: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; Windows' list of known games) and which window is in front, only to switch HDR. It never reads game memory or injects anything into games.
