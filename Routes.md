# Les routes

Vous pouvez créer des routes en `get` ou en `post`.


Pour créer une routes, vous pouvez appeler `$router->get('/home', 'Home#create');`.

Le fichier se situe dans `App/routes.php`.

Dans l'exemple ci-dessus, l'on va enregistrer une route passant pas `get`, et, lorsqu'elle sera appelée, la méthode `create` de notre controller `Home` sera appelé.

L'on peut rajouter un nom à la routes en ajoutant en paramètre le nom:

`$router->get('/home', 'Home#create', 'accueil');`

Il en va de même pour `post`.