# Semaine 17
## Objectif
* Retrouver PHP
* Reviser les bases de données
* Faire fonctionner les deux ensemble

## Mardi
### Kata (PHP) : Raindrops   
[C'est parti!](https://github.com/simplonco/php-raindrops)

### Choisir les présentations de vendredi

### Langages, stockage des données, base de données. 
Jusque-là, pour stocker des données, vous utilisiez le filestorage (JSON, XML) et le localstorage du navigateur. Mais rappelez-vous vous avez également déjà explorer l'intéraction entre Node et les diverses bases de données (Mongo, Sqlite...)  
Nous allons voir maintenant comment faire intéragir PHP avec les bases de données.
   
![Waoh](https://media.giphy.com/media/NSOvBQd5CBZxS/giphy.gif)  

### Révision des bases de données

Comme déjà vu précédemment, en résumé, une base de données est généralement propre à une application.
Dedans, vous trouverez des tables.  
Chaque table correspond généralement à un type d'objet.  
Dans chaque table vous trouverez 
* des colonnes qui correspondent chacune à une propriété de cet objet.
* des lignes qui correspondent chacune à un objet.  

Afin d'identifier de manière unique un objet, chaque ligne a une clé qui permet de le retrouver facilement, et de le distinguer des autres objets. 
Pour manipuler une base de données, on utilise un langage spécifique : SQL ou l'un de ses dérivés.   
Il en existe d'autres mais ce sont les plus utilisés.  

Attention, impossible de revenir en arrière une fois la requête SQL lancée et vous risquez de souvent vous planter au début.


![Oups](https://media.giphy.com/media/A0FGCbbooHe1y/giphy.gif)


* [On commence avec un petit tuto](https://github.com/simplonco/php-training/blob/master/courses/Tutoriel%20MySQL%20-%20Introduction.pdf)
* [Et on continue en ajoutant PHP et les jointures](https://github.com/simplonco/php-pdo-training/blob/master/courses/Tutoriel%20MySQL%20II%20-%20PDO.pdf)

#### Petit lexique
* SQL : Structured Query Language  
* POD : PHP Data Objects 
* CRUD : Create Read Update Delete
* RTFM : ...

### Exercice
* [Les joies du CRUD - partie 1](https://github.com/simplonco/php-exercises-crud1)

### Ressources
On vous parle souvent de PHPMyAdmin, mais je vous invite à regarder MySQLWorkbench : 
* [MySQLWorkbench](https://www.mysql.com/fr/products/workbench/)
* [OC](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql)
* [OC again](https://openclassrooms.com/courses/concevez-votre-site-web-avec-php-et-mysql/lire-des-donnees-2)
* Codecademy et SoloLearn vous proposent de bons tutos, comme d'habitude.
* [Les requêtes SQL](https://www.syncfusion.com/resources/techportal/details/ebooks/SQL_Queries_Succinctly)
* [Installer PHPMyAdmin](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-16-04)
* [Encore un peu d'install sous Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-the-llmp-stack-linux-lighttpd-mysql-and-php-on-ubuntu-12-04)
* [Présentation Simplon Toulouse](https://github.com/SimplonTlse02/prez/blob/master/2017-01_sql-101.pdf)

## Mercredi
### Révisions
### Exercice 
* [Authentification](https://github.com/simplonco/php-challenge-auth)

## Jeudi 
### Randori (PHP) : Difference Of Squares
Find the difference between the sum of the squares and the square of the sums of the first N natural numbers.   

The square of the sum of the first ten natural numbers is:      

(1 + 2 + ... + 10)^2 = 55^2 = 3025   

The sum of the squares of the first ten natural numbers is:       

1^2 + 2^2 + ... + 10^2 = 385    


Hence the difference between the square of the sum of the first ten natural numbers and the sum of the squares is 2640:    

3025 - 385 = 2640   

### Exercice  
* [Les randonnées à la Réunion](https://github.com/simplonco/php-training-mysql) 

## Vendredi
### Présentations


## Liens
### CV
* [Construire son CV en ligne](https://resume-builder.qwilr.com/)
* [Un autre](https://sumry.me/home) 
* [Trouver des professionnels dans un domaine précis](https://www.myjobglasses.com)

### PHP
* [Design patterns](https://github.com/domnikl/DesignPatternsPHP)
* [Composer](https://getcomposer.org/)
* [Packagist](https://packagist.org/)
* [Le mode facile pour PHP/SQL](https://idiorm.readthedocs.io/en/latest/querying.html)
* [Gérez plus facilement les dates avec Carbon](http://carbon.nesbot.com/)
* [PHP Code Examples](http://hotexamples.com/)

### SQL
* [Un Fiddle pour SQL](https://www.db-fiddle.com)
* [Le git des patterns et modèles de BDD](http://dbpatterns.com/)
* [Dessiner de jolis modèles facilement](https://www.quickdatabasediagrams.com)
* [Quelle requête faire?](http://www.webanalytix.fr/quelle-requete-sql-faire/)
* [SQL Workbench](https://www.mysql.com/products/workbench/)
* [Developper tips](https://scene-si.org/2017/04/10/mysql-tips-for-developers)
* [Si PHPAdmin vous embête](http://stackoverflow.com/questions/37879448/mysql-fails-on-mysql-error-1524-hy000-plugin-auth-socket-is-not-loaded)
* [Cheat sheet](http://cse.unl.edu/~sscott/ShowFiles/SQL/CheatSheet/SQLCheatSheet.html)
* [Join](http://www.dofactory.com/sql/join)

### Javascript
* [Une IA imbattable au TicTacToe](https://medium.freecodecamp.com/how-to-make-your-tic-tac-toe-game-unbeatable-by-using-the-minimax-algorithm-9d690bad4b37)
* [Développer une IA pour jouer aux échecs](https://medium.freecodecamp.com/simple-chess-ai-step-by-step-1d55a9266977)
* [Un nouveau tuto très complet pour Phaser](https://hacks.mozilla.org/2017/04/html5-games-workshop-make-a-platformer-game-with-javascript)
* [Twitter Lite](https://blog.twitter.com/2017/introducing-twitter-lite)
* [Prettier code formatter](http://jlongster.com/prettier-1.0)
* [GraphQL](https://medium.freecodecamp.com/so-whats-this-graphql-thing-i-keep-hearing-about-baf4d36c20cf)
* [Typescript chez Slack](https://slack.engineering/typescript-at-slack-a81307fa288d)
* [Un MMORPG avec Phaser](http://www.dynetisgames.com/2017/03/18/phaser-quest/)
* [Les meilleurs moteurs JS pour créer des jeux](http://ourcodeworld.com/articles/read/308/top-15-best-open-source-javascript-game-engines)
* [Framework : GlimmerJS](https://medium.com/@edwards/why-im-excited-about-glimmerjs-3631bd0c95c4)

### HTML/CSS
* [Foundation Building Blocks](http://zurb.com/article/1469/foundation-building-blocks-over-100-compo)
* [Grid layout + postCSS](https://medium.com/@SylvainPV/css-grid-layout-and-postcss-now-kiss-5e35f61a6f00)
* [AR in 10  lines of HTML](https://dev.to/andraconnect/augmented-reality-in-10-lines-of-html)
* [Des icônes simples](https://simpleicons.org)

### Git
* [Config Git](https://blog.scottnonnenberg.com/better-git-configuration)
* [Trouver un bug avec Git](https://dev.to/gonedark/using-git-bisect)

### Design
* [Lessons from a UX Designer](https://medium.com/@hemeon/70ish-life-and-business-lessons-for-designers-9d8c5b9e3476)
* [Bottom navigation](https://blog.prototypr.io/bottom-navigation-interface-fa4bff52065f)
* [Accessibility](https://uxdesign.cc/designing-accessible-products-e8aa79b55ebc)
* [Evolution du design de sites emblématiques](https://medium.com/startup-grind/from-the-internet-archives-the-ancient-design-of-your-favorite-websites-754b345b174b)
* [Prédictions pour le futur de l'UX Design](http://trydesignlab.com/blog/where-ux-design-5-years-predictions)
* [Complete guide to UX Design process](http://www.dtelepathy.com/blog/design/the-complete-product-design-process)
* [Consistency](https://uxplanet.org/design-principle-consistency-6b0cf7e7339f)
* [UI Design Patterns](http://ui-patterns.com/patterns)
* [Signup/login forms](http://mediatemple.net/blog/tips/interesting-takes-log-sign-forms/)
* [Test colors](https://material.io/color)
* [Livres essentiels](https://medium.com/the-year-of-the-looking-glass/books-that-changed-my-perspective-502c25baeeaa)
* [No share buttons on mobile](https://bigmedium.com/ideas/no-mobile-share-buttons.html?utm_term=0_df65b6d7c8-8fe1469542-42764681)
* [Look like an awesome UX Designer](https://uxplanet.org/24-ways-to-look-like-an-awesome-ux-designer-c26addab6add)
* [Improve your visual design skills](https://uxdesign.cc/3-ways-to-improve-your-visual-design-skills-fa9dc8e583ff)
* [Understanding color theory](https://en.99designs.fr/blog/tips/the-7-step-guide-to-understanding-color-theory/)

### MISC DEV
* [Le debug, c'est la vie](https://css-tricks.com/debugging-tips-tricks)
* [Free eBooks](http://www.allitebooks.com/)
* [Headless chrome is coming](https://www.chromestatus.com/features/5678767817097216)
* [Scaling is useless](https://jacquesmattheij.com/does-it-scale-who-cares)
* [Electron bad, react-native good](https://josephg.com/blog/electron-is-flash-for-the-desktop/)
* [FAQ PWA](https://javebratt.com/pwa-faq)

### MISC
* [Tout ce qu'il faut pour travailler](http://remotestash.co/)
* [Turing Award](https://news.mit.edu/2017/tim-berners-lee-wins-turing-award-0404)
* [Freelance copywriter](http://getcoleman.com/)
* [Speak the right language](https://latenightcoding.co/the-right-language/)
* [Les créatifs doivent apprendre à coder](http://www.nrj.fr/active/reussir-formation/pourquoi-les-creatifs-doivent-ils-apprendre-a-coder-31267642)
* [Love in the time of cryptography](https://backchannel.com/love-in-the-time-of-cryptography-dd3a74193ffb)
* [Pointing and calling](http://www.atlasobscura.com/articles/pointing-and-calling-japan-trains)
* [Fun at the Unix terminal](http://blog.regehr.org/archives/1483)
* [Education of a developper](https://hackernoon.com/education-of-a-programmer-aaecf2d35312)
* [Reddit's April Fool](https://redditblog.com/2017/04/13/how-we-built-rplace)
* [La vie sans internet](http://www.theminimalists.com/internet)
* [Un script pour archiver son history bash](https://undertitled.com/2017/04/12/historian-because-please-stop-deleting-my-bash-history.html)
* [Travailler 80h par semaine, un mythe bien connu](http://brianknapp.me/programmer-60-80-hour-weeks/)
* [Un gros client peut mettre votre startup en danger](http://www.howardlove.com/dancing-elephants-dangerous/)
* [AutoDraw](https://www.autodraw.com/)
* [Awesome hacking](https://github.com/Hack-with-Github/Awesome-Hacking)
* [Design Sprint Kit](https://designsprintkit.withgoogle.com/)