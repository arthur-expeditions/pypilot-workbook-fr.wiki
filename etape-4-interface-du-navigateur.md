Sur l'écran de l'interface utilisateur pypilot d'openplotter, il y a deux boutons `Browser Control` et `Open`. 

* `Browser Control` est un bouton à bascule qui active ou non l'interface web du pypilot.
* Cliquer sur `Ouvrir` démarre un navigateur web sur http://localhost:8080 affichant l'interface du pypilot.

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110981380-5a9c6080-8367-11eb-8cf5-785f5263cb42.png"/></p>

> Note : sur Tinypilot, l'interface se trouve sur le port :80.

Vous pouvez également ouvrir l'interface du navigateur depuis la machine sur laquelle vous exécutez votre client VNC ou toute autre machine branchée sur le même réseau. Il suffit de taper http://10.10.10.1:8080/ dans un navigateur et vous voyez apparaître l'interface du pypilot.

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110981510-8881a500-8367-11eb-8679-792757488941.png"/></p>

> Note : si vous exécutez `pypilot_web` [en ligne de commande](https://github.com/pypilotWorkbook/workbook/wiki/Step-8-Looking-under-the-hood-of-openplotter#running-pypilot-at-the-prompt), pour des raisons de débogage, il fonctionne sur le port 8000 au lieu de 8080, vous devez donc taper http://10.10.10.1:8000.

***
[Étape 5 : l'interface du HAT >>>](etape-5-interface-du-hat)
