# Semaine 21
## Objectifs
* Comprendre les frameworks les plus en vue avec PHP
* Symfony 4/Symfony flex
* Laravel 

### Présentations de la semaine : 
* Mardi : Geoffrey :  GitLab
* Mercredi : Valentin : Docker
* Jeudi : Edmond : Le pattern CQRS
* Vendredi : Sandrine : Le numérique par secteur d'activité
* Plus présentations libres au choix


## Lundi 
### Présentation des projets de la semaine dernière.

(CakePHP, FuelPHP, Zend Framework)

## Projets Symfony et Laravel

L'idée est de travailler en pair programming. Ce sera donc par groupe de deux que vous reprendrez le projet du blog commencé avec la master class d'Allan.

 Pour rappel : 
[le pair programming](http://referentiel.institut-agile.fr/pairing.html)

[Symfony](https://symfony.com/4)

[Symfony/flex](https://symfony.com/doc/current/setup/flex.html)

[Flex et le squelette](https://makina-corpus.com/blog/metier/2018/comment-demarrer-un-projet-symfony-4-en-5-minutes)

[Laravel](https://laravel.com/docs/5.6/installation)

[Laravel VS Symfony 4](https://www.dailyrazor.com/blog/laravel-vs-symfony/)

  Les groupes seront constitués ainsi : 

* Simon R & Valentin : Symfony
* Simon D, David et Geoffrey : Laravel (à vous de vous organisez pour le roulement 😁)
* Vanessa & Edmond : Symfony
* Marion & Clément : Laravel
* Sandrine & Rashid : Symfony
* Guillaume & Philippe Laravel
* Christopher & Julien : Symfony


## Mardi
### Kata (PHP) : Change  
[Instructions](https://github.com/simplonco/php-change)


## Mercredi
### Révisions pour ceux qui veulent.

### Pour les autres : 
### Rappel sur les tests unitaires

#### Ressources
* [Pourquoi?](https://gundars.me/php/unit-testing-php-big-picture/)
* [Petite présentation](https://docs.google.com/presentation/d/1nVD5DP8Mf1GX_1L1_Ww1RhwkOBRHpb-WNDlPKy5n4kk/pub?slide=id.p)
* [Le cas PHPUnit](http://slides.com/johnnorton/be-nice-to-future-you-write-unit-tests-with-phpunit#/)
* [Plein de présentations](https://phpunit.de/presentations.html)


### Rappel sur le TDD   
#### Cycle itératif
* Créer un test sur un (et un seul) aspect du programme
* S'assurer que le test échoue comme prévu
* Ecrire juste assez de code pour que le test passe
* Refactoring jusqu'à ce que le code soit assez simple
* Retour à la première étape

#### Quelques conseils
* Un bug qui apparaît = (au moins) un test unitaire qui manque.
* Attention : tout au long du cycle de vie du projet, veiller à bien créer un test unitaire également en cas de bug!    
* Une modif de code => dérouler à nouveau TOUS les tests unitaires.
* Dans l'idéal, le code de chaque test unitaire permet à lui seul de comprendre à quoi sert celui-ci.

#### Ressources
* [TDD](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
* [Les katas pour apprendre le TDD](http://www.peterprovost.org/blog/2012/05/02/kata-the-only-way-to-learn-tdd)
* [Topo Agile](http://referentiel.institut-agile.fr/tdd.html)
* [Critères pour mesurer la simplicité du code](http://referentiel.institut-agile.fr/simplicite.html)
* [Par l'exemple](http://www.eecs.yorku.ca/course_archive/2003-04/W/3311/sectionM/case_studies/money/KentBeck_TDD_byexample.pdf)
* [Master Class](https://www.youtube.com/watch?v=l8dQr28Y6BU)

### Exercices
* [Calculator](https://github.com/ldevernay/UnitTestCalculator)

#### Nombre mystère 
Il faut deviner le nombre choisi par l'ordinateur
* Choisir un nombre entre 0 et 9
* Le programme dit si le nombre mystère est plus
ou moins
* Après 3 tentatives, la partie est perdue

## En TDD! A rendre avant dimanche minuit


## Jeudi 
### Randori (PHP)
* 1+1 = 2
* 2+7 = 11
* 9+9 = 22
* 40+5 = 55

Réalisez le programme correspondant en TDD.
Attention, le code produit sera testé avec d'autres tests.

### Switch programming ! 

Chaque "duo" Laravel échange avec un autre duo Laravel et reprend par conséquent le travail des copains ! Idem pour les groupes Symfony

## Vendredi
### Présentations


## Liens

### SQL
* [Pourquoi SQL?](http://blog.sqlizer.io/posts/sql-43)
* [Se simplifier la vie avec des vues](https://reflect.io/blog/database-views/)
* [Comprendre les jointures en passant par les maths](https://medium.com/basecs/set-theory-the-method-to-database-madness-5ec4b4f05d79)

### Javascript
* [Arrow functions for beginners](https://hackernoon.com/javascript-arrow-functions-for-beginners-926947fc0cdc)
* ['this' for beginners](https://hackernoon.com/javascript-the-keyword-this-for-beginners-fb5238d99f85)
* [Regular expressions for beginners](https://hackernoon.com/javascript-learn-regular-expressions-for-beginners-bb6107015d91)
* [30j pour maîtriser javascript](https://javascript30.com/)
* [Petit jeu pour maîtriser les boucles en Js](http://play.elevatorsaga.com/)
* [POO en ES6](https://www.sitepoint.com/patterns-object-inheritance-javascript-es2015/)

### HTML/CSS
* [IotaCSS](https://medium.com/iotacss/introducing-iotacss-c2d29d5ff893)
* [MiniCSS](http://minicss.org/)


### Design
* [Une app iOS sans code?](https://medium.com/@suzannexie/introducing-lightwell-365287103ff5)
* [Icons](http://img.icons8.com/)
* [Wireframes](https://medium.muz.li/wireframes-are-dead-why-i-havent-used-wires-in-over-a-year-8027fcce1b3f)
* [Figma](https://www.figma.com/)
* [Mobile navigation patterns](https://blogs.adobe.com/creativecloud/basic-patterns-of-mobile-navigation)

### MISC DEV
* [Security WTF](https://www.troyhunt.com/reckon-youve-seen-some-stupid-security-things-here-hold-my-beer/)
* [Devenir dev web](https://www.theodinproject.com/)
* [Des ressources gratuites et témoignages pour devenir dev FullStack](https://hackernoon.com/100-free-resources-to-learn-full-stack-web-development-5b40e0bdf5f2)
* [Jeu mobile pour apprendre à coder](http://www.hackedapp.com/)
* [Se lancer dans la VR](https://blog.ycombinator.com/how-to-get-into-vr)
* [Liux DIY](https://github.com/MichielDerhaeg/build-linux)
* [Design better data tables](https://uxdesign.cc/design-better-data-tables-4ecc99d23356)
* [Front-end dev](https://alligator.io)

### MISC
* [Stop the standup meeting](http://devteams.at/stop_the_daily_standup_meeting)
* [SEO : Google's algorithm](https://medium.freecodecamp.com/seo-secrets-reverse-engineering-googles-algorithm-92fad4f5a39)
* [**Exprimer son besoin**](https://www.smashingmagazine.com/2017/05/writing-mobile-application-requirements/)