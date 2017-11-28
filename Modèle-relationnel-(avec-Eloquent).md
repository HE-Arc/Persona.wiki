# A quoi ça sert ?
Eloquent est un ORM travaillant avec Laravel nous permettant d'effectuer des requêtes sans faire de SQL. De manière à pouvoir utiliser les relations que nous avons mises en place dans notre base de données avec Eloquent, il est nécessaire de faire quelques précisions dans les modèles des ressources concernées.

Dans le cadre de ce projet, les ressources suivantes sont concernées : FriendshipRequest, Country, Quality, Personality et User.

Nous recommandons la lecture de la [documentation officielle sur les relations avec Eloquent](https://laravel.com/docs/5.5/eloquent-relationships) afin d'avoir un maximum de détails.

# Relations 1-N
Comme indiqué précédemment, il faut ajouter un peu de code au sein des modèles afin d'indiquer à Eloquent que nous allons utiliser certaines relations et comment celles-ci fonctionnent.

Voici un exemple simple avec Country et User (relation 1-N) :

    // Dans le modèle User.php
    public function country()
    {
        return $this->belongsTo('App\Country', 'country_id', 'id');
    }

Nous indiquons à Eloquent qu'à un utilisateur correspond un seul pays (belongsTo) et comment cela est représenté dans la base de données. Ceci nous permet d'utiliser `->country` sur un utilisateur afin de récupérer directement son pays ce qui est équivalent à faire un `join` en SQL, mais sans les inconvénients.

Il est également possible (mais pas obligatoire) d'ajouter le code équivalent dans le modèle Country :

    // Dans le modèle Country.php
    public function users()
    {
        return $this->hasMany('App\User', 'country_id', 'id');
    }

Ce morceau de code indique cette fois qu'un pays est relié à plusieurs utilisateus (hasMany) et permet d'utiliser `->users` sur un pays et ainsi récupérer tous les utilisateurs provenant d'un certain pays.

Ce même système est utilisé pour les personnalités des utilisateurs.

# Relation N - N
Cette fois, c'est un peu plus compliqué, car une table associative sera nécessaire. Nous utilisons ce système pour la relation réflexive des amitiés des utilisateurs ainsi que la gestion des qualités.

Voici l'exemple avec les qualités : 

    // Dans le modèle User.php
    public function qualities()
    {
      return $this->belongsToMany('App\Quality', 'user_qualities');
    }

Nous indiquons qu'un utilisateur peut disposer de plusieurs qualités (belongsToMany) et le nom de la table associative. Selon si les conventions proposées par Laravel sont respectées ou non, il sera nécessaire de préciser différentes informations en paramètres (comme les noms de colonne des clés étrangères ou de la table associative).

Grâce à ce bout de code nous pouvons utiliser la notation `->qualities` à partir d'un utilisateur pour récupérer directement une collection regroupant ses qualités.

Il est également possible de faire l'équivalent dans le modèle qualité :

    // Dans le modèle Quality.php
    public function users()
    {
      return $this->belongsToMany('App\User', 'user_qualities');
    }

Ceci permettant d'accéder aux utilisateurs ayant une qualité en commun avec `->users` depuis une qualité.

Les requêtes d'amitiés et amitiés sont gérées de la même manière que les qualités en devant toutefois préciser plus d'informations, car les conventions n'ont pas été respectées. Il est également intéressant de remarquer que tout se trouve dans le modèle utilisateur puisque la relation est réflexive.



