# Fehlerbehebung und FAQ

## Ein Bildschirm ist nicht zurückgekommen / die Anordnung stimmt nicht
Drücke **Win + P → Erweitern**: Windows schaltet alle Bildschirme wieder ein. Nutze danach *Alle einschalten* in der App, damit sie sich die Anordnung wieder merkt.

## HDR bleibt nach dem Beenden eines Spiels an
Öffne `hdr-auto.log` im Datenordner (*Einstellungen → Datenordner → Verwalten → Ordner öffnen*; standardmäßig `%APPDATA%\LNK Screen Manager`): Jeder Spielstart, jedes Beenden und jede HDR-Änderung wird dort protokolliert (z. B. „HDR war beim Start schon an, bleibt unverändert“). Seit Version 1.4.2 übernimmt die App nach einem Neustart während eines Spiels das Spiel wieder oder schaltet HDR beim Start aus.

## HDR lässt sich nicht einschalten
- Der Monitor muss HDR unterstützen (ein Strich — in der HDR-Spalte bedeutet nein).
- Der Bildschirm muss eingeschaltet sein.
- Aktualisiere den Grafiktreiber; bei manchen Monitoren muss HDR im eigenen Bildschirmmenü aktiviert werden.
- Unter älteren Windows-10-Versionen nutzt die App automatisch die ältere HDR-Methode.

## Ein Spiel bleibt mit Auto-HDR in SDR
Manche Spiele prüfen HDR nur beim Start. Nutze die **Verknüpfung „In HDR spielen“** (Rechtsklick auf das Spiel auf der Seite Spiele): HDR wird vor dem Spielstart eingeschaltet.

## Ein Spiel fehlt auf der Seite Spiele
Klicke auf der Seite Spiele auf **Aktualisieren** oder füge es mit **Spiel hinzufügen** hinzu (seine `.exe` auswählen).

## Ein Spiel zeigt „HDR unbekannt“
PCGamingWiki hat noch keine Info dazu. Unterstützt das Spiel HDR, schalte einfach seinen Schalter ein.

## Sicherheitswarnung (SmartScreen / Virenschutz)
Die EXE ist nicht signiert. Siehe [Erste Schritte](Erste-Schritte). Du kannst den SHA-256-Hash prüfen oder sie [selbst kompilieren](Kompilieren-und-mitwirken).

## Die App startet nicht mit Windows
Prüfe [Einstellungen](Einstellungen) → *Mit Windows starten* und Task-Manager → *Autostart-Apps* → „LNK Screen Manager“ muss aktiviert sein. Wurde die EXE verschoben, öffne sie einmal: Der Startpfad wird automatisch aktualisiert.

## Alles zurücksetzen
App beenden (Rechtsklick auf das Symbol neben der Uhr → Beenden), dann den Datenordner (`%APPDATA%\LNK Screen Manager` oder den in den Einstellungen gewählten) und den Registrierungsschlüssel `HKCU\Software\LNK Screen Manager` löschen, falls vorhanden.

## FAQ
**Sicher mit Anti-Cheat?** Ja. Die App berührt nie Spielprozesse; sie ändert nur die Windows-Anzeigeeinstellung, genau wie die Einstellungen-App.

**Verbraucht sie im Hintergrund Ressourcen?** Etwa 2–4 MB RAM und 0 % CPU im Leerlauf. Keine Dauerabfrage: Windows benachrichtigt sie.

**Laptops, mehrere Grafikkarten, USB-Docks?** Ja — sie nutzt die Standard-Anzeige-API von Windows, dieselbe wie die Einstellungen-App.

**Windows 7 / 8?** Nein, nur Windows 10 oder 11.

**Wo sind meine Daten?** Siehe [Datenschutz](Datenschutz).
