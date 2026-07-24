# Balise — carnet de terrain

PWA (installable sur Android et iPhone) pour :
- te situer (coordonnées + commune, via l'API officielle `api-adresse.data.gouv.fr`) et confirmer le relief/forêt via un lien carte
- tenir un carnet d'observations d'oiseaux, enregistré directement sur ton téléphone (aucun compte, aucun serveur)

## Mettre en ligne avec GitHub Pages (gratuit)

1. Crée un compte sur [github.com](https://github.com) si tu n'en as pas.
2. Crée un nouveau dépôt (bouton vert **New**), nomme-le par exemple `balise`, coche **Public**, valide.
3. Dans ce nouveau dépôt, clique sur **Add file → Upload files**, et dépose les 5 fichiers fournis :
   - `index.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`
4. Clique sur **Commit changes**.
5. Va dans **Settings → Pages** (menu de gauche).
6. Sous « Build and deployment », choisis la branche `main` et le dossier `/ (root)`, puis **Save**.
7. Après 1 à 2 minutes, GitHub affiche l'adresse de ton site, du type :
   `https://TON-PSEUDO.github.io/balise/`

## Installer l'app sur ton téléphone

- **Android (Chrome)** : ouvre l'adresse ci-dessus → menu ⋮ → **Ajouter à l'écran d'accueil**.
- **iPhone (Safari, obligatoire — pas Chrome)** : ouvre l'adresse → bouton Partager (carré avec flèche) → **Sur l'écran d'accueil**.

L'icône « Balise » apparaît alors comme une vraie app, en plein écran, sans barre d'adresse.

## Fonctionnalités chasse à la bécasse

- **Onglet Bilan** : bandeau qui indique si la saison est ouverte (à partir des dates que tu renseignes), compteur de prélèvements de la saison en cours avec barre de quota si tu en définis un, répartition Vue/Levée/Prélevée/Loupée, classement des lieux-dits et des chiens.
- **Lieu-dit et chien** : deux champs optionnels dans le formulaire d'observation, avec autocomplétion sur ce que tu as déjà saisi.
- **Phase lunaire** : calculée automatiquement (hors ligne, sans API) et enregistrée avec chaque observation — affichée aussi en direct dans le formulaire.
- **Export CSV** en plus du JSON, pratique pour recopier vers une déclaration ou un tableur.
- **Saison cynégétique** : les statistiques et le quota se calculent sur une saison que tu définis (mois de démarrage du comptage, par défaut juillet), pas sur l'année civile.

## À savoir

- Le carnet d'oiseaux est stocké *dans le téléphone* (localStorage). Utilise le bouton **⬇ Exporter** dans l'onglet Carnet pour télécharger toutes tes observations dans un fichier `.json` (à garder dans tes fichiers, un cloud, etc.), et **⬆ Importer** pour les recharger — sur le même téléphone après un vidage de cache, ou sur un nouveau téléphone. L'import fusionne avec ce qui existe déjà, sans doublons.
- Chaque observation garde automatiquement la date/heure et la position (coordonnées + commune) du moment où tu l'ajoutes, en plus du statut que tu coches : Vue, Levée non vue, Prélevée ou Loupée.
- La détection commune fonctionne pour la France (API `api-adresse.data.gouv.fr`).
- L'app ne devine pas automatiquement « forêt » ou « montagne » : elle te propose un lien vers OpenStreetMap centré sur ta position pour le voir visuellement. Si tu veux un vrai calcul (ex. via les couches forêt de l'IGN), c'est possible mais demande une autre API — dis-le-moi si ça t'intéresse.

## Mettre à jour une installation existante

Si tu avais déjà installé l'app avant cette mise à jour : re-uploade les fichiers modifiés (`index.html`, `service-worker.js`) sur GitHub, rouvre l'app, ferme-la complètement (swipe pour la quitter) puis rouvre-la — le service worker chargera la nouvelle version.
