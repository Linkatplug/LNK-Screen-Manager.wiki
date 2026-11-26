# Erste Schritte

## Voraussetzungen
- Windows 10 oder Windows 11 (64 oder 32 Bit).
- Nichts zu installieren: Die App nutzt .NET Framework 4, das in Windows enthalten ist.
- Keine Administratorrechte nötig.

## Installation
1. Lade `LNK-Screen-Manager-x.y.zip` unter **Releases** des Repositorys herunter.
2. Entpacke es an einen beliebigen Ort (z. B. `Dokumente\Tools`).
3. Starte `LNK Screen Manager.exe`.

### „Der Computer wurde durch Windows geschützt“ (SmartScreen)
Die EXE ist nicht signiert (Signaturzertifikate kosten Geld, dieses Projekt ist kostenlos). Beim ersten Start kann Windows diese Warnung zeigen:
klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Das passiert nur einmal pro Datei.

Um zu prüfen, dass die Datei echt ist, vergleiche ihren SHA-256-Hash mit dem im Release angegebenen:
```powershell
Get-FileHash "LNK Screen Manager.exe"
```
Du kannst sie auch [selbst kompilieren](Kompilieren-und-mitwirken).

## Erster Start
- Das Fenster öffnet sich auf der Seite **Bildschirme**, alle Monitore sind erkannt.
- Sprache und Design folgen Windows automatisch (änderbar in den [Einstellungen](Einstellungen)).
- Beim Schließen (X) bleibt die App als **Symbol neben der Uhr**. Rechtsklick: Profile, Bildschirme und HDR; Linksklick: Fenster wieder öffnen.

## Mit Windows starten
[Einstellungen](Einstellungen) → *Mit Windows starten*: Die App startet unauffällig neben der Uhr, bereit für Profile und Auto-HDR.

## Deinstallieren
1. Rechtsklick auf das Symbol neben der Uhr → **Beenden**.
2. Falls aktiv, zuerst *Mit Windows starten* ausschalten (oder „LNK Screen Manager“ unter Task-Manager → Autostart-Apps deaktivieren).
3. Die EXE löschen, und, um Profile und Einstellungen zu entfernen, den Datenordner (`%APPDATA%\LNK Screen Manager` oder den in den Einstellungen gewählten) sowie den Registrierungsschlüssel `HKCU\Software\LNK Screen Manager`, falls vorhanden.
