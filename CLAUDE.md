# CLAUDE.md — Simulateur ENR Mauges Communauté

Simulateur web du taux de couverture heure par heure, des surplus, du déficit et de l'écrêtement quand on développe
le solaire et l'éolien. Projet de cours (Smart Grids, ESIEE Paris, 2026), aujourd'hui présenté dans un portfolio :
https://quetinn.github.io/ y renvoie et en cite les chiffres.

## Règles
1. **Ne pas modifier le moteur de calcul.** Le bloc `const MOTEUR = (function(){…})();` de `app/index.html` est
   identique à celui de `maquette/maquette.html` ; `node tests/parite_app.mjs` le vérifie et rejoue 135 cas.
2. **Aucune hypothèse en dur dans l'interface** : valeurs, bornes, unités et sources viennent de `META` (`app/data.js`).
   Les chiffres de l'introduction sont calculés par le moteur.
3. **Ne pas modifier à la main** `public/data/`, `app/data.js`, `tests/` ni `reference-js/` : ils sont produits par des
   scripts Python absents de ce dépôt.
4. **Français**, avec le vocabulaire du projet : « taux de couverture (heure par heure) », énergie produite, surplus,
   déficit, pointe d'injection, écrêtement, heures de vigilance. Pas « autonomie ».
5. **Chaque chiffre a une unité et une explication** (bouton « i »).
6. **Hors ligne** : ni CDN, ni `fetch`, ni module ES. Seul le fond de carte vient d'Internet, avec repli.
7. **Accessibilité** : clavier, contraste AA, pas d'information par la couleur seule, `prefers-reduced-motion`.
8. **Dépôt public** : pas de nom de tiers, de chemin local ni de fichier de travail.

## Commandes
- `node tests/parite_app.mjs` : contrôle du moteur.
- `node app/scripts/captures.mjs <dossier>` : captures d'écran (non versionnées).
- `sh app/scripts/publier_pages.sh` : mise en ligne, seulement après accord. Fusionner sur `main` ne publie rien.
