# Vie privée

## Ce qui est enregistré, et où
Tout reste sur votre PC, dans `%APPDATA%\LNK Screen Manager` :

| Fichier | Contenu |
|---|---|
| `profiles.txt` | Vos profils (écrans allumés, écrans en HDR) |
| `names.txt` | Noms personnalisés des écrans |
| `layout.txt` | Position, résolution et fréquence mémorisées de chaque écran |
| `games.txt` | Vos choix par jeu et les infos HDR en cache |
| `settings.ini` | Réglages de l'appli |

La seule autre chose écrite est l'entrée de démarrage Windows (`HKCU\...\Run`), et seulement si *Lancer avec Windows* est activé.

## Réseau
L'appli ne fait **qu'un seul type** de requête réseau, et seulement si *Infos HDR en ligne* est activé (Réglages → HDR des jeux) :
- pour chaque jeu pas encore consulté, elle envoie à `pcgamingwiki.com` l'**identifiant Steam public** du jeu (jeux Steam) ou son **titre** (autres boutiques), et lit le champ « HDR » de sa page ;
- chaque jeu n'est consulté **qu'une fois**, le résultat est gardé dans `games.txt`.

Pas de compte, pas de statistiques, pas de télémétrie, pas de vérification de mises à jour. Désactivez *Infos HDR en ligne* et l'appli ne se connecte jamais à Internet.

## Jeux
L'appli lit quels programmes sont installés (données des boutiques : Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot ; liste des jeux connus de Windows) et quelle fenêtre est au premier plan, uniquement pour basculer le HDR. Elle ne lit jamais la mémoire des jeux et n'y injecte rien.
