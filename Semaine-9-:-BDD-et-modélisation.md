# Semaine 9
## Objectifs
* Savoir modéliser une base de données de plusieurs façons
* Créer et modifier une base de données
* Récupérer des données 

## Lundi
### Correction des exos
### La veille de la semaine
* Lundi : SQL
* Mardi : IIFE
* Mercredi : ESS
* Jeudi : Les jointures en SQL
* Lundi : Procédures stockées avec MySQL

### Modèle Entité/Association (=MCD)
* Propriété
* Entité
* Relation     

#### Ressources
* [Le must](http://www.lsis.org/espinasseb/Supports/BD/EntiteRelation-Base-4p.pdf)
* [Une prez](http://www.ai.univ-paris8.fr/%7Elysop/bd/seance2-ModeleEA.pdf)
* [Une autre](http://cui.unige.ch/%7Enerima/modeleEA3.pdf)
* [Encore une autre](https://perso.liris.cnrs.fr/marc.plantevit/documents/C5ER.pdf)

### Exercice : cinéma (tchi tcha)
En vue de la mise en place d'un logiciel de réservation de places de cinéma, modélisez en trinômes la base de données attendue grâce au modèle entité-association.   

Le client attend que vous leur présentiez ce que vous avez fait demain matin. Vous avez 5 min chrono pour y réfléchir puis 5 min chrono pour poser des questions.     
Après, le client repart et vous vous débrouillez!     
On commence quand vous voulez/pouvez.     
Rendu papier.

#### BONUS 
Le client s'interroge sur la possibilité de mettre en place un système de carte de fidélité.

### MCD, MLD, WTF?    
En très résumé : 
* MCD (Modèle conceptuel de données) = diagramme Entité/Association
* MLD (Modèle logique de données) = Merise.     
 
[Pour passer de l'un à l'autre](http://www.lsis.org/espinasseb/Supports/BD/Rappels-BD%20Relationnelles-4p.pdf)   
Concrètement, c'est bien de connaître le MLD et de savoir l'obtenir à partir du MCD. Ca peut même être posé en question lors de la certif. Mais dans la pratique vous aurez surtout besoin du MCD et d'UML.   

## Mardi
### Kata   
Input : une année.
Output : l'année est-elle bissextile?

### La méthode Merise
Le but c'est d'apprendre le concept et non pas de faire une thèse.
#### Le système d'information : 
Contient des données et les traitements nécessaires pour assimiler et stocker les informations entrantes et produire les informations sortantes.
Dans les systèmes d'information nous retrouvons généralement les traitements suivants : 
  * Consultation des données
  * Calculs des données
  * Ajout de données
  * suppression des données
  * Modification des données
  * Recherche des données

Exemple: Le propriétaire d'une vidéothèque reçoit une livraison de nouvelles cassettes vidéo. Pour chaque cassette vidéo, il lit le titre, le producteur et la durée et sauvegarde ces informations dans la base de données de la vidéothèque. Il a donc utilisé un traitement d'ajout de données afin de transformer les informations entrantes (titre, producteur, durée) en données.

#### La représentation informatique des données : 

En bref pour reprendre ce que nous a présenté Geoffrey : 

Les données d'un système d'information peuvent être stockées et manipulées à l'aide d'un outil informatique spécialisé dans ce domaine. Actuellement les Systèmes de Gestion de Bases de Données (SGBD, exemples : ORACLE, INFORMIX, DB2, PARADOX, ACCESS, etc...) constituent le type de logiciel le mieux adapté pour informatiser la plupart des systèmes d'information. Sachant que les tables représentent la base de stockage d'une base de données, on peut représenter n'importe quel système d'information par un ensemble de tables dont chacune contient un certain nombre de champs de données.
Un système de gestion de bases de données (SGBD) est un logiciel qui nous permet de créer, de modifier et d'exploiter des bases de données. Ce système constitue donc notre interface pour accéder aux données.

Utilisateur -----------> SGBD----------->Données (BD)
### La méthode d'analyse MERISE
MERISE est une méthode d'analyse qui permet d'établir une représentation claire et précise du système d'information.
Elle est définie en trois parties : 

 * Le niveau conceptuel : 
Il décrit l'ensemble des données du système d'information, sans tenir compte de l'implémentation informatique de ces données. Il indique la signification des données, représenté par un formalisme qui s’appelle : Modèle conceptuel des données (MCD)

 * Le niveau logique : 
Il se base sur le modèle conceptuel des données, en prenant en compte l'implémentation du système d'information par un SGBD.
Ce niveau introduit la notion de tables logiques, et établit la première étape vers la constitution des tables sur un SGBD.
Il est représenté par un formalisme qui s’appelle : Modèle logique des données (MLD)

 * Le niveau physique : 
Il fait référence au modèle logique des données.
C’est à partir de ce niveau que l’on pourra créer la base de données.
Il est représenté par un formalisme qui s’appelle : Modèle physique des données (MPD)

Ces 3 étapes sont nécessaires pour traduire un système d'information en une base de données :

 #### Analyse -----> MCD ----->  MLD ----->  MPD ------> BD

### Modèle conceptuel de données : 

Le modèle conceptuel de données (MCD) fait référence à tous les objets du système d'information et aux relations entre les objets. Le formalisme utilisé est connu sous le nom de "Schéma Entité-Relation". Il se base autour de 3 concepts principaux, les entités, les relations et les propriétés.

#### Entités 
Une entité permet de modéliser un ensemble d'objets concrets ou abstraits de caractéristiques comparables.
Une entité est caractérisée  par son nom et ses propriétés. Nom de l'entité  : CLIENT


#### Propriété 
Une propriété est une donnée élémentaire d'une entité. Nom, Prénom, Adresse, Code postal, Ville
Pour faire référence à chaque occurrence d'une entité, l'entité doit être munie d'un identifiant. L'identifiant est composé d'une ou de plusieurs propriétés de l'entité. A chaque valeur de l'identifiant doit correspondre une et une seule occurrence de l'entité.
Par exemple, il est nécessaire d'ajouter un code client dans l'entité CLIENT car les propriétés existantes ne sont pas nécessairement uniques (ex Nom du client). Le code client permet donc l' unicité du client. La ou les propriétés qui constituent l'identifiant sont soulignées.

#### Relation :
Une relation décrit un lien entre deux ou plusieurs entités. Chaque relation possède un nom qui est généralement constitué par un verve à l'infinitif). Chaque relation a obligatoirement un identifiant, qui est composé par les identifiants des entités auxquelles elle est liée. L'occurence d'une relation est représentée par les occurrences des entités liées à la relation. (Occurrence : CLIENT 1, CLIENT 2... Chacun de ces clients représente une occurrence de l'entité CLIENT). Ce lien est relié par le biais de traits appelés : cardinalités.

(schéma exemple de relation entre un client et une commande)

#### Cardinalités
Une cardinalité est définie comme ceci : minimum, maximum.
Les cardinalités les plus répandues sont les suivantes : 0,N ; 1,N ; 0,1 ; 1,1. On peut toutefois tomber sur des règles de gestion imposantes cardinalités avec des valeurs particulières, mais cela reste assez exceptionnel et la présence de ces cardinalités imposera  l'implantation de traitements supplémentaires.
La cardinalité minimale exprime le nombre de fois minimum où une occurrence d'une entité participe à une relation. Cette cardinalité est généralement 0 ou 1.
* Cardinalité minimale = 0 : Certaines occurrences de l'entité ne participent pas à la relation
* Cardinalité minimale = 1 : Chaque occurrence de l'entité participe au moins une fois à la relation
La cardinalité maximale exprime le nombre de fois maximum où une occurrence d'une entité participe à une relation. Cette cardinalité vaut souvent 1 ou n, avec n indiquant une valeur >1 mais pas connue.
* Cardinalité maximale = 1 : Chaque occurrence de l'entité participe au plus une seule fois à la relation.
* Cardinalité maximale = n : Chaque occurrence de l'entité peut participer plusieurs fois à la relation.

(schéma exemple de quelques occurrences de la relation «OBTENIR»)

### Modèle logique de données (MLD)
Le modèle logique de données se base sur un modèle conceptuel des données. Il est composé de tables logique reliées entre elles par des flèches.

#### Passage du MCD au MLD
* Entité : L'entité est transformée en table. Les propriétés de l'entités deviennent les attributs de la table. L'identifiant de l'entité devient la clé primaire de la table.
* Clé primaire : attribut unique

(schéma exemple entité CLIENT)

* Relation avec cardinalitées (x,n) et (x,1) ou x = 0 ou 1
On copie la clé primaire de la table dont la cardinalité est (x,n) dans la table dont la cardinalité est (x,1). L’attribut est appelé clé étrangère. Les deux tables sont liées par une flèche qui pointe de la table à clé étrangère vers la table qui contient la clé primaire correspondante.
* Clé étrangère : 
La clé étrangère représente un champ (ou des champs) qui pointe vers la clé primaire d’une autre table. L’objectif de la clé étrangère est d’assurer l’intégrité référentielle des données. En d’autres mots, seules les valeurs devant apparaître dans la base de données sont permises.



(schéma exemple sur la relation CLIENT, FACTURE) 

* Relation avec cardinalitées (x,n) et (x,n) ou x = 0 ou 1
Il y a création d’une table supplémentaire ayant comme clé primaire une clé composée des identifiants des 2 entités. Lorsque la relation contient des propriétés, celles-ci deviennent attributs de la table supplémentaire. 

schéma exemple (FACTURE, ARTICLE)

### Modèle physique de données (MPD)
Le modèle physique de données se base sur un modèle logique de données. Il est composé de tables physiques. Chaque table logique du MLD correspondra à une table physique du MPD.

* Passage du MLD au MPD
Les attributs de la table logique deviennent les champs de la table physique. Pour chaque champ on indiquera un nom, son type et sa longueur.

(schéma exemple table CLIENT)

#### Quelques liens : 
* [Introduction à la méthode Merise](http://www.sousdoues.com/formations/merise/tutoriel-merise-1-introduction-a-la-methode/)
* [Initiation Merise](http://www.sousdoues.com/formations/merise/tutoriel-merise-1-introduction-a-la-methode/)
* [Clés étrangères au niveau du MPD et du MLD](http://www.base-de-donnees.com/cle-etrangere/)

### Exercice : cinéma (suite)
Avec les mêmes trinômes, reprenez l'exercice d'hier : modélisez l'application avec Merise. Présentation jeudi matin.
Rendu papier.
 

## Mercredi
### UML    
Christopher vous l'a déjà présenté alors c'est bon.
Non?
Tant pis, c'est reparti!
 
#### En bref

* Unified Modeling Language
* Langage de modélisation.
* Objectif : uniformiser les méthodes, être compréhensible par tous.

#### Les diagrammes

UML permet de réaliser plusieurs types de diagrammes.
Concrètement, on en utilise surtout quatre :
* Diagramme de classes 
* Diagramme de cas d'utilisation 
* Diagramme de séquence
* Diagramme d'activité

##### Diagramme de classes  
> (très proche de la modélisation entité/association) -> modèle objet/BDD   

![Class](https://camo.githubusercontent.com/98c2c1290a5f5bf66d28bad001da27e1e859c720/687474703a2f2f7374696365662e756e69762d6c656d616e732e66722f6e756d2f766f6c323031302f30332d616c6f6e736f2f696d616765732f7374696365665f323031305f616c6f6e736f5f303330312e6a7067)

##### Diagramme de cas d'utilisation   
> (qui peut faire quoi?) -> user stories    

![Pas class](https://camo.githubusercontent.com/5db6c9d8766f41db2d58a7d94e7a7e4d6712d2c6/687474703a2f2f312e62702e626c6f6773706f742e636f6d2f2d49585147487474356d2d632f554a6b384e6852654861492f4141414141414141476e4d2f3437365448427a736656412f73313630302f72656c6174696f6e2d6361732d7574696c69736174696f6e2e706e67)    

#####  Diagramme de séquence     
> Interactions entre les différents systèmes     

![Sequence](https://camo.githubusercontent.com/8dcbf3a90ba9d98c20745c9478db9e43c97d671b/687474703a2f2f7777772e69626d2e636f6d2f737570706f72742f6b6e6f776c6564676563656e7465722f5353365242585f31312e342e322f636f6d2e69626d2e73612e6f6f6d6574686f642e646f632f696d616765732f756d6c73657175656e63656469616772616d2e676966)

##### Diagramme d'activité    
> Enchaînement des écrans    

![Activite](https://camo.githubusercontent.com/d8c9f61c68775c5a4a7c62d79d535a3d29b8c8db/68747470733a2f2f73647a2d75706c6f61642e73332e616d617a6f6e6177732e636f6d2f70726f642f75706c6f61642f6578656d706c652532306469616772253230616374697669742543332541392e706e67)

Note : le diagramme d'activité peut se substituer au diagramme de séquence. 
![Activite>Sequence](https://camo.githubusercontent.com/b3ddb4ad953713f3ad2afea19a42ff9ef5e6f41e/68747470733a2f2f73647a2d75706c6f61642e73332e616d617a6f6e6177732e636f6d2f70726f642f75706c6f61642f7377696d6c616e65732e706e67)

##### Ressources  
* [Tuto OC](https://openclassrooms.com/courses/debutez-l-analyse-logicielle-avec-uml/uml-c-est-quoi)
* [Diagrammes de classes](https://fr.slideshare.net/MireilleBF/uml-classes-par-les-exemples)
* [Encore du diagramme de classes](https://www.ibm.com/developerworks/rational/library/content/RationalEdge/sep04/bell/)
* [Cas d'utilisation et diagramme de classe (What else?)](https://fr.slideshare.net/naydnabil/uml-cas-dutilisation-35085090)
* [Cours en ligne](http://www-inf.it-sudparis.eu/cours/CSC4002/EnLigne/Cours/CoursUML/index.html)
* [Développez.com](https://laurent-audibert.developpez.com/Cours-UML/)
* [Cours en ligne qui pique les yeux](http://uml.free.fr/cours/i-p20.html)
* [Analyse et conception avec UML](http://www.uml-sysml.org/uml/lanalyse-et-la-conception-architecturale)

##### Indispensable!
* [Des tonnes d'exemples à partir de cas réels](http://www.vertabelo.com/blog)

### Exercice : cinéma (suite)
Avec les mêmes trinômes, reprenez l'exercice d'hier : modélisez l'application avec UML (diagramme de classes + cas d'utilisation et plus si affinités). Présentation jeudi matin.
Rendu papier.

## Mercredi
### Bases de données (SQL)
Jusque-là, pour stocker des données, vous utilisiez JSON, XML et localstorage.
Voici enfin un outil vraiment fait pour ça : les bases de données!    

![Magie magie](https://camo.githubusercontent.com/5d360714d1b4434ccb114dd166474dcda8e9b3d5/68747470733a2f2f6d656469612e67697068792e636f6d2f6d656469612f4e534f764251643543425a78532f67697068792e676966)  

En résumé, une base de données est généralement propre à une application. Dedans, vous trouverez des tables.
Chaque table correspond grosso-modo à un type d'objet.
Dans chaque table vous trouverez

* des colonnes qui correspondent chacune à une propriété de cet objet.
* des lignes qui correspondent chacune à un objet.

Pour que ce ne soit pas trop le bordel, chaque ligne a une clé qui permet de retrouver facilement un objet. Pour manipuler une base de données, on utilise un langage spécifique : SQL ou l'un de ses dérivés.
Il en existe d'autres mais ce sont les plus utilisés.

Attention, impossible de revenir en arrière une fois la requête SQL lancée et vous risquez de souvent vous planter au début.    

![oopsie](https://camo.githubusercontent.com/7025fb66c06e618e9e59489f87d8cba04cc4a4b6/68747470733a2f2f6d656469612e67697068792e636f6d2f6d656469612f413046474362626f6f486531792f67697068792e676966)

### Ressources  
* [Prez SQL + JS](https://github.com/SimplonTlse02/prez/blob/master/2017-01_sql-101.pdf)
* [Comprendre les bases de données](http://www.base-de-donnees.com/)
* [Requêtes SQL en bref](https://www.syncfusion.com/ebooks/sql_queries_succinctly)
* [Intro aux BDD](http://www.lsis.org/espinasseb/Supports/BD/IntroBdDetSGBD-4p.pdf)
* [On reprend tout](http://www.lsis.org/espinasseb/Supports/BD/Rappels-BD%20Relationnelles-4p.pdf)
* [Développez.com](https://laurent-audibert.developpez.com/Cours-BD/?page=conception-des-bases-de-donnees-modele-a)
* [OC](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql)
* [Introduction aux bases de données](https://www.guru99.com/introduction-to-database-sql.html)
* [Le même avec SQL](https://www.guru99.com/sql.html)
* [En vidéo et en français (et en bien habillé)](https://www.youtube.com/watch?v=RyyzW13Y0vg&index=1&list=PLcOmJ-JvAV1c_ypwtELBZ1a6XUmpDnd_3)
* [Langage SQL](http://www.lsis.org/espinasseb/Supports/BD/LangageSQL-4p.pdf)
* [Tout MySQL](https://www.techotopia.com/index.php/MySQL_Essentials)
* [Tuto MySQL](http://www.mysqltutorial.org/)
* [Un autre tuto MySQL](http://www.dofactory.com/sql/tutorial)
* [Construire une requête](http://www.webanalytix.fr/quelle-requete-sql-faire/)

#### Cheat sheet
* [Cheat Sheet SQL](http://www.cheat-sheets.org/sites/sql.su/)
* [Une autre cheat sheet plus jolie](http://files.zeroturnaround.com/pdf/zt_sql_cheat_sheet.pdf)
* [Encore une autre](http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html)
* [SQL en résumé](https://towardsdatascience.com/sql-cheat-sheet-for-interviews-6e5981fa797b)

##### Apprendre en jouant
* [Zoo](http://sqlzoo.net/wiki/SQL_Tutorial)
* [Bolt](https://sqlbolt.com/)

#### Outils
* [DB Fiddle](https://www.db-fiddle.com/)
* [SQL Pad](http://rickbergfalk.github.io/sqlpad/)
* [Mysql Workbench](https://www.mysql.com/products/workbench/)  
* [Quick DBD](https://www.quickdatabasediagrams.com/)
* [DbNinja](https://www.dbninja.com/)

### Exercice : cinéma (suite et fin)
Avec les mêmes trinômes, reprenez l'exercice d'hier et d'avant-hier. Cette fois, vous avez jusqu'à dimanche minuit, le temps de bien tout digérer.   
Grâce à vos nouveaux super-pouvoirs de SQL, créez la base de données pour le logiciel du cinéma. 
On attend de voir les requêtes de création de la base de données. 
Comment récupérer la liste des clients?
Comment récupérer la liste des films?
Comment récupérer la liste des clients qui ont vu un film donné?
Comment récupérer la liste des clients qui ont vu un film cette semaine?
Comment savoir si une salle est pleine?

### Révisions

## Jeudi 
### Randori
[Raindrops](https://github.com/simplonco/php-raindrops)

## Vendredi