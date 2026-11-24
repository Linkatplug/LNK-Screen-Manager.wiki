# HDR automatico per i giochi

Quando si avvia un gioco che supporta l'HDR, il suo schermo passa in HDR automaticamente. Quando il gioco si chiude, l'HDR torna com'era.

## Come funziona
1. **I giochi vengono rilevati** automaticamente:
   - le tue librerie **Steam** (tutti i dischi),
   - i giochi di **Epic Games**, **GOG**, **Xbox / PC Game Pass**, **EA app**, **Ubisoft Connect**, **Battle.net**, **Amazon Games** e **Riot**,
   - i giochi già **riconosciuti da Windows** (Game Bar),
   - i giochi **aggiunti da te** (*Aggiungi un gioco* → scegli il gioco mentre è in esecuzione, o il suo `.exe`).
2. L'**info HDR** di ogni gioco viene letta una sola volta su [PCGamingWiki](https://www.pcgamingwiki.com) — tramite ID per Steam, tramite titolo esatto per gli altri negozi (*HDR nativo*, *HDR (limitato)*, *niente HDR*, *HDR sconosciuto*). I giochi con HDR sono attivati per impostazione predefinita.
3. Quando la **finestra del gioco passa in primo piano**, LNK attiva l'HDR sullo schermo in cui viene mostrata.
4. Quando il gioco **si chiude**, l'HDR viene disattivato — solo se l'aveva attivato LNK. Se l'avevi attivato tu, non viene toccato.

I launcher sono gestiti: se un launcher avvia il vero gioco e poi si chiude, l'HDR resta attivo finché non si chiude il gioco stesso (LNK attende qualche secondo e segue il nuovo processo).

## La pagina «Giochi»
- Interruttore **HDR automatico** (in alto a destra): attiva o disattiva l'intera funzione.
- **Filtri**: *Tutti*, *HDR auto* (giochi che cambieranno), *Da verificare* (giochi senza info HDR — decidi tu).
- Ogni gioco ha il suo interruttore. Modificarlo segna il gioco come *manuale* (la tua scelta prevale su PCGamingWiki).
- **Clic destro** su un gioco: collegamento «Gioca in HDR», apri la cartella del gioco, segui di nuovo PCGamingWiki, rimuovi dall'elenco (giochi aggiunti a mano).
- Pulsante **Aggiorna**: cerca i giochi appena installati.

## Quale schermo?
[Impostazioni](Impostazioni) → *Schermo da passare in HDR*:
- **Schermo del gioco** (predefinito): lo schermo in cui appare la finestra del gioco,
- oppure uno **schermo fisso** (es. sempre il tuo monitor da gioco principale).

## Collegamento «Gioca in HDR»
Alcuni giochi controllano l'HDR solo all'avvio: se l'HDR viene attivato dopo la comparsa della loro finestra, restano in SDR fino al riavvio. Per questi giochi usa il **collegamento «Gioca in HDR»** (clic destro sul gioco). Attiva l'HDR **prima**, poi avvia il gioco (tramite Steam / Epic se serve) e disattiva l'HDR alla chiusura.

## Da sapere
- Nessun controllo continuo: Windows avvisa l'app quando una finestra passa in primo piano, quindi l'HDR automatico usa **0 % di CPU** quando non succede nulla.
- **Sicuro con gli anti-cheat**: l'app non inietta nulla nei giochi e non ne legge la memoria; cambia solo l'impostazione dello schermo di Windows.
- Il passaggio all'HDR richiede circa mezzo secondo.
- PCGamingWiki è un progetto della comunità: i giochi piccoli sono spesso «sconosciuti». Attivali tu se supportano l'HDR.
