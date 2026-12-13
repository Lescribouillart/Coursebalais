# Alpine Line

Jeu de montagne infinie en 3D pour un **skieur**, adapté du moteur Flowline
(MIT, © 2026 Alexander Yue). Voir `FLOWLINE-LICENSE.txt`.

## Fichiers du jeu

- `index.html` : jeu assemblé en un fichier
- `shell.html` : interface et feuille de style
- `src/` : moteur, terrain, neige déformable, physique et rider 3D
- `build.py` : assemblage du jeu
- `server.js` : petit serveur local Node.js

## Lancer le jeu

```bash
npm run dev
```

Puis ouvrir `http://127.0.0.1:3000`.

Le HTML utilise le module Three.js depuis le CDN configuré dans le projet source.

## Commandes

- `←` / `→` : diriger
- `↑` : accélérer en position repliée
- `↓` : freiner
- `Espace` : sauter
- `Maj` ou `X` : boost
- `R` : recommencer
- `F` : plein écran

## Direction visuelle et physique

- caméra 3D projetée derrière le rider
- terrain triangulé avec pente, rollers et virages
- piste sans fin et conditions déterministes
- jauge de flow augmentée par une trajectoire propre
- effets de poudre, traces de carres, brouillard et météo
- rendu entièrement généré, sans image ni modèle 3D externe

## Vérification

```bash
npm run build
```

Le build régénère `index.html` à partir de `shell.html` et des modules de `src/`.
