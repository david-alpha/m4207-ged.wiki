Les variables de sessions sont indispensables à tout projet web.

# Comment déclarer une ouverture de session.

sur les fichiers controller, insérer le use en haut :

use Symfony\Component\HttpFoundation\Session\Session;

Dans les paramètres de fonction 

Request $request

Pour créer une session :: $session = new Session();

Pour attribuer une variable à une variable de session :: $session->set('nameUser', $user->getNom()); où nameUser est le nom de la variable de session et $user->getNom() est la variable à stocker.

Pour récupérer une variable de session :: $session->get('nameUser'); 

Pour annuler une session dans la fonction /logout : 

> #[Route('/logout', name: 'logout')]

>     public function logout(Request $request): Response

>     {

> 		//on détruit toute trace de la session

> 		$session = $request->getSession();

> 		$session->clear();

> 		//on redirige vers le login

>         return $this->redirectToRoute('login');

>     }


