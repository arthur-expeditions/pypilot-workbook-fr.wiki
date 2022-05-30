Sur l'écran de l'interface utilisateur d'openplotter pypilot, il y a deux autres boutons 'Browser Control' et 'Open'. 'Browser Control' est une bascule, vous pouvez l'activer, et il active l'interface du navigateur. 

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110981380-5a9c6080-8367-11eb-8cf5-785f5263cb42.png"/></p>

Lorsque vous cliquez sur 'Ouvrir', cela démarre un navigateur sur http://localhost:8080, qui est l'endroit où se trouve l'interface du navigateur.

> Note : sur Tinypilot, l'interface se trouve sur le port :80.

En fait, vous pouvez également ouvrir l'interface du navigateur depuis la machine sur laquelle vous exécutez votre client VNC. Il suffit de taper http://10.10.10.1:8080/ et vous voyez apparaître l'interface du navigateur. 
 
<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110981510-8881a500-8367-11eb-8679-792757488941.png"/></p>
 
Au moment où j'écris ces lignes, elle affiche Serveur pypilot : Not Connected. Cela semble être lié à une incompatibilité de bibliothèque qui peut être résolue avec la solution de contournement suivante :

```
sudo pip3 uninstall python-socketio python-engineio flask-socketio
sudo pip3 install "flask-socketio<5" "python-socketio<5"
```

> Note : si vous exécutez pypilot_web [en ligne de commandes](https://github.com/pypilotWorkbook/workbook/wiki/Step-8-Looking-under-the-hood-of-openplotter#running-pypilot-at-the-prompt), pour des raisons de débogage, il fonctionne sur le port 8000 au lieu de 8080, vous devez donc taper http://10.10.10.1:8000.

***
[Étape 5 : l'interface du HAT >>>](etape-5-interface-du-hat)
