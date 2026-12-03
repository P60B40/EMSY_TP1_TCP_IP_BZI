# TP1 Linux TCP/IP
## Configuration du réseaux entre la VM et l'hôte en NAT

<img width="741" height="431" alt="configuration NAT VM" src="https://github.com/user-attachments/assets/a78cda61-c415-4739-91fe-f040797fe682" />

### Question 1 Que signifie la configuration NAT
Le mode de configuration NAT (Network Address Translation) permet à la machine virtuelle d'accéder au réseau via la machine hôte. VMware crée un réseau privé entre l'hôte et la VM, puis traduit les adresses afin de permettre l'accès au réseau externe (ETML/Internet)
### Question 2 Quelle est la différence entre Bridge et NAT
La différence entre les modes NAT et Bridged est la suivante :

- NAT : la machine virtuelle utilise un réseau privé créé par VMware.
- Bridged (accès par pont) : la machine virtuelle est directement connectée au même réseau que la machine hôte.
 ## Trouver l'ip de la machine hôte et celle de la machine sur la VM
 ### Question 3 Quelle commande est utilisé pour trouver cette information
 Pour pouvoir trouver l'ip de notre machine virtuelle il faut utilisé la commande linux `sudo ifconfig` (sudo car il faut lancer en mode administrateur)
 
 <img width="650" height="169" alt="image" src="https://github.com/user-attachments/assets/a5bbdf48-4f4f-4ac1-abae-5bac31b7d30d" />

 Pour trouver celle de l'hôte, sur le terminal windows `ipconfig`

 <img width="696" height="300" alt="image" src="https://github.com/user-attachments/assets/e85a1078-19c3-4ae5-a3bc-649dfa2bb30d" />

### Question 4 Observation
- L'adresse IP de ma machine virtuelle est : 192.168.230.128
- L'adresse IP de la machine hôte est : 192.168.230.1

On constate que les deux machines appartiennent au même réseau, car elles possèdent le même préfixe réseau `192.168.230`. Seul le dernier nombre de l'adresse IP change, ce qui permet d'identifier chaque machine de manière unique sur ce réseau.

### Question 5 Commande ping et protocole
Depuis l'hôte il faut entré la commande dans invite de commande windows `ping 192.168.230.128` 

<img width="667" height="235" alt="image" src="https://github.com/user-attachments/assets/f2d0c9ac-3059-4b61-a933-53159dc7532c" />

Depuis la machine virtuelle on utilise la commande `ping 192.168.230.1`

<img width="500" height="357" alt="image" src="https://github.com/user-attachments/assets/240ed580-49f1-483a-9b61-e376d2602ee3" />

Le protocole utilisé est ICMP (Internet Control Message Protocol). La machine hôte envoie un message « Echo Request » et la machine virtuelle répond avec un message « Echo Reply »

 <img width="600" height="497" alt="image" src="https://github.com/user-attachments/assets/b0bb8578-268f-4c9c-98a0-53730d82a134" />

### Question 6 Analyse de Wireshark
Grâce à Wireshark, il est possible d'observer les paquets ICMP échangés entre la machine hôte et la machine virtuelle et d'analyser les informations contenues dans ceux-ci. Un filtre permettant de voir uniquement les messages ICMP sera implémenté pour la lisibilité

<img width="1043" height="202" alt="image" src="https://github.com/user-attachments/assets/78ad4644-9426-4e92-af78-c72989b3840c" />

On observe ici deux adresses IP : celle de la machine hôte (192.168.230.1) et celle de la machine virtuelle (192.168.230.128).

On remarque également les 4 requêtes « Echo Request » envoyées par la machine hôte ainsi que les 4 réponses « Echo Reply » retournées par la machine virtuelle.

Cette capture confirme que le protocole utilisé par la commande `ping` est ICMP (Internet Control Message Protocol).

**Remarque :** Il est important de rappeler que le mot `sudo` doit être placé avant chaque commande exécutée sur la machine virtuelle Linux, car il permet de lancer la commande avec les droits administrateur. Sans ces privilèges, certaines commandes ne fonctionneront pas. 
## Ouverture d'une session telnet depuis l'hôte
