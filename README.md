# CoC Farm Bot · versions

Les versions publiées de **CoC Farm Bot**, le farm automatique pour Clash of Clans sur PC
(Windows, Google Play Jeux). Le développement se fait ailleurs ; ce dépôt ne contient que
l'installateur de la dernière version et son numéro.

<!-- version -->
Dernière version : **6.4.1** (1 décembre 2026), 55 Mo.

- Nouveau : rapport des comptes. Le bot fait le tour de tes comptes et montre les réserves, les ouvriers libres, le labo, l'animalerie et chaque amélioration en cours avec son temps restant (page Rapport des comptes, ou touche V).
- Changement de compte par le nom dans la liste Supercell ID (menu des comptes, touches N puis L).
- Changer de compte depuis le téléphone : ordre « compte » (ntfy ou Telegram).
- Statistiques du jour, par compte et par armée : ce qui rapporte le plus par heure.
- Fin de combat intelligente, au choix : le combat se termine dès que le butin ne baisse plus.
- La croix des paramètres du jeu est reconnue : le bot ne reste plus coincé sur cette fenêtre.
<!-- /version -->

## Installer

1. Télécharge **[CoC-Farm-Bot-installation.exe](https://github.com/NoCodeNoobie/coc-farm-bot-versions/raw/main/CoC-Farm-Bot-installation.exe)**.
2. Double-clique dessus. Windows affiche peut-être « Windows a protégé votre ordinateur » :
   clique sur **Informations complémentaires**, puis **Exécuter quand même** (l'installateur
   n'est pas signé).
3. Suis les étapes : le bot s'installe avec tout ce qu'il lui faut (Python compris), sans droits
   d'administrateur, et met un raccourci sur le Bureau.

Déjà installé ? Le bot te prévient tout seul d'une nouvelle version et l'installe en un clic, en
gardant ta configuration.

## À savoir

Utiliser un bot est contraire aux conditions d'utilisation de Supercell : un compte peut être
suspendu ou banni. Le bot ne modifie pas le jeu, mais utilise-le à tes risques, avec des sessions
limitées. Ce projet est indépendant et n'est pas affilié à Supercell.

## Pour le bot

`version.json` donne la dernière version, ses nouveautés, l'adresse de son installateur et son
empreinte SHA-256. Le bot le lit au lancement (au plus une fois toutes les 6 heures) et vérifie
l'empreinte avant d'installer quoi que ce soit.
