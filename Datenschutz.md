# Datenschutz

## Was gespeichert wird, und wo
Alles bleibt auf deinem PC. Standardmäßig ist der Datenordner `%APPDATA%\LNK Screen Manager` (also `C:\Users\<du>\AppData\Roaming\LNK Screen Manager`):

| Datei | Inhalt |
|---|---|
| `settings.ini` | App-Einstellungen |
| `profiles.txt` | Deine Profile (welche Bildschirme an, welche mit HDR) |
| `names.txt` | Eigene Bildschirmnamen |
| `layout.txt` | Gespeicherte Position, Auflösung und Bildwiederholrate jedes Bildschirms |
| `games.txt` | Deine Auswahl pro Spiel und die zwischengespeicherten HDR-Infos |
| `hdr-auto.log` | Auto-HDR-Protokoll: erkannte Spiele, HDR an / aus, Suche nach HDR-Infos |
| `hdr-sessions.txt` | Laufende Spiele (vorübergehend, damit HDR auch nach einem Neustart wieder ausgeht) |

### Speicherort ändern
*Einstellungen → Aktionen → Datenordner → Verwalten*:
- **Ordner öffnen** öffnet den aktuellen Datenordner.
- **Speicherort ändern…** verschiebt alle Dateien in den gewählten Ordner (dort wird ein Unterordner `LNK Screen Manager` angelegt, außer der Ordner heißt schon so). Die Dateien werden kopiert, geprüft und dann aus dem alten Ordner entfernt.
- **Zurück zum Standardort** verschiebt sie wieder nach `%APPDATA%\LNK Screen Manager`.

Ist der gewählte Ordner nicht verfügbar (Laufwerk getrennt), nutzt die App so lange den Standardort.

### Registrierung
Die App schreibt nur zwei Werte in die Registrierung, beide in deinem Benutzerkonto (`HKCU`):
- `HKCU\Software\LNK Screen Manager` → `DataFolder`: der gewählte Datenordner, nur wenn du ihn geändert hast;
- den Windows-Autostart-Eintrag `HKCU\...\Run`, nur wenn *Mit Windows starten* aktiv ist.

## Netzwerk
Die App stellt **nur eine Art** von Netzwerkanfrage, und nur wenn *Online-HDR-Infos* aktiv ist (Einstellungen → Spiele-HDR):
- für jedes noch nicht abgefragte Spiel sendet sie an `pcgamingwiki.com` die **öffentliche Steam-ID** (Steam-Spiele) oder den **Titel** (andere Shops) und liest das Feld „HDR“ der Spielseite;
- jedes Spiel wird **nur einmal** abgefragt, das Ergebnis wird in `games.txt` gespeichert.

Kein Konto, keine Statistiken, keine Telemetrie, keine Update-Prüfung. Schalte *Online-HDR-Infos* aus, und die App geht nie online.

## Spiele
Die App liest, welche Programme installiert sind (Daten der Shops: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; Windows-Liste bekannter Spiele) und welches Fenster im Vordergrund ist — nur um HDR umzuschalten. Sie liest nie den Speicher von Spielen und injiziert nichts.
