# Semaine 19
## Objectif
* Retrouver la programmation objet
* Appliquer avec PHP

## Lundi
### Présentations de la semaine : Chaque notion abordée cette semaine devra être présentée
#### Sujets : 
*  Mardi : Design patterns : Clément
* Mercredi : ORM : Philippe
* Jeudi : SOLID : Guillaume
* Vendredi : procédures stockées : Vanessa

![POO](https://media.giphy.com/media/xT0BKmlssbs8Efrt60/giphy.gif)

## Programmation orientation objet

Piqûre de rappel : Révisions sur le vocabulaire propre à la programmation orientée objet. 

#### La POO :

La POO est un paradigme de programmation informatique.
[Définition](http://www.depannetonpc.net/lexique/lire_56_programmation-orientee-objet.html)


#### Classes, instances et objets : 
[définition et découverte](https://www.pierre-giraud.com/php-mysql/cours-complet/php-poo-classes-objets.php)


### Créer et manipuler des objets
### Les relations des objets

Étant donné qu’en POO les objets logiciels interagissent entre eux, il y a donc des relations entre les classes.
On distingue quatre types de relations durables 

* [Association](http://tvaira.free.fr/bts-sn/poo-c++/cours-poo-c++/cours-bases-poo-4.pdf)


* [Agrégation](http://tvaira.free.fr/bts-sn/poo-c++/cours-poo-c++/cours-bases-poo-4.pdf)

* [Composition](http://tvaira.free.fr/bts-sn/poo-c++/cours-poo-c++/cours-bases-poo-4.pdf)
 
* [Héritage](http://tvaira.free.fr/bts-sn/poo-c++/cours-poo-c++/cours-bases-poo-4.pdf)


* [Il existe une relation temporaire : la dépendance](http://tvaira.free.fr/bts-sn/poo-c++/cours-poo-c++/cours-bases-poo-4.pdf)

#### Instance et intanciation

   Une instance, c'est tout simplement le résultat d'une instanciation. Une instanciation, c'est le fait d'instancier une classe. Instancier une classe, c'est se servir d'une classe afin qu'elle nous crée un objet. En gros, une instance est un objet.
Une instance est une représentation particulière d'une classe.
Lorsque l'on crée un objet, on réalise ce que l'on appelle une « instance de la classe ». C'est à dire que du moule, on en extrait un nouvel objet qui dispose de ses attributs et de ses méthodes. L'objet ainsi créé aura pour type le nom de la classe.

#### Le principe d'encapsulation

L'un des gros avantages de la POO est que l'on peut masquer le code à l'utilisateur (l'utilisateur est ici celui qui se servira de la classe, pas celui qui chargera la page depuis son navigateur).
[pourquoi c'est important](https://www.pierre-giraud.com/php-mysql/cours-complet/php-poo-encapsulation.php)

#### Le constructeur
En programmation orientée objet, vous entendrez souvent parler de « constructeur ».
Un constructeur est en fait une méthode qui va nous permettre de rendre notre classe immédiatement opérationnelle et utilisable en définissant des propriétés dès qu’un utilisateur va vouloir créer une nouvelle instance de cette classe.
[Pour mieux comprendre](http://php.net/manual/fr/pdo.construct.php)

[Comment créer un constructeur](https://www.pierre-giraud.com/php-mysql/cours-complet/php-poo-constructeur.php)


```
<?php
class NomDeMaClasse
{
  // Attributs>
  // Constantes
  // Méthodes
}
 ``` 


       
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
* [La  version facile](https://github.com/SimplonTlse02/php-strutils) #### Devra être impérativement traité en TDD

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
* Reprendre [l'exercice des randonnées à la Réunion](https://github.com/simplonco/php-training-mysql) et le refaire en utilisant l'ORM.

## Jeudi 
### Randori (PHP)  
Write a program that will convert a trinary number, represented as a string (e.g. '102012'), to its decimal equivalent using first principles.  
[More info](https://github.com/simplonco/php-trinary)

### MasterClass Symfony : Allan
* [Les slides](https://slides.com/ldevernay/master-class-symfony)

## Vendredi
### Présentations libres : Quelques idées : 
* Hacker.io
* Users story mapping (Marion)
* Selenium 
* Mavo.io
* Regex
* Netlify
* ORM


## On n'oublie pas pour autant le reste : 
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