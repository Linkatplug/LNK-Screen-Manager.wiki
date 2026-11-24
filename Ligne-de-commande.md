# Ligne de commande

Toutes les options marchent depuis un raccourci, un script, un bouton Stream Deck, une tâche planifiée, etc.

| Commande | Effet |
|---|---|
| `"LNK Screen Manager.exe"` | Ouvre la fenêtre (ou ramène celle déjà lancée). |
| `"LNK Screen Manager.exe" --tray` | Démarre réduit près de l'heure (utilisé par *Lancer avec Windows*). |
| `"LNK Screen Manager.exe" --profile "Jeu"` | Applique un profil sans ouvrir la fenêtre. |
| `"LNK Screen Manager.exe" --play "steam:1091500"` | Active le HDR, lance le jeu, coupe le HDR à sa fermeture. |
| `"LNK Screen Manager.exe" --all-on` | Rallume tous les écrans. |
| `"LNK Screen Manager.exe" --list > ecrans.txt` | Écrit les écrans et leur état dans un fichier (pour les scripts). |

## Remarques
- Les noms de profils ne tiennent pas compte des majuscules.
- Les clés de jeu pour `--play` ont la forme `steam:<appid>`, `epic:<AppName>` ou `exe:<chemin>`. Le plus simple : clic droit sur un jeu → **raccourci « Jouer en HDR »**, puis regardez la cible du raccourci.
- Si l'appli tourne déjà près de l'heure, elle se met à jour après une commande.
- Si un affichage se retrouve dans un mauvais état : **Win + P → Étendre** rallume tous les écrans.
