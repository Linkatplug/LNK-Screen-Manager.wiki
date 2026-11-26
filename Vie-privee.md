# Vie privée

## Ce qui est enregistré, et où
Tout reste sur votre PC. Par défaut, le dossier des données est `%APPDATA%\LNK Screen Manager` (soit `C:\Users\<vous>\AppData\Roaming\LNK Screen Manager`) :

| Fichier | Contenu |
|---|---|
| `settings.ini` | Réglages de l'appli |
| `profiles.txt` | Vos profils (écrans allumés, écrans en HDR) |
| `names.txt` | Noms personnalisés des écrans |
| `layout.txt` | Position, résolution et fréquence mémorisées de chaque écran |
| `games.txt` | Vos choix par jeu et les infos HDR en cache |
| `hdr-auto.log` | Journal du HDR auto : jeux détectés, HDR activé / coupé, recherche des infos HDR |
| `hdr-sessions.txt` | Jeux en cours (temporaire, pour couper le HDR même après un redémarrage) |

### Changer l'emplacement
*Réglages → Actions → Dossier des données → Gérer* :
- **Ouvrir le dossier** ouvre le dossier des données actuel.
- **Changer d'emplacement…** déplace tous les fichiers dans le dossier choisi (un sous-dossier `LNK Screen Manager` y est créé, sauf si le dossier porte déjà ce nom). Les fichiers sont copiés, vérifiés, puis supprimés de l'ancien dossier.
- **Revenir à l'emplacement par défaut** les remet dans `%APPDATA%\LNK Screen Manager`.

Si le dossier choisi n'est plus disponible (disque débranché), l'appli utilise l'emplacement par défaut en attendant.

### Registre
L'appli n'écrit que deux valeurs dans le registre, toutes deux dans votre compte utilisateur (`HKCU`) :
- `HKCU\Software\LNK Screen Manager` → `DataFolder` : le dossier des données choisi, seulement si vous l'avez changé ;
- l'entrée de démarrage Windows `HKCU\...\Run`, seulement si *Lancer avec Windows* est activé.

## Réseau
L'appli ne fait **qu'un seul type** de requête réseau, et seulement si *Infos HDR en ligne* est activé (Réglages → HDR des jeux) :
- pour chaque jeu pas encore consulté, elle envoie à `pcgamingwiki.com` l'**identifiant Steam public** du jeu (jeux Steam) ou son **titre** (autres boutiques), et lit le champ « HDR » de sa page ;
- chaque jeu n'est consulté **qu'une fois**, le résultat est gardé dans `games.txt`.

Pas de compte, pas de statistiques, pas de télémétrie, pas de vérification de mises à jour. Désactivez *Infos HDR en ligne* et l'appli ne se connecte jamais à Internet.

## Jeux
L'appli lit quels programmes sont installés (données des boutiques : Steam, Epic, GOG, Xbox, EA, Ubisoft, Battle.net, Amazon, Riot ; liste des jeux connus de Windows) et quelle fenêtre est au premier plan, uniquement pour basculer le HDR. Elle ne lit jamais la mémoire des jeux et n'y injecte rien.
