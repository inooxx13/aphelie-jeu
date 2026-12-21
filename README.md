# Aphélie

Répare ta station et ramène ton équipage entier. Jeu Windows 64 bits, en français.

## Jouer

1. Ouvre la [dernière version](https://github.com/inooxx13/aphelie-jeu/releases/latest) et télécharge le fichier `Aphelie_….zip`.
2. Dézippe-le, puis lance le `.exe`.

À partir de la version 11, le menu du jeu prévient quand une nouvelle version est sortie. Ta partie est gardée d'une version à l'autre.

## « Windows a protégé votre ordinateur »

Windows peut afficher ce message au premier lancement, avec « Éditeur inconnu ». Ce n'est pas une alerte virus : le jeu n'est pas signé et Windows ne le connaît pas encore.

1. Vérifie que tu as bien téléchargé le jeu depuis cette page.
2. Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

Si ton antivirus annonce une vraie menace, avec un nom de virus, ne lance pas le jeu.

Pour vérifier ton fichier, ouvre PowerShell dans le dossier du jeu et tape `Get-FileHash .\Aphelie_N.exe`, en remplaçant `N` par le numéro de ta version. Pour la dernière version, le résultat doit être le même que `sha256_exe` dans [version.json](version.json), sans tenir compte des majuscules.
