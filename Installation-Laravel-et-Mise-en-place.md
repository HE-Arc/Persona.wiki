# Installation de Laravel

L'installation de _Laravel_ n'est pas triviale et demande un certain nombre d'étapes à réaliser dans l'ordre afin d'avoir un projet fonctionnel.

## Installation et configuration de WampServer

[Téléchargez _WampServer_](http://www.wampserver.com/) et vérifiez à:
* ne pas avoir une ancienne version installée. Si c'est le cas, veillez à sauver vos projets dans un dossier tiers et désinstallez l'ancienne version. Puis supprimez le dossier _Wamp_.
* installez [Visual Studio](https://www.visualstudio.com/fr/) afin d'avoir VC.
* lancez l’exécutable en mode administrateur (clic droit sur l’exécutable puis choisir "exécuter en tant qu’administrateur").

Une fois l'installation terminée, il faut changer les paramètres afin d'utiliser la dernière version de _PHP_ et _MySQL_. Pour cela, cliquez sur l'icône _WampServer_ et naviguez comme illustré sur l'exemple ci-dessous afin de choisir la version la plus récente.

Si d'autres configurations vous ont échappé telles que le navigateur ou l'éditeur par défaut, il est possible de modifier le fichier _wampmanager.conf_ à la racine du dossier _wamp_.

![illustration du choix de la version php](https://user-images.githubusercontent.com/26296277/33134004-db4ce716-cf9e-11e7-963b-9ebebded7229.png)

Faites de même avec _MySQL_.

### PHP

Il faut encore ajouter la commande _php.exe_ au _Path_. Pour cela, commencez par localiser la commande _php.exe_ se trouvant dans le répertoire d'installation de _WampServer_ (p.ex. D:\wamp64\bin\php\php7.1.9). Ensuite, accédez aux propriétés système avancées en appuyant sur la _touche Windows + R_ et tapez "SystemPropertiesAdvanced.exe" puis allez dans _variable d'environnement_. Ajoutez le chemin pour le _Path_ utilisateur et système.

## Installation de Composer

[Téléchargez Composer](https://getcomposer.org/download/), lancez l’installeur et suivez les instructions d'installation. Comme nous avons ajouté la commande _php.exe_ au _Path_, l'installeur devrait proposer automatiquement l'utilisation de celle-ci. Si ce n'est pas le cas, "browsez" jusqu'à la commande localisée dans le chapitre précédent. L'installeur ajoute la commande _composer_ de lui-même dans le _Path_.

## Installation git

[Téléchargez Git](https://git-for-windows.github.io/) et suivez les instructions d'installation. Choisissez l'option "use Git from Windows Commande Prompt" afin que l'installeur ajoute la commande _git_ au _Path_ de lui-même.

## Installation de Laravel via composer

Maintenant que tous les outils sont installés et utilisables, nous pouvons créer notre premier projet _Laravel_. Pour cela, cliquez sur l'icône _WampServer_ puis sur le dossier _www_. Une fois dans le dossier, faites _SHIFT + Clic droit_ et cliquez sur "Ouvrir une fenêtre de commande ici". Dans cette fenêtre, tapez la commande suivante :

> `composer create-project --prefer-dist laravel/laravel blog`

# Configuration du projet
Maintenant que _Laravel_ est fonctionnel, nous pouvons cloner puis configurer le projet _Persona_ afin de pouvoir l'utiliser.

## Clonage du Git

Il faut tout d'abord cloner le projet _Persona_ sur sa machine depuis le git. Pour cela il existe deux manières de procéder.
<hr/>

**Git bash**

Ouvrir une invite de commande git dans le dossier ou vous voulez cloner le git en faisant un _clic droit_. Ensuite, lancez la commande suivante.

> `git clone https://github.com/HE-Arc/Persona.git`
<hr/>

**GitHub Desktop**

Ouvrir _GitHub Desktop_ et ajouter un _dépôt (repository)_ en choisissant l'option _clone repository_. Entrez ensuite le lien (https://github.com/HE-Arc/Persona.git) du _dépôt Git_ et le dossier de destination dans l'onglet _URL_.

Le projet est maintenant cloné, mais il faut encore mettre à jour les dépendances en utilisant _composer_.
<hr/>

> `composer install`

<span style="color:grey">
<b>Note:</b> la commande reste la même si c'est la première fois que vous l'utilisez ou si le projet contient déjà les fichiers utiles (<i>composer-lock</i> et <i>composer.json</i> liste des dépendances). <i>Composer</i> vérifie si ces fichiers existent et réagi en fonction.
</span>

## Configuration des fichiers

À la racine du projet se trouve un fichier _.env.exemple_. Utlisez une invite de commande pour le copier et changer son nom en _.env_. Cette partie est nécessaire, car le fichier _.env_ n'est pas versionné, du fait qu'il possède des informations sensibles comme l'accès à la base de données.

Avec l'invite de commande _Windows_:

>`xcopy .env.example .env`

Avec _GitBash_:

>`cp .env.example .env`

Ensuite ouvrez le fichier _.env_ avec par exemple _Notepad++_ afin de le modifier comme l'exemple ci-dessous.

![illustration des changements à apporter au _.env_](
https://user-images.githubusercontent.com/26296277/33323687-95330c84-d44d-11e7-84a8-6e7fe12cc527.JPG)

<span style="color:grey">
<b>Note:</b> les champs renseignés par des étoiles doivent être rempli par vos données, celles-ci étant sensibles. Les valeurs des autres champs peuvent également changer selon vos données. Par exemple le nom de la base de données peut varier.
</span>

## Base de données

Créez une nouvelle base de données en choisissant l'une des manières ci-dessous.
<hr/>

**invite de commande Windows**

Il faut d'abord s'assurer d'avoir la commande _mysql_ dans le _Path_. Si ce n'est pas le cas, localisez la commande et ajoutez le chemin dans la variable d'environnement. Une fois ceci fait lancer la commande ci-dessous.

>`mysql -u root -p`

<span style="color:grey">
<b>Note:</b> le mot de passe par défaut est vide ("").
</span>
<p></p>

Vous pouvez ensuite créer une nouvelle base de données.

>`create database <nom de la table>`

<span style="color:grey">
<b>Note:</b> le nom de la base de données dans le fichier _.env_ doit correspondre à celui donné à la commande _create database_.
</span>
<p></p>
<hr/>

**phpMyAdmin**

Un autre moyen de créer une base de données de manière graphique est d'utiliser _phpMyAdmin_. Pour cela:

- Accédez à l'icône _Wamp_ et cliquez sur _phpMyAdmin_.
- Cliquez sur "Nouvelle base de données".
- Donnez un nom à celle-ci et choisissez "utf8mb4_general_ci" comme entrelacement.

![exemple de création d'une nouvelle base de données](https://user-images.githubusercontent.com/26296277/33328875-71d724a6-d45b-11e7-970f-70c97784dd74.JPG)

<hr/>

Une fois la base de données créée, retournez dans l'invite de commande Windows et après avoir quitté la commande _mysql_ lancez la commande suivante.

>`php artisan migrate`

Celle-ci permet de créer toutes les tables dans la base de données selon les modèles existant dans votre projet.

## Installation de Node.js

[Téléchargez Node.js](https://nodejs.org/en/download/) et suivez les instructions. Veillez à tout cocher lorsque l'installeur vous demande de choisir des composants (cela permet l'ajout automatique de la commande dans le _Path_).

Ouvrez une invite de commande à la racine du projet _Persona_ et lancez l'installation des dépendances.

>`npm install`

>`npm install --save-dev laravel-echo pusher-js`

Puis une fois terminé lancez la commande ci-dessous.

>`npm run dev`

## Fin de l'installation et de la configuration du projet

Une fois toutes les étapes ci-dessus effectuées essayez d'accéder à la page d'accueil du projet ne tapant l'_URL_ suivante.

>`http://localhost/Persona/public/index.php/login#`

<span style="color:grey">
<b>Note:</b> l'<i>URL</i> peut varier selon le dossier source et celui où se trouve le projet.
</span>  
<p><p/>

Les prochains chapitres du document traitent plutôt de l'implémentation et fonctionnement du projet.
