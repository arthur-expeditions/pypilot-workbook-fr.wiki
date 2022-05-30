Nous avons donc un logiciel et un matériel. Comment interagissons-nous avec ce système ? Nous le faisons par le biais d'une _interface utilisateur_. Avant de décrire les différentes options, un mot sur le fonctionnement interne du logiciel Pypilot.

Le logiciel Pypilot est composé de différents modules qui fonctionnent en même temps et en parallèle. Un logiciel peut faire cela. Les modules interagissent les uns avec les autres. Comment interagissent-ils ? Ils interagissent en lisant et en écrivant des choses sur un module de stockage de données commun, comme un tableau noir. Par exemple, le module compas écrit le cap actuel sur le tableau noir, le module d'interface utilisateur écrit le cap souhaité sur le tableau noir, puis le module de pilotage automatique lit ces deux valeurs sur le tableau noir et dirige le bateau.

Le fonctionnement de l'interface utilisateur est maintenant clair : Elle affiche sur un écran les valeurs de certains de ces paramètres du tableau noir, et si vous appuyez sur un bouton, l'interface utilisateur écrit de nouvelles valeurs sur ce tableau noir. Ensuite, le système matériel et logiciel combiné fait son travail en fonction de ce qu'il lit sur le tableau noir.

En fait, c'est ainsi que fonctionnent toutes les interfaces utilisateur de Pypilot. Il y en a plusieurs. Elles écrivent et lisent toutes sur ce même tableau noir. Elles peuvent même travailler en parallèle : si vous appuyez sur un bouton dans une interface utilisateur, vous voyez la même chose se produire dans l'autre interface utilisateur. En gros, toutes ces interfaces offrent la même fonctionnalité.

Passons maintenant en revue les différentes interfaces utilisateur disponibles :

* Interface du navigateur
* Interface du chapeau
* Interface OpenPlotter (Python)
* Interface OpenCPN Plugin

Tout d'abord, l'interface **Navigateur**. Lorsque vous démarrez pypilot, vous pouvez aller sur http://your-pypilot-server et vous obtenez une interface web avec toutes les fonctions de base de pypilot. Je vous expliquerai plus tard en quoi consistent ces fonctions. Cela devrait toujours fonctionner depuis n'importe quel ordinateur portable, tablette ou téléphone intelligent. Bien sûr, naviguer sur un bateau avec un téléphone à la main n'est pas optimal, mais c'est un bon dernier recours à garder en tête.

Deuxièmement, l'interface **Hat**. C'est celle qui fonctionne avec le petit écran LCD et le petit clavier. Elle a été baptisée Hat parce qu'elle fonctionne généralement avec une carte de circuit imprimé que vous pouvez coller sur le dessus de la framboise. Vous n'avez pas vraiment besoin de ce circuit imprimé spécifique : vous pouvez simplement connecter vos touches directement aux broches gpio du raspberry. L'interface Hat offre l'ensemble des fonctionnalités de pypilot sous forme de menus sur l'interface du panneau LCD. En combinaison avec l'image légère de la distribution TinyPilot et un raspberry miniature ("pizero"), cela donne une implémentation autonome et très compacte de pypilot.

Troisièmement, l'interface **Openplotter**. Comme nous l'avons dit, vous pouvez télécharger le système de navigation marine OpenPlotter, qui inclut pypilot. Spécialement pour OpenPlotter, une interface basée sur python a été ajoutée, avec des fenêtres popup, etc. Cette interface OpenPlotter est typiquement connectée au même pypilot qui tourne sur le raspberry OpenPlotter. Cette interface Openplotter est généralement connectée à la même interface pypilot que celle qui fonctionne sur openplotter raspberry. 

Enfin, il existe une interface pypilot très spéciale, qui prend la forme d'un **plugin pour OpenCPN**. OpenCPN est un logiciel de traçage de cartes nautiques, il dispose d'une carte mobile, etc. Si vous installez le plugin pypilot dans opencpn, vous obtenez un bouton supplémentaire, et lorsque vous le cliquez, une autre interface utilisateur pypilot apparaît. En théorie, ce plugin n'a rien à voir avec opencpn, dans le sens où c'est encore une autre interface utilisateur pypilot. Il est relativement simple et rapide parce qu'il a été programmé en C++, comme OpenCPN, et il est commodément situé sous un bouton, donc il ne prend pas longtemps à démarrer. Ce qui le rend spécial, c'est qu'il possède certaines caractéristiques d'intégration spécifiques avec OpenCPN. Par exemple, il montre sur la carte où pypilot se dirige. Nous y reviendrons plus tard.

***

Ces quatre interfaces utilisateur ont donc toutes en commun de s'interfacer avec le système pypilot par le biais de ce module de tableau noir, qui fait partie du logiciel pypilot. Les véritables fonctions de pypilot sont définies par le logiciel pypilot ; les interfaces utilisateur ne font que les mettre à votre disposition. Il est donc temps de décrire ce que sont réellement ces fonctions pypilot.

***
[Fonctions Pypilot >>>](fonctions-pypilot)
