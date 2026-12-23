---
layout: default
title: La magie de Laravel
published: true
date: 2026-10-17
tags:
  - architecture
  - tech
  - web
  - framework
  - laravel
cover: /assets/images/2026-10-17-la-magie-de-laravel.jpeg
cover_alt: Illustration de l'exploration sous le capot de Laravel et le fonctionnement des Facades
cover_caption: Invisible au premier coup d'œil.
---

{% include article_header.html %}

Ah ! Comme la compréhension des choses est amère... 
## Le constat

Après quelques séances de débogage avec **Laravel**, à tenter de remonter les traces, j'ai fini par en **ouvrir le capot**.  
J'ai farfouillé dans ses classes pour savoir ce que je faisais de travers.  

Cette façon de faire, sûrement plus cavalière que de se contenter de la doc, m'a filé des sacrés maux de tête.  
Je manquais clairement de connaissances.  

En remontant la trace, je tombais sur des **proxys** qui ne contiennent aucune logique métier : l’appel à leurs méthodes passe par `__callStatic()`, se résout dans le conteneur au moment de l’exécution, et renvoie vers une implémentation dont je n'imaginais pas l'existence à la seule lecture du fichier.  

C'est ce que [Laravel](https://laravel.com/) appelle des **[Facades](https://laravel.com/php/docs/facades)**, à ne pas confondre avec le design pattern de Facade du *Gang of Four*.

```php
// Ce que cet appel statique ne montre pas : 
// 1. Cache hérite de Illuminate\Support\Facades\Facade (pas un GoF Facade).
// 2. put() n'existe pas en dur sur la classe : __callStatic() intercepte l'appel.
// 3. Le conteneur résout le service lié à 'cache' puis délègue à l'instance réelle.
Cache::put('user:42', $profile, 300);
```

Ça fait partie, comme la **découverte automatique de services**, d'un ensemble de mesures poussant la **DX** (Developer eXperience) au maximum.

## Un peu de friction...

Alors oui ça me gêne tandis que bon nombre de personnes trouvent ça génial.  

Du fait de ne pas pouvoir regarder ce qui se passe en *arrière boutique* en toute clarté, on devient **dépendant** de l'outil. Il faut simplement se dire que tout marche comme il faut, le problème c'est vous et vous ne serez pas toujours aidé pour localiser votre erreur.

Moi qui aime la liberté, y compris de pouvoir se relever seul quand on se trompe, j'avoue que ce n'est pas toujours simple à accepter.  

Bien sûr je comprends que c'est un positionnement qui a du sens sur le marché des frameworks web, proposer une **DX** aussi forte et un outillage aussi vaste permet de laisser les devs se concentrer sur le code métier, de donner accès aux entreprises à un large vivier de profils employables, et de faciliter l'adoption de solutions payantes.  

Mais je vois là un **enfermement** dans des schémas de pensée pas toujours sains, une **spécialisation** des devs dans l'outil plutôt que dans la compétence, une diminution de la capacité d'une entreprise à changer d'outil quand ça peut être essentiel pour elle.

## ...Et de mesure

J'en ai longtemps voulu à Laravel de cette dose excessive de **magie noire**.  
Et paradoxalement, maintenant que je comprends mieux les choix qu'ils ont fait et ce qu'ils offrent réellement par rapport à un micro-framework comme **[Mezzio](https://docs.mezzio.dev/mezzio/v3/getting-started/quick-start/)** ou **[Slim](https://www.slimframework.com/)**, je suis désormais plus enclin à m'en servir.  

Étonnamment Laravel m'a donné envie de découvrir **[Symfony](https://symfony.com/)**, pour véritablement sentir les différences en codant, pas seulement sur le papier. 

Quoi qu'il en soit, je ne leur en veux plus. Mon entêtement m'a poussé à aller chercher des réponses et à me mettre au défi de coder moi-même un *proto-framework* assez rapidement.  

Et j'en suis heureux parce que j'ai énormément appris, même si je sais que **la compréhension n'est pas équivalente à de la compétence**.

<u>À lire aussi</u> : [Connaître son environnement](/blog/connaitre-son-environnement) (retour sur Docker, volumes et goulots d'étranglement).