# Poké-TCG Ultimate

Retrouvez le jeu sur [https://bryandrouet.github.io/TCGP](https://bryandrouet.github.io/TCGP)

## Backend : Firebase

Le jeu utilise **Firebase** (projet `tcgp-27e34`) :

- **Firebase Authentication** : connexion Google et email/mot de passe,
  réinitialisation de mot de passe par email.
- **Cloud Firestore** : collections `players` (un document par joueur,
  identifiant = UID Firebase Auth) et `sessions` (instance unique).

La configuration Firebase web est dans `script.js` et `admin.js`
(`firebaseConfig`). Il s'agit de la configuration publique d'une
application web Firebase ; la sécurité repose sur les règles
Firestore et Firebase Auth du projet, à vérifier dans la console
Firebase.

Champs principaux d'un document `players` : `email`, `collection`,
`packsByGen` (par génération : `availablePacks`, `lastDrawTime`,
`points`, `bonusPacks`), `currentBooster`, `boosterRevealedCards`,
`lastDrawTime`, `availablePacks`, `bonusPacks`,
`notificationsEnabled`, `adminNotification`, `role`.

## Fichiers principaux

- `index.html` / `script.js` : le jeu.
- `admin.html` / `admin.js` : panneau d'administration
  (réservé aux comptes dont le document `players` a `role: 'admin'`).
- `maintenance-config.js` / `maintenance.js` / `maintenance.html` :
  mode maintenance (activer via `window.maintenance = true`).
- `generator.js` : génération de cartes.
- `sw.js` : service worker en mode passthrough (cache désactivé),
  `clear-cache.html` : page de nettoyage du cache navigateur.

## Backups

Le dossier `backups/` contient des exports JSON des données joueurs,
sessions et comptes. Ces fichiers contiennent des données
personnelles (emails, collections) : ne pas les diffuser, et
envisager de les retirer du dépôt public.
