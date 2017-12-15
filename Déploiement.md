Le processus de déploiement de son application peut paraître déroutant au premier regard. Ce document vous présente deux façons de déployer, plus ou moins facilement, votre application sur un serveur distant. Notez que ces processus partagent des étapes très similaires à [[l'installation locale de Laravel|Installation Laravel et Mise en place]].

# Prérequis généraux
Quelques prérequis sur le serveur sont nécessaires au bon déploiement de l'application. Vérifiez d'abord que les éléments suivants sont installés :

1. Git avec la commande :  `git --version`
2. Composer avec la commande : `composer --help`
3. NodeJS avec la commande : `nodejs -v`
4. NPM avec la commande: `npm -v`

# Déploiement manuel
La première façon de déployer le serveur est de façon "manuelle". Ce n'est pas la meilleure des techniques, ni la plus élégante, mais elle devrait marcher à tous les coups ! Si vous souhaitez quelque chose de plus automatisé, jetez un oeil au chapitre suivant.

## Déploiement initial

Premièrement, placez-vous à la racine du serveur web :

    cd www

Puis téléchargez le projet à partir de Github avec la commande :

    git clone https://github.com/HE-Arc/Persona.git

Déplacez-vous dans le projet crée et modifiez les droits d'accès des dossiers `bootstrap/cache` et `storage` pour que le serveur puisse les modifier :

    cd Persona
    sudo chown -R user:user /var/www/Persona
    sudo chmod -R 775 /var/www/Persona/bootstrap/cache
    sudo chmod -R 775 /var/www/Persona/storage

Initialisez Composer avec les commandes suivantes :

    composer install --no-dev
    composer update --no-dev

Renommez le fichier d'environnement d'exemple et générez une clé :

    cp .env.example .env
    php artisan key:generate

### Modifications de fichiers à la main

Il est temps de modifier quelques fichiers à la main !

Tout d'abord, il nous faut changer quelques variables dans le fichier `.env` fraîchement créé. On peut notamment penser à `APP_NAME` et à `APP_ENV`, cette dernière peut être passée en `production`. Renseignez ici aussi les identifiants Pusher en complétant les variables`BROADCAST_DRIVER`, `PUSHER_APP_ID`, `PUSHER_APP_KEY` et `PUSHER_APP_SECRET`.

La base de données est spécifiée dans le fichier se trouvant dans le dossier `config/database.php`, on ne passe donc pas par le fichier `.env` pour renseigner l'accès à la base de données. Dans ce fichier, ajoutez :

    // ...
    'mysql' => [
        'driver' => 'mysql',
        'host' => env('MYSQL_HOST', env('DB_HOST', 'localhost')),
        'port' => env('MYSQL_PORT', env('DB_PORT', '3306')),
        'database' => env('GROUPNAME', env('DB_DATABASE', 'forge')),
        'username' => env('GROUPNAME', env('DB_USERNAME', 'forge')),
        'password' => env('PASSWORD', env('DB_PASSWORD', '')),
        'charset' => 'utf8mb4',
        'collation' => 'utf8mb4_unicode_ci',
        'prefix' => '',
        'strict' => false
    ],
    // ...

Si votre site est sécurisé (en HTTPS), il vous faudra modifier les paramètres Pusher du fichier `app.js`, notamment la variable `encrypted: true`. La même chose peut être réalisée dans le fichier `config/broadcasting.php`.

### Configuration Nginx

Modifiez le path du serveur Nginx pour afficher la page d'accueil de l'application dans le fichier `~/www/config/nginx.conf` :

    root /www/Persona/public

Puis redemarrez le serveur :

    sudo sv restart nginx

### Migrations

Initialisez les migrations en lancant la commande artisan suivante :

    php artisan migrate

Puis peuplez les tables de la base de données avec :

    php artisan db:seed

### Initialisation du chat

Le chat utilise Laravel Echo avec Pusher. Pour installer ces modules, faîtes les commandes `npm install` suivantes puis buildez en production avec la dernière commande :

    npm install
    npm install vue-resource
    npm install --save laravel-echo pusher-js
    npm run prod

## Mise à jour

Pour mettre à jour le serveur après des modifications concluantes pushées sur Github, faîtes la commande :

    git pull

à la racine du projet. Cette méthode rend inaccessible le serveur pendant la mise à jour, si cela vous pose un problème, jetez un oeil au chapitre suivant !

Il est aussi possible de semi-automatiser le processus de mise à jour avec un script bash basique comme celui-ci :

```bash
#!/bin/bash
set -xe
cd www/Persona
git pull
```

Puis lancez le fichier par SSH au serveur avec la commande :

    ssh mon-serveur < update.sh

# Déploiement avec Laravel Envoy

Si la méthode manuelle vous semble fastidieuse, vous pouvez automatiser pas mal de tâches avec Laravel Envoy. Cette technologie permet de créer plusieurs tâches imbriquées (ce qui permet de différencier un déploiement initial d'un déploiement de mise à jour) et peut éviter de rendre le site inaccessible pensant le déploiement d'une mise à jour. Cependant, elle demande d'avoir un accès au serveur (Linux ou Mac seulement) par SSH.

Pour ce faire :

1. Installez Envoy en utilisant Composer :
	`composer global require laravel/envoy`
2. Ajoutez envoy au Path, sous Windows :
	`C:\Users\myname\AppData\Roaming\Composer\vendor\bin`
3. Créez puis modifiez un fichier `Envoy.blade.php` à la racine du projet.
4. Exécutez la commande : `envoy run mytask`

Pour plus d'informations, visitez [la documentation officielle](https://laravel.com/docs/5.5/envoy) et [ce fichier tout préparé](https://github.com/papertank/envoy-deploy).