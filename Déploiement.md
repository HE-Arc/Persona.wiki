Le processus de déploiement de son application peut paraître déroutant au premier regard. Ce document vous présente deux façons de déployer, plus ou moins facilement, votre application sur un serveur distant. Notez que ces processus partagent des étapes très similaires à [[l'installation locale de Laravel|Installation Laravel et Mise en place]].

# Prérequis généraux
Quelques prérequis sur le serveur sont nécessaires au bon déploiement de l'application. Vérifiez d'abord que les éléments suivants sont installés :

1. Git avec la commande :  `git --version`
2. Composer avec la commande : `composer --help`
3. NodeJS avec la commande : `nodejs -v`
4. NPM avec la commande: `npm -v`

# Déploiement manuel
La première façon de déployer le serveur est de façon "manuelle". Ce n'est pas la meilleure des techniques, ni la plus élégante, mais elle devrait marcher à tous les coups ! Si vous souhaitez quelque chose de plus automatisé, jetez un oeil au chapitre suivant.

Premièrement, placez-vous à la racine du serveur web :

    cd www

Puis téléchargez le projet à partir de Github avec la commande :

    git clone https://github.com/HE-Arc/Persona.git

Déplacez-vous dans le projet crée et modifiez les droits d'accès des dossiers `bootstrap/cache` et `storage` pour que le serveur puisse les modifier :

    cd Persona
    sudo chown -R poweruser:poweruser /var/www/Persona
    sudo chmod -R 775 /var/www/Persona/bootstrap/cache
    sudo chmod -R 775 /var/www/Persona/storage