La création d'une table dans la base s'effectue à partir de la commande 
php artisan make:migration NomDeLaMigration

Par exemple :
php artisan make:migration create_users_table 
génèrera un fichier PHP dans le répertoire database/migrations (horodaté) contenant une classe du nom de la migration indiquée en paramètre.
La commande reconnait automatiquement dans le nom fourni :
- l'opération : create
- l'objet : "users"
- le type d'objet : table
On peut cependant (c'est recommandé) ajouter des paramètres optionnels permettant de s'assurer des informations à créer : 
# php artisan help make:migration
`Description:`
  `Create a new migration file`

`Usage:`
  `make:migration [options] [--] <name>`

`Arguments:`
  `name                   The name of the migration`

`Options:`
      `--create[=CREATE]  The table to be created`<br/>
      `--table[=TABLE]    The table to migrate`<br/>
      `--path[=PATH]      The location where the migration file should be created`<br/>
      `--realpath         Indicate any provided migration file paths are pre-resolved absolute paths`<br/>
      `--fullpath         Output the full path of the migration`<br/>
  `-h, --help             Display this help message`<br/>
  `-q, --quiet            Do not output any message`<br/>
  `-V, --version          Display this application version`<br/>
      `--ansi             Force ANSI output`<br/>
      `--no-ansi          Disable ANSI output`<br/>
  `-n, --no-interaction   Do not ask any interactive question`<br/>
      `--env[=ENV]        The environment the command should run under`<br/>
  `-v|vv|vvv, --verbose   Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug`<br/>