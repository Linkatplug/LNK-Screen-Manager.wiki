# Riga di comando

Tutte le opzioni funzionano da un collegamento, uno script, un tasto Stream Deck, un'attività pianificata, ecc.

| Comando | Effetto |
|---|---|
| `"LNK Screen Manager.exe"` | Apre la finestra (o riporta in primo piano quella già aperta). |
| `"LNK Screen Manager.exe" --tray` | Si avvia ridotta accanto all'orologio (usato da *Avvia con Windows*). |
| `"LNK Screen Manager.exe" --profile "Gioco"` | Applica un profilo senza aprire la finestra. |
| `"LNK Screen Manager.exe" --play "steam:1091500"` | Attiva l'HDR, avvia il gioco e disattiva l'HDR alla chiusura. |
| `"LNK Screen Manager.exe" --all-on` | Riaccende tutti gli schermi. |
| `"LNK Screen Manager.exe" --list > schermi.txt` | Scrive gli schermi e il loro stato in un file (per gli script). |

## Note
- I nomi dei profili non distinguono maiuscole e minuscole.
- Le chiavi di gioco per `--play` hanno la forma `steam:<appid>`, `epic:<AppName>` o `exe:<percorso>`. Il modo più semplice: clic destro su un gioco → **collegamento «Gioca in HDR»**, poi guarda la destinazione del collegamento.
- Se l'app è già accanto all'orologio, si aggiorna dopo un comando.
- Se uno schermo resta in uno stato sbagliato: **Win + P → Estendi** riaccende tutti gli schermi.
