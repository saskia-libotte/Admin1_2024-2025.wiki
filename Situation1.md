# Identification du problème : 
Le directeur se plaint de problèmes de connexion internet ou d'accès aux service de l'entreprise. \
On va donc se mettre sur le pc directeur et faire des tests. 

# Collecte des symptomes : 

On va commencer par faire des tests de bases en lignes de commandes dans le terminale du pc du directeur
* `ip a` fonctionne on a bien reçu une adresse ip du DHCP
* `ping 8.8.8.8` fonctionne on a donc bien accès à internet
\
![image](https://github.com/user-attachments/assets/91a2d2d8-57ea-4c5c-b4c8-a3e14d49f560)

* `ping www.google.com` ne fonctionne pas
\
![image](https://github.com/user-attachments/assets/899b3dfd-5933-4da4-8c23-235020a6e96a)

* `ping www.woodytoys.lab` ne fonctionne pas 
\
![image](https://github.com/user-attachments/assets/eb9e4251-c674-4c31-b616-2c88244ed7e2)

* `nslookup wwww.google.com ou www.woodytoys.lab` renvoie le message REFUSED

# Description du problème : 

Le message `"Temporary failure in name resolution"` veut dire qu'il n'arrive pas à traduire le nom de domaine en adresse ip.\
Le message `"REFUSED"` montre que le DNS refuse les requêtes.

On a surêment un problème au niveau de la configuration du serveur DNS car il ne nous permet même pas de faire de requêtes.\
\
![image](https://github.com/user-attachments/assets/31abd632-df92-4d03-a269-7b439d37f1f3)


# Proposition de solution : 

En allant dans le fichier de configuration qui se trouve dans `etc/bind/named.conf` on se rend compte d'un erreur : \
\
![image](https://github.com/user-attachments/assets/dcf1a830-8061-4a86-9e4e-9cb4811f3d90)
\
On constate ici que le DNS n'est pas du tout configuré pour ecouter les requêtes de notre réseau. En effet dans allow-recursion on a 192.168.1.0/24 alors que notre plage d'adresses IP privées est 192.168.0.0/24. 

Après cette modification au redemarre le server DNS et on refait un `ping www.google.com`. Et on constate que cela fonctionne : \
\
![image](https://github.com/user-attachments/assets/8330cae2-2ca5-4498-a490-ddcad4bbb8b5)



