# Building & contributing

## Build
No Visual Studio, no SDK, no NuGet: the project builds with the C# compiler that ships with Windows (.NET Framework 4).

```
git clone https://git.linkatplug.be/linkatplug/LNK-Screen-Manager.git
cd LNK-Screen-Manager
build.bat
```
`build.bat` compiles once, generates the icon and logo into `assets\`, then builds `LNK Screen Manager.exe` with the icon embedded.

> The compiler is C# 5: do not use newer syntax (string interpolation `$"..."`, `?.`, `=>` members, `nameof`, etc.).

## Project layout
| File | Role |
|---|---|
| `src\Core.cs` | Windows display API (CCD): list screens, on/off, HDR, remembered layout, profiles, names, data folder |
| `src\Games.cs` | Game detection (Steam, Epic, Windows), PCGamingWiki lookup, auto HDR watcher, “Play in HDR” |
| `src\App.cs` | Tray icon, actions, settings, startup, command line, entry point |
| `src\Pages.cs` | Main window, side menu, Screens / Games / Settings pages |
| `src\Ui.cs` | Theme (dark / light), animations, logo, custom controls, menus, dialogs |
| `src\Lang.cs` | Translations |

## Add or fix a language
All texts are in `src\Lang.cs`. The French text is the key; each line has the English, German, Spanish, Italian and Portuguese versions:
```csharp
{ "Écrans", R("Screens", "Bildschirme", "Pantallas", "Schermi", "Telas") },
```
To add a language: add its code and native name at the top (`Codes`, `Native`), add one column to `R(...)` and fill it in.

## Design principles
- **0 % CPU when idle**: no timers or polling while nothing happens (the animation timer only runs while something moves).
- **The window only exists while open**; closed, it is destroyed and memory is given back to Windows.
- **No dependencies**, a single small exe.

## Reporting a bug
Open an issue on the repository with your Windows version, your monitors (model, HDR or not) and what you expected.
