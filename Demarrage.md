# Démarrage

## Configuration requise
- Windows 10 ou Windows 11 (64 ou 32 bits).
- Rien à installer : l'appli utilise .NET Framework 4, inclus dans Windows.
- Pas besoin de droits administrateur.

## Installation
1. Téléchargez `LNK-Screen-Manager-x.y.zip` dans les **Publications** (Releases) du dépôt.
2. Dézippez-le où vous voulez (ex. `Documents\Outils`).
3. Lancez `LNK Screen Manager.exe`.

### « Windows a protégé votre ordinateur » (SmartScreen)
L'exe n'est pas signé (les certificats de signature sont payants, et ce projet est gratuit). Au premier lancement, Windows peut afficher cet avertissement :
cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Cela n'arrive qu'une fois par fichier.

Pour vérifier que le fichier est authentique, comparez son empreinte SHA-256 avec celle indiquée dans la publication :
```powershell
Get-FileHash "LNK Screen Manager.exe"
```
Vous pouvez aussi [le compiler vous-même](Compiler-et-contribuer) à partir du code source.

## Premier lancement
- La fenêtre s'ouvre sur la page **Écrans**, avec tous vos moniteurs détectés.
- La langue et le thème suivent Windows automatiquement (modifiables dans [Réglages](Reglages)).
- Fermer la fenêtre (X) garde l'appli sous forme d'**icône près de l'heure**. Clic droit dessus : profils, écrans et HDR ; clic gauche : rouvrir la fenêtre.

## Lancer avec Windows
[Réglages](Reglages) → *Lancer avec Windows* : l'appli démarre discrètement près de l'heure, prête pour vos profils et le HDR auto.

## Désinstaller
1. Clic droit sur l'icône près de l'heure → **Quitter**.
2. Si l'option est active, désactivez d'abord *Lancer avec Windows* (ou retirez « LNK Screen Manager » dans Gestionnaire des tâches → Applications de démarrage).
3. Supprimez l'exe, et, pour effacer vos profils et réglages, le dossier des données (`%APPDATA%\LNK Screen Manager`, ou celui choisi dans Réglages) ainsi que la clé de registre `HKCU\Software\LNK Screen Manager` si elle existe.
