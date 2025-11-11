# Exercices-de-troubleshooting-DHCP N°2

Auteur(s) :Audrey Ravalison
Date :11/11/25
## 1. Bug Report
En observant le réseau de WoodyToys, j’ai remarqué que les deux machines, celle de la direction et celle de l’atelier, avaient la même adresse IP. C’est ce qui expliquait la connexion instable et le fait qu’un seul poste pouvait accéder à Internet à la fois. J’ai donc décidé d’aller vérifier la configuration du serveur DHCP pour comprendre pourquoi il attribuait la même adresse aux deux ordinateurs.

## 2. Collecte des symptômes

Machine utilisée : PC de la direction et PC de l’atelier
But : Vérifier les adresses IP attribuées
Commande utilisée : ip a
Résultat attendu : Chaque machine doit avoir une IP différente (par exemple 192.168.0.11 et 192.168.0.12).
Résultat obtenu : Les deux machines ont la même adresse IP (192.168.0.10).
Analyse : Cela explique les coupures : quand deux machines partagent la même IP, une seule peut communiquer correctement avec Internet.

<img width="1235" height="775" alt="image" src="https://github.com/user-attachments/assets/9b485b16-2bca-4bc8-890b-ccc15b84a226" />
<img width="1233" height="756" alt="image" src="https://github.com/user-attachments/assets/c6a8bb1c-d380-42cb-899f-11c9e1efe2f1" />

### Liste des outils 👍
Wireshark, nano, ping, ip a, dhcpd -d, named -g


## 3. Identification et description du problème

J’ai vérifié la configuration du serveur DHCP avec la commande nano /etc/dhcp/dhcpd.conf. J’ai vu que la plage d’adresses IP était définie sur une seule adresse : range 192.168.0.10 192.168.0.10;. C’est donc pour cela que les deux machines recevaient la même IP et ne pouvaient pas se connecter en même temps. J’ai corrigé cette plage en la changeant pour range 192.168.0.3 192.168.0.253;, puis j’ai redémarré les appareils. Pour finir, j’ai testé la connexion avec la commande ping 8.8.8.8 sur les deux postes, et tout fonctionnait normalement : les deux pouvaient accéder à Internet en même temps.

Hypothèse :
Le consultant a modifié la configuration du DHCP en limitant la plage d’adresses IP à une seule adresse (192.168.0.10), ce qui provoque un conflit entre les postes.

## 4. Proposition de solution

J’ai corrigé le problème en modifiant la configuration du serveur DHCP. La plage d’adresses IP a été élargie pour permettre d’attribuer des adresses différentes à chaque machine. Après avoir redémarré le serveur et les deux postes, j’ai vérifié avec la commande ip a que les ordinateurs avaient bien des IP distinctes. j'ai fait un test de connexion avec "ping 8.8.8.8" a confirmé que tout fonctionnait normalement : les deux machines peuvent maintenant se connecter à Internet en même temps, et la connexion est stable.

<img width="1225" height="744" alt="image" src="https://github.com/user-attachments/assets/06d42977-c7e9-4d62-93c2-aabf0201daad" />
<img width="1209" height="723" alt="image" src="https://github.com/user-attachments/assets/8c0f2873-0fb9-4a3c-972a-293fc424b43c" />



