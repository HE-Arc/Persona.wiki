# Création des Migrations, Modèles & Controllers
Nous avons utilisé la commande `php artisan` afin de créer et mettre en place les fichiers et leur contenu par défaut.
## Utilisateurs
La commande `php artisan make:auth` permet de mettre en place tous les composants nécessaires pour une gestion utilisateur de base (inscription, login, home, ...). Pour plus d'informations, voir : [Authentication Official Documentation](https://laravel.com/docs/5.5/authentication)
## Autres ressources
La commande `php artisan make:model YourModelName -mcr` permet de créer un nouveau modèle, migration et controller pré-remplis dans votre projet.

Nous avons utilisé cette commande afin de générer nos différentes ressources (Quality, Personality, Country, ...).

# Migrations
Afin de mettre en place la base de données il faut utiliser la commande `php artisan migrate:install`. Il est également possible de remplacer `install` par `refresh` si vous aviez précédemment lancé un `install`. 

Pour plus d'informations sur l'installation, se référer à la section correspondante de ce Wiki.

# Modèle logique
Ci-dessous la structure de la base de données mise en place avec nos fichiers de migrations.
![Schema logique BDD](https://user-images.githubusercontent.com/18008067/33328789-380fea78-d45b-11e7-97bc-3960f0e214a0.PNG)

Nous retrouvons en rouge les tables mises en place automatiquement (`make:auth` et pour la gestion de Laravel) et en bleues les tables créées à partir de nos fichiers de migration.

Les tables `friend_requests` et `user_qualities` sont des tables associatives (relation N - N), la première est utilisée pour la gestion des amitiés entre utilisateurs (en relation réflexive sur la table `users`) et la seconde afin de gérer les qualités (table `qualities`) correspondantes aux utilisateurs. Chaque utilisateur pouvant avoir plusieurs amis ou qualités, et inversement, c'est pourquoi des tables associatives sont nécessaires.

Les autres tables représentent les pays ainsi que les personnalités des utilisateurs. Chaque utilisateur dispose d'un pays et d'une personnalité. Ces relations sont donc représentées avec un lien 1 - N et impliquent une clé étrangère dans la table `users`.

# Seeding
Nous avons mis en place un système de seeding afin de pouvoir remplir la base de données de manière rapide et avec des données tangibles. Ce système repose sur la bibliothèque [Faker](https://github.com/fzaninotto/Faker) et l'implémentation se trouve dans les fichiers suivants : _Persona/database/seeds/_

Lancer `php artisan db:seed` permet de remplir grâces à des scripts SQL les tables `countries`, `personalities` et `qualities`, mais également de générer 50 utilisateurs avec des données tangibles. En plus d'être très complets, les utilisateurs vont aussi créer des requêtes d'amitiés et devenir amis avec d'autres utilisateurs déjà présents ou venant d'être ajoutés par le script.

Cette génération permet de tester le projet avec des données réelles équivalentes à celle de vrais utilisateurs inscrits.

La génération des utilisateurs est paramétrable en modifiant les taux directement dans le fichier _Persona/database/seeds/UsersTableSeeder.php_.

