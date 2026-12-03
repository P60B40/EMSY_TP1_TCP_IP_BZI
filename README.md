# TP1 Linux TCP/IP
## Configuration du réseaux entre la VM et l'hôte en NAT

<img width="741" height="431" alt="configuration NAT VM" src="https://github.com/user-attachments/assets/a78cda61-c415-4739-91fe-f040797fe682" />

Le mode configuration NAT veut dire Network Address Translation, notre machine virtuelle ici agit comme un routeur il va séparer le réseaux "ETML/Internet" et crée un réseau privé.

La différence entre la configuration Bridged et NAT : 
- NAT la VM utilise son propre réseau privé
- Bridge (accès par pont) : la VM va utilisé le même réseau que le PC hôte
 ## Trouver l'ip de la machine hôte et celle de la machine sur la VM
 Pour pouvoir trouver l'ip de notre machine virtuelle il faut utilisé la commande
 `sudo ifconfig` (sudo car il faut lancer en mode administrateur)
 
 
