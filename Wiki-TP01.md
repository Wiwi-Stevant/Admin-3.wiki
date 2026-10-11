# Étudiants :
* William Stevant
* Eliott Sauvenière

# Installation and discovery of the Proxmox hypervisor

## Objectif
L'objectif de ce TP est de préparer l'infrastructure que nous allons utiliser pour les TP d'admin 3. Nous allons donc utiliser Proxmox qui possédera 3 VMs, 2 autres Proxmox et un Pfsense. Les 2 sous-proxmox auront aussi 2 VMs plus tard.

## Schéma réseau
<img width="1218" height="832" alt="image" src="https://github.com/user-attachments/assets/315177aa-0335-43cc-9db3-2789443b696c" />

## Connexion à Proxmox
Nous nous sommes rendus sur le Proxmox de l'école via le (liens disponible dans le pdf)[https://hyp-01.lab.ephec-ti.be]. Une fois sur le site, nous entrons notre login (stu06) et notre mot de passe. Ensuite, nous changeons le realm en *Proxmox VE authentication server*.

## Installation
### Pfsense
Nous nous rendons ensuite sur l'hyp-02 -> 4063 (fwns0601). Pour le debut de l'instalation,

#### Interface LAN et WAN
Une fois pfSense installé, nous avons configuré les interfaces LAN et WAN. Nous avons donc lié le WAN à vtnet0, le LAN à vtnet1 et nous avons mis vtnet2 en optionnel.

#### Adresses IP
Une fois les interfaces LAN et WAN configurées, nous passons aux adresses IP. Nous commençons par le WAN, refusons de passer par DHCP et mettons 172.31.90.6/24. Pour le LAN, nous mettons 192.31.90.254. Nous refusons encore le DHCP et ne configurons pas d'adresse IPv6.
<img width="1467" height="816" alt="image" src="https://github.com/user-attachments/assets/154c7965-e45a-40ca-8d87-d51d3e4a1643" />

Une fois cela fait, nous pouvons recommencer, mais sur l'interface du LAN vtnet1. Ici, nous refusons encore le DHCP et mettons l'adresse IP 172.31.80.206/24.
<img width="1467" height="816" alt="image" src="https://github.com/user-attachments/assets/959924a9-3ffd-4c26-983e-c75868b7379b" />

## Configuration de pfSense
Maintenant, nous pouvons nous rendre sur le site de configuration de pfSense depuis les machines de l'EPHEC ou le VDI.
Nous pouvons ensuite aller dans « Connexion à distance » et renseigner l'adresse IP qui nous est fourni : `193.190.65.82:33892`. Ensuite, nous entrons notre HE et notre mot de passe pour accéder à la bonne VM. Maintenant, nous pouvons nous rendre sur le site via l'adresse IP de notre LAN `172.31.80.206` et nous y connecter. 

### Interfaces
Une fois connectés, nous changeons le mot de passe et renommons les interface LAN et OPT1 en MGM et VMN.
<img width="1226" height="550" alt="image" src="https://github.com/user-attachments/assets/7f0d537d-3f92-4f9c-a8ff-52050756d136" />

Maintenant, nous créons une interface dédiée à notre groupe avec vtnet2. Nous avons pas vraiment compris ce que nous devions mettre dans le champ VLAN Tag.
<img width="1226" height="550" alt="image" src="https://github.com/user-attachments/assets/fbd16cd0-7554-4e02-b0b6-43fbf73a3fbc" />

Nous ajoutons cette interface et l'activons dans ses paramètres. Nous lui attribuons également une adresse IPv4 statique du sous résaux 10.6.0.0/24 (10.6.0.254)
<img width="1157" height="881" alt="image" src="https://github.com/user-attachments/assets/64041e87-f0b1-401e-94f4-9653ae016385" />

### Firewall
Maintenant, nous devons nous occuper du firewall en ajoutant une nouvelle règle sur notre nouvelle interface afin de permettre au trafic de VMNet d'être routé vers les autres interfaces si besoin (notamment vers le WAN pour l'accès à Internet).
<img width="1178" height="899" alt="image" src="https://github.com/user-attachments/assets/b3c036bd-9fb0-400f-a710-25436231b9e2" />

### DHCP
Ensuite, nous allons dans les paramètres du DHCP de notre nouvelle interface pour l'activer et y mettre une pool range pour les ip des futures VM.
<img width="1178" height="899" alt="image" src="https://github.com/user-attachments/assets/7d672ccb-2433-4452-9e39-08be4362e521" />

## Installation de Proxmox dans la deuxième VM

Une fois le Proxmox installé, nous pouvons nous rendre sur l'IP de celui-ci depuis le jump server pour y configurer les switchs virtuels.  
<img width="653" height="359" alt="image" src="https://github.com/user-attachments/assets/659ec229-b2e1-44b7-8e0b-dc33c12fe9ab" />

Une fois le linux bridge créé, nous pouvons nous occuper des disques. 
<img width="841" height="483" alt="image" src="https://github.com/user-attachments/assets/6f32e745-09fe-42c3-9c0b-541b57726e33" />

Pour installer Debian, nous allons dans la partie « ISO Images » du disque local et nous collons le lien. Cependant, lorsque nous regardons dans nos fichiers, nous avons la version 13.7.0 et non la 13.1.0. Il faut donc modifier cette partie dans l'URL dans le PDF.  
<img width="669" height="277" alt="image" src="https://github.com/user-attachments/assets/ebf53d63-0127-46cd-bc3e-7007004fd7a0" />

### Test de la connexion VLAN

Nous créons un VLAN avec une adresse IP que nous retirerons par la suite.  
<img width="631" height="397" alt="image" src="https://github.com/user-attachments/assets/86c3323a-b7d9-4f70-a572-bf5e2a360189" />

Nous essayons d'effectuer un ping pour vérifier la connectivité réseau.
<img width="811" height="471" alt="image" src="https://github.com/user-attachments/assets/3917b23a-3f79-42e8-a372-77ec4e994cd3" />
 
### Déploiement des VM
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/5f99b0d6-3b72-47c9-b711-960537acd119" />
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/42e16dd1-4be6-411e-9c7e-5ccfad33db87" />
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/2de40e3a-253f-4aa7-912d-e17547984f87" />
<img width="795" height="598" alt="image" src="https://github.com/user-attachments/assets/6adf61ea-86e5-4533-86bd-af713ccffd43" />

Nous avons un problème avec le DHCP (pas étonnant)
<img width="1919" height="450" alt="image" src="https://github.com/user-attachments/assets/999026b7-bbe6-40c8-ae9a-9394012f107c" />
