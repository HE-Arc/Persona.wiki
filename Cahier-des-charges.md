## Informations
**Nom :** Persona

**Réalisation :** Fleury Anthony, Hirschi Christophe, Schnaebele Marc

**Description :** Réseau social travaillant avec les personnalités (type psychologique) des utilisateurs

**Objectif du projet :** Réaliser un site Internet avec usage du Framework Laravel

**Enseignant responsable du cours :** Grunenwald David

## Description
Persona est réseau social qui a pour particularité de travailler avec les personnalités des utilisateurs. Il pourra notamment proposer de rentrer en contact avec des personnes ayant de bonnes correspondances avec le type de personnalité de l’utilisateur.

Persona ne permettra pas d’établir la personnalité des utilisateurs, mais leur demandera d’indiquer les résultats qu'ils auront obtenu après avoir passé un des tests (sites externes) qui leurs seront proposés.

Le profil de personnalité avec lequel travaillera Persona est établi par le test [MBTI](https://fr.wikipedia.org/wiki/Myers_Briggs_Type_Indicator) permettant de déterminer le type psychologique de tout individu. Ce test repose sur une série de questions auxquelles l’utilisateur doit répondre avant de se voir attribuer l’une des 16 personnalités référencées. Ce profil est représenté sous forme de quatre lettres qui le rendent donc facilement identifiable et transmissible.

L’objectif de Persona sera avant tout de regrouper des gens ayant des personnalités réputées se combinant bien ensemble, que ce soit amicalement ou amoureusement. Le site génèrera donc des propositions automatiques selon les intérêts de l’utilisateur. Ce dernier aura entre autres la possibilité de paramétrer ses intérêts (personnalité, proximité, genre, etc) de manière à affiner les propositions de Persona.

Une fonction de recherche d’utilisateur sera disponible afin de trouver manuellement d’autres utilisateurs correspondant à certains critères et consulter leur profil.

Les utilisateurs auront la possibilité d’ajouter d’autres utilisateurs dans leurs contacts. Cette fonctionnalité est essentielle, car elle permet de garder contacts avec les éventuelles rencontres réalisées sur le site.

Enfin, un tchat sera à la disposition des utilisateurs leur permettant de discuter entre eux. Les communications ne pourront être établies qu’entre deux personnes par fenêtre de tchat.

Persona se distingue par le fait de favoriser lors d’une première phase les rencontres et échanges de manière anonyme (sans nom/prénom ni photo de profil) avant de dévoiler ses informations lors de l’ajout en contact avec un autre utilisateur.

## Maquette visuelle

![Maquette visuelle de Persona](https://user-images.githubusercontent.com/18551560/31130885-e97b7b4e-a858-11e7-8f95-d661f53ec8b6.png)

## Fonctionnalités
### Général
* L’utilisation de Persona nécessite une inscription utilisateur demandant de renseigner un minimum d’informations
* L’utilisateur pourra se connecter et se déconnecter de son compte
* L’utilisateur pourra modifier les paramètres et informations relatives à son compte
* L’utilisateur peut rechercher d’autres utilisateur selon certains critères
* L’utilisateur peut consulter le profil d’autres utilisateurs
* L’utilisateur peut ajouter d’autres utilisateurs dans ses contacts (retrait possible)
* L’utilisateur se voit proposer des contacts automatiquement selon certains critères
* L’utilisateur peut discuter en ligne avec d’autres utilisateurs (sans être obligatoirement amis)

### Technologies
* Utilisation du framework Laravel
* Utilisation d’AJAX

### Autres
* Le site sera en grande partie responsive (utilisable, mais pas forcément top)
* Flat design et sobre
* Utilisable sur tous les navigateurs récents
