Nous avons laissé l'Arduino pendre sur le bureau, avec toutes les broches d'entrée à la merci des décharges électrostatiques. Donc la prochaine chose à faire maintenant est de le câbler. En gros, mettre en place l'électronique. Tout ce que vous devez savoir se trouve dans les commentaires du code source de `motor.ino`.

Le **schéma de référence** se trouve sur le site de pypilot. Sur la page du Pypilot Motor Controller, descendez et cliquez sur [schematics](https://pypilot.org/schematics/hbridge_controller.pdf). La première page est une implémentation d'un pilote de moteur avec un pont en H, la deuxième page montre comment câbler toutes les entrées.

Le schéma de référence est une conception robuste. De nombreuses personnes décident de ne pas s'en tenir à cette conception pour diverses raisons :

* L'indisponibilité de certaines pièces.
* La disponibilité de tous les autres types de contrôleurs de moteurs.
* Des idées & exigences différentes.

Tout d'abord, quelques remarques sur la conception.

L'Arduino et le contrôleur de moteur sont séparés du logiciel PyPilot sur le Raspberry Pi. D'un côté nous manipulons des courants PWM élevés et de l'autre un IMU délicat. Le schéma de référence présente une **connexion série** avec isolation galvanique. Ceci pour plusieurs raisons :

* La connexion est susceptible de capter des interférences et doit être correctement protégée contre les EMS.
* Aussi, parce que le niveau logique 5V de l'Arduino ne correspond pas au niveau logique 3V3 du Raspberry.
* Vous ne voulez pas avoir une boucle de terre ici, étant donné les courants élevés du moteur, la longueur des câbles et les signaux PWM à haute fréquence.

Les courtes distances et la mauvaise disponibilité des découpleurs galvaniques semblent avoir poussé les réalisateurs à sauter l'isolation galvanique, se heurtant à la nécessité d'utiliser des décaleurs de niveau à la place. La connexion USB entre les deux est utilisée dans les prototypes, mais n'est pas conseillée pour les configurations opérationnelles.

L'Arduino a 3 types de gestion PWM, qui sont en fait des types de pilotes moteur différents.

* Le type **0** correspond à un pont en H, comme dans le schéma de référence. Quatre broches de sortie de l'Arduino correspondent à 4 FETS dans un H-Bridge. Le type 0 est sélectionné en reliant la broche D6 de l'Arduino à la masse.
* Le type **1** pour un signal de style RC, un courant 50Hz sur D9 où la largeur d'impulsion dicte la position demandée du servo. Les moteurs RC fonctionnent de cette façon. Pour sélectionner le type 1, reliez D6 à VCC. Ce type mentionne également la programmation d'un ESC, mais je n'ai aucune idée de comment cela fonctionne. Toute contribution est la bienvenue.
* Le type **2** vous donne un signal PWM (D9) et un signal de direction (D2 ou D3). Ce type est un peu mis à part car moins non recommandé à ses débuts, jusqu'à récemment. Vous devez l'activer en éditant `motor.ino` et en décommentant `#define VNH2SP30`. L'activation de ce type a perturbé les lectures des capteurs dans le passé, donc assurez-vous que vous avez la dernière version de `motor.ino`.

J'ai analysé les signaux qui en sont sortis dans le passé ; voir ce clip : https://youtu.be/Z4K_Hwsje40.

Les capteurs liés aux broches de l'Arduino comprennent la température du contrôleur, la température du moteur, le courant du moteur, la tension du pilote, le retour de l'angle du gouvernail, les interrupteurs de fin de course. Certaines mesures de ces capteurs sont traitées dans l'Arduino (fin de course, courant, tension), d'autres sont renvoyées au logiciel pypilot et utilisées pour le fonctionnement des servos et la collecte de statistiques. Si vous n'implémentez pas de capteur, vous devez relier les entrées à la masse et désactiver le capteur dans le code de `motor.ino`. Il est préférable d'implémenter tous les capteurs, car la plupart d'entre eux sont là pour la sécurité.

Dans les algorithmes de pilotage "basique" et "simple", le capteur de barre n'est pas utilisé pour positionner le servo, mais seulement pour les arrêts en fin de course. Dans l'algorithme de pilotage "absolu" récemment publié, la position de la barre est utilisée pour le positionnement.

Pour l'instant, cela met fin à ce petit braindump sur l'électronique. Si vous n'aimez pas l'électronique, vous feriez mieux d'acheter un contrôleur de moteur Pypilot prêt à l'emploi.

***
[Étape 10 : Installation de Tinypilot >>>](etape-10-installation-de-tinypilot)
