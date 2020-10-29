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

La raison de ce choix tient dans le fait que nous connaissons déjà en partie Python via nos projets respectifs de développement web de l'année passée. Nous voulions travaillé avec un language connu et qui ne nous demanderait pas une période d'apprentissage supplémentaire vu le temps restreint que nous possèdons pour mettre en place le projet. Qui plus est Python est un language de plus en plus populaire au sein des entreprises ce qui représente une plus value pour notre apprentissage. Python a été classé par l'IEEE (Institute of Electrical and Electronics Engineers) comme le meilleur language de programmation en 2019 (score de 100) dans quasi tout les domaines et pour sa polyvalence entre autre. 

#### Choix du framework : Django

Le framework Django a été choisi pour à peu près les mêmes raisons que nous avons décidés de choisir python comme language : 
- Nous l'avons déjà utilisé et donc n'avons plus ou presque plus à passer par la case apprentissage.
- Django est utilisé dans pas mal d'entreprises réputées.
- Ci-dessous un tableau représentant les pour et les contres repris du github d'un de nos groupe de l'année passée:

| PRO'S (+) | CON'S (-) |
| --------- | --------- |
| <ul><li> Popular development tool. </li><li> It's easy to find documentation. </li><li> The community is active. </li><li> Well-known architecture (MVC) => It implies rigour. </li><li> Easy to learn syntax. </li><li> Portability (suit all kind of web application). </li><li> Used by famous companies such as : _Instagram,_*Spotify,* *The Washington Post,...* => It means that we're using a framework that was thrusted to work with by big companies, proof of a certain quality. </li><li> Seen in course => It's easy to have feedback from our teachers. </li> | <ul><li> Far from being the fastest (queries/seconde). </li><li> Not really suited for small projects and quick applications. </li><li> Can be an overkill, since it's a big framework and we might not have the utility of all the tools implemented.</li><li> Django is updating slowly, we might not have the latest tech always available.</li></ul>|

#### Choix de la base de donnée : MariaDB

### Front-End

#### Choix du Framework js: Angular 

Le choix du framework pour le front-end est parti de la volonté d'apprendre un framework nouveau quitte à perdre du temps au début à apprendre ce nouveau framework. La logique est inverse à celle pour le choix du back-end. Notre volonté ici est de pouvoir apprendre un nouveau framework, ayant tous coder en React l'année passée. Qui plus est le choix c'est fait aussi parce que notre expérience avec React n'avait pas été toujours la plus agréable pour certains. La volonté de changement c'est donc vu imposée.

#### Choix du Framework css: Bootstrap

Pour le choix du framework css, nous nous sommes basés sur notre expérience passée avec bootstrap qui s'est révélé très bonne et très agréable. Nous voulions donc préservé ce framework pour nous faciliter la tâche mais aussi nous permettre de nous focaliser sur d'autres éléments.

### Codage du contrôleur

Nous avons choisi de travailler avec Arduino et donc nous travaillons dans l'environnement proposé par Arduino (language proche du C et du C++). Pour faciliter le codage à distance nous utilisons aussi des simulateurs en ligne.

## Electronique et équipements

#### Choix du contrôleur : 

#### Choix des outils : 

#### Coût d'achat :

#### Design retenu :

