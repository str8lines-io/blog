# Str8lines - Blog technique

Carnet de notes et retours d'expérience autour de l'architecture logicielle, PHP, Docker/DevOps et du développement web.

## Structure cible du dépôt

- `index.md` : page d'accueil (filtrage par tags, pagination, aperçu des brouillons à venir).
- `_config.yml` : configuration Jekyll (`jekyll-theme-cayman`, exclusions dont `_notes/` et `_models/`).
- `docker-compose.yml` : configuration docker compose pour le dev local.
- `_posts/` : billets publiés (`AAAA-MM-JJ-slug.md`, sans date future).
- `_drafts/` : brouillons en cours (ignorés par GitHub Pages).
- `_notes/` : documentation interne du blog (exclue du build).
- `_models/` : templates pour simplifier la création d'articles.
- `_includes/` : éléments de template réutilisables.
- `assets/images/` : captures et illustrations.
- `assets/css/style.scss` : surcharge CSS au-dessus du thème (avec en-tête `---` vide).
- `_layouts/default.html` : layout local optionnel utile pour surcharger le thème Cayman.

## Règles d'écriture et de publication

- Front matter : `layout: default`, `title`, `date`, `tags`, `published` (`true` / `false`).
- Images : balises standard ou HTML vers `/assets/images/...`.
- Liens internes : `{% post_url AAAA-MM-JJ-slug %}`.

## Lancement local (Docker Compose)

```bash
docker compose up
```
