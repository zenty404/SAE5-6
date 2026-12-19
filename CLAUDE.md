# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

Site vitrine de INGECO TERRITOIRES (SASU à vocation sociale), projet scolaire BUT Informatique. Cibles prioritaires : institutions et financeurs, d'où un ton sobre et sérieux. Livraison finale le 9 janvier.

Contrainte imposée par le cahier des charges : **HTML + CSS uniquement, sans framework, sans JavaScript, sans outil de build**. Une seule feuille de style commune : `css/style.css`.

**N'utiliser que les notions vues en cours** (CM1 HTML, CM2 CSS et solutions des TP dans `~/Documents/IUT/DevWeb/`). Donc pas de flexbox, grid, `@media`, variables CSS, `rem`, `box-sizing`, `max-width`/`min-height`, `line-height`, `transition`, `::marker`, `outline`, attributs `aria-*` / `autocomplete`, liens `tel:`. La mise en page se fait comme dans les TP : `display: inline-block` + `width` en %, `float`, `vertical-align`, unités `px`/`em`/`%`.

## Lancer / vérifier

Pas de build, pas de tests, pas de dépendances. Ouvrir `index.html` dans un navigateur. Capture rapide en ligne de commande :

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars --screenshot=out.png --window-size=1280,1900 "file://$PWD/index.html"
```

Chrome headless impose une largeur minimale de 500 px : pour tester le mobile, utiliser `--window-size=500,...` (une largeur plus petite donne une capture tronquée, pas un vrai bug).

## Architecture

- 3 pages : `index.html` (accueil), `activites.html` (3 pôles + Hub Jeunesse), `contact.html` (formulaire + coordonnées).
- **Header et footer sont dupliqués dans les 3 pages** (pas d'inclusion possible en HTML pur) : toute modification doit être reportée dans les 3 fichiers. Seule la classe `actif` du lien de navigation change d'une page à l'autre.
- Les cartes de l'accueil pointent vers les ancres `activites.html#conseil`, `#formation`, `#engagement` ; garder ces `id` synchronisés.
- `css/style.css` est organisé par sections commentées : palette (commentaire), base, header, footer, boutons, sections communes, accueil, pages intérieures, activités, contact. Pas de media queries (hors cours) : les cartes ont une largeur fixe et passent à la ligne seules, le reste est en %.
- Classes de mise en page réutilisées : `.container`, `.section`, `.section-grise`, `.deux-colonnes` (pour alterner texte/photo, on inverse l'ordre des deux `div` dans le HTML), `.cartes`/`.carte`, `.btn`/`.btn-blanc`, `.entete-page` (bandeau titre des pages intérieures).

## Contenu provisoire

- Les textes sont préparés dans `textes.txt` (ignoré par git), à partir du cahier des charges. Ceux qu'on a pu écrire sont déjà dans le site. Les autres restent une **description entre crochets** `[...]` en attendant les infos de la cliente. Ne pas inventer de vrais textes à leur place, sauf demande explicite.
- 4 images générées par IA (Canva) sont en place : `images/provisoire-*.jpg`, dans des `<figure class="illustration">` avec la légende « Image d'illustration provisoire ». Elles sont à remplacer par les vraies photos de la structure.
- La photo des dirigeantes reste un bloc `<div class="photo">` en pointillés. Ne pas la générer : ce sont de vraies personnes.
- Coordonnées, liens réseaux sociaux (`href="#"`) et `action="#"` du formulaire restent à renseigner.

## Couleurs et accessibilité

Couleurs issues du logo, écrites en hexadécimal (variables CSS hors cours) et listées dans le commentaire en tête de `css/style.css`. Le turquoise (`#1f9e96`) et l'orange (`#e2672e`) vifs ne passent pas le contraste WCAG AA avec du texte blanc : pour un fond sous du texte blanc, utiliser le turquoise foncé `#15756f` ou l'orange foncé `#c4521d` (survol : `#a8431a`). Les teintes vives sont réservées au logo, aux bordures et aux décorations.

## Commits

Messages en français, sur une seule ligne simple, **sans ligne `Co-Authored-By`** ni autre attribution (demande explicite de l'utilisateur).
