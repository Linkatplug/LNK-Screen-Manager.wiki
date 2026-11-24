# Compiler et contribuer

## Compiler
Ni Visual Studio, ni SDK, ni NuGet : le projet se compile avec le compilateur C# fourni avec Windows (.NET Framework 4).

```
git clone https://git.linkatplug.be/linkatplug/LNK-Screen-Manager.git
cd LNK-Screen-Manager
build.bat
```
`build.bat` compile une première fois, génère l'icône et le logo dans `assets\`, puis produit `LNK Screen Manager.exe` avec l'icône intégrée.

> Le compilateur est en C# 5 : pas de syntaxe plus récente (interpolation `$"..."`, `?.`, membres `=>`, `nameof`, etc.).

## Organisation du code
| Fichier | Rôle |
|---|---|
| `src\Core.cs` | API d'affichage Windows (CCD) : liste des écrans, allumage, HDR, disposition mémorisée, profils, noms, dossier de données |
| `src\Games.cs` | Détection des jeux (Steam, Epic, Windows), recherche PCGamingWiki, surveillance HDR auto, « Jouer en HDR » |
| `src\App.cs` | Icône près de l'heure, actions, réglages, démarrage, ligne de commande, point d'entrée |
| `src\Pages.cs` | Fenêtre principale, menu latéral, pages Écrans / Jeux / Réglages |
| `src\Ui.cs` | Thème (sombre / clair), animations, logo, contrôles, menus, dialogues |
| `src\Lang.cs` | Traductions |

## Ajouter ou corriger une langue
Tous les textes sont dans `src\Lang.cs`. Le texte français sert de clé ; chaque ligne contient les versions anglaise, allemande, espagnole, italienne et portugaise :
```csharp
{ "Écrans", R("Screens", "Bildschirme", "Pantallas", "Schermi", "Telas") },
```
Pour ajouter une langue : ajoutez son code et son nom en haut (`Codes`, `Native`), une colonne à `R(...)`, et remplissez-la.

## Principes
- **0 % de processeur au repos** : aucun minuteur ni sondage quand rien ne se passe (le minuteur d'animation ne tourne que pendant un mouvement).
- **La fenêtre n'existe que quand elle est ouverte** ; fermée, elle est détruite et la mémoire rendue à Windows.
- **Aucune dépendance**, un seul petit exe.

## Signaler un bug
Ouvrez un ticket sur le dépôt avec votre version de Windows, vos moniteurs (modèle, HDR ou non) et ce que vous attendiez.
