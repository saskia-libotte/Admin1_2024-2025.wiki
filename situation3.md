# Identification du problème : 
Le directeur se plaint de problèmes de connexion ou d'accès aux service de l'entreprise. On va donc se mettre sur le pc directeur et faire des tests.

# Collecte des symptomes : 
* `ip a` fonctionne on a bien reçu une adresse ip du DHCP
* `ping 8.8.8.8` fonctionne on a donc bien accès à internet
![image](https://github.com/user-attachments/assets/114f0e8b-d4c1-4544-9789-d450553e4865)

* `ping www.google.com` fonctionne on a bien une réponse de google.com
![image](https://github.com/user-attachments/assets/792819a5-6a45-4fce-8cbd-c59066c56dc4)

* `ping www.woodytoys.lab` ne fonctionne pas 
![image](https://github.com/user-attachments/assets/e7db0942-3214-4884-8fa8-2553926352c6)

* `nslookup www.woodytoys.lab` renvoit le message SERVFAIL

# Description du problème : 

# Proposition de solution : 