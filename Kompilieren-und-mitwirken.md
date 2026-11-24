# Kompilieren und mitwirken

## Kompilieren
Kein Visual Studio, kein SDK, kein NuGet: Das Projekt wird mit dem C#-Compiler gebaut, der mit Windows geliefert wird (.NET Framework 4).

```
git clone https://git.linkatplug.be/linkatplug/LNK-Screen-Manager.git
cd LNK-Screen-Manager
build.bat
```
`build.bat` kompiliert einmal, erzeugt Symbol und Logo in `assets\` und baut dann `LNK Screen Manager.exe` mit eingebettetem Symbol.

> Der Compiler unterstützt C# 5: keine neuere Syntax verwenden (String-Interpolation `$"..."`, `?.`, `=>`-Member, `nameof` usw.).

## Projektaufbau
| Datei | Aufgabe |
|---|---|
| `src\Core.cs` | Windows-Anzeige-API (CCD): Bildschirme auflisten, ein/aus, HDR, gespeicherte Anordnung, Profile, Namen, Datenordner |
| `src\Games.cs` | Spielerkennung (Steam, Epic, Windows), PCGamingWiki-Abfrage, Auto-HDR-Überwachung, „In HDR spielen“ |
| `src\App.cs` | Symbol neben der Uhr, Aktionen, Einstellungen, Autostart, Befehlszeile, Einstiegspunkt |
| `src\Pages.cs` | Hauptfenster, Seitenmenü, Seiten Bildschirme / Spiele / Einstellungen |
| `src\Ui.cs` | Design (dunkel / hell), Animationen, Logo, Steuerelemente, Menüs, Dialoge |
| `src\Lang.cs` | Übersetzungen |

## Eine Sprache hinzufügen oder korrigieren
Alle Texte stehen in `src\Lang.cs`. Der französische Text ist der Schlüssel; jede Zeile enthält die englische, deutsche, spanische, italienische und portugiesische Fassung:
```csharp
{ "Écrans", R("Screens", "Bildschirme", "Pantallas", "Schermi", "Telas") },
```
Neue Sprache: Code und Namen oben eintragen (`Codes`, `Native`), eine Spalte zu `R(...)` hinzufügen und ausfüllen.

## Grundsätze
- **0 % CPU im Leerlauf**: keine Timer oder Abfragen, solange nichts passiert (der Animations-Timer läuft nur während einer Bewegung).
- **Das Fenster existiert nur, solange es offen ist**; geschlossen wird es zerstört und der Speicher an Windows zurückgegeben.
- **Keine Abhängigkeiten**, eine einzige kleine EXE.

## Fehler melden
Öffne ein Ticket im Repository mit deiner Windows-Version, deinen Monitoren (Modell, HDR oder nicht) und dem erwarteten Verhalten.
