# Dépannage et FAQ

## Un écran n'est pas revenu / la disposition est fausse
Appuyez sur **Win + P → Étendre** : Windows rallume tous les écrans. Utilisez ensuite *Tout allumer* dans l'appli pour qu'elle mémorise de nouveau la disposition.

## Le HDR reste après avoir quitté un jeu
Ouvrez `hdr-auto.log` dans le dossier des données (*Réglages → Dossier des données → Gérer → Ouvrir le dossier* ; par défaut `%APPDATA%\LNK Screen Manager`) : chaque lancement, fermeture et changement de HDR y est noté (ex. « HDR déjà actif au lancement, laissé tel quel »). Depuis la version 1.4.2, si l'appli a été redémarrée pendant un jeu, elle reprend le jeu ou coupe le HDR à son démarrage.

## Le HDR ne s'active pas
- Le moniteur doit gérer le HDR (un tiret — dans la colonne HDR signifie que non).
- L'écran doit être allumé.
- Mettez à jour le pilote graphique ; certains moniteurs demandent d'activer le HDR dans leur propre menu.
- Sur les anciennes versions de Windows 10, l'appli utilise automatiquement l'ancienne méthode HDR.

## Un jeu reste en SDR avec le HDR auto
Certains jeux ne vérifient le HDR qu'au démarrage. Utilisez le **raccourci « Jouer en HDR »** (clic droit sur le jeu dans la page Jeux) : le HDR est activé avant le lancement du jeu.

## Un jeu manque dans la page Jeux
Cliquez sur **Actualiser** dans la page Jeux, ou ajoutez-le avec **Ajouter un jeu** (choisir son `.exe`).

## Un jeu indique « HDR inconnu »
PCGamingWiki n'a pas encore l'info. Si le jeu gère le HDR, activez simplement son interrupteur.

## Avertissement de sécurité (SmartScreen / antivirus)
L'exe n'est pas signé. Voir [Démarrage](Demarrage). Vous pouvez vérifier l'empreinte SHA-256 ou [le compiler vous-même](Compiler-et-contribuer).

## L'appli ne démarre pas avec Windows
Vérifiez [Réglages](Reglages) → *Lancer avec Windows*, et Gestionnaire des tâches → *Applications de démarrage* → « LNK Screen Manager » doit être activé. Si vous avez déplacé l'exe, ouvrez-le une fois : le chemin de démarrage se met à jour tout seul.

## Tout remettre à zéro
Quittez l'appli (clic droit sur l'icône près de l'heure → Quitter), puis supprimez le dossier des données (`%APPDATA%\LNK Screen Manager`, ou celui choisi dans Réglages) et la clé de registre `HKCU\Software\LNK Screen Manager` si elle existe.

## FAQ
**Sans risque avec les anti-triches ?** Oui. L'appli ne touche jamais aux processus des jeux ; elle change seulement le réglage d'écran de Windows, exactement comme l'appli Paramètres.

**Consomme-t-elle en arrière-plan ?** Environ 2-4 Mo de RAM et 0 % de processeur au repos. Pas de surveillance en boucle : c'est Windows qui la prévient.

**PC portables, plusieurs cartes graphiques, stations d'accueil USB ?** Oui — elle utilise l'API d'affichage standard de Windows, la même que l'appli Paramètres.

**Windows 7 / 8 ?** Non, Windows 10 ou 11 uniquement.

**Où sont mes données ?** Voir [Vie privée](Vie-privee).
