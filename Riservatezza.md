# Riservatezza

## Cosa viene salvato, e dove
Tutto resta sul tuo PC, in `%APPDATA%\LNK Screen Manager`:

| File | Contenuto |
|---|---|
| `profiles.txt` | I tuoi profili (schermi accesi, schermi in HDR) |
| `names.txt` | Nomi personalizzati degli schermi |
| `layout.txt` | Posizione, risoluzione e frequenza memorizzate di ogni schermo |
| `games.txt` | Le tue scelte per gioco e le info HDR in cache |
| `settings.ini` | Impostazioni dell'app |

L'unica altra cosa scritta è la voce di avvio di Windows (`HKCU\...\Run`), e solo se *Avvia con Windows* è attivo.

## Rete
L'app fa **un solo tipo** di richiesta di rete, e solo se *Info HDR online* è attivo (Impostazioni → HDR dei giochi):
- per ogni gioco non ancora consultato, invia a `pcgamingwiki.com` l'**ID pubblico di Steam** (giochi Steam) o il **titolo** (altri negozi), e legge il campo «HDR» della sua pagina;
- ogni gioco viene consultato **una sola volta**, il risultato viene salvato in `games.txt`.

Nessun account, nessuna statistica, nessuna telemetria, nessun controllo degli aggiornamenti. Disattiva *Info HDR online* e l'app non si collega mai a Internet.

## Giochi
L'app legge quali programmi sono installati (dati dei negozi: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; elenco dei giochi noti a Windows) e quale finestra è in primo piano, solo per cambiare l'HDR. Non legge mai la memoria dei giochi e non vi inietta nulla.
