# Auto-HDR für Spiele

Startet ein Spiel mit HDR-Unterstützung, wechselt sein Bildschirm automatisch zu HDR. Wird das Spiel beendet, kehrt HDR in den vorherigen Zustand zurück.

## So funktioniert es
1. **Spiele werden automatisch erkannt**:
   - deine **Steam**-Bibliotheken (alle Laufwerke),
   - Spiele von **Epic Games**, **GOG**, **Xbox / PC Game Pass**, **EA app**, **Ubisoft Connect**, **Battle.net**, **Amazon Games** und **Riot**,
   - Spiele, die **Windows bereits kennt** (Game Bar),
   - **selbst hinzugefügte** Spiele (*Spiel hinzufügen* → das laufende Spiel auswählen oder seine `.exe`).
2. Die **HDR-Info** jedes Spiels wird einmalig auf [PCGamingWiki](https://www.pcgamingwiki.com) gelesen — bei Steam über die ID, bei anderen Shops über den exakten Titel (*natives HDR*, *HDR (eingeschränkt)*, *kein HDR*, *HDR unbekannt*). Spiele mit HDR sind standardmäßig aktiviert.
3. Kommt das **Spielfenster in den Vordergrund**, schaltet LNK HDR auf dem Bildschirm ein, auf dem es angezeigt wird.
4. Wird das Spiel **beendet**, wird HDR wieder ausgeschaltet — nur wenn LNK es eingeschaltet hatte. Hattest du HDR selbst eingeschaltet, bleibt es unverändert.

Launcher werden berücksichtigt: Startet ein Launcher das eigentliche Spiel und schließt sich dann, bleibt HDR an, bis das Spiel selbst beendet wird (LNK wartet einige Sekunden und folgt dem neuen Prozess).

## Die Seite „Spiele“
- Schalter **Auto-HDR** (oben rechts): schaltet die ganze Funktion ein oder aus.
- **Filter**: *Alle*, *Auto-HDR* (Spiele, die umschalten werden), *Zu prüfen* (Spiele ohne HDR-Info — entscheide selbst).
- Jedes Spiel hat seinen eigenen Schalter. Eine Änderung markiert das Spiel als *manuell* (deine Wahl hat Vorrang vor PCGamingWiki).
- **Rechtsklick** auf ein Spiel: Desktop-Verknüpfung „In HDR spielen“, Spielordner öffnen, PCGamingWiki wieder folgen, aus der Liste entfernen (manuell hinzugefügte Spiele).
- Schaltfläche **Aktualisieren**: sucht nach neu installierten Spielen.

## Welcher Bildschirm?
[Einstellungen](Einstellungen) → *Bildschirm für HDR*:
- **Spielbildschirm** (Standard): der Bildschirm, auf dem das Spielfenster erscheint,
- oder ein **fester Bildschirm** (z. B. immer dein Haupt-Gaming-Monitor).

## Verknüpfung „In HDR spielen“
Manche Spiele prüfen HDR nur beim Start: Wird HDR erst nach dem Erscheinen ihres Fensters eingeschaltet, bleiben sie bis zum nächsten Start in SDR. Für diese Spiele die **Desktop-Verknüpfung „In HDR spielen“** verwenden (Rechtsklick auf das Spiel). Sie schaltet HDR **zuerst** ein, startet dann das Spiel (bei Bedarf über Steam / Epic) und schaltet HDR beim Beenden wieder aus.

## Gut zu wissen
- Keine Dauerabfrage: Windows benachrichtigt die App, wenn ein Fenster in den Vordergrund kommt — Auto-HDR verbraucht **0 % CPU**, solange nichts passiert.
- **Anti-Cheat-sicher**: Die App injiziert nichts in Spiele und liest nicht deren Speicher; sie ändert nur die Windows-Anzeigeeinstellung.
- Das Umschalten von HDR dauert etwa eine halbe Sekunde.
- PCGamingWiki ist ein Community-Projekt: Kleine Spiele sind oft „unbekannt“. Schalte sie einfach selbst ein, wenn sie HDR unterstützen.
