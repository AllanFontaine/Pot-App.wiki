# Backlog et User Stories triées par ordre d'importance

## Besoins clients
- Application qui permet de gérer son potager
- Un recueil d'informations sur les plantes
- La meilleure période pour planter et quelles plantes planter

## User Stories
* [Anciennes versions des User Stories](https://github.com/AllanFontaine/Pot-App/tree/master/Docs/US_Versions)
* **Version actuelle :**
:warning: L'ordre des US est défini par __#Px.y__ où __x.y__ représente le numéro de l'épic que l'us divise suivi du numéro de priorité (croissant) et __P__ la lettre du type d'utilisateur. Elles sont aussi triées par rapport au type d'utilisateur.

|US N° (x.y)|Personne en charge du détails|
| :--: | :--: |
|[1.2](#v-12)|Emmanuel Fourreau|
|[2.1](#v-21)|Allan Fontaine|
|[4.1](#u-41)|Kevin Vandenede|
|[6.1](#u-61)|Celia Hassaine|
|[7.3](#u-73)|Florent Theys|
|[8.1](#u-81)|Glenn Crompton|

|Type d'utilisateur|Abréviation|Description|
| :--: | :--: | :--: |
|Administrateur|A|Gestionnaire du site web|
|Visiteur|V|Personne qui n'a pas encore de compte|
|Utilisateur|U|Personne qui possède un compte|

### Epic: 

1. Accès à un wiki reprennant les infos de pleins de plantes
2. Processus d'inscritpion
3. Processus d'authentification
4. Espace personnel
5. Gestion du potager
6. Conseil sur quoi planter
7. Automatisation de l'arrosage
8. Graphiques reprennant diverses infos (consommation d'eau etc)
9. Accès à un historique de plantaison

### US:

__V__ 1.1 En tant que visiteur, je veux avoir accès à une page d'accueil afin d'avoir des infos sur ce que le produit proposé prend en charge.<br>

#### V 1.2 
<details>
<summary> <b>En tant que visiteur, je veux avoir accès à un wiki reprenant des infos sur les plantes afin de pouvoir me renseigner sur celles-ci.</b>
</summary>
<h5>Prérequis :</h5>Informations sur les plantes encodées en base de données.
<h5> Tâches </h5>
<i>Le site Web possédera :</i><br>
<ul>
	<li> Une page spécialisée dans la collecte d'informations sur les plantes.</li>
	<li> Cette page se trouvera dans dans l'espace personnel
	utilisateur mais sera aussi accesible par un visiteur non connecté.</li>
</ul>
<i>Cette page possèdera :</i><br>
<ul>
  <li> Un moteur de recherche performant, permettant de recherché la plante voulue.</li>
  <li> Un historique des recherches effectuées sous forme de liste cliquable.</li>
  <li> Le résultat de la recherche sera affiché sur le milieu de la page.</li>
  <li> Les descriptions des plantes possèderont toutes les informations relatives à l'entretien de ces dernières ainsi que des informations complémentaire diverses.</li>
</ul>
<h5> Les routes de demandes API </h5>
<h5> Critères d'acceptations </h5>
<h5> Mockup </h5>

</details> <br>

__A__ 1.3 En tant qu'administrateur, je veux pouvoir facilement avoir accès aux infos dans le wiki afin d'en ajouter/enlever/modifier.<br>

#### V 2.1
<details>
<summary>
<b>En tant que visiteur, je veux pouvoir m'inscrire au site afin de pouvoir utiliser le produit.</b>
</summary>
<h5>Prérequis:</h5>La base de données devra posséder une table d'utilisateur pour pouvoir enregistrer les données.
<h5> Tâches </h5>
<i>La navbar de la page d'accueil possède un bouton "S'enregistrer".</i>
<ul>
	<il> Cliquer sur le bouton amène à une page avec un formulaire à remplir.</il>
</ul>
<i>Le formulaire à remplir est un stepper avec plusieurs champs.</i>
<ul>
	<li> Le stepper empêche l'utilisateur de remplir le prochain champ tant que les précédents sont pas remplis.</li>
	<li> Chaque étape possède un bouton précédent pour revenir à celle d'avant et un bouton suivant pour passer à l'étape d'après une fois les champs nécessaire remplis.</li>
	<li> La première étape du stepper comprendra les informations d'ordre générale tel que le nom, le prénom et l'adresse.</li>
	<li> Les champs nom et prénom seront obligatoire et le champ adresse sera facultatif.</li>
	<li> La seconde étape du stepper comprendra les informations propre au compte, c'est-à-dire le nom d'utilisateur, l'email, le mot de passe et la confirmation de ce dernier.</li>
	<li> Tout les champs ici sont obligatoire avec en prime l'email qui doit être sous format email et le mot de passe et la confirmation de celui-ci qui doivent correspondre.</li>
	<li> La dernière étape du fomulaire possède un bouton reset en plus des boutons précédent et suivant. Ce bouton remet à zéro le formulaire.</li>
	<li>Lorsqu'on appuie sur le bouton suivant lors de la dernière étape, cela envoi le formulaire.</li>
</ul>
<i>Une fois le formulaire envoyé, l'utilisateur est redirigé vers le dashboard de son compte personnel.</i><br>
<i>Lorsque le formulaire est envoyé, les informations de ce dernier sont enregistrés en base de données.</i>
<ul>
	<li>Les données sont envoyées de manière chiffrées à la base de donnée.</li>
	<li>Un nouvel utilisateur est créé en base de données avec les données remplis dans le formulaire.</li>
</ul>
<h5> Les routes de demandes API </h5>
<h5> Critères d'acceptations </h5>
<h5> Mockup </h5>
</details> <br>

__V__ 2.2 En tant que visiteur, je veux recevoir un mail de confirmation de mon inscription au site.<br>

__U__ 2.3 En tant qu'utilisateur nouvellement inscrit, je veux arriver sur la page de mon espace personnel.<br>

__U__ 3.1 En tant qu'utilisateur, je veux pouvoir m'identifier afin d'avoir accès à mon espace personnel.</b>

__U__ 3.2 En tant qu'utilisateur, je veux pouvoir réinitialiser mon mot de passe afin d'en créer un nouveau et d'accéder à mon espace personnel.<br>

__U__ 3.3 En tant qu'utilisateur, je veux être redirigé vers ma page d'espace personnel une fois connecté.<br>

__A__ 3.4 En tant qu'administrateur, je veux pouvoir limité le nombre de tentatives de connexion autorisé afin d'éviter les attaques par force brute.<br>

#### U 4.1
En tant qu'utilisateur, je veux avoir accès à un espace personnel afin de gérer mes infos.<br>

__U__ 4.2 En tant qu'utilisateur, je veux être capable de modifier mes informations personnelles afin d'effectuer des changements si besoin.<br>

__U__ 5.1 En tant qu'utilisateur, je veux avoir la possibilité d'accéder à mon potager virtuel afin d'ajouter/enlever une parcelle.<br>

__U__ 5.2 En tant qu'utilisateur, je veux pouvoir assigner des plantes à ma/mes parcelle(s).<br>

__U__ 5.3 En tant qu'utilisateur, je veux pouvoir modifier mon assignation des plantes afin de pouvoir changer les plantes.<br>

__U__ 5.4 En tant qu'utilisateur, je veux pouvoir recevoir des informations sur les plantes que j'ai décidé de planter afin de savoir comment régler l'arrosage.<br>

#### U 6.1
<details>
<summary>
<b>En tant qu'utilisateur, je veux pouvoir demander des conseils sur ce que je dois planter afin d'optimiser mon rendement.</b></summary>
<h5>Prérequis:</h5>La base de données doit posséder les infos nécessaires : saison, rotation, consommation des sols de la plante, ...
<h5> Tâches </h5>
<i>Création d'un bouton conseillez-moi.</i>
<ul>
	<li> Ce bouton est accessible dès que je commence le processus d'assignement d'une plante à une parcelle.</li>
	<li> Le bouton conseillez-moi est disponible aussi en page d'accueil du site une fois connecté.</li>
	<li> L'appui sur le bouton déclenche alors une pop-up qui demande sur quel parcelle je désire avoir un conseil.</li>
</ul>
<i> Création de la pop-up.</i>
<ul>
	<li> La pop-up présente alors sous la forme d'un formulaire les critères pouvant être pris en compte.</li>
	<li> Les critères dont ne possèdont déjà les infos seront pré remplis et le reste seront vide de base.Le choix est donc laisser à l'utilisateur de remplir les champs qu'il veut pour la recherche du conseil.<br>
		<code>
			- saison: char(20) <br>
			- plante précédentes: char(50) <br>
			- emplacement jardin: char(10) //sud-nord-est-ouest
		</code>
	</li>
</ul>
<i> Les champs de la pop-up une fois remplis, peuvent être confirmer via un bouton de confirmation.</i>
<ul>
	<li> Si des critères restent vide, une seconde pop-up va me demander de confirmer ou annuler mon choix tout en expliquant que la recherche sera plus efficace avec plus de critères remplis.</li>
	<li> Si j'appuie sur le bouton d'annulation, je retourne alors sur le formulaire afin de remplir les informations manquantes ou que j'aurais omis de remplir.</li>
</ul>
<i></i>
<i> La pop-up possède un bouton annuler.</i>
<ul>
	<li> Lorsque j'appuie sur le bouton annuler, la pop-up disparais et je retourne sur la page sur laquelle j'étais avant de lancer le conseil.</li>
</ul>
<i> L'application effectue une recherche pour avoir la meilleure correspondance par rapport aux critères mis.</i>
<ul>
	<li> Un calcul est effectué croisant plusieurs données repris en base de donnée avec les critères donnés par l'utilisateur.</li>
	<li> Une liste des 3 meilleures plantes à planter est alors affichée.</li>
	<li> Un message s'affiche rappelant que ce ne sont que des propositions pour une utilisation optimale mais que l'utilisateur est libre de ce qu'il plante.</li>
</ul>
<h5> Les routes de demandes API </h5>
<h5> Critères d'acceptation </h5>
<h5> Mockup </h5>
</details> <br>

__U__ 6.2 En tant qu'utilisateur, je veux pouvoir annuler mon choix afin de pouvoir planter ce dont j'ai envie.<br>

__U__ 7.1 En tant qu'utilisateur, je veux pouvoir gérer la hauteur de l'arrosage afin d'arroser la plante à bonne hauteur.<br>

__U__ 7.2 En tant qu'utilisateur, je veux que mon arrosage prennent en compte les caractéristiques de la plante afin de l'arroser de manière optimale.<br>


#### U 7.3
<details>
<summary> <b>En tant qu'utilisateur, je veux que mon arrosage prennent en compte les facteurs extérieurs afin d'utiliser la quantité d'eau adéquate.</b>
</summary>
<h5>Prérequis:</h5>
<h5> Tâches </h5>
	<i> Mise en place d'une sonde mesurant la teneur en eau du sol.</i><br>
	<ul>
		<li> Connecter la sonde à l'arduino.</li>
		<li> Vérifier la connectivité.</li>
		<li> Récupérer les données envoyées par la sonde.</li>
		<li> Sauvegarder ces données.</li>
		<li> Traiter les données pour qu'elles influencent l'arrosage.</li>
	</ul>
	<i> Mise en place d'une sonde mesurant la température ambiante.</i><br>
	<ul>
		<li> Connecter la sonde à notre arduino.</li>
		<li> Vérifier la connectivité.</li>
		<li> Récupérer les données envoyées.</li>
		<li> Sauvegarder ces données.</li>
		<li> Traiter les données pour qu'elles influencent l'arrosage.</li>
	</ul>
	<i> Récupérer les informations de précipitations.</i><br>
	<ul>
		<li> Récupérer les données d'un site météorologique. (IRM ou autre)</li>
		<li> Sauvegarder les données.</li>
		<li> Traiter les données pour qu'elles influencent l'arrosage.</li>	
	</ul>
<h5> Critères d'acceptation </h5>
<h5> Mockup </h5>
</details>	<br>


#### U 8.1
<details>
<summary> <b>En tant qu'utilisateur, je veux pouvoir avoir accès à des graphiques sur la consommation de ma parcelle afin d'en observer l'évolution.</b>
</summary>
<h5>Prérequis:</h5>Les sondes doivent récupérer les données de la quantité d'eau déjà écoulée.
<h5> Tâches </h5>
<i>Je veux que deux types de graphiques soient disponible en fonction des données que je veux visualiser.</i>
<ul>
	<li> Les graphiques en ligne (voir mockup) pour les données qui varient en fonction du temps, comme la température extérieure, l'humidité extérieure ou encore l'humidité du sol.</li>
	<li> Les graphiques en colonne (voir mockup) pour pouvoir voir la quantité d'eau qui a été déjà deversée sur ma parcelle pour chaque jour.</li>
</ul>
<i>Pour les graphiques en lignes :</i>
<ul>
	<li> Sur l'axe de abscisses se trouve l'unité de temps qui sera affichée par sa date et son heure. C'est l'axe qui ordonnera les données dans le temps. Les anciennes données seront proche de 0 et les nouvelles à gauche.</li>
	<li> Sur l'axe des ordonnées se trouve l'unité selon laquelle nous voulons faire le graphique. Les plus petites données tendent vers 0 et elles montent en fonction de l'ordonnée. Les possibilités de valeurs sont : <br>
   	- L'humidité du sol de notre parcelle en %, ou l'ordonnée sera bloquée à 100 pour une meilleur visibilité des données.<br>
	- L'humidité extérieure en %, ou l'ordonnée sera bloquée à 100 pour une meilleur visibilité des données.<br>
	- La température extérieure en °C.
	</li>
</ul>
<i>Les graphiques doivent être accessible depuis certains points de l'application.</i>
<ul>
	<li> Pour le taux d'humidité dans le sol, celui-ci se trouve dans la partie "information supplémentaire de ma parcelle". (Voir US 5.4)
	</li>
	<li> Pour le taux d'humidité dans l'air, celui-ci se trouve dans "mon profil d'utilisateur". (Voir US 4.1)</li>
	<li> Pour la température extérieure, celui-ci se trouve dans "mon profil utilisateur". (voir US 4.1)</li>
</ul>
<i>Je veux avoir 3 boutons disponibles (Jour, Semaine, Mois) au dessus des graphiques pour que quand je clique sur l'un d'eux la quantité de données recherchées soit équivalent au bouton qui soit cliqué.
Exemple: si le bouton "Mois" est cliqué un appel est fait et toutes les données recoltées ce dernier mois sont affichées.</i>
<i>Pour les graphiques en colonnes :</i>
<ul>
	<li> Sur l'axe des abscisses se trouve chacun des jours de la semaine.</li>
	<li> Sur l'axe des ordonnées se trouve la quantité d'eau déversée en L ayant un maximum de "x".</li>
	<li> Quand je clique sur plus d'infos pour une de mes parcelles, une requête est faite pour récuperer la quantité d'eau qui a été deversée les 7 derniers jours sur cette parcelle. Ce qui permettra de comparer la quantité d'eau utilisée chaque jour.
	</li>
	<li> Je veux que la graphique d'eau déversée soit accessible depuis la partie "information supplémentaire de ma parcelle". (Voir US 5.4)</li>
</ul>
<h5> Les routes de demandes API </h5>
   - Les données liées à la parcelle: 'url'/api/donnees-parcelle/{user-id}/ <br>
   - Les donnees liées à la au user: 'url'/api/donnees-user/{user-id}/ <br>
   - Les donnees liées à la parcelle filtrer sur la date: 'url'/api/donnees-parcelle/{user-id}/?date={a partir de}
<h5> Critères d'acceptation </h5>
	- Les graphiques affichés affiche les données correctes et dans le bon ordre. <br>
	- L'utilisateur peut visualiser ses données de maniere claire. <br>
	- L'utilisateur peut décider de combien de temps en arrière il veut aller pour visualiser ses données.
<h5> Mockup </h5>
<img src="https://github.com/AllanFontaine/Pot-App/blob/master/Docs/Images/US8.1_Mockup_1.png" alt="Mockup_1" />
<img src="https://github.com/AllanFontaine/Pot-App/blob/master/Docs/Images/US8.1_Mockup_2.png" alt="Mockup_2" />
</details><br>

__A__ 8.2 En tant qu'administrateur, je veux pouvoir récupérer les données de chaque utilisateur afin de calculer la quantité d'eau économisée.<br>

__U__ 9.1 En tant qu'utilisateur, je veux pouvoir avoir accès à un historique de ce que j'ai planté.<br>

__A__ 9.2 En tant qu'administrateur, je veux pouvoir avoir des statistiques sur ce qui a le plus été planté et à quel période.<br>
