# Troubleshooting & FAQ

## A screen did not come back / the layout is wrong
Press **Win + P → Extend**: Windows turns every screen back on. Then use *Turn all on* in the app so it remembers the layout again.

## HDR stays on after quitting a game
Open `hdr-auto.log` in the data folder (*Settings → Data folder → Manage → Open folder*; by default `%APPDATA%\LNK Screen Manager`): each game start, close and HDR change is logged there (e.g. "HDR already on at launch, left as is"). Since version 1.4.2, if the app was restarted during a game, it picks the game up again or turns HDR off when it starts.

## HDR does not turn on
- The monitor must support HDR (a dash — in the HDR column means it does not).
- The screen must be on.
- Update your graphics driver; some monitors need HDR enabled in their own on-screen menu.
- On old Windows 10 builds the app uses the older HDR method automatically.

## A game stays in SDR with auto HDR
Some games only check HDR when they start. Use the **“Play in HDR” shortcut** (right-click the game on the Games page): HDR is turned on before the game starts.

## A game is missing from the Games page
Click **Refresh** on the Games page, or add it with **Add a game** (choose its `.exe`).

## A game says “HDR unknown”
PCGamingWiki has no info for it yet. If the game supports HDR, just turn its switch on.

## The app shows a security warning (SmartScreen / antivirus)
The exe is not code-signed. See [Getting started](Getting-started). You can verify the SHA-256 hash or [build it yourself](Building-and-contributing).

## The app does not start with Windows
Check [Settings](Settings) → *Start with Windows*, and Task Manager → *Startup apps* → “LNK Screen Manager” must be enabled. If you moved the exe, open it once: the startup path is updated automatically.

## Reset everything
Quit the app (right-click the clock icon → Quit), then delete the data folder (`%APPDATA%\LNK Screen Manager`, or the one chosen in Settings) and the registry key `HKCU\Software\LNK Screen Manager` if it exists.

## FAQ
**Is it safe with anti-cheat?** Yes. It never touches game processes; it only changes the Windows display setting, exactly like the Settings app.

**Does it use resources in the background?** About 2-4 MB of RAM and 0 % CPU when idle. It does not poll; Windows notifies it.

**Laptops, several graphics cards, USB docks?** Yes — it uses the standard Windows display API, the same one used by the Settings app.

**Does it work on Windows 7/8?** No, Windows 10 or 11 only.

**Where is my data?** See [Privacy](Privacy).
