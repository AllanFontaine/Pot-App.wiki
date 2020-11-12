# Backlog et User Stories triées par ordre d'importance

## Besoins clients
- Application qui permet de gérer son potager
- Un recueil d'informations sur les plantes
- La meilleure période pour planter et quelles plantes planter

## User Stories
* [Anciennes versions des User Stories](https://github.com/AllanFontaine/Pot-App/tree/master/Docs/US_Versions)
* **Version actuelle :**
:warning: L'ordre des US est défini par __#Px__ où __x__ représente le numéro de priorité (croissant). Elles sont aussi triées par rapport au type d'utilisateur.

|US N° (Px)|Personne en charge du détails|
| :--: | :--: |
|1|Emmanuel Fourreau|
|4|Allan Fontaine|
|6|Kevin Vandenede|
|7|Celia Hassaine|
|8|Florent Theys|
|11|Glenn Crompton|

|Type d'utilisateur|Abréviation|Description|
| :--: | :--: | :--: |
|Administrateur|A|Gestionnaire du site web|
|Visiteur|V|Personne qui n'a pas encore de compte|
|Utilisateur|U|Personne qui possède un compte|

#### Administrateur

#### Visiteur
<details>

<summary>1. __#P1__ En tant que visiteur, je veux pouvoir avoir des renseignements sur les plantes que je veux planter.</summary>

>Le site Web possédera une page spécialisée dans la collecte d'informations des plantes. Cette page possédera un moteur de recherche, un historique des recherches effectuées sous forme de liste cliquable et sur le milieu de la page se trouvera le résultat de la recherche. Chaque page descriptive d'une plante possédera toutes les informations nécessaires à l'entretien de celle-ci et d'autres informations complémentaires.
</details>

#### Utilisateur
> L'utilisateur possède les mêmes droits que le visiteur.

1. __#P2__ En tant qu’utilisateur, je veux être capable d'arroser une parcelle.

2. __#P3__ En tant qu'utilisateur, je veux être capable de gérer la hauteur d'arrosage.

3. __#P4__ En tant qu'utilisateur, je veux que l'arrosage se fasse de manière automatique.  

4. __#P5__ En tant qu'utilisateur, je veux que l'arrosage se fasse en fonction des caractéristiques de chaque plante.

5. __#P6__ En tant qu'utilisateur, je veux avoir accès à un espace personnel pour la gestion de mon potager.
> - En tant qu'utilisateur, lorsque j'arrive sur mon espace personnel de gestion je vois : 
	1) Si je ne suis pas encore identifié sur le site : 
		- La barre de navigation du haut reprenant un lien vers : "Accueil", "Votre potager", "Wiki", "About Us"
		- Un bouton login en haut à droite pour s'identifier
		- Un bouton Sign Up en haut à droite pour créer un compte utilisateur
		- Un message au milieu de la page qui dit : "Pour avoir accès à votre potager, merci de vous connecter"
		- Un gros bouton Login au milieu de la page
		- Un gros bouton Sign Up au milieu de la page
	2) Si je suis identifié sur le site mais que je ne possède pas encore de parcelles : 
		- La barre de navigation du haut reprenant un lien vers : "Accueil", "Votre potager", "Wiki", "About Us"
		- Du texte en haut à droite (remplaçant les boutons login et sign up) qui dit : "Vous êtes connecté(e) en tant que (nom_utilisateur)"
		- Un bouton au milieu de la page qui me permet d'ajouter une parcelle à mon compte
	3) Si je suis identifié sur le site et que je possède au moins une parcelle : 
		- La barre de navigation du haut reprenant un lien vers : "Accueil", "Votre potager", "Wiki", "About Us"
		- Du texte en haut à droite (remplaçant les boutons login et sign up) qui dit : "Vous êtes connecté(e) en tant que (nom_utilisateur)"
		- Un tableau qui reprend le détail de ma/mes parcelle(s) comme suit : 
			1) Numéro de la parcelle
			2) Légume ou plante présent dans cette parcelle
			3) Un bouton AFFICHER qui renvoie vers une page de monitoring de la parcelle
			4) Un bouton ASSIGNER qui renvoie vers une page d'assignation de parcelles
		- Un bouton en dessous du tableau qui me permet d'ajouter une parcelle à mon compte

6. __#P7__ En tant qu'utilisateur, je veux être conseillé sur ce que je dois planté.
>- En tant qu'utilisateur, lorsque je commence le processus d'assignement d'une plante à une parcelle, je peux appuyer sur le bouton "conseillez-moi".

	- En tant qu'utilisateur, je peux appuyer sur le bouton "conseillez-moi" sur la page d'accueil du site.

		* un pop-up demande alors la parcelle sur laquelle je désire avoir un conseil.
	

	- J'ai alors une page qui présente, sous la forme d'un formulaire, les critères. Ceux qui manquent auront un input vide et ceux pour lesquels on a déjà l'information seront remplis au préalable. Libre à l'utilisateur de changer les informations et de compléter ce qu'il nous manque. 
		
		* saison: char(20)

		* plante précédentes: char(50)

		* emplacement jardin: char(10) //sud-nord-est-ouest

	- J'appuie alors sur le bouton confirmer.
		
		* Si des critères restent vide, un pop-up va me prévenir que le plus de détails possible assurent un conseil plus adapté.

			+ La question "Etes-vous sur de laisser certains critères vident?" sera alors posée.
			
			+ Si j'en suis certain de ce choix, j'appuie sur le bouton "oui".

			+ Si je ne suis pas certain de ce choix, j'appuie sur le bouton "non" et je retourne alors sur le formulaire pour remplir les critères manquants.


	- Un calcul est effectué en croisant plusieurs données de la base de données et mes critères pour proposer les meilleures et pires plantes.

	- Une liste des 3 meilleures plantes à planter sont alors proposées. 

		* Un petit message rappelle tout de même que le choix final nous revient et que ces propositions ne sont que des pistes.


	- à tout moment, je peux appuyer sur le bouton "annuler" si je ne veux plus être conseillé. Je retourne alors sur la page d'accueil ou la page pour assigner une plante à une parcelle selon le point de commencement de l'utilisateur.

7. __#P8__ En tant qu'utilisateur, je veux pouvoir assigner une plante à une parcelle. 
>- Sur la page du gestionnaire de mon potager, à coter de la parcelle souhaité, je pourrai cliquer sur un bouton "assigner"
- Le bouton me redirige vers une page dédiée à l'assignement d'un plant à cette parcelle
- Sur cette page se trouvera un champ me demandant quel légume je souhaite assigner à cette parcelle
- A coté du champ se trouve un menu déroulant reprennant tous les légumes cultivable en Belgique

- A la fin de la page se trouve un bouton me permettant de valider mon assignation.

8. __#P9__ En tant qu'utilisateur, je veux pouvoir modifier le contenu d'une parcelle.

9. __#P10__ En tant qu'utilisateur, je veux pouvoir supprimer le contenu d'une parcelle.

10. __#P11__ En tant qu'utilisateur, je veux savoir où les plantes sont placées dans le potager.

11. __#P12__ En tant qu'utilisateur, je veux connaitre les besoins des plantes que j'ai plantées.

12. __#P13__ En tant qu'utilisateur, je veux connaitre les caractéristiques des plantes que j'ai plantées.

13. __#P14__ En tant qu'utilisateur, je veux avoir un historique de mes anciennes plantations.

14. __#P15__ En tant qu'utilisateur, je veux avoir accès à la quantité d'eau déjà déversée.