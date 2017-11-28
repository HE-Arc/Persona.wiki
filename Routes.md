# Routes
Les routes représentent le système qui va permettant de rediriger l'utilisateur (traitements, vues, etc) selon l'url qu'il souhaite consulter.

Le fichier regroupant les routes se trouve dans _Persona/routes/web.php_. Celui-ci liste toutes les routes du projet et comment elles seront traitées par Laravel. Chacune des routes que nous avons mises en place dispose de son propre nom afin de pouvoir être utilisée simplement au sein du code.

Une partie de ces routes a été générée automatiquement lors de la commande `make:auth`, celles-ci regroupent tout ce qui est en lien avec la gestion de l'utilisateur (login, logout, register, password reset, etc.)

Voici une partie des routes mises en place par nos soins : 

* `/` : Renvoie sur l'accueil du site ou la page d'accueil d'utilisateur selon s'il l'utilisateur est connecté ou non
* `/home` : Page d'accueil utilisateur connecté
* `/user/{user_alias}` : Permet d'accéder au profil d'un utilisateur
* `/user/{user_alias}/friendrequests` : Permet de gérer les requêtes d'amis de l'utilisateur connecté
* `/user/{user_alias}/friends` : Permet de gérer les amitiés de l'utilisateur connecté
* `/chat` : Permet d'accéder à la page de chat si l'utilisateur est connecté

D'autres routes comme `/user/{user_alias}/add` servent à effectuer des traitements, par exemple ici, lancer une requête d'amitié vers l'utilisateur indiqué. Celles-ci servent principalement à la gestion des requêtes d'amitiés, l'édition de profil ou aux recherches d'utilisateurs.

