# houssenmoshine.github.io

Site utilisateur GitHub Pages du compte **HoussenMoshine** :
https://houssenmoshine.github.io/

Page centrale (hub) qui présente et relie les projets de développement.
Chaque projet garde son propre dépôt ; quand un projet est publié sur
GitHub Pages, il est servi à `https://houssenmoshine.github.io/<nom-du-projet>/`
et relié depuis la page d'accueil (`index.html`).

## Ajouter un projet à la page d'accueil

Dans `index.html`, copier un bloc `<article class="carte">` (un modèle
commenté est en place dans la section « Projets web ») :

- projet publié en site de projet → lien relatif `/<nom-du-projet>/` ;
- projet sans page web → lien vers `https://github.com/HoussenMoshine/<dépôt>`.

## Déploiement

Publication classique GitHub Pages depuis la racine du dépôt (branche
`main`) : aucun build, un seul fichier `index.html`, aucun asset externe.

## État

- 11/12/2026 : création du dossier local, de la page d'accueil, du dépôt
  distant `HoussenMoshine/houssenmoshine.github.io` (créé manuellement sur
  github.com) et premier `git push`. Site en ligne sur
  https://houssenmoshine.github.io/ (vérifié le même jour).
