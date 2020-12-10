### **GROUPE 5**

Dans le cadre de notre cours "Gestion intégrée des technologies",
il nous a été demandé de créer par groupe de 5 ou 6 un projet d'innovation qui intégrerait les techniques et technologies vues pendant nos années antérieures à l'EPHEC. Ce projet devant répondre à un besoin sociétale, nous nous sommes basé sur les différents objectifs de développement durable (ODD) du site des [Nations Unies](https://www.un.org/sustainabledevelopment/fr/objectifs-de-developpement-durable/). Nous avons ensuite brainstormé pour trouver des solutions aux problèmes génériques présentés par les ODD et avons conclu sur le développement de l'une de ces idées : **Le développement d'un produit de gestion automatisé d'un potager.** 
Le projet est décrit dans [cette page](https://github.com/AllanFontaine/Pot-App/wiki/Projet) du wiki.

---

### Navigation
Le wiki est divisé en plusieurs pages dont voici le contenu :<br>
__0. Accueil :__ C'est la page sur laquelle vous vous trouvez actuellement, elle comprend la raison de la naissance de ce projet ainsi que l'explication de comment le wiki a été pensé.<br>
__1. Description du projet :__ Cette page contient la brêve description de la phase de brainstorming qui a mené à choisir Pot-App comme projet ainsi que la description de ce dernier.<br>
__2. Methodologie Scrum :__ Cette page contient les informations sur la répartition des tâches au sein de l'équipe au niveau de la méthodologie Scrum ainsi qu'un résumé de chaque sprint (contenant sprint review, sprint meetings, vélocité, ...).<br>
__3. User Stories :__ Cette page contient le backlog de l'application, les epics ainsi que les User stories. Une User storie est détaillée par personne.<br>
__4. Choix des technologies :__ Cette page contient une explication de tout les choix technologiques effectués, que ce soit d'un point de vue logiciel, hardware ou encore en terme d'équipement divers.<br>
__5. Schémas__ Cette page contient les schémas pensé lors de l'analyse de notre projet ainsi que les liens inhérents au site web.<br>
__6. Test :__ Cette page contient les méthodes de test implémentées ainsi que les rapport de test coverages de ces derniers.<br>
__7. Sécurité:__ Cette page présente toutes les mesures de sécurité et de GDPR pensées et misent en place au sein de notre application.<br>
__8. Amélioration:__ Cette page contient les points de l'application dont nous sommes les plus content ainsi que les pistes d'amélioration envisagés et les aspect lié à l'accessibilité mis en place tout du long.<br>
__9. Collaboration:__ Cette page contient les deux interviews effectuées auprès de nos contacts ainsi que la façon dont a été géré le groupe avec les outils de collaboration utilisé. C'est ici que sont aussi les informations relatives au __Trello__ et au __Clockify__.<br>
__10. Webographie:__ Cette page contient des liens vers les ressources utilisés pour la création et l'implémentation du projet.<br>
__11. Conclusions:__ Cette page contient une conclusion générale ainsi que nos conclusions personnelles.

### Différents points important pour coaching
__1.2 La liste des points d'améliorations particulièrement pertinents, ainsi que des bugs restants à corriger__ 
<br><br>
- S'assurer du bon fonctionnement et de la communication finale entre notre arduino et l'api déployée.
- Fonctionnement final de notre système de reset password
- Ajout du champ, et de la donnée contenant la hauteur de l'arrosage de nos plants en base de données
- Fin du design sur le shop et sur le about-us
- Relecture du texte au sein de notre site-web pour que il soit compréhensible mais aussi sans faute
- Regarder pour de la responsivness
- Ajout d'informations dont un "countdown", le lien vers notre wiki mais surtout agencement des composants déja présents dans le détail de chacune des parcelles
- Multiplication de la quantité d'eau sur une parcelle en fonction de la taille de celle-ci
- Test unitaires Angular
<br><br>
__1.5 La liste des aspects de votre projet particulièrement intéressants, difficiles, conséquents, ou dont vous êtes particulièrement fiers__ 
<br><br>
Voir [ici](https://github.com/AllanFontaine/Pot-App/wiki/Amelioration#aspects-particuli%C3%A8rements-int%C3%A9ressant)
<br><br>
__2.1 Description du projet__ 
<br><br>
La description du projet est reprise [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/Projet).
<br><br>
__2.2 Backlog avec US ordonnées par ordre d'importance__ 
<br><br>
Le backlog est repris [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/User_Stories).
<br><br>
__2.5 (optionnel si pertinent) interactions avec le client s'il y en avait un__ 
<br><br>
Nous n'avions pas de client, mais nous avions été voir des personnes qui nous ont aidé et qui ont pu s'impliquer dans le projet à leur manière. Vous pouvez lire tout cela [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/Collaboration)
<br><br>
__2.6 La listes des technologies utilisées et intégrées dans votre projet__ 
<br><br>
Le liste des technologies est reprise [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/Choix-technologiques-et-techniques).
<br><br>
__2.7 documentation et schémas__ 
<br><br>
Nos Schéma se trouvent [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/Sch%C3%A9mas)
<br><br>
__3 Le lien vers les rétrospectives réalisées (un lien vers ce qui existe, ne pas commencer prendre du temps pour en refaire rétrospectivement !)__ 
<br><br>
Les rétrospectives que nous avons réalisé se trouvent [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/Scrum)
<br><br>
__3.2 Explication de la façon dont vous avez utilisé git__ 
<br><br>
La maniere dont nous avons utilisé git est le premier point [sur cette page](https://github.com/AllanFontaine/Pot-App/wiki/Choix-technologiques-et-techniques)
<br><br>
__3.3 lien trello & 3.4 liens clockify vers graphes pertinents (projet entier, par catégorie, par personne)__ <br>
<br>
Les liens pout le clockify et le trello sont [ici](https://github.com/AllanFontaine/Pot-App/wiki/Collaboration#trello-et-clockify-)
<br><br>

__3.6 Règles de bonne pratiques que vous avez décidées, nom du linter utilisé__ 
<br><br>
- Prettier ESLint v0.4.0 : Linter JavaScript 
- Prettier Code Formatter
- Pylint : Linter préimplémenté au sein de Visual Studio code
- Django REST API : Programmée complètement en français pour 2 raisons, la première étant si des adeptes de la culture et de l'informatique veulent utiliser les requètes publiques elles sont disponibles, et la deuxieme est que si ces mêmes personnes veulent améliorer une partie de notre API les pulls requests sont disponibles sur note github.
- Angular Front-End : Programmée en anglais, pour s'assurer d'une lisibilité constante de toutes les fonctions que nous implémentons
- Arborescence des fichiers, 2 directory bien distincts "FrontEnd" et "Backend" l'un étant pour notre api REST et l'autre pour notre application Angular
<br><br>

__4.3 Lien vers documentation de l'API__ 
<br><br>
https://api.pot-app.be/api/swagger/
<br><br>
__4.8 Explications de ce qui a été réalisé pour la configuration serveur__ 
<br><br>
Configuration de base : 
<br>
<ul>
    <li>Création de user avec droit root</li>
    <li>Authentification par mot de passe désactivée</li>
    <li>Connexion en root désactivée</li>
    <li>Désactivation des ports inutiles</li>
</ul>
<br>
Configuration Apache2 :
<ul>    
      <li>Installer Apache2 "npm install apache2"</li>
      <li>Configuration des sites dans /etc/apache2/sites-available/</li>
      <li>Activer la configuration du site grâce à la commande "a2ensite configuration.conf"</li>
      <li>Ajout des headers nécessaire dans la configuration (voir sécurité)</li> 
      <li>Reload apache grâce à systemctl reload apache2</li>
</ul>
<br><br>
Fail2Ban: 
<br><br>
Installation de Fail2Ban ( Npm install fail2ban ) 
<br>
Configuration Fail2Ban (/etc/fail2ban/jail.local)
<br><br>
__5.6 (optionnel car passe en bonus) Outils de mesure de metrics mis en place__ 
<br><br>
Implementer le texte ici
<br><br>
__6.1-2-3 Explications de ce qui a été réalisé pour les tests__ 
<br><br>
Test de l'api grace à l'outil Postman, test qui ont été ajoutée dans le dossier "./Backend" du repo.
<br><br>
__7.1-2-3 Explications de ce qui a été réalisé pour la sécurité__ 
<br><br>

Tout l'aspect sécurité se retrouve sur [cette page](https://github.com/AllanFontaine/Integration_Project_EPHEC/wiki/Sécurité#sécurité-)  

<br><br>
__7.4 Outil et compte-rendu pour tester la sécurité du site__ 
<br><br>
L'outil a été le site web https://pentest-tools.com/home
Le compte-rendu se trouve [ici](https://github.com/AllanFontaine/Pot-App/blob/master/Docs/Images/scan_report_1.pdf)
<br><br>
__7.5 Votre approche d'un point de vue légal et GDPR__ 
<br><br>
Tout l'aspect GDPR se retrouve sur [cette page](https://github.com/AllanFontaine/Integration_Project_EPHEC/wiki/Sécurité#aspect-gdpr-) 
<br><br>
__8.1 (optionnel) modèle financier de votre projet__ 
<br><br>
Implementer le texte ici
<br><br>
__9.1  Outil et compte-rendu pour tester l'accessibilité du site__ 
<br><br>
Les implémentations relatives à l'accessibilité se retrouvent [ici](https://github.com/AllanFontaine/Pot-App/wiki/Amelioration#accessibilit%C3%A9) 
<br><br>