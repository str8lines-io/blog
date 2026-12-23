
Jekyll utilise le moteur de templates **Liquid** pour injecter des données dynamiques dans les fichiers Markdown et HTML.

# Les 3 délimiteurs à connaître

1. **Les objets (affichage d'une valeur)** : `{{ ... }}`
   - Exemple : `{{ post.title }}` ou `{{ site.title }}`
2. **Les tags (logique : boucles, conditions)** : `{% ... %}`
   - Exemple : `{% for post in site.posts %} ... {% endfor %}`
3. **Les filtres (transformation d'une valeur)** : `|` à l'intérieur de `{{ ... }}`
   - Exemple : `{{ post.date | date: "%d/%m/%Y" }}`

# Variables globales utiles dans Jekyll
- `site.posts` : Liste de tous les articles publiés dans `_posts/`, triés du plus récent au plus ancien.
- `site.title` / `site.description` : Valeurs définies dans `_config.yml`.
- `page.title` / `page.url` : Propriétés de la page courante (définies dans son front matter).

# Structures fréquentes pour `index.md`

## Lister les articles avec extrait ou description
```liquid
<ul>
  {% for post in site.posts %}
    <li>
      <strong>{{ post.date | date: "%d/%m/%Y" }}</strong> —
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% if post.description %}
        <p>{{ post.description }}</p>
      {% endif %}
    </li>
  {% endfor %}
</ul>
```

## Afficher un message s'il n'y a pas encore d'article publié

{% for post in site.posts limit:5 %}
  ...
{% endfor %}

## Filtres Liquid les plus utiles

- `relative_url` : Préfixe proprement un lien avec le `baseurl` du site (indispensable sur GitHub Pages si le blog est dans un sous-chemin `/blog`).
    - Exemple : `{{ post.url | relative_url }}`
- `date: "%d/%m/%Y"` : Formate une date au format français (`11/12/2026`).
- `escape` : Échappe les caractères HTML spéciaux.
- `strip_html` / `truncatewords: 30` : Utile pour générer un aperçu propre depuis `post.content`.
# Piège dans Obsidian

Obsidian n'interprète pas le code Liquid (il l'affiche comme du texte brut dans l'aperçu), ce qui est normal : c'est GitHub Pages / Jekyll qui exécute Liquid au moment de générer le site HTML.