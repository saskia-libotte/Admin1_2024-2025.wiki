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
![image](https://github.com/user-attachments/assets/0c2b5b6b-0b53-4a23-b422-a0a39b1171ce)

On va faire une capture de trace avec wireshark afin de voir ce qui se passe lorsqu'on ping woodytoys.lab : 
![image](https://github.com/user-attachments/assets/27e2386e-3406-4006-987f-6acd22756be2)

# Description du problème : 
On constate donc avec le message SERVFAIL et la trace wireshark que le resolver n'arrive pas à resoudre la requêtes. 
# Proposition de solution : 

Dans le fichier named.conf on constate qu il n'y a pas de zone pour woosytoys.lab