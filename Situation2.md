# Identification du problème : 
Le directeur se plaint de problèmes de connexion ou d'accès aux service de l'entreprise.

# Collecte des symptomes : 
Sur le pc direction : 
* ip addr fonctionne le pc a bien reçu une adresse ip dynamique.
On peut voir aussi grace a wireshark que le dhcp donne bien une adresse ip.
![image](https://github.com/user-attachments/assets/7be8fd54-58d1-4028-b82a-29011e8f9f3a)
* `ping 8.8.8.8` fonctionne 
* `ping www.google.com` fonctionne
* `ping www.woodytoys.lab` ne fonctionne pas
* `nslookup www.woodytoys.lab`  renvoit NXDOMAIN
![image](https://github.com/user-attachments/assets/308519c6-743c-4c10-a8b9-af0b9652dded) \
On constate donc que le résolution DNS ne fonctionne pas car le domaine ne peut pas être trouvé ou n'existe pas.
![image](https://github.com/user-attachments/assets/deee4c8a-b1fa-4cea-a70b-75cff617b98f)


# Description du problème : 
On constate quand même que le résolveur fonctionne pour le domaine `www.google.com`. Le problème vient du faire que le DNS n'arrive pas 

# Proposition de solution : 
Il faut faire en sorte que le résolveur qui ne connait pas woodytoys.lab le delegue au serveur qui le connaisse et qui donc répondra au client. \
![image](https://github.com/user-attachments/assets/0fb1dbf8-89f5-4e86-a265-d01acc868f59)
![image](https://github.com/user-attachments/assets/18c2f62c-c69e-42c0-b736-abe002b5b35d)
