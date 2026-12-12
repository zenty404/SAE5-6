# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

Site vitrine de INGECO TERRITOIRES (SASU à vocation sociale), projet scolaire BUT Informatique. Cibles prioritaires : institutions et financeurs, d'où un ton sobre et sérieux. Livraison finale le 9 janvier.

Contrainte imposée par le cahier des charges : **HTML + CSS uniquement, sans framework, sans JavaScript, sans outil de build**. Une seule feuille de style commune : `css/style.css`.

## Lancer / vérifier

Pas de build, pas de tests, pas de dépendances. Ouvrir `index.html` dans un navigateur. Capture rapide en ligne de commande :

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --hide-scrollbars --screenshot=out.png --window-size=1280,1900 "file://$PWD/index.html"
```

Chrome headless impose une largeur minimale de 500 px : pour tester le mobile, utiliser `--window-size=500,...` (une largeur plus petite donne une capture tronquée, pas un vrai bug).

## Architecture

- 3 pages : `index.html` (accueil), `activites.html` (3 pôles + Hub Jeunesse), `contact.html` (formulaire + coordonnées).
- **Header et footer sont dupliqués dans les 3 pages** (pas d'inclusion possible en HTML pur) : toute modification doit être reportée dans les 3 fichiers. Seul l'`aria-current="page"` du lien de navigation change d'une page à l'autre.
- Les cartes de l'accueil pointent vers les ancres `activites.html#conseil`, `#formation`, `#engagement` ; garder ces `id` synchronisés.
- `css/style.css` est organisé par sections commentées : variables (`:root`), base, header, footer, boutons, sections communes, accueil, pages intérieures, activités, contact, puis **responsive en fin de fichier** (`max-width: 900px` tablette, `max-width: 600px` téléphone).
- Classes de mise en page réutilisées : `.container`, `.section`, `.section-grise`, `.deux-colonnes` (+ `.inverse` pour alterner texte/photo), `.cartes`/`.carte`, `.btn`/`.btn-blanc`, `.entete-page` (bandeau titre des pages intérieures).

## Contenu provisoire

- Les textes ne sont pas encore écrits : chaque texte est une **description entre crochets** `[...]` de ce qui doit être affiché. Ne pas inventer de vrais textes à la place, sauf demande explicite.
- Les photos sont des blocs `<div class="photo">` en pointillés décrivant l'image attendue, à remplacer par `<img src="images/..." alt="...">` (dossier `images/`).
- Coordonnées, liens réseaux sociaux (`href="#"`) et `action="#"` du formulaire restent à renseigner.

## Couleurs et accessibilité

Couleurs issues du logo, définies en variables dans `:root` (turquoise, orange, leurs variantes `-fonce`, gris clair, texte sombre). Le turquoise et l'orange vifs ne passent pas le contraste WCAG AA avec du texte blanc : pour un fond sous du texte blanc, utiliser `--turquoise-fonce` ou `--orange-fonce` (survol : `--orange-tres-fonce`). Les teintes vives sont réservées au logo, aux bordures et aux décorations.

## Commits

Messages en français, sur une seule ligne simple, **sans ligne `Co-Authored-By`** ni autre attribution (demande explicite de l'utilisateur).
