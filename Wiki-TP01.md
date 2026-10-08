# Installation and discovery of the Proxmox hypervisor

## Objectif

## schema
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/1fd7d71e-92f2-45d3-93eb-6e6a57a93c27" />

## connection proxmox
nous nous somme rendu sur le Proxmox de l'école via le (liens disponible dans le pdf)[https://hyp-01.lab.ephec-ti.be]. une fois sur le site, nous entrons notre login (stu06) et notre mot de passe, ensuite nous changeons le realm en *Proxmox VE authentication server*.

## instalation
### Pfsense
nous nous rendons ensuite sur l'hyp-02 -> 4063 (fwns0601). Pour le debut de l'instalation,






#### interface vlan et wan
une fois pfsense instaler, nous avons configurer les interface vlan et wan, nosu acons donc lier le wan au vtnet0, le lan au vtnet1 et nous acons mis le vtnet2 en optionnel.

#### adresse ip
une fois les vlan et wan configurer, nous passons aux adresse ip. on commence par le wan, refuson de passer par DHCP et on met 172.31.90.6/24. pour le lan, nous mettons 192.31.90.254. nous refusons encore le dhcp et ne mettons pas d'ipv6
<img width="1467" height="816" alt="image" src="https://github.com/user-attachments/assets/154c7965-e45a-40ca-8d87-d51d3e4a1643" />

une fois cela fait, on peux recommencer mais sur l'interface du lan vtnet1. ici nous refuson encore le dhcp et mettons l'ip 172.31.80.206/24.
<img width="1467" height="816" alt="image" src="https://github.com/user-attachments/assets/959924a9-3ffd-4c26-983e-c75868b7379b" />

## Configuration de Pfsens
maintenant, nous pouvons nous rendre sur le site de configuration de pfsens depuis les machine ephec ou le VDI.
nous pouvons ensuite aller sur connection a distance et rensegner l'ip qui nous est fournis `193.190.65.82:33892`. ensuite, nous entrons notre he et le mot de passe et nous arrivons sur la bonne vm. maintenant, nous pouvons nous rendre sur le site via l'ip de notre lan `172.31.80.206` et nous y connecter. 

une fois connecter, nous changeons le mot de passe et renommons les interface LAN et OPT1 en MGM et VMN.


