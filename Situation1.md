# Identification du problème : 
Le directeur se plaint de problèmes de connexion internet ou d'accès aux service de l'entreprise. \
On va donc se mettre sur le pc directeur et faire des tests. 

# Collecte des symptomes : 

On va commencer par faire des tests de bases en lignes de commandes dans le terminale du pc du directeur
* `ip a` fonctionne on a bien reçu une adresse ip du DHCP
* `ping 8.8.8.8` fonctionne on a donc bien accès à internet
![image](https://github.com/user-attachments/assets/91a2d2d8-57ea-4c5c-b4c8-a3e14d49f560)

* `ping www.google.com` ne fonctionne pas
![image](https://github.com/user-attachments/assets/899b3dfd-5933-4da4-8c23-235020a6e96a)

* `ping www.woodytoys.lab` ne fonctionne pas 
![image](https://github.com/user-attachments/assets/eb9e4251-c674-4c31-b616-2c88244ed7e2)

* `nslookup wwww.google.com ou www.woodytoys.lab` renvoie le message REFUSED

# Description du problème : 

Le message `Temporary failure in name resolution` veut dire qu'il n'arrive pas à traduire le nom de domaine en adresse ip.\
Le message REFUSED montre que le DNS refuse les requêtes. 

# Proposition de solution : 