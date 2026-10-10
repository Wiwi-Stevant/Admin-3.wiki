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

### Interface
une fois connecter, nous changeons le mot de passe et renommons les interface LAN et OPT1 en MGM et VMN.
<img width="1226" height="550" alt="image" src="https://github.com/user-attachments/assets/7f0d537d-3f92-4f9c-a8ff-52050756d136" />

maintenant, nous faisons une interface dédié a notre groupe avec vtnet2(ne sais pas ce qu'il faut faire dans vlan tag type)
<img width="1226" height="550" alt="image" src="https://github.com/user-attachments/assets/fbd16cd0-7554-4e02-b0b6-43fbf73a3fbc" />

nous ajoutons cette interface et l'activons dans ses parametre. nous lui donnons aussi une ipv4 statique du sous résaux 10.6.0.0/24 (10.6.0.254)
<img width="1157" height="881" alt="image" src="https://github.com/user-attachments/assets/64041e87-f0b1-401e-94f4-9653ae016385" />

### Firewall
maintenant, nous devons nous occuper du firewall en ajoutant une nouvelle regle pour la nouvelle interface pour que le trafic de VMNet sois routé vers les autres interfaces si besoin (notamment vers le WAN pour l'accès à Internet).
<img width="1178" height="899" alt="image" src="https://github.com/user-attachments/assets/b3c036bd-9fb0-400f-a710-25436231b9e2" />

### DHCP
ensuite on vas dans les parametre du dhcp pour la nouvelle interface pour l'activer et y mettre une pool range pour les ip des future vm.
<img width="1178" height="899" alt="image" src="https://github.com/user-attachments/assets/7d672ccb-2433-4452-9e39-08be4362e521" />

## installation du de proxmox dans la 2eme vm

bla bla bla

une fois le proxmox installer, on peux se rendre sur l'ip de celui ci depuis le jump serveur pour y configurer les switchs virtuel
<img width="653" height="359" alt="image" src="https://github.com/user-attachments/assets/659ec229-b2e1-44b7-8e0b-dc33c12fe9ab" />

une fois le linux bridge fait, on peut s'occuper des disque 
<img width="841" height="483" alt="image" src="https://github.com/user-attachments/assets/6f32e745-09fe-42c3-9c0b-541b57726e33" />

pour installer debian, on vas dans la partie iso image du disque local et on colle le lien. seulement, quand on regarde dans nos fichier on a la version 13.7.0 et non la 13.1.0, il faut donc changer cette partie dans l'url du pdf.
<img width="669" height="277" alt="image" src="https://github.com/user-attachments/assets/ebf53d63-0127-46cd-bc3e-7007004fd7a0" />

### on teste que la connection vlan

on cree un vlan avec une ip 
<img width="631" height="397" alt="image" src="https://github.com/user-attachments/assets/86c3323a-b7d9-4f70-a572-bf5e2a360189" />

on essaye de ping (ici j'ai fait de la merde car je ping depuis le proxmod tout au dessus (de dehors du jump serveur) et en plus je ping la mauvaise ip (quand je fait les chose correctement ça marche pas mais vsy on aura les probleme plus tard tant pis))
<img width="616" height="448" alt="image" src="https://github.com/user-attachments/assets/94a0788e-260b-4e2a-8b8e-b08bb158c9c7" />
 
### deploiment des vm
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/5f99b0d6-3b72-47c9-b711-960537acd119" />
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/42e16dd1-4be6-411e-9c7e-5ccfad33db87" />
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/2de40e3a-253f-4aa7-912d-e17547984f87" />
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/6adf61ea-86e5-4533-86bd-af713ccffd43" />

probleme avec le dhcp (pas étonnant)
<img width="1919" height="926" alt="image" src="https://github.com/user-attachments/assets/999026b7-bbe6-40c8-ae9a-9394012f107c" />
