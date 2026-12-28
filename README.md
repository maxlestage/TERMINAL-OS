# TERMINAL OS

Le site de présentation d'un thème terminal rétro pour iPhone et Apple Watch : quatre écrans (CRT Green, Amber Mode, Classic Unix, Pixel Future), dix widgets, six cadrans, seize icônes et un terminal.

**https://maxlestage.github.io/TERMINAL-OS/** ([English](https://maxlestage.github.io/TERMINAL-OS/en/), [Español](https://maxlestage.github.io/TERMINAL-OS/es/))

C'est uniquement un site de présentation. L'application est développée à part, avec [RYFLOW](https://maxlestage.github.io/RYFLOW/).

## Comment il est fait

Le site est écrit uniquement en [RYTHME](https://github.com/maxlestage/Rythme), avec [FACILE](https://github.com/maxlestage/Facile) : les pages, les styles, les dessins, les démonstrations et l'export.

| Fichier | Rôle |
| --- | --- |
| `site/textes/fr.ry`, `en.ry`, `es.ry` | les textes, un fichier par langue, avec les mêmes champs |
| `site/accueil.ry`, `pages.ry` | les pages |
| `site/cadre.ry` | l'en-tête, la barre du bas et le pied de page |
| `site/appareils.ry` | l'iPhone et les cadrans |
| `site/icones.ry` | les dessins en pixels, écrits comme des grilles de texte |
| `site/client/` | ce qui vit dans la page : le choix de l'écran, les widgets, le terminal |
| `site/styles/palettes.ry` | les couleurs des quatre écrans |
| `site/styles/` | les styles et les animations |
| `site/public/` | les polices et les images |
| `site/tests/` | les tests |
| `site/exporter.ry` | l'écriture du site en fichiers, pour GitHub Pages |

## Le modifier depuis un téléphone

1. Ouvrir le fichier sur GitHub, par exemple `site/textes/fr.ry`, et toucher le crayon.
2. Changer le texte, puis « Commit changes » sur `master`.
3. Le site est vérifié, testé et publié tout seul, avec les dernières versions de RYTHME et de FACILE. L'onglet **Actions** montre où il en est.

Un champ ajouté dans une langue doit l'être dans les deux autres : les tests le vérifient. Si une vérification échoue, le site déjà en ligne reste en place.

La première fois seulement : **Settings → Pages → Source → GitHub Actions**.

## Le lancer sur un ordinateur

```sh
facile dev site             # http://localhost:3000
facile test site            # les tests
rythme site/exporter.ry     # les fichiers du site, dans dist/
```

## Droits

© 2026 Maxime Nathan Lestage, tous droits réservés. Les polices gardent leur licence, SIL OFL : voir `site/public/fonts/LICENCES.txt`. iPhone, Apple Watch, iOS et watchOS sont des marques d'Apple Inc. ; ce projet n'est pas lié à Apple.
