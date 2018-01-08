Heroku
===================
Avant de commencer, il est préférable de déjà avoir un repository Git dans lequel le projet se situe. Il est aussi nécessaire de posséder un compte sur heroku.com. Si ce n'est pas le cas, s'inscrire. 
Le tuto présente la procédure d'installation et de déploiement pour un porjet PHP.

----------

### Installer Composer


    $ curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer

### Installer heroku


    $ sudo add-apt-repository "deb https://cli-assets.heroku.com/branches/stable/apt ./"
    $ curl -L https://cli-assets.heroku.com/apt/release.key | sudo apt-key add -
    $ sudo apt-get update
    $ sudo apt-get install heroku

> ** :pencil2: Note:**

> Pour vérifer qu'heroku est bien installé il suffit de taper la commande suivante : 
	> `$ heroku --version`

### Se connecter à heroku

    $ heroku login

> ** :pencil2: Note:**

> Il est possible de créer une clé SSH en tapant la commande suivant
	> `$ heroku keys:add`

### Créer un remote au repository Git du projet déjà existant 

    $ heroku git:remote -a php-siteperso-exercice
    


----------

Lorsque les étapes précédentes sont réalisées, tout devrait être en place pour passer aux étapes suivantes afin déployer votre site PHP.

### Créer un fichier composer.json

À la racine du projet, créer un fichier composer.json contenant des acolades vides : `{ }`. L'enregistrer et le pusher sur votre repository Git.


### Push sur le remote heroku

    $ git push heroku master

> ** :pencil2: Note:**

> Si le site possède un dossier public contenant l’index, le css, etc, créer un fichier « Procfile » à la racine du projet. Attention, il ne possède pas d’extension. Y écrire : 
	> ` web: vendor/bin/heroku-php-apache2 public/`