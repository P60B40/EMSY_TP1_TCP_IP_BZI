# TP1 Linux TCP/IP
## Configuration du réseaux entre la VM et l'hôte en NAT

<img width="741" height="431" alt="configuration NAT VM" src="https://github.com/user-attachments/assets/a78cda61-c415-4739-91fe-f040797fe682" />

Le mode configuration NAT veut dire Network Address Translation, notre machine virtuelle ici agit comme un routeur il va séparer le réseaux "ETML/Internet" et crée un réseau privé.

La différence entre la configuration Bridged et NAT : 
- NAT la VM utilise son propre réseau privé
- Bridge (accès par pont) : la VM va utilisé le même réseau que le PC hôte
 ## Trouver l'ip de la machine hôte et celle de la machine sur la VM
 Pour pouvoir trouver l'ip de notre machine virtuelle il faut utilisé la commande linux
 `sudo ifconfig` (sudo car il faut lancer en mode administrateur)
 
 <img width="650" height="169" alt="image" src="https://github.com/user-attachments/assets/a5bbdf48-4f4f-4ac1-abae-5bac31b7d30d" />

l'adresse ip de ma VM est donc : 192.168.230.128 
Depuis l'hôte il faut entré la commande dans invite de commande windows `ping 192.168.230.128` 

<img width="667" height="235" alt="image" src="https://github.com/user-attachments/assets/f2d0c9ac-3059-4b61-a933-53159dc7532c" />

On observe que 4 paquet de sont envoyé depuis ma machine hôte (windows) jusqu'à ma VM (Linux), aucun paquet n'a été perdu, le temps de réponse (ping) est de moins d'un ms ce qui est normale car les deux "machine" sont en réalités sur le même appareil.
le protocole utilisé est ICMP (Internet Control Message Protocol), une requête est envoyé de l'host "echo request" et une réponse est émise par la VM (serveur) "echo reply".

 <img width="600" height="497" alt="image" src="https://github.com/user-attachments/assets/b0bb8578-268f-4c9c-98a0-53730d82a134" />

Avec le programme Wireshark, il est possible de suivre le chemin des paquets envoyer.


 
