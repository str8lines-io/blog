# Workflow de publication (Jekyll & GitHub Pages)

## Rôle des dossiers du dépôt
- `_drafts/` : Brouillons en cours d'écriture. Ignorés par GitHub Pages lors du build. Pas de date requise dans le nom de fichier.
- `_posts/` : Articles publiés et listés automatiquement sur `index.md`.
- `_notes/` : Documentation interne du blog (exclu via `_config.yml`).
- `assets/images/` : Images et captures d'écran utilisées dans les articles.
- `index.md` : Page d'accueil du blog (génère la liste des articles publiés).
- `_config.yml` : Configuration globale de Jekyll (thème, titre, exclusions).

## Format des noms de fichiers
- **Dans `_drafts/`** : `mon-sujet-en-cours.md` (tout en minuscules, tirets à la place des espaces, sans accents ni caractères spéciaux).
- **Dans `_posts/`** : `AAAA-MM-JJ-titre-de-l-article.md` (ex. `2026-12-11-architecture-solid-php.md`).
  - *Attention* : Jekyll ignore tout article dont la date dans le nom de fichier est dans le futur.

## En-tête YAML (Front Matter) obligatoire
Chaque article doit commencer par un bloc YAML entre deux lignes `---` :

```yaml
---
layout: default
title: "Titre clair et explicite de l'article"
published: true
date: 2026-08-18
tags:
  - philosophie
  - imposteur
  - architecture
---
```

- `published: false` : Empêche la génération de la page publique, même si le fichier est placé dans `_posts/`.
    
- `published: true` : Autorise la mise en ligne dès que le fichier est dans `_posts/` et poussé sur GitHub.
## Checklist avant de publier un article

1. Déplacer le fichier de `_drafts/` vers `_posts/`.
2. Renommer le fichier avec la date du jour : `AAAA-MM-JJ-slug.md`.
3. Vérifier le front matter (`layout: default`, `title`, `published: true`).
4. Utiliser les liens relatifs (aucun `[[wikilink]]` Obsidian) et les chemins d'images (`/assets/images/...`).
5. Faire un `git status` puis `git add`, `git commit`, `git push`.