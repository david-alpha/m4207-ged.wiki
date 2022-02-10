Les variables de sessions sont indispensables à tout projet web.

# Comment déclarer une ouverture de session.

sur les fichiers controller, insérer le use en haut :

use Symfony\Component\HttpFoundation\Session\Session;

Dans les paramètres de fonction 

Request $request

Pour créer une session :: $session = new Session();

