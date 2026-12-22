# houssenmoshine.github.io

Site utilisateur GitHub Pages du compte **HoussenMoshine** :
https://houssenmoshine.github.io/

Portfolio / page vitrine centralisée des projets de développement de
Houssen Moshine, axée sur le développement IA et le vibe coding (écriture,
musique, images) ainsi que la création de contenu (montage, visuels) :
projet principal mis en avant (CyberPlume), tous les dépôts personnels du
compte, le site Multipolaris, la chaîne YouTube, la page de soutien et le
contact WhatsApp.

Chaque projet garde son propre dépôt ; quand un projet est publié sur
GitHub Pages, il est servi à `https://houssenmoshine.github.io/<nom-du-projet>/`
et relié depuis cette page.

## Structure

- `index.html` — la page (HTML sémantique, aucun JavaScript requis)
- `styles.css` — styles sobres, clair/sombre selon le système, responsive
- `images/houssen-portrait-pro.jpeg` — photo de profil affichée en en-tête

## Ajouter ou modifier un projet sur la page

Dans `index.html`, copier un bloc `<article class="carte">` dans la grille
« Tous mes projets » :

- projet publié en site de projet → lien relatif `/<nom-du-projet>/` ;
- projet sans page web → lien vers `https://github.com/HoussenMoshine/<dépôt>`.

## Déploiement

Publication classique GitHub Pages depuis la racine du dépôt (branche
`main`) : aucun build, aucun asset externe.

## État

- 11/12/2026 : création du dépôt et du site ; puis refonte en portfolio
  complet (photo de profil, CyberPlume en projet principal, l'ensemble des
  dépôts personnels, YouTube, soutien, WhatsApp).
- 13/12/2026 : MatosLocal publié sur GitHub Pages et relié depuis la grille
  (lien relatif vers le site) ; ajout du dépôt `jeux` (trois jeux
  Python/pygame pour Linux).
- 15/12/2026 : ajout de `on-vous-rappelle`, le quatrième jeu (plateformer),
  désormais dans son propre dépôt ; carte mise en avant en tête de la grille
  avec une capture d'écran (`images/on-vous-rappelle.png`).
- 22/12/2026 : ajout de `gargote-doree` (incrémental actif de cuisine) dans
  son dépôt dédié, en carte mise en avant avec une capture d'écran
  (`images/gargote-doree.png`). Le badge « Nouveau » passe sur ce jeu.
