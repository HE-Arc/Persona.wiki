# Gestion des utilisateurs

Ce document traite de l'implémentation des différentes parties liées à l'inscription et l'édition de profils d'utilisateurs.

## Authentification

_Laravel_ propose la gestion des utilisateurs par authentification et permet de l'implémenter facilement. Pour cela il suffit de lancer les deux commandes suivantes dans un nouveau projet _Laravel_.

>`php artisan make:auth`
>`php artisan migrate`

La première va automatiquement créer les _controllers_, les _views_ et les _routes_ nécessaires pour l'authentification des utilisateurs. la seconde s'occupe de la migration des modèles vers la base de données.

<span style="color:grey">
<b>Note:</b> les _controllers_ et les _views_ se trouvent dans leur dossier respectif dans le sous dossier _Auth_. Les _routes_ sont quant à elles dans le fichier _web.php_ se trouvant dans le dossier _routes_.
</span>
<p></p>

Nous avons gardé ce système offert par _Laravel_ afin de nous faciliter la tâche et de gagner du temps.

## Formulaires d'enregistrement et d'édition d'un profile

Les formulaires d'inscription et d'édition d'un profil sont très proches. Cependant ils varient légèrement comme le montre la capture. Ceci est dû au fait que nous ne voulions pas avoir un formulaire d'inscription demandant trop d'informations. Cependant suite à une inscription il est possible de compléter son profil un peu à l'idée de _Facebook_.

![illustration des formulaires d'inscription et d'édition de profil côte à côte.](https://user-images.githubusercontent.com/26296277/33344182-553c8250-d488-11e7-8a0d-8ef50748a840.JPG)

En effet, comme on peut le constater l'ajout de qualités est possible lors de l'édition ce qui ne l'est pas dans le formulaire d'inscription. Nous reviendrons sur les qualités un peu plus tard.

Les personnes attentives auront remarqué que le formulaire d'édition (à gauche) est prérempli. Les informations de l'utilisateur sont chargées au travers de la méthode _showEdit_ du _UserController_ et sont affichées grâce à _profile-edit_.

Dans les deux cas, lorsque l'utilisateur soumet le formulaire et qu'une erreur apparaît, les informations précédemment entrées ne sont pas perdues. Ceci est implémenté en utilisant le tableau _old_ contenant les valeurs du tableau _request_ transmises lors de la soumission du formulaire.

## Validation des formulaires

_Laravel_ offre la possibilité d'avoir un validateur pouvant être appelé dans les paramètres d'une méthode. Celui-ci sera donc appelé automatiquement à la soumission du formulaire. Il sera possible d'exécuter le code de la méthode seulement si la validation réussit. Voici la commande créant le validateur dans le dossier _Resquests_.

>`php artisan make:request <nom du validateur>`

Le fichier de validation possède deux méthodes:

<hr/>

**authorize**

Cette méthode permet par exemple de vérifier si l'utilisateur a les droits de modifications. On pourrait bloquer la modification d'une ressource pour les utilisateurs qui ne sont pas admin. Si la méthode _authorize_ échoue, alors la validation n'a pas lieu.

Dans notre cas tous les utilisateurs ont le droit de modifier leur profil. En retournant _true_ dans la méthode _authorize_ cela permet de ne pas faire de vérification et d'autoriser tout le monde.

```
public function authorize()
{
  return true;
}
```

<hr/>

**rules**

Cette méthode contient les règles de validation du formulaire. Si l'une des règles n'est pas respectée, une redirection vers l'ancien emplacement est faite.

La première ligne de la méthode permet de récupérer l'utilisateur afin de pouvoir ignorer son _e-mail_ et son _pseudo_ s'ils ne sont pas modifiés. En effet, si l'utilisateur met à jour son profil sans les modifier, la validation échouera. Ceci est dû au fait qu'ils doivent être uniques.

```
public function rules()
    {
        $user = Auth::user();

        // Règles de base pour l'enregistrement et l'édition
        $rules = [
            'lastname' => 'required|string|max:255',
            'firstname' => 'required|string|max:255',
            'alias' => 'string|max:20|unique:users',
            'email' => 'string|email|max:255|unique:users',
            'country_id' => 'required|exists:countries,id',
            'personality_id' => 'required|exists:personalities,id',
            'gender' => ['required', Rule::in(['m', 'f'])],
            'birthday' => 'required|date',
            'quality_id' => 'exists:qualities,quality|max:8'
        ];

        //Règles modifiées en cas d'édition
        if(!empty($user)){
            $rules['alias'] = 'string|max:20|unique:users,alias,'.$user->id;
            $rules['email'] = 'string|email|max:255|unique:users,email,'.$user->id;
        }

        return $rules;
    }
```

<hr/>

**Utilisation**

Il faut passer le validateur comme premier paramètre de la méthode qui sera appelée lors du _submit_. Par exemple si le validateur se nomme _UserPost_ il faudra l'utiliser comme suite.

```
public function updateFromEdit(UserPost $request, $alias)
{
  ...
}
```

<span style="color:grey">
<b>Note:</b> comme vous l'avez remarqué d'autres paramètres peuvent suivre le validateur.
</span>
<hr/>

## Profil de l'utilisateur

Lorsqu'un utilisateur est sur son profil il voit ses informations personnelles et deux graphiques montrant le pourcentage de ses amis se partageant personnalités ou qualités.

Le chargement des données est fait au travers de la méthode _showProfile_ du _UserController_ et l'affichage grâce à _profile-auth_.  

Les graphiques utilisent les _charts_ de _Google_. Ils sont créés dans _profile-auth_. Tout d'abord il faut créer le tableau de données. Ensuite la création des _charts_ se résume en deux lignes de code avec:

- donutchart_personality le tableau de données.
- data_personality l'_id_ de la _div_ contenant le _chart_.
- options_personality les options du graphique.

```
var chart = new google.visualization.PieChart(document.getElementById('donutchart_personality'));
chart.draw(data_personality, options_personality);
```

## Qualités

Les qualités d'un utilisateur servent à personnaliser son profil. Elles sont uniquement disponibles lors de l'édition du profil d'un utilisateur après enregistrement.  

La relation dans la base de données entre la table des utilisateurs et des qualités est de type _many to many_. Mais en utilisant correctement _Laravel_ il est simple de trouver toutes les qualités d'un utilisateur ou à l'inverse tous les utilisateurs possédant une qualité. Mais cette partie est expliquée dans un autre document.

Une implémentation intéressante qui nous reste à regarder est celle des listes de qualités permettant de les gérer avec un _drag and drop_.

![illustration de la gestion des qualités.](https://user-images.githubusercontent.com/26296277/33348783-f53c9678-d497-11e7-9f48-1df54d2bf7a3.JPG)

Ce sont à la base deux listes _HTML_ de type _ul_ qui au travers de _scripts JS_ deviennent "interactive". L'élément clé qu'il faut se souvenir ici c'est _sortable_ c'est grâce à cette fonction _JQuery_ que le _drag and drop_ devient possible.

```
$( function() {
    $("#sortable1, #sortable2" ).sortable({
        connectWith: ".connectedSortable",
        receive: function (event, ui) {
            var element = ui.item;
            if(element.find('input').attr("name") == "quality_id[]"){
                element.find('input').attr("name", "quality_not_id[]");
            }
            else{
                if ($("#sortable2").children().length > 8) {
                    alert("Select only 8 qualities");
                    $(ui.sender).sortable('cancel');
                }
                else{
                    element.find('input').attr("name", "quality_id[]");
                }
            }
        }
    }).disableSelection();
});
```
