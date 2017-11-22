# Installation de Laravel
L'installation de _Laravel_ n'est pas trivial et demande un certain nombre d'étapes à réaliser dans l'ordre afin d'avoir un projet fonctionnel

## installation et configuration de WampServer
[Téléchargez _WampServer_](http://www.wampserver.com/) et vérifiez à:
* ne pas avoir une ancienne version installé. Si c'est le cas veillez à sauver vos projets dans un dossiers tière et désinstaller l'ancienne version. Puis supprimer le dossier _Wamp_.
* installez [Visual Studio](https://www.visualstudio.com/fr/) afin d'avoir VC.
* lancez l’exécutable en mode administrateur (clique droit sur l’exécutable puis choisir "exécuté en temps qu’administrateur).

Une fois l'installation il faut changer les paramètres afin d'utiliser la dernière version de _PHP_ et _MySQL_. Puis cela cliqué sur l'icon _WampServer_ et naviguez comme illustré sur l'exemple ci-dessous afin de choisir la version la plus récente.

Si d'autres configurations vous on échappés tel que le navigateur ou l'éditeur par défaut il est possible de modifier le fichier _wampmanager.conf_ à la racine du dossier _wamp_.

![illustration du choix de la version php](https://user-images.githubusercontent.com/26296277/33134004-db4ce716-cf9e-11e7-963b-9ebebded7229.png)

Faite de même avec _MySQL_.

### PHP
Il faut encore ajouter la commande _php.exe_ au _Path_. Pour cela commencez par localiser la commande _php.exe_ se trouvant dans le répértoir d'installation de _WampServer_ (p.ex. D:\wamp64\bin\php\php7.1.9). Ensuite accédez au propriétés sytème avancés en appuyant sur la _touche Windows + R_ et tapez "SystemPropertiesAdvanced.exe" puis aller dans _variable d'environnement_. Ajoutez le chemin pour le _Path_ utilisateur et système.

## Installation de Composer
[Téléchargez Composer](https://getcomposer.org/download/), lancez l’installeur et suivez les instructions d'installation. Comme nous avons ajouté la commande _php.exe_ au _Path_ l'installeur devrait proposé automatiquement l'utilisation de celle-ci. Si ce n'est pas le cas "browsez" jusqu'à la commande localisé dans le chapitre précédant. L'installeur ajout la commande _composer_ de lui même dans le _Path_.

## Installation git
[Téléchargez Git](https://git-for-windows.github.io/) et suivez les instructions d'installation. Choisissez l'option "use Git from Windows Commande Prompt" afin que l'installeur ajout la commande _git_ au _Path_ de lui même.

## Installation de Laravel via composer
Maintenant que tous les outils sont installés et utilisables nous pouvons créer notre premier projet _Laravel_. Pour cela cliquez sur l'icon _WampServer_ puis sur le dossier _www_. Une fois dans le dossier faite _SHIFT + Clic droit_ et cliquez sur "Ouvrir une fenêtre de commande ici". Dans cette fenêtre tapez la commande suivante:
> composer create-project --prefer-dist laravel/laravel blog
