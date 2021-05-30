# Les messages Flash

Vous pouvez facilement intégrer des messages flash dans votre site.

Par défaut, 5 types de messages flash sont présents:
* `valid`
* `info`
* `alert`
* `error`
* `other`

Pour les 4 premiers types, il suffira d'appeler la méthode static propre au type et de lui donner en paramètre le message à afficher.

Pour un message de type valid, il suffira de faire `Flash::valid('Connecté!')`. Pour `info`, `alert`, `error`, le principe est le même, juste à remplacer `valid` par le type.

Pour `other`, vous devez passer en premier paramètre le message (string), en second, la couleur du texte (string), et en troisième paramètre, la couleur de fond (string). Pour les couleurs, vous pouvez les données dans le format que vous souhaitez.