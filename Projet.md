## Phase de brainstorming (17/09/2020) :
A la suite de l'énoncé des objectifs du projet d'intégration, une séance de brainstorming s'est organisée peu après la formation du groupe. Plusieurs projets ont émergés d'ODD qui nous tenaient à cœur (ODD 6 : Eau propre et assainissement, ODD 4 : Education de qualité, ODD 15 : Vie terrestre, ...).
Parmi les projets proposés, quelques-uns se sont démarqués : 
* *Gestionnaire de potager :*
Le projet consiste en 
* *Plateforme étudiante :*
Le projet consiste en
* ...

## Description du projet retenu (19/09/2020): 

### Pot'App

Le projet consiste en la réalisation d'un gestionnaire de potager automatisé pour des personnes ne s'y connaissant que très peu.
Le principe serait d'avoir trois sondes, une mesurant la température, une autre l'humidité du sol et encore une la vitesse du vent. Selon ces trois facteurs le système d'arrosage automatique irriguera plus où moins les plantes en eau en se basant sur leur nécessité quotidienne.
Les sondes seront liées à un contrôleur qui enverra les informations vers notre site qui permettrait en temps réel d'observer les informations de notre potager (température, force du vent, humidité, progression de l'irrigation).
De plus, nous mettons à disposition un wiki reprenant des informations sur le plus de plantes qu'il est possible de planter en Belgique dans un potager chez un particulier.

## Description des Workflow git envisagés :

### Feature branch workflow

Ce workflow git est basé sur le faite de faire une branche à chaque feature développée. Il permet d'éviter que 2 personnes programmes sur la même partie de code en même temps sans le savoir, codant ainsi quelque chose qui a peut-être déjà été codé. Son défaut est qu'il demande un grand nombre de création de branche.

### Découpage thématique

Ce workflow était celui choisi de base, qui obligeait à découpé le projet en branche/thème. On aurait donc eu dans le cadre de notre projet 3 thèmes : électronique, front-end, back-end. Malgré la certaine facilité à mettre en place, il pose quand même des problèmes quand à la gestion des fusions qui ne sont font pas toujours sans casse.

## Description des Workflow git choisi (1/10/2020):

### Gitflow workflow 

Ce workflow git est basé autour des délivrables du projet. Il est très pratique pour des projets qui ont des dates précises pour les délivrables. Il permet en effet de faire progresser le projet en utilisant 2 branches principales en parallèles : 
* La branche master qui contient toutes les versions qui sont potentiellement délivrable sur le marché.
* La branche développement qui représente la branche sur laquelle on développe les features.
La branche master ne contient donc que l'évolution du produit une fois les features de la branche développement ajoutées et permet donc de tracer l'historique des versions. La branche développement quant à elle sert de branche de travail et des branches par features sont potentiellement crée à partir de celle-ci. On ne fusionnera donc la branche développement et master qu'à chaque développement opérationnel du code.

![gitflow](./Img/Gitflow.png)