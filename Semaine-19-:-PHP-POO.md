# Semaine 20
## Objectif
* Retrouver la programmation objet
* Appliquer avec PHP

## Lundi
### Choisir les présentations de vendredi

![POO](https://media.giphy.com/media/xT0BKmlssbs8Efrt60/giphy.gif)

### Programmation orientation objet

Piqûre de rappel : Révisions sur le vocabulaire propre à la programmation orientée objet. 

#### Les objets :

La POO est un paradigme de programmation informatique. Un objet représente un concept, une idée ou toute autre entité du monde physique, comme une voiture, une personne ou encore une page d’un livre. Il possède une structure interne d’un comportement, et il sait interagir avec ses pairs. Il s’agit donc de représenter ces objets et leurs relations ; l’interaction entre les objets via leur relation permet de concevoir et réaliser les fonctionnalités attendues. L’étape de modélisation revêt une importance majeure et nécessaire pour la POO. C’est elle qui permet de transcrire les éléments du réel sous forme virtuelle.
Exemple : une voiture, une personne, un personnage, un animal, un nombre ou bien un compte bancaire peuvent être vus comme des objets.

#### Attributs ou données membres
Les « attributs » (aussi appelés « données membres ») sont les caractères propres à un objet.
Exemple : Une personne, par exemple, possèdent différents attributs qui lui sont propres comme le nom, le prénom, la couleur des yeux, le sexe, la couleur des cheveux, la taille...

#### Méthodes
Les « méthodes » sont les actions applicables à un objet.
Exemple : Un objet personne dispose des actions suivantes : manger, dormir, boire, marcher, courir... 

#### Les classes

Une classe est une entité regroupant des variables et des fonctions. Chacune de ces fonctions aura accès aux variables de cette entité. Une classe est donc un regroupement logique de variables et fonctions que tout objet issu de cette classe possédera.
Sachez qu'en réalité, on ne les appelle pas comme ça : il s'agit d'attributs (ou propriétés) et de méthodes.
Un attribut désigne une variable et une méthode désigne une fonction.


### Créer et manipuler des objets
### Les relations des objets
Étant donné qu’en POO les objets logiciels interagissent entre eux, il y a donc des relations entre les classes.
On distingue quatre types de relations durables 

* Association

représente une relation durable entre deux classes.
Exemple : Une personne peut posséder des voitures.
La relation "possède" est une association entre les classes Personne et Voiture.
Les associations peuvent donc être nommées pour donner un sens précis à la relation.

* Agrégation

L’agrégation est un cas particulier d’association non symétrique exprimant une relation de contenance.
Exemple : Une ligne d’une commande contient l’achat d’un article. Les agrégations n’ont pas besoin d’être nommées : implicitement elles
signifient « contient » ou « est composé de ».

* Composition
 
Une composition est une agrégation plus forte signifiant « est composé d’un » et impliquant :
un composant ne peut appartenir qu’à un seul composite (agrégation non partagée)
la destruction du composite entraîne la destruction de tous ses composants (il est responsable du cycle de vie de ses parties).
Exemple : Une commande est composée d’une ou plusieurs lignes.
Remarque : L’agrégation et la composition sont deux cas particuliers d’association.

* Héritage

L’héritage permet d’ajouter des éléments (propriétés et/ou comportement) à une classe existante pour en obtenir une nouvelle plus précise.
Exemple : Un wagon-bar est un wagon avec quelque chose en plus (un bar).

On tient compte que :

les relations d’association, d’agrégation et de composition illustrent une relation de type « avoir » : X « a » Y
la relation d’héritage illustre une relation de type « être » :
X « est » Y En effet :

Une personne a une voiture et non une personne est une voiture donc l’association
un chat est un animal et non un chat a un animal donc l’héritage.

* Il existe une relation temporaire : la dépendance
* Lorsqu’un objet « utilise » temporairement les services d’un autre objet, cette relation d’utilisation est une dépendance entre classes.
Une dépendance s’illustre par une flèche en pointillée dans un diagramme de classes en UML.
Exemple : un objet livre passé en paramètre de la méthode emprunter() pour une bibliothèque, cela peut être aussi un objet instancié localement dans une méthode.
Généralement, les dépendances ne sont pas montrées dans un diagramme de classes car elles ne sont qu’une utilisation temporaire donc un détail de l’implémentation que l’on ne considère pas judicieux de mettre en avant.

   Une instance, c'est tout simplement le résultat d'une instanciation. Une instanciation, c'est le fait d'instancier une classe. Instancier une classe, c'est se servir d'une classe afin qu'elle nous crée un objet. En gros, une instance est un objet.

Une instance est une représentation particulière d'une classe.

Lorsque l'on crée un objet, on réalise ce que l'on appelle une « instance de la classe ». C'est à dire que du moule, on en extrait un nouvel objet qui dispose de ses attributs et de ses méthodes. L'objet ainsi créé aura pour type le nom de la classe.

Par exemple, les objets Hugo, Romain, Nicolas, Daniel sont des instances (objets) de la classe Personne.

#### Le principe d'encapsulation

L'un des gros avantages de la POO est que l'on peut masquer le code à l'utilisateur (l'utilisateur est ici celui qui se servira de la classe, pas celui qui chargera la page depuis son navigateur). Le concepteur de la classe a englobé dans celle-ci un code qui peut être assez complexe et il est donc inutile voire dangereux de laisser l'utilisateur manipuler ces objets sans aucune restriction. Ainsi, il est important d'interdire à l'utilisateur de modifier directement les attributs d'un objet : l'utilisateur de la classe doit se contenter d'invoquer les méthodes en ignorant les attributs. Il n'a pas à les trifouiller. Pour instaurer une telle contrainte, on dit que les attributs sont privés.

```
<?php
class NomDeMaClasse
{
  // Attributs>
  // Constantes
  // Méthodes
}
 ``` 
#### Le constructeur
Le constructeur est une méthode particulière. C'est elle qui est appelée implicitement à la création de l'objet (instanciation).

Dans notre exemple, le constructeur n'a ni paramètre ni instruction. Le programmeur est libre de définir des paramètres obligatoires à passer au constructeur ainsi qu'un groupe d'instructions à exécuter à l'instanciation de la classe. 

Instanciation d'une classe
L'instanciation d'une classe est la phase de création des objets issus de cette classe.

Lorsque l'on instancie une classe, on utilise le mot-clé new suivant du nom de la classe.

Cette instruction appelle la méthode constructeur ( __construct() ) qui construit l'objet et le place en mémoire.

Voici un exemple qui illustre 4 instances différentes de la classes Personne.


       
#### Exemple    
```  
class Vehicule {
private $poids;
private $vitesse;
public function avancer(){
	return "vroum vroum";
}

 public function __construct($pds,$v){
  $this->poids = $pds;
  $this->vitesse = $v;
  }
  
  public static function klaxonner(){
  	echo "pouet";
  }
  
  public function getPoids(){
  	return $this->poids;
  }
  
  public function setPoids($p){
  	$this->poids = $p;
  }
  
  public function getVitesse(){
  	return $this->vitesse;
  }
  
  public function setVitesse($v){
  	$this->vitesse = $v;
  }
}

$titine = new Vehicule(1000, 50);
echo $titine->avancer();
echo $titine->getPoids();

Vehicule::klaxonner();

class Voiture extends Vehicule {
	private $nbre_passagers;
	public function allumer_autoradio(){
		return "lalala";
	}
	
public static function klaxonner(){
  	echo "tut";
  }
	 public function __construct($pds,$v,$n){
	 	parent::__construct($pds,$v);
  $this->nbre_passagers = $n;
  }
	
public function getNbre_passagers(){
  	return $this->nbre_passagers;
  }
  
  public function setNbre_passagerse($n){
  	$this->nbre_passagers = $n;
  }
}

$ferrari = new Voiture(800, 100, 2);
echo $ferrari->avancer();
echo $ferrari->allumer_autoradio();
echo $ferrari->klaxonner();
```

#### Les principes d'une bonne conception
* [SOLID](http://blog.xebia.fr/2011/07/18/les-principes-solid/) 

#### TDD Test Driven Development
* Aide à respecter les principes de conception
On a parfois tendance à écrire plus de code que nécessaire. Il est assez facile d'oublier la fonctionnalité que nous souhaitons ajouter car nous sommes perdu·e·s dans la recherche d'un bogue ou dans un enchevêtrement de fonctions.
Ecrire les tests en premier vous permet de vous souvenir de ce que vous êtes en train de construire. Vous pouvez le visualiser comme un fil rouge qui vous guide dans la jungle de votre programme !

* [The vidéo qui rappelle les avantages principaux à suivre une démarche TDD :](https://vimeo.com/97516288)
* [Ajouter une fonctionnalité en TDD red/Green](https://openclassrooms.com/fr/courses/4425126-testez-votre-projet-avec-python/4435400-ajoutez-une-fonctionnalite-en-tdd-red-green)
* [Ajouter une fonctionnalité en TDD Refactorer](https://openclassrooms.com/fr/courses/4425126-testez-votre-projet-avec-python/4435414-ajoutez-une-fonctionnalite-en-tdd-refactorez)


#### Des solutions éprouvées à des problèmes récurrents
* Les design Patterns
 
Depuis les débuts de la programmation, tout un tas de développeurs ont rencontré différents problèmes de conception. La plupart de ces problèmes étaient récurrents. Pour éviter aux autres développeurs de buter sur le même souci, certains groupes de développeurs ont développé ce qu'on appelle des design patterns (ou masques de conceptions en français). Chaque design pattern répond à un problème.
* [Design Patterns PHP](http://designpatternsphp.readthedocs.io/en/latest/)


#### Ressources
* [La doc PHP](http://php.net/manual/en/language.oop5.inheritance.php)
* [This time with PHP](https://github.com/simplonco/php-poo-training/blob/master/courses/Tutoriel%20PHP%20-%20Introduction%20%C3%A0%20la%20POO.pdf)
* [Classes abstraites et autres joyeusetés](https://github.com/simplonco/php-poo-training/blob/master/courses/Tutoriel%20PHP%20-%20POO%20partie%202.pdf)
* [Modèle MVC](https://github.com/simplonco/php-training/wiki/MVC---Training)
* [PHP et MVC](https://openclassrooms.com/courses/votre-site-php-presque-complet-architecture-mvc-et-bonnes-pratiques)
* [Un exemple](https://gist.github.com/MaximePawlakFr/0370f06181f4676f8aa990b8ac5d91f5)

### Liens
* [Intro à la POO en PHP](http://creersonsiteweb.net/page-php-programmation-orientee-objet)
* [Générer du HTML avec PHP](https://github.com/simplonco/php-training/wiki/Activit%C3%A9-POO:-Helpers-Class)
* [Autoload ou comment charger ses classes PHP](https://www.grafikart.fr/formations/programmation-objet-php/autoload)
* [POO PHP chez OC](https://openclassrooms.com/courses/programmez-en-oriente-objet-en-php/introduction-a-la-poo)
* [Wikipedia : POO](https://fr.wikipedia.org/wiki/Programmation_orient%C3%A9e_objet)

### Exercice
* [La  version facile](https://github.com/SimplonTlse02/php-strutils)

## Mardi
### Kata (PHP) 
[Des maths?!](https://github.com/simplonco/php-largest-series-product)

### Interlude : les procédures stockées
* [OC](https://openclassrooms.com/courses/administrez-vos-bases-de-donnees-avec-mysql/procedures-stockees)
* Créer une procédure stockée
```  
DELIMITER |
CREATE PROCEDURE afficher_race_selon_espece (IN p_espece_id INT)  
BEGIN
    SELECT id, nom, espece_id, prix 
    FROM Race
    WHERE espece_id = p_espece_id;  
END |
DELIMITER ; 
```  
* Utiliser une procédure stockée
```    
CALL afficher_race_selon_espece(1);
```   
OU
```  
SET @espece_id := 2;
CALL afficher_race_selon_espece(@espece_id);
```  


### ORM
* [La présentation qui va bien](https://slides.com/ldevernay/orm)

### Exercice
* [Plateforme de commerce](https://github.com/SimplonTlse02/php-rpgmgch)

## Mercredi
### Révisions

### Exercice
* Reprendre [l'exercice des randonnées à la Réunion](https://github.com/simplonco/php-training-mysql) et le refaire en suivant le modèle MVC. 

## Jeudi 
### Randori (PHP)  
Write a program that will convert a trinary number, represented as a string (e.g. '102012'), to its decimal equivalent using first principles.  
[More info](https://github.com/simplonco/php-trinary)

### MasterClass Symfony
* [Les slides](https://slides.com/ldevernay/master-class-symfony)

## Vendredi
### Présentations libres


## Liens
### CV
* [Enjeux de l'insertion professionelle digitale](https://www.youtube.com/watch?v=t-DeT72Z2sc)
* [Les slides qui vont avec](https://prezi.com/i_mjb4m4x7_8/insertion-pro-digitale/)
* [Choisir sa future boîte en fonction des technos qu'elle utilise](http://www.welcometothejungle.co/stacks)
* [Portfolios](https://www.webdesignerdepot.com/2017/04/the-best-new-portfolio-sites-april-2017/)

### PHP
* [Faire des bots](https://botman.io/1.5/installation)
* [Debug avec Atom](https://github.com/bensoille/simplonMars_systemInstall/wiki/HowTo-xdebug)
* [PHP POO](http://valuebound.com/resources/blog/object-oriented-programming-concepts-php-part-1)

### SQL
* **[Tout ce qu'il faut savoir, en PDF, en français, avec des exemples](http://www.lsis.org/espinasseb/Supports/BD/LangageSQL-4p.pdf)**
* [Introduction aux BDD et SGBD](http://www.lsis.org/espinasseb/Supports/BD/IntroBdDetSGBD-4p.pdf)
* [Bonus : cas des accès concurrents](http://www.lsis.org/espinasseb/Supports/BD/GestTransacConcurrence-4p.pdf)

### Javascript
* [ES6 : arrow functions](https://medium.com/javascript-scene/familiarity-bias-is-holding-you-back-its-time-to-embrace-arrow-functions-3d37e1a9bb75)
* [Comprendre React et Angular](https://www.sitepoint.com/choosing-between-react-and-angular)
* [es7 async functions](https://derickbailey.com/2017/04/18/you-need-es7s-async-functions-heres-why)
* [async iterators and generators](https://jakearchibald.com/2017/async-iterators-and-generators)
* [Random](https://github.com/Yomguithereal/pandemonium)
* [Closure for beginners](https://blog.joefallon.net/2017/04/simple-beginners-guide-to-javascript-closure/)
* [Your site without javascript](https://building.calibreapp.com/your-site-without-javascript-ce65f07e850)
* [Why React?](https://css-tricks.com/project-need-react)

### HTML/CSS
* [Learn cool stuff](http://thecodeplayer.com/)
* **[Introduction to Sass](https://designmodo.com/introduction-sass/)**

### Git

### Game
* [Un moteur physique](http://piqnt.com/planck.js/)

### Design
* [Designing Dropbox](https://medium.com/dropbox-design/illustrating-a-more-human-brand-part-1-e1cfe3c28d9)
* [Free photos for creative use](http://join.deathtothestockphoto.com/)
* [Outil gratos pour les protos](https://zeplin.io/)
* [Cas pratiques](http://www.archiviograficaitaliana.com/)
* [French trademarks](http://blog.presentandcorrect.com/french-trademarks)
* [Stock d'images, icônes et vidéos gratuites](http://thestocks.im/#)
* [Skeleton screens](https://medium.com/ux-for-india/facilitating-better-interactions-using-skeleton-screens-a034a51120a5)
* [Responsive navigation patterns](https://www.smashingmagazine.com/2017/04/overview-responsive-navigation-patterns)
* [Le web des 90s](https://envato.com/blog/13-terrible-web-trends-90s-recreate)

### Agile
* [Agile smells](https://github.com/ericsiber/agile-smells)
* [Scrum Day 2013](https://github.com/ericsiber/agile-smells/wiki/Scrum-Day-2013)
* [Agile Tour Toulouse 2013](https://github.com/ericsiber/agile-smells/wiki/Agile-Tour-Toulouse-2013)
* [Relecture de code](https://fr.slideshare.net/ericsiber/agile-laval-2016-la-relecture-de-code-avant-tout-des-pratiques)
* [TDD par la pratique](https://docs.google.com/presentation/d/1nVD5DP8Mf1GX_1L1_Ww1RhwkOBRHpb-WNDlPKy5n4kk/pub?slide=id.p)
* [Personal Kanban depuis les tranchées](https://fr.slideshare.net/ericsiber/personal-kanban-depuis-les-tranches-avec-trello-meetup-trello-france)
* [Eric Siber](https://eric.siber.fr/)

### MISC DEV
* [CodePen Projects](https://css-tricks.com/can-dos-codepen-projects/)
* [Silent teacher](http://silentteacher.toxicode.fr/)
* [DevArt](https://devart.withgoogle.com/fr)
* [Bonnes pratiques](http://www.webdesignertrends.com/2017/04/pratiques-web/)
* [App iOS pour apprendre à mieux coder](http://www.py-app.com/)
* [Une autre](https://getmimo.com/)
* [Awesome plugins for Atom](https://github.com/mehcode/awesome-atom)
* [35 bad programming habits](https://techbeacon.com/35-bad-programming-habits-make-your-code-smell)

### MISC
* [Alternatives à Adobe Illustrator](https://onextrapixel.com/10-best-alternatives-to-adobe-illustrator/)
* [Devenir davantage créatif](https://medium.com/the-mission/100-ways-to-be-more-creative-bbaa99643fe5)
* [Machine-learning](https://www.quora.com/How-do-you-explain-Machine-Learning-and-Data-Mining-to-non-Computer-Science-people/answer/Pararth-Shah)
* [Sortir de sa zone de confort](https://www.nerdfitness.com/blog/why-you-need-to-do-sh-that-scares-you/)
* [Bis](https://medium.com/@shauntagrimes/19-things-you-can-do-instead-of-being-comfortable-6b3cec8dcee5)
* [Devenir autodidacte](https://lonerwolf.com/autodidact/)

### Bonus
* La Keynote d'ouverture de Devoxx France : https://www.youtube.com/watch?v=172dKBvh9O8
* De la responsabilité des ingénieurs : https://www.youtube.com/watch?v=jpvMOIVU-Z4
* Video games: The quest for smart dumbness. : https://www.youtube.com/watch?v=Kc8VO97ukB8
* La disruption des langues a commencé. https://www.youtube.com/watch?v=1re8onvMHnE
* TypeScript : dès lundi sur votre App Legacy : https://www.youtube.com/watch?v=r0zxw423gm4
* Pourquoi votre entreprise, à l'instar de Google et Facebook, devrait stocker l'ensemble de son code dans un seul repo ? : https://www.youtube.com/watch?v=7Dfes-qJQ54
* Le Streaming d'API : pourquoi et comment transformer vos APIs statiques en données temps réel ? : https://www.youtube.com/watch?v=MmVRkkZ7qHk
* :heart: Optimiser les performances d'une webapp : https://www.youtube.com/watch?v=9PRPPJFaF_o
* Node.js comme les grands : https://www.youtube.com/watch?v=RIRB2AFrPV8
* Mixité dans le monde des webcomponents : https://www.youtube.com/watch?v=izBshf4DawQ
* Mode offline : Notre application mobile fonctionne au niveau -5 d’un parking : https://www.youtube.com/watch?v=LBYVd-mVMq0
* Vue.js, à l'ombre des géants : https://www.youtube.com/watch?v=OLR3BypLNGI
* Kate CDN: Comment reprendre les derniers km qui nous séparent des internautes ? : https://www.youtube.com/watch?v=avi-lFAwwyA
* À la découverte des Observables : https://www.youtube.com/watch?v=ocgVSQhashY
* L’enfer de l’objet Date JS : https://www.youtube.com/watch?v=CciS6pNw1TA
* Développez des applications web desktop avec Electron de Github : https://www.youtube.com/watch?v=kJIy3vvnmHw
* Statistiques ou vie privée ? Les deux ! : https://www.youtube.com/watch?v=UJbTdWKJwYY
* Introduction à la Philosophie de l'intelligence artificielle : https://www.youtube.com/watch?v=pDPFnywbWDo
* Les interfaces utilisateurs comme fonctions pures du temps : https://www.youtube.com/watch?v=5aCmqwCZtxA
* De bronze à légendaire, comment réussir vos IA de bot : https://www.youtube.com/watch?v=8kBQMQyLHME

* Il y en avait beeeeeaaaaucoup d'autres, je vous laisse cliquer sur le détail de jeudi ou vendredi ici : http://cfp.devoxx.fr/2017/index.html
* Et la chaine youtube est juste là : https://www.youtube.com/channel/UCsVPQfo5RZErDL41LoWvk0A