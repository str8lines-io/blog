---
layout: default
title: Les petits secrets de Caddy
published: true
date: 2026-08-20
tags:
  - web
  - devops
  - docker
  - caddy
cover: /assets/images/2026-08-20-les-petits-secrets-de-caddy.jpeg
cover_alt: Illustration du débogage de l'authentification basique de Caddy et des secrets Docker
cover_caption: Entre variables d'environnement, hashes et secrets Docker.
---

{% include article_header.html %}

Encore une journée à s'arracher les tifs...
## Une théorie bien propre

Aujourd'hui j'ai voulu utiliser l'**authentification simple** de mon serveur web [Caddy](https://caddyserver.com/) (v2.11.4).  
Si vous ne le savez pas, Caddy permet de protéger une appli web que l'on sert avec une étape de login en somme.  

Un peu comme le fait *Apache* avec les fichiers `.htpasswd`.  
Pour ça rien de plus simple, dans le fichier de configuration du serveur il suffit d'ajouter la ligne suivante :

```caddyfile
basic_auth {
    username password
}
```

Rien d'effrayant me direz vous... et bien si.  

Notamment parce qu'il est nécessaire de ne pas laisser traîner des **identifiants en clair** dans votre code.  
Mais alors comment faire pour passer une variable ?  

Heureusement Caddy prévoit ça et vous pouvez utiliser les **variables d'environnement**, qu'on peut définir en CLI ou injecter facilement pour ceux qui utilisent [Docker](https://www.docker.com/).  
Donc plus de texte en clair dans notre fichier de configuration Caddyfile !

En somme on obtiendrait ceci :

```caddyfile
basic_auth {
    {$MY_AWESOME_USERNAME} {$MY_AWESOME_PASSWORD}
}
```

Pour utiliser cette authentification il faut hasher le mot de passe avec Caddy.  

Pour les profanes il s'agit de réaliser une opération mathématique qui condense le mot de passe.  
Et là... on entre en terre inconnue.  

La commande est simple hein, et elle donne un hash tout à fait correct, d'ailleurs la voici la commande à taper :

```shell
caddy hash-password --plaintext "mon_super_mot_de_passe"
```

## Oui mais pas dans mon cas

Alors une fois qu'on obtient ce hash, on est heureux.  
Et si comme moi vous utilisez [Docker Compose](https://docs.docker.com/compose/), vous l'ajoutez à vos variables d'environnement dans votre `docker-compose.yml`, et PAN ! Ça ne fonctionne pas.  

Donc on regarde les logs de notre serveur Caddy, on nous explique que notre hash n'est pas correct, Caddy essaie de le décoder en *base64* mais n'y arrive pas...

Alors qu'est-ce qui pourrait ne pas aller ? Caddy tente-t-il de déchiffrer `{$MY_AWESOME_PASSWORD}` au lieu du hash lui-même ?  
L'utilisation de variable d'env plante-t-elle parce que le hash contient, comme `{$MY_AWESOME_PASSWORD}` un symbole `$` ? Faut-il convertir notre hash en base64 ?  

Et bien j'en sais rien...

Après avoir tenté d'échapper les `$` dans mon hash, utilisé mon hash converti en base64 et vérifié que Caddy prenait bien en compte les variables d'env que je lui fournis, j'étais perdu.

Et alors que je fouillais dans les fichiers de Caddy, j'ai eu une révélation :

> Tiens... mes **secrets Docker** sont bien présents dans les fichiers du container Caddy...
> Et si Caddy savait lire des fichiers directement ? Ça serait vachement mieux que des variables d'environnement pour le coup !

Et la réponse à cette interrogation est un grand **OUI** !  
En effet il est tout à fait toléré d'utiliser les lignes suivantes dans notre configuration Caddy :

```caddyfile
basic_auth {
    {file./run/secrets/MY_AWESOME_USERNAME} {file./run/secrets/MY_AWESOME_PASSWORD}
}
```

Et là... POUF ! Ça marche !

> **⚠️ Petit piège :** assurez-vous qu'il n'y a pas de saut de ligne final dans vos fichiers de secrets, sinon Caddy le lira comme faisant partie du mot de passe ou du hash.

Alors dis comme ça, on peut penser que j'y ai passé une heure le temps d'apprendre tout ceci.  
Mais que nenni ! Je n'ai pas compté mais il aura fallu plusieurs heures de débogage, d'épluchage de logs, de lectures internet, et de questions posées à une IA.  

Et même si une IA aurait pu répondre juste rapidement, ici ça n'a pas été le cas, pourquoi ?   
Parce que dès le début de la conversation elle a affirmé que Caddy ne supportait pas les secrets Docker nativement.  
Ce qui est peut-être vrai dans une certaine mesure, mais qui a bien failli me faire passer à côté de cette solution.

Alors oui, c'est la première fois que je mets ça en place avec un serveur Caddy et dans un tel environnement, mais il y a de quoi vieillir prématurément quand on enchaîne les situations de ce genre.

<u>À lire aussi</u> : [Connaître son environnement](/blog/connaitre-son-environnement) (retour sur Docker, volumes et goulots d'étranglement).