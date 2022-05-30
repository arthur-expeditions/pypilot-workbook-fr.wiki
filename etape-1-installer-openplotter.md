La première chose à faire est d'installer openplotter, car c'est de loin le moyen le plus simple et le plus rapide de faire fonctionner pypilot. 

Pour installer openplotter, il suffit de suivre les instructions sur [ce lien] (https://openplotter.readthedocs.io/en/latest/getting_started/installing.html) : Installation / Basic. Vous avez seulement besoin d'une carte SD, d'un Raspberry Pi et d'un lecteur de carte SD. Le terme "Headless" signifie que vous n'avez pas besoin de connecter un écran, une souris ou un clavier à votre Raspberry : vous accédez au Raspberry par VNC, une sorte de bureau à distance.
* Téléchargez 'Openplotter Headless' depuis [ce lien] (https://openplotter.readthedocs.io/en/latest/getting_started/downloading.html), et décompressez-le. J'ai obtenu un fichier image appelé 2020-12-16-OpenPlotter-v2-Headless.img après l'avoir décompressé.
* Gravez ce fichier sur la carte SD avec le [Raspberry Pi Imager] (https://www.raspberrypi.org/software/). Dans la liste déroulante du système d'exploitation, faites défiler jusqu'en bas, 'Use Custom', puis sélectionnez le fichier .img.
* Lorsque la carte SD a été écrite, sortez-la du lecteur de carte SD, **stick** dans le Raspberry, et branchez le cordon d'alimentation dans le raspberry.

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110975789-7819fc00-8360-11eb-8c05-6d49a67040b3.png"/></p>

* Au bout de 2 minutes maximum, vous verrez apparaître un point d'accès Wi-Fi, appelé 'openplotter'. Connectez votre ordinateur à ce point. Le mot de passe Wi-Fi est 12345678.
* Windows a la mauvaise habitude d'interrompre les connexions Wi-Fi lorsqu'il n'arrive pas à envoyer un ping à Bill Gates. Gardez donc un œil sur votre connexion, vous devrez peut-être vous reconnecter plusieurs fois.
* Si la connexion est établie, vous obtiendrez une adresse IP dans la plage 10.10.10.0 et vous pourrez envoyer un ping à 10.10.10.1. C'est votre openplotter raspberry.
* Téléchargez maintenant RealVNC VNC Viewer depuis [ici] (https://www.realvnc.com/en/connect/download/viewer/windows/). Ouvrez-le et connectez-vous à 10.10.10.1:5900. Le nom d'utilisateur est pi, le mot de passe est raspberry. Vous verrez le bureau et il y aura un avertissement. Si vous êtes sous Linux, vous pouvez utiliser Remmina (ubuntu) ou un autre client VNC.
* Ok l'avertissement, et appuyez sur Next plusieurs fois. En cours de route, vous devez donner un nouveau mot de passe pour l'utilisateur pi. À la fin, voici ce que vous voyez :

<p align="center"><img width="70%" src="https://user-images.githubusercontent.com/17980560/110821795-b516bd80-8290-11eb-9b91-c281b9c4ad36.png"/></p>

* N'oubliez pas de vous offrir quelque chose d'agréable ! Vous avez franchi la première étape.

***
[Etape 2 : Installer Pypilot >>>](etape-2-installer-pypilot)
