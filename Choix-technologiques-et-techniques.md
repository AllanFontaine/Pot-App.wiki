## Table of content
1. [Workflow git](#workflow-git)
    1.1 [Workflow envisagés](#workflow-envisagés)
    1.2 [Workflow choisi](#workflow-choisi)
2. [Technologies](#technologies)
   2.1 [Back-end](#back-end)
2.2 [Front-end](#front-end)
2.3 [Electronique et équipements](#electronique-et-équipements)

## Workflow git

### Workflow envisagés :

#### Feature branch workflow

Ce workflow git est basé sur le faite de faire une branche à chaque feature développée. Il permet d'éviter que 2 personnes programmes sur la même partie de code en même temps sans le savoir, codant ainsi quelque chose qui a peut-être déjà été codé. Son défaut est qu'il demande un grand nombre de création de branche.

#### Découpage thématique

Ce workflow était celui choisi de base, qui obligeait à découpé le projet en branche/thème. On aurait donc eu dans le cadre de notre projet 3 thèmes : électronique, front-end, back-end. Malgré la certaine facilité à mettre en place, il pose quand même des problèmes quand à la gestion des fusions qui ne sont font pas toujours sans casse.

### Workflow choisi :
(1/10/2020)
#### Gitflow workflow 

Ce workflow git est basé autour des délivrables du projet. Il est très pratique pour des projets qui ont des dates précises pour les délivrables. Il permet en effet de faire progresser le projet en utilisant 2 branches principales en parallèles : 
* La branche master qui contient toutes les versions qui sont potentiellement délivrable sur le marché.
* La branche développement qui représente la branche sur laquelle on développe les features.
La branche master ne contient donc que l'évolution du produit une fois les features de la branche développement ajoutées et permet donc de tracer l'historique des versions. La branche développement quant à elle sert de branche de travail et des branches par features sont potentiellement crée à partir de celle-ci. On ne fusionnera donc la branche développement et master qu'à chaque développement opérationnel du code.

![gitflow](https://github.com/AllanFontaine/Pot-App/blob/master/Docs/Images/Gitflow.PNG)

## Technologies

### Back-End

#### Choix du langage : Python

#### Choix du framework : Django

#### Choix de la base de donnée : MariaDB

### Front-End

#### Choix du Framework js: Angular 

#### Choix du Framework css: Bootstrap

### Codage du contrôleur

## Electronique et équipements

#### Choix du contrôleur : 

#### Choix des outils : 

#### Coût d'achat :

#### Design retenu :

