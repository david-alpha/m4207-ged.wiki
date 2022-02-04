# Création d'un  projet

le paramètre projet doit être remplacé par le nom de votre projet (sans espaces

`symfony new projet --full`



# Création d'une entity
## Création
Pour créer une entity (une table) tapez la commande suivante et suivez les instructions

`symfony console make:entity`

## Mise à jour de la BD
une fois l'entité créée en ligne de commande, taper les deux commandes suiavntes :
1. symfony console make:migration
1. symfony console doctrine:database:create

# Créer un controller
La syntaxe d'un controller est Première lettre en majuscule suivi du mot Controller : exemple AdminController ou SecurityController

Afin de créer un controller, il faut se placer à la racine du projet et taper la commande : symfony console make:controller

Cette action va créer

    un fichier dans /src/controller
    un répertoire (qui porte le nom du controller) et un fichier index.html.twig à l’intérieur du répertoire /templates
