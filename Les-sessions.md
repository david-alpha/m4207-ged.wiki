Les variables de sessions sont indispensables à tout projet web.

# Comment déclarer une ouverture de session.

sur les fichiers controller, insérer le use en haut :

use Symfony\Component\HttpFoundation\Session\Session;

Dans les paramètres de fonction 

Request $request

Pour créer une session :: $session = new Session();

Pour attribuer une variable à une variable de session :: $session->set('nameUser', $user->getNom()); où nameUser est le nom de la variable de session et $user->getNom() est la variable à stocker.

