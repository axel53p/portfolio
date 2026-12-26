# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

Portfolio personnel statique (CV en ligne) d'un étudiant en BUT Informatique. Tout le contenu visible est en **français** : garder cette langue pour les textes, les commentaires CSS et les attributs `title`/`aria-*`.

Aucun build, aucune dépendance, aucun test ni linter : HTML et CSS bruts, sans JavaScript. Pour voir la page, ouvrir `index.html` dans un navigateur (ou `python -m http.server` à la racine). Dépôt GitHub : `axel53p/portfolio`.

## Architecture

- `index.html` : tout le contenu. Il n'y a ni `<style>` ni `style="..."` en ligne : les styles vont dans `css/style.css`.
- `css/style.css` : organisé en sections commentées (Variables, Base, Barre du haut, En-tête, Sections, À propos, Projets, Compétences, Parcours, Contact, Responsive). Les couleurs sont des variables dans `:root` (`--front` bleu, `--back` orange, `--ok` vert, `--deny` rouge…). La police Archivo Variable vient d'un CDN (jsDelivr / fontsource), et `font-stretch` sert à la typographie des titres.
- Chaque projet est un `<article class="project">` sur deux colonnes : texte à gauche (titre, `.meta`, liste, `ul.tools`), et à droite une `<figure>` qui contient une image de `img/` (balise `<img>` avec `width`/`height` réels, `loading="lazy"` et un `alt` descriptif). Il n'y a plus de SVG dans la page. Les images sont nommées `description_projet.png` en minuscules (ex. `carte_controle_sae204.png`, `plateau_puissance4.png`).

