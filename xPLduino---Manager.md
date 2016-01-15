# Installation

Afin d'installer le manager sur un PC, un bug nécessite de travaillé sur un version compilé avec les codes sources.

Pour cela : 

 - Télécharger linux mint 13 Maia [Télécharger Linux Mint Maya 13](http://mint-mirror.gwendallebihan.net/isos/stable/13/linuxmint-13-cinnamon-dvd-32bit.iso)

Pour installer Linux Mint 13 sur un PC Windows, il est nécessaire d'installer un machine virtuel

 - Télécharger [Virtual Box 5.0](http://download.virtualbox.org/virtualbox/5.0.12/VirtualBox-5.0.12-104815-Win.exe)

 - Installation de la machine virtuel sur Windows

 - Lancer la VM et créer un configuration VM (Prévoir 15Go de disque dur et 1024 de ram)

 - Charger l'ISO de Linux Mint depuis la VM [Voir Manuel Virtual Machine](http://download.virtualbox.org/virtualbox/UserManual_fr_FR.pdf)

 - Lancer la machine virtuel

 - Faire l'installation de linux mint (Suivre l'installation standard)

 - Une fois l'installation terminé, redémarrer la VM 

 - Dans un terminal, lancer : 
      - sudo apt-get update
      - sudo apt-get install monodevelop  
      - sudo apt-get install gtk-sharp3 (si la ligne du dessus ne fonctionne pas)
      - sudo apt-get install mono-complete (si la ligne du dessus ne fonctionne pas)

 - Télécharger l'application xplduino-Manager [Application xplduino Manager](https://github.com/TheGrumpy/xPLduinoProject/archive/master.zip) 

 - Lancer Monodevelop

 - Ouvrir le projet xplduino-Manager

 - Dans monodevelop, cliquez sur compiler


# Création d'un nouveau projet

