Une entity est une table.
# Création d'une entité et identification des champs et des types
Commande pour créer une entity : symfony console make:entity

Ensuite rentrer le nom de la table (sans espace avec une majuscule au début).

Puis rentrer le nom des property (champs) et répondez aux questions de types, de longueur éventuelle et de null.

Une fois que tous les champs sont nommés, appuyer sur entrée.
Le mot Success apparait.

# Migration vers la base de données

Pour appliquer ces modifications tapez les commandes suivantes 
* symfony console make:migration
* symfony console doctrine:migrations:migrate

# Création d'un crud
Pour créer un crud, c'est à dire un module qui permet de créer, lire, mettre à jour et supprimer des enregistrements dans la base de données, vous devez taper la commande suivante 
symfony console make:crud

puis suivre les instructions 


