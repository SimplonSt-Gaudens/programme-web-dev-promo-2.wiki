# Semaine 20 : Projets en groupe  
Cette semaine, vous allez à nouveau mener un projet en groupe. 
# Les présentations de la semaine : 
* Mardi : Julien : Selenium 
* Mercredi : Simon R : Mavo.io
* Jeudi  : Simon D : Regex
* Vendredi : Rashid : Netlify

Il s'agit cette fois de créer une plate-forme afin de gérer l'emprunt de films. 

![Movies!](https://media.giphy.com/media/UDjF1zMreMld6/giphy.gif) 

Pour cela, vous allez vous appuyer sur : 
* un framework PHP qui sera attribué à chaque groupe,
* une base de données,
* un fichier JSON pour l'initialisation. 

## Les groupes
* Julien, Clément, Marion, Guillaume et Simon D : [CakePHP](https://www.video2brain.com/fr/formation/les-fondamentaux-de-cakephp)
* Sandrine, Valentin, Geoffrey, Edmond et Philippe : [Laravel](https://www.anthedesign.fr/developpement-web/php-avec-laravel/)
* Vanessa, David, Christopher, Simon R et Rashid : [Symfony](https://openclassrooms.com/fr/courses/3619856-developpez-votre-site-web-avec-le-framework-symfony/3620140-symfony-un-framework-php)
## Avant toute chose : 
# MVC : 
* [Evoluer vers une architecture MVC](https://bpesquet.developpez.com/tutoriels/php/evoluer-architecture-mvc/#) 
* [Méthodologie de développement MVC d'une application PHP](https://tahe.developpez.com/web/php/mvc/?page=page_1)
* [Modèle et ORM](https://www.supinfo.com/articles/single/1750-architecture-mvc-php-1-modeles-orm)


## Gestion de projet  
Point quotidien par mail, répartition des tâches... vous connaissez le topo. 
Plutôt que Trello, utilisez Taïga.

## Installation  
* Allez sur [le répertoire github](https://github.com/ldevernay/PHP_movies) afin de récupérer le fichier films.json que vous connaissez déjà.  
* Extrayez de ce fichier la liste des titres de films.
* Grâce à [l'API OMDB](http://www.omdbapi.com/), récupérez toutes les infos dont vous avez besoin (vous en saurez davantage plus tard).
* Regardez comment installer et utiliser le framework qui vous a été attribué. 

## User Stories
![user stories](https://media.giphy.com/media/nuuS1IlKqd2dq/giphy.gif)
### Internaute
* En tant qu'internaute non-connecté, je dois me connecter pour accéder aux fonctionnalités d'utilisateur ou d'administrateur (y compris la liste des films).   


### Utilisateur
* En tant qu'utilisateur, j'accède à la page d'accueil du site pour consulter la liste des films disponibles.
* En tant qu'utilisateur, je peux trier la liste des films par titre, durée ou année de sortie.
* En tant qu'utilisateur, je peux rechercher un film dans la liste par mot-clé (présent dans le titre ou le résumé de celui-ci).
* En tant qu'utilisateur, je peux filtrer les films de la liste par disponibilité.
* En tant qu'utilisateur, depuis la liste, je peux ajouter un ou plusieurs films à mon panier.
* En tant qu'utilisateur, depuis la liste, je peux accéder à mon panier afin de consulter la liste des films que je veux emprunter.
* En tant qu'utilisateur, depuis mon panier, je peux retourner à la liste des films.
* En tant qu'utilisateur, depuis mon panier, je peux valider ce panier pour emprunter les films. 
* En tant qu'utilisateur, lorsque je valide mon panier, je suis ramené à la liste des films. 
* En tant qu'utilisateur, lorsque je valide mon panier, mon panier est vidé.
* En tant qu'utilisateur, lorsque je valide mon panier, les films empruntés sont affichés sur la liste des films mais indiqués comme empruntés.
* En tant qu'utilisateur, depuis la liste des films, je peux rendre un ou plusieurs films qui sont alors à nouveau disponibles. 

### Administrateur
* En tant qu'administrateur, depuis la liste des films, je peux accéder à l'écran d'ajout des films.
* En tant qu'administrateur, depuis l'écran d'ajout des films, je peux chercher des films via l'API OMDB puis les ajouter à la liste. 
* En tant qu'administrateur, depuis la liste des films, je peux ajouter à l'écran de modification de chaque film. 
* En tant qu'administrateur, depuis l'écran de modification d'un film, je peux modifier tous les champs d'un film sauf le titre. 
* En tant qu'administrateur, depuis la liste des films, je peux supprimer un film. 
* En tant qu'administrateur, lorsque je supprime un film, un écran de confirmation me permet de confirmer ou non mon choix.

# Conseils divers
* Ne faites pas forcément les user stories dans l'ordre.
* Les user stories sont conçues de façon à pouvoir être facilement réparties. 
* Les user stories ne sont pas triées par difficulté ni par ordre d'importance. Essayez de voir dans quel ordre et de quelle façon les prendre en charge pour que le déroulement du projet soit aussi naturel que possible. 


## Liens
### CV
* [Job satisfaction](https://80000hours.org/career-guide/job-satisfaction/)
* [For a better life](https://80000hours.org/career-guide/how-to-be-successful)
* [Become well-connected](http://firstround.com/review/how-to-become-insanely-well-connected/)
* [Free resume templates](https://trendytheme.net/20-best-free-html-resume-templates-to-download/)

### PHP
* [Did you mean...](https://aurbano.eu/blog/2008/05/30/did-you-mean-in-php/)

### SQL
* [GROUP BY](https://periscopedata.com/blog//everything-about-group-by.html)
* [Stored procedures](https://medium.com/@peter.lafferty/mysql-stored-procedures-101-6b4fe230967)
* [Mot de passe perdu?](https://doc.ubuntu-fr.org/mysql)
* [Socket perdu?](https://solidfoundationwebdev.com/blog/posts/how-to-fix-mysql-error-1524-hy000-plugin-auth_socket-is-not-loaded-in-mysql-5-7)

### Javascript
* [TypeScript](https://thenewstack.io/typescript-getting-popular)

### HTML/CSS
* [Grid](http://jonibologna.com/spring-into-css-grid/)
* [Margin, padding, etc](https://www.sitepoint.com/set-css-margins-padding-cool-layout-tricks/)
* [Multicolor backgrounds](https://blog.prototypr.io/css-only-multi-color-backgrounds-4d96a5569a20)
* [Learn CSSGrid](http://griddy.io/)
* [Slides en HTML/CSS](https://webslides.tv)

### Git

### Game

### Design
* [Design for non-designers](https://medium.com/startup-grind/how-to-not-suck-at-design-a-5-minute-guide-for-the-non-designer-291efac43037)
* [**Visual design fundamentals**](https://medium.freecodecamp.com/before-you-can-master-design-you-must-first-master-the-fundamentals-1981a2af1fda)
* [Kerning game](http://type.method.ac/#)
* [Editeur gratuit de SVG en ligne](https://www.vecteezy.com/editor)
* [**Diversity & Design**](https://uxdesign.cc/diversity-and-design/home)
* [Design sprint, concrètement](http://www.dtelepathy.com/blog/design/the-ultimate-and-free-tool-for-facilitating-design-sprints)

### MISC DEV
* [StackOverflow survey](https://stackoverflow.blog/2017/04/19/programming-languages-used-late-night)
* [Des algos basiques avec Python](https://github.com/keon/algorithms)
* [Create your own programming language](https://tomassetti.me/resources-create-programming-languages)
* [Programming concepts](https://thesocietea.org/2014/10/programming-concepts-the-stack-and-the-heap/)
* [Learnable Programming](http://worrydream.com/LearnableProgramming/)
* [Fab404](https://fab404.com/)
* [CodeLabs](https://codelabs.developers.google.com/)
* [Il y a une vie de dev après le boulot](https://www.sitepoint.com/can-9-5-developers-good-developers/)

### MISC
* [Slideshows for hackers](http://jdan.github.io/cleaver/)
* [Age & Tech](https://hbr.org/2017/04/i-joined-airbnb-at-52-and-heres-what-i-learned-about-age-wisdom-and-the-tech-industry)
* [Augmentez votre productivité](https://chrome.google.com/webstore/detail/news-feed-eradicator-for/fjcldmjmjhkklehbacihaiopjklihlgg?hl=en)
* [Freelance.tv](http://freelance.tv/)
* [Discomfort zone](https://medium.com/the-year-of-the-looking-glass/staying-in-the-discomfort-zone-11a2366a5fc1)
* [Adventure Time en CSS](http://minocernota.com/articles/pure_css_game/)
* [Women in Tech](https://uxdesign.cc/overcoming-the-challenges-of-being-a-woman-in-tech-91930375c40f)
* [Creating > consuming](https://medium.com/the-mission/stop-consuming-and-start-creating-9a54c0a47892)