Dans cette étape, vous allez installer pypilot. Dans Openplotter, c'est très facile. En se référant à l'histoire ci-dessus, cela va installer le composant logiciel pypilot, et le composant interface utilisateur d'Openplotter.

* Le coin supérieur gauche montre une icône de framboise. C'est votre menu de démarrage. Quand je dis Raspberry, je veux dire cette icône.
* Cliquez sur Raspberry -> Openplotter -> Settings. Dans le premier onglet, vous verrez une liste d'applications Openplotter. Vous verrez 'Press refresh' au moins 7 fois sur votre écran, alors ne l'ignorez pas. Il s'agit de ce bouton :

<p align="center"><img src="https://user-images.githubusercontent.com/17980560/110821208-25710f00-8290-11eb-80f0-70bf8b9ef610.png"/></p>

* À ce stade, le panneau des paramètres se bloque. Il se bloque parce qu'il essaie d'accéder à l'internet. Vous pouvez maintenant essayer d'agir comme un professionnel de l'informatique intelligent, en essayant quelque chose pour lequel vous n'avez pas besoin de vous lever de votre chaise, ou vous pouvez vous procurer un bon vieux câble Ethernet et le coller dans le raspberry. Pour le plaisir d'aller de l'avant, je suggère cette dernière solution. L'écran va se rafraîchir avec les numéros de version.
* Faites défiler jusqu'à Pypilot, cliquez dessus, installez-le, dites oui. Cela prendra quelques minutes. Vous aurez amplement le temps de vous offrir une tasse de thé.
Quand c'est fait, vous verrez un nouvel élément de menu Raspberry -> Openplotter -> Pypilot. Cliquez dessus. Cela fait apparaître votre première interface utilisateur pypilot, l'interface utilisateur openplotter.

<p align="center"><img src="https://user-images.githubusercontent.com/17980560/110822041-f6a76880-8290-11eb-9a82-f24b67e2c4a7.png"/>
<br><i>pas ok</i></p>

* Vous verrez 3 choses qui ne vont pas ici. Premièrement, il n'a pas réussi à détecter un "IMU". Je vous l'ai dit : pypilot a besoin d'un IMU. L'IMU doit être relié par 4 fils à la tête GPIO du raspberry. Si vous êtes malin, vous en avez commandé un à l'avance dans la boutique de pypilot, et vous le collez juste à l'endroit sur le header GPIO. Si vous pensez avoir été malin et que vous avez commandé un clone sur une boutique en ligne douteuse, vous devez souder des fils pour connecter 3v3, SCL, SDA et GND et croiser les doigts.

<p align="center"><img src="https://user-images.githubusercontent.com/17980560/110822270-31110580-8291-11eb-8fc6-72dd6e42b019.png"/></p>

* La ligne inférieure de l'écran indique que vous devez activer i2c. Allez dans Raspberry -> Preferences -> Raspberry Pi configuration, cliquez sur l'onglet Interfaces, et activez i2c. Retournez à l'interface utilisateur de pypilot et cliquez sur Refresh. L'IMU est maintenant visible.

* Enfin, changez 'Disabled' en 'Autopilot'. Lorsque les changements sont appliqués, vous avez un pypilot en marche ! Ne laissez pas votre thé refroidir.

<p align="center"><img width="80%" src="https://user-images.githubusercontent.com/17980560/112214726-d2983f80-8c1f-11eb-8a0f-6716891fa542.png"/>
<br><i>ok</i></p>

[Étape 3: L'interface utilisateur d'openplotter >>>](etape-3-interface-utilisateur-openplotter)

