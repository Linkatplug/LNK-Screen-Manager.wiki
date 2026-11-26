# Riservatezza

## Cosa viene salvato, e dove
Tutto resta sul tuo PC. Per impostazione predefinita la cartella dei dati è `%APPDATA%\LNK Screen Manager` (cioè `C:\Users\<tu>\AppData\Roaming\LNK Screen Manager`):

| File | Contenuto |
|---|---|
| `settings.ini` | Impostazioni dell'app |
| `profiles.txt` | I tuoi profili (schermi accesi, schermi in HDR) |
| `names.txt` | Nomi personalizzati degli schermi |
| `layout.txt` | Posizione, risoluzione e frequenza memorizzate di ogni schermo |
| `games.txt` | Le tue scelte per gioco e le info HDR in cache |
| `hdr-auto.log` | Registro dell'HDR automatico: giochi rilevati, HDR attivato / disattivato, ricerca delle info HDR |
| `hdr-sessions.txt` | Giochi in corso (temporaneo, per disattivare l'HDR anche dopo un riavvio) |

### Cambiare la posizione
*Impostazioni → Azioni → Cartella dei dati → Gestisci*:
- **Apri la cartella** apre la cartella dei dati attuale.
- **Cambia posizione…** sposta tutti i file nella cartella scelta (vi viene creata una sottocartella `LNK Screen Manager`, a meno che la cartella non abbia già questo nome). I file vengono copiati, verificati e poi rimossi dalla vecchia cartella.
- **Torna alla posizione predefinita** li riporta in `%APPDATA%\LNK Screen Manager`.

Se la cartella scelta non è disponibile (unità scollegata), l'app usa nel frattempo la posizione predefinita.

### Registro di sistema
L'app scrive solo due valori nel registro, entrambi nel tuo account utente (`HKCU`):
- `HKCU\Software\LNK Screen Manager` → `DataFolder`: la cartella dei dati scelta, solo se l'hai cambiata;
- la voce di avvio di Windows `HKCU\...\Run`, solo se *Avvia con Windows* è attivo.

## Rete
L'app fa **un solo tipo** di richiesta di rete, e solo se *Info HDR online* è attivo (Impostazioni → HDR dei giochi):
- per ogni gioco non ancora consultato, invia a `pcgamingwiki.com` l'**ID pubblico di Steam** (giochi Steam) o il **titolo** (altri negozi), e legge il campo «HDR» della sua pagina;
- ogni gioco viene consultato **una sola volta**, il risultato viene salvato in `games.txt`.

Nessun account, nessuna statistica, nessuna telemetria, nessun controllo degli aggiornamenti. Disattiva *Info HDR online* e l'app non si collega mai a Internet.

## Giochi
L'app legge quali programmi sono installati (dati dei negozi: Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot; elenco dei giochi noti a Windows) e quale finestra è in primo piano, solo per cambiare l'HDR. Non legge mai la memoria dei giochi e non vi inietta nulla.
