---
layout: default
title: Anatomie d'un Framework Web PHP
published: false
date:
tags:
  - architecture
  - web
  - framework
  - psr
  - solid
cover: /assets/images/2026-12-16-anatomie-d-un-framework-web.jpeg
cover_alt: Schéma industriel représentant les différents composants d'un framework web
cover_caption: Une machinerie bien huilée
---
## Qu'est-ce qu'un framework ?

Simple couche de transport I/O
Ensemble de composants
Un objet de DX car un objet d'automatisation
Un objet de performance car il doit permettre de produire de la valeur
Un opinion ou arbitrage concernant l'organisation du cycle de vie I/O, le choix de fonctionnalités, et degré d'abstraction ou agnosticisme.
## Le kernel

N'obéit à aucune PSR
Entrypoint
Pluralité de noms (App)

## Les messages - Requests & Responses

PSR-7 & PSR-17
Input et Ouput
Parsing

## Le router

N'obéit à aucune PSR
Est un service parfois un Middleware

## Le contrôleur

Pattern MVC, les débats sur MVP et MVVM ne changent rien à sa nécessité

## Le conteneur de services

PSR-11
Ce qu'on peut en faire : constantes, services

## Les middlewares

PSR-15
Pile d'exécution
Est géré très différemment d'un framework à l'autre
Diversité de genre (Global, Groupe, Route)
Diversité de paradigmes (instances, recettes)

## Les events

PSR-14
Complémentarité avec les middlewares

## Developer Experience

Toutes les features non nécessaires : service wiring, parameter wiring, ORM...