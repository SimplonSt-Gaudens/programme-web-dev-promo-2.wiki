# Semaine 15
## Objectifs
* Découvrir PHP
* Réaliser ses premiers projets en PHP
* Rendre tous les exercices proposés avant dimanche minuit

## Lundi 
### Présentation des projets
### Choisir les présentations de vendredi
### Les bases de PHP
#### Origine  

* PHP, Rasmus Ledorf, 1995
* Python, Guido Von Rossum, 1991
* Ruby, Yukihiro Matsumoto "Matz", 1995  

Conçu pour le développement web, peut être aussi utilisé pour des applications en CLI.  

#### Part de marché  

* 2010 | 73 %
* 2013 | 79 %
* 2016 | 82 %  

#### En bref  
* Pas de typage
* Les variables s'écrivent avec un $ au début
* Les instructions se terminent avec un ;
* Les fichiers portent l'extension .php et le code s'exécute entre les balises <?php ET ?
>
* La concaténation se fait avec un point

```<?php
$foo = "bar";
$fruit = 'pommes';
$pommes = $fruit . ' granny';
$total = 8;
echo "J'ai mangé $total $pommes"
// va afficher : J'ai mangé 8 pommes granny
/* Ceci est un commentaire
multi­ligne
*/  
```

#### Debug

Pour débugger le contenu d'une variable, on utilise la fonction var_dump ( echo ne marche
pas avec un tableau)  

```
<?php
$fruits = array('orange','pomme','poire');
var_dump($fruits);
/*affichera :
array(3) {
[0]=> string(6) "orange"
[1]=> string(5) "pomme"
[2]=> string(5) "poire"
}
*/   
```

#### PHP et HTML
On peut insérer du php dans un fichier html (à condition qu'il porte l'extension .php)  

```<div>
<h1><?php echo myfunc("PHP is awesome") ?></h1>
</div>  
```


Intégrer un autre fichier est facile !  

* header.php  

```  
<html>
<head>
<title><?php echo $pageTitle; ?></title>
<link src="style.css" />
</head>
<body>   
```  

* home.php  

```  
<?php
$pageTitle = "Welcome home !";
include "header.php";
?>
<h1>Welcome to my awesome Site</h1>
<p>Bla bla bla</p>
<?php include "footer.php";   
```

#### GET et POST
Si on accède à l'url http://localhost:8000/index.php?page=home&foo=bar, un tableau
géré automatiquement par le moteur de PHP créera le tableau 


```  
$_GET
echo $_GET['page']; // affichera home  
```  

Pour un formulaire, on utilisera la superglobale $_POST où l'indice du tableau est la valeur de l'attribut name. 

* formulaire.html

```
<form action="/save.php" method="post">
<input name="username" />
</form>
```  

* save.php

```  
echo $_POST['username'];  
```  

#### Isset
Pour vérifier l'existence d'une variable ou d'un élément de tableau.  

```  
if(isset($pomme)) {
echo 'la variable $pomme existe et vaut : ' . $pomme;
}
if(!isset($_GET['foo'])) {
echo 'le querystring ne contient pas foo';
}
```   

#### Serveur
Pour lancer le serveur, utiliser le serveur interne du moteur PHP (dev only!)
```  
php ­S 0.0.0.0:8000 ­t public 
```   

### Liens 
* Comme d'habitude, Codecademy est votre ami.
* [Tout PHP en une page](https://learnxinyminutes.com/docs/php/)
* [Le support de Boulogne](https://github.com/simplonco/php-training/blob/master/courses/Tutoriel%20PHP%20-%20Introduction.pdf)
* [PHP the right way](http://www.phptherightway.com/)
* [Doc officielle](http://php.net/manual/en/index.php)
* [Awesome PHP](https://github.com/ziadoz/awesome-php)
* [PHPStorm, un IDE pour PHP](https://www.jetbrains.com/phpstorm/)

### Exercices
* [Attention, un exercice peut en cacher un autre et un autre et...](https://github.com/SimplonTlse02/php-exercise)
* **ATTENTION : gardez-vous le TP des exos Date pour plus tard.**

## Mardi
### Kata (PHP)
Créez une fonction qui indique si un entier est pair ou impair.

### Exercice
[Site perso](https://github.com/SimplonTlse02/php-siteperso)

## Mercredi
### Révisions

## Jeudi
### Randori (PHP)
Créez une fonction qui renvoie la somme de tous les entiers positifs du tableau.

```
[1,-4,7,12] => 1 + 7 + 12 = 20
```  

### Un dernier exercice pour la route
[Traiter un fichier .csv](https://github.com/SimplonSt-Gaudens/php-composing)

## Vendredi
### Hour of Code   
9h, école des Caussades, classe de CM1 : 
* Allan
* Kevin
* Carole
* Julien

### Présentations
* David : Grav
* Julien : python
* Odile : SemVer

### Cookies
* https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies
* http://www.faqs.org/rfcs/rfc6265.html


#### Liens
* [PHP pour les nuls](https://www.youtube.com/playlist?list=PLbLDQI0AILjIKXJLwu8X9SfhmklWpVhUz)



## Liens 
### Un peu d'ES6 pour la route   
* [Babel et ES6](https://davidwalsh.name/es2015-babel)
* [Babel chez Simplon Toulouse](https://github.com/SimplonTlse02/programme-dev-web/tree/master/2016-12-19_semaine-16/babel-cli)
* [Comprendre ES6](https://leanpub.com/understandinges6/read)
* [Les étapes pour apprendre ES6](https://bytearcher.com/articles/roadmap-for-learning-javascript-language/)
* [Les promesses en images](http://kosamari.com/notes/the-promise-of-a-burger-party)
* [Les mauvais côtés d'ES5 corrigés par ES6](https://medium.freecodecamp.com/5-javascript-bad-parts-that-are-fixed-in-es6-c7c45d44fd81#.8bw21iwwu)
* [Babel nous apprend ES6](https://babeljs.io/learn-es2015/)
* [ES6 chez Simplon Toulouse](https://github.com/SimplonTlse02/programme-dev-web/wiki/assets/2016-12-19_es6_v02.pdf)
* [Dites "au revoir" aux boucles](http://jrsinclair.com/articles/2017/javascript-without-loops/)
* **[Un exercice pour la route. Envoyez et je corrigerai](https://github.com/SimplonTlse02/programme-dev-web/tree/master/2016-12-19_semaine-16/hello-xmas)**
* [L'exercice de la Master Class](https://github.com/jordanlefort/mc-es6)

### Web
* [Publier une page Web en envoyant un simple mail](http://www.publishthis.email/)
* [Une bonne alternative à gh-pages](http://surge.sh/)

### Misc
* [Les probas en images](http://students.brown.edu/seeing-theory/index.html) 
* [Les joies du recrutement](http://www.mattfriz.com/#/outbursts/tech-interview-torture-chamber)
* [Illusions](http://www.ritsumei.ac.jp/~akitaoka/index-e.html)
* [Vous aimiez Gulp? Regardez Brunch!](http://brunch.io/)
* [Trouver un boulot qui nous plaît](https://billmei.net/blog/silicon-valley-job-search)
* [Dev RoadMap 2017](https://github.com/kamranahmedse/developer-roadmap)

### Exploration
* git : help.autocorrect