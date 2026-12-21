# SURGE 3D — Bêta

Jeu 3D navigateur (mobile) dans l'univers de *The Flash* (Force Véloce, Central City).
Héroïne : **Nova Reyes**, nouvelle héroïne (pas Barry Allen).

## Jouer

- Bêta : https://surge-3d-beta-ltj0aa-preview.freebuff.site
- Production : https://surge-3d-beta-ltj0aa.freebuff.site

## Stack

- Three.js (géométrie procédurale, pas de modèles importés)
- HTML/CSS/JS monofichier (`public/index.html`)
- Rendu WebGL, contrôles tactiles (joystick + boutons), zoom caméra
- Audio procédural (Web Audio), son coupable

## Modèles 3D open source (GitHub)

Références étudiées pour la ville, les personnages et les animations :

- `watsonbkeel/forbidden-city-3d` — ville procédurale (Three.js r162, 332 bâtiments, 108 personnages), MIT
- `creativoma/walking-threejs` — animation de personnage GLTF
- `founden-bot/almighty-orbit-threejs` — viewer GLB (Mixamo)
- `nicky-nym/city3d` — bâtiments architecturaux

Le jeu utilise pour l'instant de la géométrie procédurale. Pour remplacer par des modèles GLTF/GLB,
voir les dossiers `data/characters` et `data/architecture` de `forbidden-city-3d`.

## Lancer en local

```bash
# Serveur statique dans public/
python3 -m http.server 8080 --directory public
```

Puis ouvrir http://localhost:8080

## Déploiement

Manifeste `freebuff-site.json` + `worker.js` (Cloudflare Workers / Freebuff).
Déploiement via Freebuff (`environment: preview` ou `production`).

## Licence

Code du jeu : usage personnel/éducatif. Les repos tiers gardent leur propre licence.
