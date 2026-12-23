
# Bonnes pratiques d'écriture et gestion des assets (Obsidian → Jekyll)

## Gestion des images et fichiers statiques

- Stocker toutes les images dans `assets/images/` (idéalement dans un sous-dossier par article, ex. `assets/images/solid-php/schema.png`).
- **Ne pas utiliser** la syntaxe Obsidian `![[image.png]]`.
- Utiliser uniquement la syntaxe Markdown standard avec un chemin absolu depuis la racine du site :
  `![Description alternative claire de l'image](/assets/images/mon-article/schema.png)`
- Poids des images : compresser les captures d'écran (PNG/WebP/JPG) avant commit pour garder un chargement rapide et un dépôt léger.
## Liens internes et externes

- **Ne pas utiliser** les wikilinks Obsidian `[[autre-article]]`.
- Pour pointer vers un autre article publié, utiliser le tag Liquid Jekyll :  
`[Lire aussi mon article sur le routage]({% post_url 2026-12-11-titre-de-l-article %})`
- Pour les liens externes, utiliser la syntaxe standard `[texte descriptif](https://exemple.com)`.
## Structure d'un article technique de qualité

1. **Accroche courte (3-4 lignes)** : Poser le problème concret rencontré, le contexte technique (ex. PHP 8.4+, architecture, CI/CD) et ce que le lecteur va en retirer.
2. **Progression logique avec titres clairs (`##`, `###`)** : Éviter les murs de texte ; aérer avec des sous-titres explicites.
3. **Blocs de code typés et concis** : Toujours préciser le langage après les trois backticks (` ```php `, ` ```sql `, ` ```bash `, ` ```yaml `) et commenter uniquement l'intention ou les pièges.
4. **Arbitrages et limites** : Expliquer _pourquoi_ une solution a été choisie plutôt qu'une autre (compromis, maintenabilité, cas où il ne faut _pas_ l'utiliser). C'est ce qui donne de la valeur face à un recruteur ou un pair.
5. **Conclusion pratique** : Résumer en quelques lignes l'enseignement principal ou ouvrir sur une piste d'amélioration.
## Relecture rapide avant push

- Titres cohérents (un seul `#` via le `title` du front matter, commencer le corps de l'article par `##`).
- Aucun chemin local machine (`C:\...` ou `/home/...`).
- Aucun token, clé API, identifiant privé ou URL interne sensible dans les exemples de code.