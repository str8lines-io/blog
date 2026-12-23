---
layout: default
title: Connaître son environnement
published: true
date: 2026-12-18
tags:
  - docker
  - laravel
  - devops
  - wsl
  - performance
cover: /assets/images/2026-12-18-connaitre-son-environnement.jpeg
cover_alt: Illustration d'une session de débogage lors de l'usage de conteneurs Docker avec les échanges entre Windows et WSL
cover_caption: Mais où se nichent les goulots d'étranglement ?!...
---

{% include article_header.html %}

Depuis des décennies, les développeurs ont tenté de réduire l'effort nécessaire à la **distribution multiplateforme** d'applications.  

C'est en partie ce qui a donné naissance à des langages comme Java, ou des technologies comme les **machines virtuelles** (VM).  

Dans cet état d'esprit, **[Docker](https://www.docker.com/)** est le dernier né.
## De l'usage de Docker

Pour les non-initiés, Docker permet de créer des **conteneurs**. Sans expliquer plus en détails ce que c'est, imaginez simplement des boites logicielles sur votre ordinateur : un serveur web, un service de stockage cloud, ou encore un serveur Minecraft...  

Docker est disponible sur *Windows*, *Linux* et *MacOS* ce qui permet aussi d'utiliser des logiciels identiques indépendamment de votre machine. Dans une équipe de dev c'est très pratique.

Dans le cadre du développement web, il est commun d'avoir un conteneur *Apache* ou *Caddy* pour servir votre application web. Ça permet de reproduire l'environnement de production et si vous le désirez, d'empaqueter votre projet en tant que conteneur pour le déployer directement tel quel en production.

Si je parle de ça c'est parce que c'est cette même méthode que j'ai choisi d'appliquer pour développer une appli web.  

Étant donné la nature du projet, que je voulais "pro", j'ai choisi mon framework (**Laravel**), mon serveur web (**Caddy**), et un ensemble de conteneurs utiles pour mon projet.  
Quand j'ai choisi ces solutions, j'aurais pu opter pour l'utilisation de **Laravel Sail**, l'outil dédié pour la gestion des conteneurs dans l'écosystème de [Laravel](https://laravel.com/).  

Mais j'ai rejeté cette option car je refusais de m'enfermer dans une suite logicielle qui m'aurait poussé à réapprendre chaque aspect de mon métier et m'aurait rendu dépendant de celle-ci.

L'installation est simple, il suffit d'un conteneur **Composer** pour créer les fichiers du projet, et partager ces derniers avec le conteneur Caddy via un **volume Docker**.  

Et le site s'affichait avec des temps de **latence** de 1 à 3 secondes selon les pages et j'imagine la gestion du cache. C'est long mais en phase de développement sur mon laptop, je n'ai pas trouvé ça trop anormal.

## Symptômes

Pendant deux mois j'ai codé avec cette configuration, et déjà sans utiliser de base de données, je trouvais les temps de chargement de plus en plus longs. Et même si ça me dérangeait, j'ai préféré avancer en remettant à plus tard l'optimisation des performances.  

Et en parlant de base de données, j'ai fini par en ajouter une.  
Encore une fois, l'installation a consisté à démarrer un conteneur **PostgreSQL**.  
Jusque-là, rien n'avait changé en termes de latence.

Mais plus la structure de données devenait complexe en termes de relations, plus je devais déboguer certaines requêtes sur ma base.  

Et au bout de 2 mois de travail, c'est là que certaines pages, particulièrement lorsqu'une requête en base de données échouait, allaient jusqu'à **30 secondes** de temps de chargement.  
C'est tout simplement intolérable, et j'y ai perdu un temps fou.  

C'est le genre de bug déprimant face auquel, si vous êtes seul, il n'y a que votre ingéniosité ou votre acharnement pour pouvoir souffler.

J'ai cherché pendant longtemps des explications sur des forums, billets de blog et dans les différentes docs. Je ne trouvais pas la source de ces latences, et personne ne semblait avoir la réponse. Au point que j'ai fini par **abandonner** cette configuration et même arrêter d'utiliser Laravel pour ce projet.

## Résolution

Jusque-là, un premier **pansement** avait amélioré les temps de chargement pour les pages habituelles. Il s'agissait d'activer **[OPCache](https://www.php.net/manual/fr/book.opcache.php)** dans PHP.  

Pour cela rien de plus simple il suffit d'éditer le fichier `php.ini` pour y faire apparaître la ligne suivante :

```config
opcache.enable=1
```

Mais cette solution ne suffisait pas, dans les pires circonstances, j'atteignais toujours les 30 secondes de chargement.

La réponse vint bien plus tard, au détour d'une discussion avec **Gemini**, cette histoire traînait toujours dans un coin de mon esprit.  
En réalité, il manquait deux pièces à ce *puzzle*, la première c'était que Laravel écrit automatiquement dans un fichier de logs.  

La seconde c'est que sous *Windows*, pour que Docker fonctionne, on utilise **WSL** ([Windows Subsystem for Linux](https://learn.microsoft.com/fr-fr/windows/wsl/)), ça permet de faire communiquer *Windows* et une distribution *Linux*.  
Et il se trouve que les fichiers de mon projet étaient dans *Windows*, et que le volume monté traverse la frontière entre *Windows* et WSL, ce qui représente un sacré **goulot d'étranglement** notamment lors des opérations d'écriture.

J'aurais pu transférer mon projet sur la distribution *Linux*, mais le problème reste entier, la copie des fichiers prend un temps fou.  
Il aurait donc fallu directement travailler dans *Linux*, notamment en récupérant le projet avec un `git pull` ainsi que les fichiers non versionnés, comme les `Docker secrets`, par un autre biais.

Quoi qu'il en soit, ayant finalement mis de côté Laravel, je ne peux plus vérifier si ces mesures suffiraient à ramener les temps de chargement à des durées acceptables.  

Mais sans avoir pu isoler formellement un timeout réseau, un retry ou une boucle lourde, le couplage *Windows*/*WSL* et écriture de logs reste l’hypothèse la plus cohérente.

## Conclusions

Gardez ceci en tête si vous démarrez un projet dans ces conditions, pensez à **démarrer directement dans WSL** plutôt que sous *Windows*.  

Il y a bien d'autres optimisations possibles, nous aurions pu désactiver les logs même si ce n'est pas toujours souhaitable.  

Et concernant l'activation d'OPCache, l'intérêt était ici limité du fait qu'il aide lors de la réévaluation des OPCodes PHP mais n’a aucun impact sur les temps d’écriture.  

De même on aurait pu complètement épouser l'écosystème Laravel avec [Herd](https://herd.laravel.com/windows), [Sail](https://laravel.com/php/docs/sail), [Forge](https://laravel.com/forge) etc. Je ne sais pas ce que donnerait un tel choix directement utilisé sous *Windows* mais j'imagine que c'est une problématique qui a été étudiée par les créateurs de ces outils.  

Bien sûr, dans ce cas, on change de paradigme : ce n'est pas une simple alternative à Docker sous *Windows* et *WSL*.

<u>À lire aussi</u> : [Les petits secrets de Caddy](/blog/les-petits-secrets-de-caddy) (Un exemple de spécificité dans un environnement utilisant Docker).