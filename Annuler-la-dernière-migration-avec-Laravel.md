Pour annuler la dernière migration effectuée, il faut lancer la commande :

php artisan migrate:rollback

puis supprimer le fichier non désiré.

ou bien régénérer la base entière :
1/ Supprimer le ou les fichiers devenus inutiles
2/ Lancer la commande de rafraichissement de la base de données

php artisan migrate:refresh

Attention, cette commande a pour effet de supprimer les objets de la base.
