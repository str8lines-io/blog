# Thème et personnalisation visuelle

## Configuration actuelle

- Le blog utilise le thème officiel GitHub Pages **`jekyll-theme-cayman`**, déclaré dans `_config.yml`.
- Les autres thèmes officiels compatibles nativement avec GitHub Pages sans plugin externe sont :
	- [Architect](https://github.com/pages-themes/architect)
	- [Cayman](https://github.com/pages-themes/cayman)
	- [Dinky](https://github.com/pages-themes/dinky)
	- [Hacker](https://github.com/pages-themes/hacker)
	- [Jour bissextile](https://github.com/pages-themes/leap-day)
	- [Merlot](https://github.com/pages-themes/merlot)
	- [Midnight](https://github.com/pages-themes/midnight)
	- [Minima](https://github.com/jekyll/minima)
	- [Minimal](https://github.com/pages-themes/minimal)
	- [Modernist](https://github.com/pages-themes/modernist)
	- [Slate](https://github.com/pages-themes/slate)
	- [Tactile](https://github.com/pages-themes/tactile)
	- [Machine à voyager dans le temps](https://github.com/pages-themes/time-machine)
## Surcharger le CSS sans casser le thème

Pour aligner le blog sur la charte graphique de `str8lines.io` :
1. Créer le fichier `assets/css/style.scss`.
2. Ajouter impérativement les deux lignes `---` tout en haut du fichier pour que Jekyll le compile :

```scss
---
---

@import "{{ site.theme }}";

/* styles personnalisés ci-dessous */
````

## Modifier la structure HTML (en-tête, navigation, pied de page)

Si besoin d'ajouter un lien retour vers `str8lines.io` ou une barre de navigation personnalisée :

1. Récupérer le fichier `_layouts/default.html` du dépôt officiel `pages-themes/cayman` sur GitHub.
2. Le placer dans `_layouts/default.html` à la racine de ce dépôt.
3. Jekyll utilisera automatiquement cette version locale à la place de celle du thème par défaut.