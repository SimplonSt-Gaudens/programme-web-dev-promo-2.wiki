Pré-requis
===================
Les pré-requis sur votre machine pour déployer un projet PHP Laravel depuis un repo Github sont :
- PHP
- Composer [https://getcomposer.org/](https://getcomposer.org/)
- Git
- Github
- Compte Heroku [http://heroku.com](http://heroku.com)

----------

### Installer Heroku CLI et PostGreSql
    $ npm install -g heroku-cli
    $ sudo apt-get install postgresql


### Configurer le projet Laravel
- Modifier le fichier "database.php" dans le dossier "config" en configurant la ligne 'default':
    `'default' => env('DB_CONNECTION', 'pgsql'),`

- Créer un fichier "Procfile" à la racine du projet:
    `web: vendor/bin/heroku-php-apache2 public/`


### Se connecter à Heroku depuis le terminal à la racine du projet
    $ heroku login


### Créer un projet remote sur Heroku 
    $ heroku create --app nom-du-projet

Sur le dashboard Heroku doit apparaître votre projet créé [https://dashboard.heroku.com/apps](https://dashboard.heroku.com/apps).
- Cliquer sur le projet et aller dans l'onglet "Deploy".
- Cliquer sur "Connect to Github".
- Sélectionner votre projet sur Github en recherchant le nom du repo.
- Cliquer sur "Enable automatic deploys".
- Choisir la branche à déployer et cliquer sur "Deploy branch".
    

### Mettre le conteneur à l'échelle (limite gratuite 1 seul dyno web)
    $ heroku ps:scale web=1


### Ajouter une base de données PostgreSql
    $ heroku addons:create heroku-postgresql:hobby-dev

###### Pour connaître les infos de connexion database:
    $ heroku config
    
- Cela donnera en retour les infos sous la forme:        `DATABASE_URL:postgres://erkzefgphjmkyx:c734186548093ef987ed83f01ef3d7885cdbafc1fc0379713809281c3bb0e60f@ec2-184-73-167-43.compute-1.amazonaws.com:5432/d8rtr5dppc4hd1`

- Correspondance:
    `{DB_CONNECTION}://{DB_USERNAME}:{DB_PASSWORD}@{DB_HOST}:{DB_PORT}/{DB_DATABASE}`

###### Pour générer la clé de connexion database:
    $ heroku run php artisan key:generate --show

- Cela donnera en retour l'info sous la forme:
     `base64:3LXTBB5F1gvi/GG1fopbqmg+O4NnDj7D7FEGRnuzn5Y=`


### Configurer les informations de connexion
###### Ligne de commande sous la forme:
     $ heroku config:set {nom de la variable}={valeur}

###### Lignes de commande nécessaires en reprenant l'exemple précédent:
    $ heroku config:set APP_DEBUG=true
    $ heroku config:set APP_KEY=base64:3LXTBB5F1gvi/GG1fopbqmg+O4NnDj7D7FEGRnuzn5Y=
    $ heroku config:set DB_CONNECTION=postgres
    $ heroku config:set DB_USERNAME=erkzefgphjmkyx
    $ heroku config:set DB_PASSWORD=c734186548093ef987ed83f01ef3d7885cdbafc1fc0379713809281c3bb0e60f
    $ heroku config:set DB_HOST=ec2-184-73-167-43.compute-1.amazonaws.com
    $ heroku config:set DB_PORT=5432
    $ heroku config:set DB_DATABASE=d8rtr5dppc4hd1

- Sur le dashboard Heroku de votre projet, cliquer sur l'onglet "Settings" puis sur "Reveal Config Vars"
Les configurations effectuées précédemment doivent apparaître.


### Migration de la base de données
    $ heroku run php artisan migrate
    $ heroku run php artisan db:seed


### Ouvrir le projet déployé
    $ heroku open


----------

Enjoy!