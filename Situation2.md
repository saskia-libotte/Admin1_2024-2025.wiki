# Identification du problème : 
Le directeur se plaint de problèmes de connexion ou d'accès aux service de l'entreprise.

# Collecte des symptomes : 
Sur le pc direction : 
* ip addr fonctionne on a donc bien accès à internet
* `ping 8.8.8.8` fonctionne on a bien accès à internet
![image](https://github.com/user-attachments/assets/e493d489-d39f-41ae-959a-938de0c0fbee)

* `ping www.google.com` fonctionne, on arrive à atteindre google.com
![image](https://github.com/user-attachments/assets/2ca927ea-7131-4b7b-989c-fcadd7259eaa)

* `ping www.woodytoys.lab` ne fonctionne pas
![image](https://github.com/user-attachments/assets/6af2d145-c6b8-49bb-8742-08e66bfb223f)

* `nslookup www.woodytoys.lab`  renvoit NXDOMAIN
![image](https://github.com/user-attachments/assets/937be459-d859-40cc-8466-88545150ccfb)

On va donc faire une capture de trace avec wireshark
![image](https://github.com/user-attachments/assets/95ffc5ff-2d18-44b0-b17d-220e408898ad)

# Description du problème : 
Le message `NXDOMAIN` monte que le serveur DNS ne trouve pas de correspondance pour le domaine woodytoys.lab.\

# Proposition de solution : 


