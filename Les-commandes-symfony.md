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
