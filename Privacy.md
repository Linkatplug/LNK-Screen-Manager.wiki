# Privacy

## What is stored, and where
Everything stays on your PC, in `%APPDATA%\LNK Screen Manager`:

| File | Content |
|---|---|
| `profiles.txt` | Your profiles (which screens on, which with HDR) |
| `names.txt` | Custom screen names |
| `layout.txt` | Remembered position, resolution and refresh rate of each screen |
| `games.txt` | Your per-game choices and the cached HDR info |
| `settings.ini` | App settings |

The only other thing written is the Windows startup entry (`HKCU\...\Run`), and only if *Start with Windows* is on.

## Network
The app makes **one kind** of network request, and only if *Online HDR info* is on (Settings → Game HDR):
- for each game not looked up yet, it sends to `pcgamingwiki.com` the game's **public Steam ID** (Steam games) or its **title** (other stores), and reads the “HDR” field of the game's page;
- each game is looked up **once**, the result is cached in `games.txt`.

No account, no analytics, no telemetry, no update check. Turn *Online HDR info* off and the app never goes online.

## Games
The app reads which programs are installed (game store data: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; Windows' list of known games) and which window is in front, only to switch HDR. It never reads game memory or injects anything into games.
