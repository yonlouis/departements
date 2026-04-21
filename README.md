# Départements français — Application Android (PWA)

Application pour apprendre les départements français, leurs numéros et leurs préfectures.

Une fois installée, elle fonctionne hors ligne, en plein écran, avec une icône sur ton écran d'accueil — comme une vraie app native.

## Déploiement en 2 minutes avec Netlify Drop (le plus simple)

1. Va sur **https://app.netlify.com/drop** depuis ton ordinateur
2. Glisse le dossier `departements-france-pwa` (décompressé) dans la zone prévue
3. Netlify te donne instantanément une URL type `https://flamboyant-xyz-123.netlify.app`
4. Sur ton téléphone Android, ouvre cette URL dans **Chrome**
5. Chrome affichera une bannière « Installer l'application » en bas de l'écran — touche **Installer**
6. L'icône apparaît sur ton écran d'accueil. Ouvre-la : tu es en mode plein écran, et l'app fonctionne même sans connexion à partir de la 2ᵉ ouverture.

Pas besoin de compte Netlify pour démarrer (tu peux en créer un ensuite si tu veux garder l'URL pour toujours).

## Alternative : GitHub Pages (si tu préfères)

1. Crée un compte sur github.com
2. Crée un dépôt public, par exemple `departements`
3. Glisse tous les fichiers du dossier dans le dépôt (sauf ce README)
4. Settings → Pages → Source : branche `main`, dossier `/` (root) → Save
5. Attends 1-2 minutes, puis ouvre `https://<ton-pseudo>.github.io/departements/` sur ton Android
6. Même procédure d'installation dans Chrome

## Si la bannière « Installer » n'apparaît pas

Certaines versions de Chrome ne l'affichent pas automatiquement. Dans ce cas :
- Menu Chrome (les trois points en haut à droite)
- **Ajouter à l'écran d'accueil** (ou **Installer l'application** selon la version)

## Fonctionnalités

- **Explorer** : touche un département pour voir son numéro, son nom et sa préfecture, avec le point exact de la préfecture localisé sur la carte
- **Trouver le département** : on te donne un nom, tu touches le bon département
- **Devine le numéro** : un département s'illumine, tu tapes son numéro
- **Devine la préfecture** : un département s'illumine, tu tapes le nom de sa préfecture
- Toggle « Afficher les numéros » pour tout voir d'un coup d'œil
- Mode clair et sombre automatiques
- Score et précision affichés pendant les quiz

## Conseil d'apprentissage

Commence par 10 minutes en mode Explorer avec les numéros affichés, région par région. Puis enchaîne avec « Devine le numéro » (plus facile, tu vois le département). Finis par « Trouver le département » et « Devine la préfecture » qui sollicitent davantage la mémoire.

Bon apprentissage !
