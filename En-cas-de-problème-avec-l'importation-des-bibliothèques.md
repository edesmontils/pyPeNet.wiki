# Si les import des bibliothèque installées ne marche pas:

créer en environnement de travail : 

    py -3 -m venv .venv

Puis:

    .venv\scripts\activate

il se peut que Windows refuse la commande précédente:
il faut changer les droit du terminal:

   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

puis refaire : 

    .venv\scripts\activate

ne pas oublier d'installer les commande dans le nouvel environnement de travail.