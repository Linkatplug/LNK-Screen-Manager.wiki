# HDR auto pour les jeux

Quand un jeu compatible HDR démarre, son écran passe en HDR automatiquement. Quand le jeu se ferme, le HDR revient comme avant.

## Fonctionnement
1. **Les jeux sont détectés** automatiquement :
   - vos bibliothèques **Steam** (tous les disques),
   - les jeux **Epic Games**, **GOG**, **Xbox / PC Game Pass**, **EA app**, **Ubisoft Connect**, **Battle.net**, **Amazon Games** et **Riot**,
   - les jeux déjà **reconnus par Windows** (Game Bar),
   - les jeux **ajoutés à la main** (*Ajouter un jeu* → choisir le jeu pendant qu'il tourne, ou son `.exe`).
2. **L'info HDR** de chaque jeu est lue une seule fois sur [PCGamingWiki](https://www.pcgamingwiki.com) — par identifiant pour Steam, par titre exact pour les autres boutiques (*HDR natif*, *HDR (limité)*, *pas de HDR*, *HDR inconnu*). Les jeux avec HDR sont activés par défaut.
3. Quand la **fenêtre du jeu passe au premier plan**, LNK active le HDR sur l'écran où elle s'affiche.
4. Quand le jeu **se ferme**, le HDR est coupé — seulement si c'est LNK qui l'avait activé. Si vous l'aviez activé vous-même, il n'y touche pas.

Les lanceurs sont gérés : si un lanceur démarre le vrai jeu puis se ferme, le HDR reste actif jusqu'à la fermeture du jeu (LNK attend quelques secondes et suit le nouveau processus).

## La page Jeux
- Interrupteur **HDR auto** (en haut à droite) : active ou désactive toute la fonction.
- **Filtres** : *Tous*, *HDR auto* (jeux qui basculeront), *À vérifier* (jeux sans info HDR — à vous de décider).
- Chaque jeu a son interrupteur. Le modifier marque le jeu *manuel* (votre choix l'emporte sur PCGamingWiki).
- **Clic droit** sur un jeu : raccourci « Jouer en HDR », ouvrir le dossier du jeu, suivre de nouveau PCGamingWiki, retirer (jeux ajoutés à la main).
- Bouton **Actualiser** : recherche les jeux nouvellement installés.

## Quel écran ?
[Réglages](Reglages) → *Écran à passer en HDR* :
- **Écran du jeu** (par défaut) : l'écran où s'affiche la fenêtre du jeu,
- ou un **écran fixe** (ex. toujours votre écran de jeu principal).

## Raccourci « Jouer en HDR »
Certains jeux ne vérifient le HDR qu'au démarrage : si le HDR s'active après l'apparition de leur fenêtre, ils restent en SDR jusqu'au prochain lancement. Pour ceux-là, utilisez le **raccourci « Jouer en HDR »** (clic droit sur le jeu). Il active le HDR **d'abord**, lance ensuite le jeu (via Steam / Epic si besoin), et coupe le HDR à sa fermeture.

## Bon à savoir
- Aucune surveillance en boucle : Windows prévient l'appli quand une fenêtre passe au premier plan, donc le HDR auto ne consomme **0 % de processeur** quand rien ne se passe.
- **Sans risque avec les anti-triches** : l'appli n'injecte rien dans les jeux et ne lit pas leur mémoire ; elle change seulement le réglage d'écran de Windows.
- La bascule HDR prend environ une demi-seconde.
- PCGamingWiki est communautaire : les petits jeux sont souvent « inconnus ». Activez-les vous-même s'ils gèrent le HDR.
