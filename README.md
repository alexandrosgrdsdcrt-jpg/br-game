# LAST ZONE — prototype 3D multijoueur

Prototype navigateur TPS stylisé, jusqu'à 10 connexions par salle, trois variantes de terrain, déplacement, saut, orbes d'énergie fictives, PV et zone qui rétrécit.

## Structure
- `public/` : client Three.js à publier sur Netlify
- `server/` : serveur Node.js + Socket.IO à déployer séparément (Render ou autre)

## Déploiement gratuit (avec limites)
### 1. Serveur
Créer un Web Service depuis GitHub, Root Directory `server`, Build `npm install`, Start `npm start`. Récupérer l'URL HTTPS.
### 2. Client
Dans `public/index.html`, avant `game.js`, ajouter :
```html
<script>window.LAST_ZONE_SERVER="https://TON-SERVEUR.onrender.com";</script>
```
Puis déployer sur Netlify avec Publish directory `public`, Build command vide.

## Commandes
WASD, souris, clic gauche (orbe d'énergie), espace, Échap.

## Limites de ce prototype
Ce dépôt est une première tranche jouable, pas un jeu commercial fini. Le serveur valide les déplacements de base et les impacts simplifiés; il faut encore ajouter authentification, matchmaking robuste, anti-triche, synchronisation interpolée, inventaire/soins, vraie victoire de fin de partie, tests de charge et optimisation avancée. Les modèles de personnages et décors sont provisoires et générés en géométrie simple. Les parties disparaissent lorsque le serveur redémarre. Les offres gratuites peuvent mettre le serveur en veille.
