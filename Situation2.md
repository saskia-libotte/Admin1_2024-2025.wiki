# Identification du problème : 
Le directeur se plaint de problèmes de connexion internet ou d'accès aux service de l'entreprise.
On va donc se mettre sur le pc directeur et faire des tests.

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

On va donc faire une capture de trace avec wireshark avec un filtre sur un `ping www.woodytoys.lab`\
![image](https://github.com/user-attachments/assets/95ffc5ff-2d18-44b0-b17d-220e408898ad)

# Description du problème : 
Le message `NXDOMAIN` montre que le resolver ne trouve pas de correspondance pour le domaine woodytoys.lab .\
On voit grace à la capture de trace que le resolver n'arrive pas à contacter woodytoys.lab.

On ira donc dans le fichier de config `etc/bind/named.conf` du résolver pour voir si la zone woodytoys est bien confidurée. 

# Proposition de solution : 
Le resolver à l'air de ne pas connaitre l'endroit ou se trouve woodytoys.lab néanmoins celui est bien configuré dans le SOA.\
Il faudra donc faire en sorte que le resolver forward la requêtes au SOA pour que celui réponde au client : 
![image](https://github.com/user-attachments/assets/681aba4e-a673-44be-be20-77af17f42815)

Après cela on redemarre le service et on constate que le problème est résolu :




