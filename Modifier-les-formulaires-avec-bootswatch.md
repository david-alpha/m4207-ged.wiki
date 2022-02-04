Récupérer le lien de votre thème

Rendez-vous sur le site bootswatch et choisissez le thème qui vous convient. il faut récupérer

    le lien CSS. Pour cela fair eun clic droit sur download puis copier le lien de bootstrap.css
    le lien JS.

Modifier le fichier base.html.twig

Rendez-vous dans le répertoire template à la racine de votre projet puis ouvrez le fichier base.html.twig et mettre les liens dans les block correspondant.

vous devez obtenir ceci

{% block stylesheets %} <link href="https://bootswatch.com/5/lux/bootstrap.css" rel="stylesheet"> {% endblock %}

{% block javascripts %} <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.0.2/dist/js/bootstrap.bundle.min.js" integrity="sha384-MrcW6ZMFYlzcLA8Nl+NtUVF0sA7MsXsP1UyJoMp4YLEuNSfAP+JcXn/tWtIaxVXM" crossorigin="anonymous"></script> {% endblock %}