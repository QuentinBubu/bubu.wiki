# Les vues et les balises supplémentaire

## Vues

Pour appeler un template, vous pouvez appeler la class `Page` avec sa méthode `show` comme ceci: `(new Page)->show('example');`

Par défaut, le fichier appeler sera dans le dossier `App/Views/templates`. Il **doit avoir** l'extension `.bubu.php`.

Le chemin d'appel peut être modifier dans le fichier `.env`, au paramètre `TEMPLATES`.

La fonction show peut prendre en second argument un code HTTP (int) et en troisième, un message qui pourra être affiché par le billet d'une variable `$message` (string)