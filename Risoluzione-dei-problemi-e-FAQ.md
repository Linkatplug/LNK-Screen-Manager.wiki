# Risoluzione dei problemi e FAQ

## Uno schermo non è tornato / la disposizione è sbagliata
Premi **Win + P → Estendi**: Windows riaccende tutti gli schermi. Poi usa *Accendi tutti* nell'app perché memorizzi di nuovo la disposizione.

## L'HDR resta attivo dopo aver chiuso un gioco
Apri hdr-auto.log nella cartella dei dati (*Impostazioni → Cartella dei dati → Gestisci → Apri la cartella*; per impostazione predefinita %APPDATA%\LNK Screen Manager): ogni avvio, chiusura e cambio di HDR viene registrato (es. «HDR già attivo all'avvio, lasciato così»). Dalla versione 1.4.2, se l'app è stata riavviata durante un gioco, riprende il gioco o disattiva l'HDR all'avvio.

## L'HDR non si attiva
- Il monitor deve supportare l'HDR (un trattino — nella colonna HDR significa di no).
- Lo schermo deve essere acceso.
- Aggiorna il driver grafico; alcuni monitor richiedono di attivare l'HDR nel proprio menu.
- Sulle versioni meno recenti di Windows 10 l'app usa automaticamente il vecchio metodo HDR.

## Un gioco resta in SDR con l'HDR automatico
Alcuni giochi controllano l'HDR solo all'avvio. Usa il **collegamento «Gioca in HDR»** (clic destro sul gioco nella pagina Giochi): l'HDR viene attivato prima dell'avvio del gioco.

## Manca un gioco nella pagina Giochi
Clicca su **Aggiorna** nella pagina Giochi, oppure aggiungilo con **Aggiungi un gioco** (scegli il suo `.exe`).

## Un gioco indica «HDR sconosciuto»
PCGamingWiki non ha ancora informazioni. Se il gioco supporta l'HDR, attiva il suo interruttore.

## Avviso di sicurezza (SmartScreen / antivirus)
L'exe non è firmato. Vedi [Per iniziare](Per-iniziare). Puoi verificare l'hash SHA-256 o [compilarlo da solo](Compilare-e-contribuire).

## L'app non si avvia con Windows
Controlla [Impostazioni](Impostazioni) → *Avvia con Windows*, e in Gestione attività → *App di avvio* «LNK Screen Manager» deve essere abilitato. Se hai spostato l'exe, aprilo una volta: il percorso di avvio si aggiorna da solo.

## Ripristinare tutto
Chiudi l'app (clic destro sull'icona accanto all'orologio → Esci), poi elimina la cartella dei dati (%APPDATA%\LNK Screen Manager, o quella scelta nelle Impostazioni) e la chiave di registro HKCU\Software\LNK Screen Manager se esiste.

## FAQ
**È sicuro con gli anti-cheat?** Sì. L'app non tocca mai i processi dei giochi; cambia solo l'impostazione dello schermo di Windows, esattamente come l'app Impostazioni.

**Consuma risorse in background?** Circa 2-4 MB di RAM e 0 % di CPU a riposo. Nessun controllo continuo: è Windows ad avvisarla.

**Portatili, più schede grafiche, dock USB?** Sì — usa l'API di visualizzazione standard di Windows, la stessa dell'app Impostazioni.

**Windows 7 / 8?** No, solo Windows 10 o 11.

**Dove sono i miei dati?** Vedi [Riservatezza](Riservatezza).
