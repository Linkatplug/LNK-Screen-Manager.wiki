# Getting started

## Requirements
- Windows 10 or Windows 11 (64-bit or 32-bit).
- Nothing to install: the app uses .NET Framework 4, which is built into Windows.
- No administrator rights needed.

## Install
1. Download `LNK-Screen-Manager-x.y.zip` from the repository **Releases**.
2. Unzip it anywhere (e.g. `Documents\Tools`).
3. Run `LNK Screen Manager.exe`.

### “Windows protected your PC” (SmartScreen)
The exe is not code-signed (signing certificates are paid; this is a free project). On first launch, Windows may show this warning:
click **More info**, then **Run anyway**. It only happens once per file.

To check the file is genuine, compare its SHA-256 hash with the one in the release notes:
```powershell
Get-FileHash "LNK Screen Manager.exe"
```
You can also [build it yourself](Building-and-contributing) from the source code.

## First launch
- The window opens on the **Screens** page with all your monitors detected.
- Language and theme follow Windows automatically (change them in [Settings](Settings)).
- Closing the window (X) keeps the app as an **icon next to the clock**. Right-click it for profiles, screens and HDR; left-click to reopen the window.

## Start with Windows
[Settings](Settings) → *Start with Windows*: the app starts quietly next to the clock, ready for your profiles and auto HDR.

## Uninstall
1. Right-click the icon next to the clock → **Quit**.
2. If enabled, turn off *Start with Windows* first (or remove “LNK Screen Manager” from Task Manager → Startup apps).
3. Delete the exe, and, to remove your profiles and settings, the data folder (`%APPDATA%\LNK Screen Manager`, or the one chosen in Settings) and the registry key `HKCU\Software\LNK Screen Manager` if it exists.
