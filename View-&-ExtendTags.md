# Les vues et les balises supplémentaire

## Vues

Pour appeler un template, vous pouvez appeler la class `Page` avec sa méthode `show` comme ceci: `(new Page)->show('example');`

Par défaut, le fichier appeler sera dans le dossier `App/Views/templates`. Il **doit avoir** l'extension `.bubu.php`.

Le chemin d'appel peut être modifier dans le fichier `.env`, au paramètre `TEMPLATES`.

La fonction show peut prendre en second argument un code HTTP (int) et en troisième, un message qui pourra être affiché par le billet d'une variable `$message` (string)

## ExtendTags

Une liste de balises ont été ajoutés, dans votre page, vous pouvez ajouter simplement une liste de fonction. Le préfix par défaut de ces tags est `+`. Ce dernier est modifiable en changeant la variable `prefix` située dans `src/ExtendHtmlTags/ExtendHtmlTags.php`.

Vous pouvez ajouter un fichier css ou js avec cette méthode: `+css('css/style')`.

Par défaut, le fichier sera cherché dans `public/assets/`. L'extension est ajoutée automatiquement. Il est de même pour les fichiers javascript.

Pour ajouter une image, vous pouvez faire `+picture('image/monImage.png')`. Ici, l'extension du fichier est **requise**!