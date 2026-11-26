# Per iniziare

## Requisiti
- Windows 10 o Windows 11 (64 o 32 bit).
- Niente da installare: l'app usa .NET Framework 4, incluso in Windows.
- Non servono diritti di amministratore.

## Installazione
1. Scarica `LNK-Screen-Manager-x.y.zip` dalle **Releases** del repository.
2. Estrailo dove vuoi (es. `Documenti\Strumenti`).
3. Avvia `LNK Screen Manager.exe`.

### «Windows ha protetto il PC» (SmartScreen)
L'exe non è firmato (i certificati di firma sono a pagamento e questo progetto è gratuito). Al primo avvio Windows può mostrare questo avviso:
fai clic su **Ulteriori informazioni**, poi su **Esegui comunque**. Succede una sola volta per file.

Per verificare che il file sia autentico, confronta il suo hash SHA-256 con quello indicato nella release:
```powershell
Get-FileHash "LNK Screen Manager.exe"
```
Puoi anche [compilarlo da solo](Compilare-e-contribuire).

## Primo avvio
- La finestra si apre sulla pagina **Schermi**, con tutti i monitor rilevati.
- Lingua e tema seguono Windows automaticamente (modificabili in [Impostazioni](Impostazioni)).
- Chiudendo la finestra (X), l'app resta come **icona accanto all'orologio**. Clic destro: profili, schermi e HDR; clic sinistro: riapre la finestra.

## Avvio con Windows
[Impostazioni](Impostazioni) → *Avvia con Windows*: l'app si avvia in silenzio accanto all'orologio, pronta per i profili e l'HDR automatico.

## Disinstallare
1. Clic destro sull'icona accanto all'orologio → **Esci**.
2. Se attivo, disattiva prima *Avvia con Windows* (oppure rimuovi «LNK Screen Manager» da Gestione attività → App di avvio).
3. Elimina l'exe e, per cancellare profili e impostazioni, la cartella dei dati (%APPDATA%\LNK Screen Manager, o quella scelta nelle Impostazioni) e la chiave di registro HKCU\Software\LNK Screen Manager se esiste.
