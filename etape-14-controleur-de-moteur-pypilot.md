C'est pour quand vous avez commandé un contrôleur pypilot prêt à l'emploi et qu'il est arrivé. La question est : quelle est la suite ?

Il s'agit d'un modèle de 2019 :

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/111851755-d0c73700-8914-11eb-9e09-b276ef2d50cb.png"></p>

Voici à quoi semble ressembler un modèle 2021 :

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/111852080-f1dc5780-8915-11eb-87bc-e001f3aceaf1.png"></p>

Le modèle 2019 correspond exactement aux schémas du site pypilot. 

Comme vous pouvez le voir sur la première image, lorsque vous connectez 12V au contrôleur du moteur, et que vous ne le connectez pas au raspberry, il y a une led qui s'allume sur l'arduino. La couleur peut être verte ou rouge. C'est la led d'alimentation.

Le câble à 4 fils avec un connecteur étanche doit être connecté au raspberry comme suit :

 Contrôleur de moteur Pypilot | Raspberry pi
-- | -- 
Vcc | 3V3 pin 1  
RxD | TxD pin 10
TxD | RxD pin 8
Gnd | Gnd pin 6

Veuillez noter que RxD et TxD sont croisés. Il s'agit d'une connexion point à point, et pour cela vous connectez TxD à RxD et vice versa. Je ne mentionnerai pas les couleurs des fils ici, vous devez le découvrir vous-même. Si vous avez acheté un IMU dans la boutique pypilot, il est livré avec un câble qui correspond à celui du contrôleur de moteur pypilot.

Une fois connecté au raspberry, il est très probable que la led RxD de l'arduino brûle continuellement, en plus de la led d'alimentation. Cela signifie que l'UART n'a pas été configuré sur votre raspberry. 

Pour corriger cela, cliquez sur Raspberry -> Préférences -> Configuration Raspberry Pi, cliquez sur l'onglet Interfaces, cochez Port série, décochez Console série, cliquez sur OK, ne redémarrez pas encore.

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/111851375-2f8bb100-8913-11eb-9cb0-82ec5b7084d2.png"></p>

Ensuite, allez dans Raspberry->Openplotter->Serial, et cliquez sur UART. Il deviendra gris et demandera un redémarrage :

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/111850508-c7d46680-8910-11eb-94ab-4915599029fc.png"></p>

Après le redémarrage, le voyant RxD de l'arduino devrait être éteint. Ensuite, vous pouvez lancer pypilot sur la console et vérifier la sortie. Vous devriez voir qu'il trouve un contrôleur arduino sur l'interface /dev/ttyAMA0. À ce moment-là, les lumières Rxd et Txd de l'arduino devraient clignoter très rapidement, comme 4 clignotements par seconde. Toutes vos interfaces utilisateur de pypilot devraient indiquer la présence d'un contrôleur de moteur.

* [Étape 15 : Comprendre motor.ino](etape-15-comprendre-motor.ino)
