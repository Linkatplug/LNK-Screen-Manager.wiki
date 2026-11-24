# Auto HDR for games

When a game that supports HDR starts, its screen switches to HDR automatically. When the game closes, HDR goes back to how it was.

## How it works
1. **Games are detected** automatically from:
   - your **Steam** libraries (all drives),
   - games from **Epic Games**, **GOG**, **Xbox / PC Game Pass**, **EA app**, **Ubisoft Connect**, **Battle.net**, **Amazon Games** and **Riot**,
   - games already **recognized by Windows** (Game Bar),
   - games you **add yourself** (*Add a game* → pick the game while it is running, or choose its `.exe`).
2. **HDR info** for each game is read once from [PCGamingWiki](https://www.pcgamingwiki.com) — by Steam ID for Steam games, by exact title for the others (*native HDR*, *HDR (limited)*, *no HDR*, *HDR unknown*). Games with HDR are switched on by default.
3. When a game's **window comes to the front**, LNK turns HDR on for the screen it is shown on.
4. When the game **closes**, HDR is turned back off — only if LNK turned it on. If you had turned HDR on yourself, it is left alone.

Launchers are handled: if a launcher starts the real game and then closes, HDR stays on until the game itself closes (LNK waits a few seconds and follows the new process).

## The Games page
- **Auto HDR** switch (top right): turns the whole feature on or off.
- **Filters**: *All*, *Auto HDR* (games that will switch), *To check* (games without HDR info — decide for yourself).
- Each game has its own switch. Changing it marks the game as *manual* (your choice wins over PCGamingWiki).
- **Right-click** a game: “Play in HDR” desktop shortcut, open game folder, follow PCGamingWiki again, remove (manual games).
- **Refresh** button: scan for newly installed games.

## Which screen?
[Settings](Settings) → *Screen to switch to HDR*:
- **Game's screen** (default): the screen where the game window appears.
- or a **fixed screen** (e.g. always your main gaming monitor).

## “Play in HDR” shortcut
Some games only check HDR when they start: if HDR is turned on after their window appears, they stay in SDR until restarted. For those, use the **“Play in HDR” desktop shortcut** (right-click the game). It turns HDR on **first**, then starts the game (through Steam / Epic when relevant), and turns HDR back off when the game closes.

## Good to know
- No polling: Windows notifies the app when a window comes to the front, so auto HDR costs **0 % CPU** when nothing happens.
- **Anti-cheat safe**: the app never injects anything into games and never reads their memory; it only changes the Windows display setting.
- HDR switching takes about half a second.
- PCGamingWiki is community-made: small games are often “unknown”. Just turn them on yourself if they support HDR.
