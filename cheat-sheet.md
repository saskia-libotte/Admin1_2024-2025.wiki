## RTFM
---------------------------------------------------------------------------------------------------------------

* `man < nom de la page >` : permet de consulter la page du manuel. <br>
* `ls` : permet lister les fichiers et les répertoires. <br>
* `ls -a` : permet lister les fichiers et les répertoires cachés. (Ceux qui commence par un point) <br>
* `ls -l` : permet lister les fichiers et les répertoires avec leurs permissions, taille, proriétaire, ... <br>
* `ls -al` : permet lister les fichiers et les répertoires avec leurs permissions, taille, proriétaire, ... <br>
* `touche < nom du fichier >` : permet de créer uin fichier vide. <br>
*  `grep "expression" < nom du fichier > ` : cherhcer la chaine de caractères "expression" à dans les fichiers ou répertoires spécfiés et affiche les lignes de correspondantes.<br>

## Manipulation de fichiers
---------------------------------------------------------------------------------------------------------------

* `echo "texte" > ou >> < nom du fichier > ` : ">" permet d'écrir dans un fichier mais va l'écraser ">>" lui va ajouter le texte.<br>
* ` vi < nom du fichier > ` : permet d'ouvrir et éditer un fichier.<br>
* `tail (-n*) < nom du fichier > ` : afficher les 10 dernières ligne d'un fichier. On peut changer le nombre de ligne en mettant un chiffre à la place de *. <br>
* ` | ` : le pipe en permet d'executer 2 ou plusieurs commandes ( la commande suivante se base sur l'output de la précedente). <br>
* `useradd` : permet à un compte admin de créer un utilisateur.<br>
* `groupadd < nom du groupe > ` : créer un nouveau groupe. <br>
* ` adduser < nom utilisateur > < nom groupe > ` : permet d'ajouter un utilisateur à un groupe. <br>
* ` chown user file ` : permet donner la propriété d'un fichier a un utilisateur. <br>
* ` chgrp ` : permet de changer l'appartenance d'un ficher a un groupe. <br> 
* ` umask ` : permet la gestion des droits sur la création de fichiers et réperoires.<br>

## Processus
---------------------------------------------------------------------------------------------------------------

* ` ps ` : permet d’afficher les processus qui tournent sur le système. <br>
* ` kill ` : permet de forcer un processus a quitter. <br>
* ` apt-get install ` : permet d'installer une "application". <br> 
* ` apt-get update ` : permet de mettre a jour.<br> 
* ` dpkg ` : permet de voir tout les packages installés. <br>

## Utilitaires réseau
---------------------------------------------------------------------------------------------------------------

* ` ip addr ` : permet d'afficher les informations de configuration des interfaces de la machine. <br>
* ` ping ` : permet de déterminer l’accessibilité d’un ordinateur ou d’un appareil au sein du réseau.<br>
* ` arp ` : permet de manipuler le cache ARP du système. <br>
* ` route ` : permet d'afficher et manipuler la table de routage du moyau. <br>
* ` traceroute ` : permet d'étudier les itinéraires des paquets de réseau. <br>
* ` netstat ` : permet d'analyser et vérifier les connexions réseaux. <br> 

## Connexion à distance et transferts de fichiers
---------------------------------------------------------------------------------------------------------------

* ` ssh host_name ` : permet d'établiure une connexion avec le protocole ssh a une machine dont host_name est l'ip. <br>
* ` SCP ou SFTP ` : permet le transfert de fichiers via le protocole ssh. SFTP offre plus de fonctionalités. <br>
* ` cat ` : permet d'affichier en console le contenu d'un fichier.<br> 
* ` less` : permet d'affichier en console le contenu d'un fichier.<br> 

## Gestion des services
---------------------------------------------------------------------------------------------------------------
* ` systemctl start ssh ` :  permet de démarrer le service ssg. <br>
* ` service --status-all ` : permet de lister les services démarrés sur la machine. <br>
