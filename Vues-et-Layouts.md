# Layouts
Dans ce projet, un seul layout est utilisé (`app.blade.php`) et correspond à l'affichage classique avec la barre de navigation en haut et le contenu centré au-dessous. Toutes les vues (excepté l'accueil non connecté) étendent donc ce layout principal.

Nous avons choisi de subdiviser ce layout en plusieurs parties et d'inclure celle-ci aux endroits nécessaires afin de pouvoir travailler sur des fichier plus petits et donc plus compréhensibles. 

Ainsi nous avons créé :

* `head.blade.php` : Contient le header
* `nav.blade.php` : Contient la partie barre de navigation
* `footer.blade.php` : Contient le footer
* `chatuser.blade.php` : Contient des assignations JS pour l'utilisation du chat

# Vues
Comme précisé plus haut, les vues de ce projet étendent toutes (sauf `welcome.blade.php`) le layout principal `app.blade.php`. Ceci permet d'éviter des répétitions de code inutiles et simplifie le contenu des vues. 

Plusieurs morceaux de codes se répétant souvent comme l'affichage de message flash (`flash_message.blade.php`) ont été séparés dans des fichiers différents afin de pouvoir être inclus dans les vues pour les mêmes raisons qu'indiquées pour l'utilisation des layouts.