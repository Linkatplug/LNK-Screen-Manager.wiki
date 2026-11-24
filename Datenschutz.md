# Datenschutz

## Was gespeichert wird, und wo
Alles bleibt auf deinem PC, in `%APPDATA%\LNK Screen Manager`:

| Datei | Inhalt |
|---|---|
| `profiles.txt` | Deine Profile (welche Bildschirme an, welche mit HDR) |
| `names.txt` | Eigene Bildschirmnamen |
| `layout.txt` | Gespeicherte Position, Auflösung und Bildwiederholrate jedes Bildschirms |
| `games.txt` | Deine Auswahl pro Spiel und die zwischengespeicherten HDR-Infos |
| `settings.ini` | App-Einstellungen |

Sonst wird nur der Windows-Autostart-Eintrag (`HKCU\...\Run`) geschrieben, und nur wenn *Mit Windows starten* aktiv ist.

## Netzwerk
Die App stellt **nur eine Art** von Netzwerkanfrage, und nur wenn *Online-HDR-Infos* aktiv ist (Einstellungen → Spiele-HDR):
- für jedes noch nicht abgefragte Spiel sendet sie an `pcgamingwiki.com` die **öffentliche Steam-ID** (Steam-Spiele) oder den **Titel** (andere Shops) und liest das Feld „HDR“ der Spielseite;
- jedes Spiel wird **nur einmal** abgefragt, das Ergebnis wird in `games.txt` gespeichert.

Kein Konto, keine Statistiken, keine Telemetrie, keine Update-Prüfung. Schalte *Online-HDR-Infos* aus, und die App geht nie online.

## Spiele
Die App liest, welche Programme installiert sind (Daten der Shops: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; Windows-Liste bekannter Spiele) und welches Fenster im Vordergrund ist — nur um HDR umzuschalten. Sie liest nie den Speicher von Spielen und injiziert nichts.
