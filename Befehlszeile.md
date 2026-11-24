# Befehlszeile

Alle Optionen funktionieren über eine Verknüpfung, ein Skript, eine Stream-Deck-Taste, eine geplante Aufgabe usw.

| Befehl | Wirkung |
|---|---|
| `"LNK Screen Manager.exe"` | Öffnet das Fenster (oder holt das bereits laufende hervor). |
| `"LNK Screen Manager.exe" --tray` | Startet minimiert neben der Uhr (wird von *Mit Windows starten* verwendet). |
| `"LNK Screen Manager.exe" --profile "Spielen"` | Wendet ein Profil an, ohne das Fenster zu öffnen. |
| `"LNK Screen Manager.exe" --play "steam:1091500"` | Schaltet HDR ein, startet das Spiel und schaltet HDR beim Beenden wieder aus. |
| `"LNK Screen Manager.exe" --all-on` | Schaltet alle Bildschirme wieder ein. |
| `"LNK Screen Manager.exe" --list > bildschirme.txt` | Schreibt die Bildschirme und ihren Zustand in eine Datei (für Skripte). |

## Hinweise
- Groß-/Kleinschreibung spielt bei Profilnamen keine Rolle.
- Spielschlüssel für `--play` haben die Form `steam:<appid>`, `epic:<AppName>` oder `exe:<Pfad>`. Am einfachsten: Rechtsklick auf ein Spiel → **Desktop-Verknüpfung „In HDR spielen“**, dann das Ziel der Verknüpfung ansehen.
- Läuft die App bereits neben der Uhr, aktualisiert sie sich nach einem Befehl.
- Ist eine Anzeige in einem falschen Zustand: **Win + P → Erweitern** schaltet alle Bildschirme wieder ein.
