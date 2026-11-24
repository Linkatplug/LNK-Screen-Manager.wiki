# Compilare e contribuire

## Compilare
Niente Visual Studio, niente SDK, niente NuGet: il progetto si compila con il compilatore C# incluso in Windows (.NET Framework 4).

```
git clone https://git.linkatplug.be/linkatplug/LNK-Screen-Manager.git
cd LNK-Screen-Manager
build.bat
```
`build.bat` compila una prima volta, genera icona e logo in `assets\`, poi produce `LNK Screen Manager.exe` con l'icona integrata.

> Il compilatore è C# 5: non usare sintassi più recente (interpolazione `$"..."`, `?.`, membri `=>`, `nameof`, ecc.).

## Struttura del progetto
| File | Ruolo |
|---|---|
| `src\Core.cs` | API di visualizzazione di Windows (CCD): elenco schermi, accensione, HDR, disposizione memorizzata, profili, nomi, cartella dei dati |
| `src\Games.cs` | Rilevamento giochi (Steam, Epic, Windows), ricerca su PCGamingWiki, sorveglianza dell'HDR automatico, «Gioca in HDR» |
| `src\App.cs` | Icona accanto all'orologio, azioni, impostazioni, avvio, riga di comando, punto di ingresso |
| `src\Pages.cs` | Finestra principale, menu laterale, pagine Schermi / Giochi / Impostazioni |
| `src\Ui.cs` | Tema (scuro / chiaro), animazioni, logo, controlli, menu, finestre di dialogo |
| `src\Lang.cs` | Traduzioni |

## Aggiungere o correggere una lingua
Tutti i testi sono in `src\Lang.cs`. Il testo francese è la chiave; ogni riga contiene le versioni inglese, tedesca, spagnola, italiana e portoghese:
```csharp
{ "Écrans", R("Screens", "Bildschirme", "Pantallas", "Schermi", "Telas") },
```
Per aggiungere una lingua: aggiungi codice e nome in alto (`Codes`, `Native`), una colonna a `R(...)` e compilala.

## Principi
- **0 % di CPU a riposo**: nessun timer né controllo continuo quando non succede nulla (il timer delle animazioni gira solo durante un movimento).
- **La finestra esiste solo quando è aperta**; chiusa, viene distrutta e la memoria restituita a Windows.
- **Nessuna dipendenza**, un unico piccolo exe.

## Segnalare un bug
Apri una segnalazione nel repository indicando la versione di Windows, i monitor (modello, HDR o no) e il comportamento atteso.
