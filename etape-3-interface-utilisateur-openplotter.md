Jetons un coup d'oeil à quelques parties de l'interface utilisateur qui sont pertinentes pour l'instant. Cliquez sur le bouton "Contrôle". L'écran **Contrôle du pilote automatique** s'affiche. Vous aurez ceci :

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110976103-c7f8c300-8360-11eb-9905-306d79e21ec2.png"/></p>

* L'écran **Commande du pilote automatique** est l'équivalent du panneau de boutons physiques connu des pilotes automatiques de bateaux. Vous verrez un cap compas. Tournez votre framboise et vous la verrez bouger. Le gros AP rouge est le bouton qui allume le pilote automatique. Pour l'instant, seul le mode compas est activé. Nous ne lui fournissons pas encore de données sur la trajectoire ou le vent, ce qui est logique. 
* Autopilot Control et l'interface utilisateur de pypilot ont tous deux un bouton **Calibration**, qui pointe vers la même fonction. L'installation de calibrage a 5 onglets, dont le premier est Alignement. Vous y verrez le bouton très important "Le bateau est à niveau". Cliquez dessus et la représentation du bateau se redressera. Je n'ai jamais réussi à faire fonctionner le reste de l'étalonnage à la maison. Il ne semble fonctionner que sur le bateau. Ne me demandez pas pourquoi.
* Le bouton **Client** vous amène directement dans la base de données du tableau noir de pypilotServer. Vous pouvez voir tout le contenu de cette base de données, et de nombreux éléments que vous pouvez modifier. C'est très dangereux, car lorsque vous faites défiler la liste, il arrive que le bouton de la souris touche un curseur et que vous changiez instantanément les valeurs. Il n'y a pas de bouton d'annulation. Je traite cet écran avec le plus grand respect : nous n'avons pas encore fait de sauvegarde de la base de données (des paramètres).
* La fonction **Scope** est beaucoup plus facile à utiliser, mais elle n'est pas intéressante à la maison, seulement sur le bateau. L'erreur ap.heading_error est intéressante si vous réglez vos gains. Mais nous n'en sommes pas encore là !
* Pour en revenir au contrôle du pilote automatique, il y a encore quelques éléments à expliquer.
  * Le "none" en haut à gauche signifie qu'aucun contrôleur Arduino n'a été trouvé.
  * Le "Disengaged" signifie que l'actionneur (moteur) ne travaille pas actuellement le gouvernail.
  * Le menu déroulant 'Pilot' montre des algorithmes de direction alternatifs. La valeur par défaut est basique, vous pouvez également choisir simple. Learning est un algorithme d'auto-apprentissage mais il est expérimental.
  * Le curseur horizontal dirige directement le gouvernail.
  * Tous les curseurs verticaux avec des chiffres et des lettres sont les gains individuels de l'algorithme de direction choisi. La colorisation est un feedback des composants individuels de l'algorithme de direction qui font de leur mieux pour diriger le bateau. Si vous tournez l'IMU, vous verrez de l'activité ici.

Nous nous sommes familiarisés avec la première interface utilisateur de pypilot. C'était celle d'Openplotter. Presque toutes les fonctions que nous avons vues ici sont également disponibles dans d'autres interfaces utilisateur.

***
[Étape 4 : L'interface du navigateur >>>](etape-4-interface-du-navigateur)
