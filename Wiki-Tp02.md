# Labo 2 — Clustering et SAN avec Proxmox VE

## 0. Pré-requis : 
Avant de commencer le Tp, nous avons besoin d'une seconde VM dans le même hyperviseur. Mais nous rencontrons un problème, il nous reste plus que 7,27 Giga de stoquage. Nous avons du réinstaller la 1ère VM pour  pouvoir mettre les 2 VM avec 7Go de stockage.  

**CAPTURE 01 — Création de la deuxième Vm**

<img width="785" height="595" alt="image" src="https://github.com/user-attachments/assets/0e775d1e-44c6-4971-877f-2db68ed27005" />

## 1. Introduction

Dans le cadre du cours d'Administration des réseaux, ce deuxième laboratoire a pour objectif de mettre en place un cluster de deux hyperviseurs Proxmox VE et de leur fournir un stockage partagé via un SAN iSCSI.

Le laboratoire permet de découvrir le fonctionnement d'un cluster, la communication entre plusieurs hyperviseurs, l'utilisation d'un réseau dédié aux migrations et la configuration d'un stockage partagé.

Les principales tâches réalisées sont :

- Configuration des réseaux SAN et migration.
- Création d'un cluster Proxmox.
- Ajout d'un deuxième hyperviseur au cluster.
- Configuration du réseau de migration.
- Connexion à un serveur SAN via iSCSI.
- Configuration d'un stockage LVM partagé.
- Vérification de l'accessibilité du stockage depuis les deux hyperviseurs.
- Préparation de la migration d'une machine virtuelle.

---

## 2. Présentation de l'infrastructure

Le laboratoire est réalisé sur l'infrastructure EPHEC, à partir de l'hyperviseur physique `hyp-02`.

Notre groupe est le groupe 6.

### 2.1 Hyperviseurs utilisés

| Paramètre | Hyperviseur 1 | Hyperviseur 2 |
|---|---|---|
| Nom | hyp06 | pve |
| Adresse de gestion | 172.31.80.6/24 | 172.31.80.106/24 |
| Adresse SAN | 10.250.0.6/24 | 10.250.0.106/24 |
| Adresse migration | 10.250.1.6/24 | 10.250.1.106/24 |
| Réseau des VM | vmnets | vmnets |
| Machines virtuelles initiales | VM 100 et VM 101 | Aucune |

Le premier hyperviseur, `hyp06`, contient les machines virtuelles existantes. Il est donc utilisé pour créer le cluster.

Le deuxième hyperviseur, `pve`, rejoint ensuite ce cluster.

### 2.2 Réseaux utilisés

| Réseau | Fonction |
|---|---|
| 172.31.80.0/24 | Administration des hyperviseurs |
| 10.250.0.0/24 | Communication avec le SAN |
| 10.250.1.0/24 | Migration et communication du cluster |
| vmnets | Réseau des machines virtuelles, avec VLAN |

Le réseau SAN utilise un MTU de 9000 afin de permettre l'utilisation de trames Jumbo.


---

## 3. Configuration réseau des hyperviseurs

### 3.1 Identification des interfaces réseau

Les interfaces réseau ont été identifiées à partir des adresses MAC dans la configuration matérielle des machines virtuelles Proxmox.

La correspondance utilisée est identique sur les deux hyperviseurs :

| Interface | Réseau | Bridge |
|---|---|---|
| nic0 | Gestion | vmbr0 |
| nic1 | Réseau des VM | vmnets |
| nic2 | Migration | migration |
| nic3 | SAN | san |

Cette identification est importante pour éviter d'associer un bridge au mauvais réseau.

### 3.2 Configuration du premier hyperviseur : hyp06

Depuis l'interface web Proxmox :

`hyp06 → System → Network`

Les bridges suivants ont été configurés :

**Bridge vmbr0**

- Interface physique : `nic0`
- Adresse IP : `172.31.80.6/24`
- Passerelle : `172.31.80.254`

**Bridge vmnets**

- Interface physique : `nic1`
- Aucune adresse IP
- VLAN aware : activé

**Bridge migration**

- Interface physique : `nic2`
- Adresse IP : `10.250.1.6/24`

**Bridge san**

- Interface physique : `nic3`
- Adresse IP : `10.250.0.6/24`
- MTU : `9000`

Le MTU 9000 a également été configuré sur l'interface physique `nic3`.

**CAPTURE 02 — Configuration réseau de hyp06**
<img width="1102" height="254" alt="image" src="https://github.com/user-attachments/assets/8434742f-a178-4d71-9efc-4621254e80ae" />

### 3.3 Configuration du deuxième hyperviseur : pve

La même configuration a été réalisée sur `pve`, en adaptant les adresses IP.

**Bridge vmbr0**

- Interface physique : `nic0`
- Adresse IP : `172.31.80.106/24`
- Passerelle : `172.31.80.254`

**Bridge vmnets**

- Interface physique : `nic1`
- Aucune adresse IP
- VLAN aware : activé

**Bridge migration**

- Interface physique : `nic2`
- Adresse IP : `10.250.1.106/24`

**Bridge san**

- Interface physique : `nic3`
- Adresse IP : `10.250.0.106/24`
- MTU : `9000`

**CAPTURE 03 — Configuration réseau de pve**
<img width="1181" height="256" alt="image" src="https://github.com/user-attachments/assets/e1af2ce2-9836-42fc-aa55-a94a740513e1" />

### 3.4 Vérification de la configuration réseau

Avant d'appliquer les modifications, le fichier de configuration a été consulté :

```bash
cat /etc/network/interfaces.new
```

Après vérification, les modifications ont été appliquées depuis l'interface graphique avec le bouton `Apply Configuration`.

Les adresses IP ont ensuite été vérifiées :

```bash
ip -br addr
```

Des tests de connectivité ont été effectués entre les deux hyperviseurs.

Depuis `hyp06` :

```bash
ping -c 4 172.31.80.106
ping -c 4 10.250.0.106
ping -c 4 10.250.1.106
```

Ces commandes permettent de tester respectivement :

- Le réseau de gestion.
- Le réseau SAN.
- Le réseau de migration.

Les tests ont permis de poursuivre la configuration du cluster.

---

## 4. Préparation du cluster

### 4.1 Vérification des noms d'hôtes

Avant la création du cluster, nous avons vérifié les noms des hyperviseurs :

```bash
hostname -f
cat /etc/hosts
```

Sur `hyp06`, le nom complet est :

```text
hyp06.lab.ephec-ti.be
```

Sur `pve`, le nom complet est :

```text
pve.ephec-ti.be
```

Les fichiers `/etc/hosts` ont été complétés afin que les deux hyperviseurs puissent résoudre leurs noms respectifs.

Correspondances utilisées :

```text
172.31.80.6 hyp06.lab.ephec-ti.be hyp06
172.31.80.106 pve.ephec-ti.be pve
```

La résolution a été testée avec :

```bash
getent hosts hyp06
getent hosts pve
```

### 4.2 Vérification de l'absence de cluster

Sur les deux hyperviseurs :

```bash
pvecm status
```

Avant la création du cluster, la commande indiquait :

```text
Error: Corosync config '/etc/pve/corosync.conf' does not exist
```

Ce message était normal, car les hyperviseurs ne faisaient encore partie d'aucun cluster.

---

## 5. Création du cluster Proxmox

### 5.1 Création sur hyp06

Le cluster a été créé depuis le premier hyperviseur, celui contenant déjà les machines virtuelles.

Chemin dans Proxmox :

`Datacenter → Cluster → Create Cluster`

Paramètres utilisés :

| Paramètre | Valeur |
|---|---|
| Cluster Name | cluster-6 |
| Link | 0 |
| Cluster Network | 10.250.1.6 |

Le réseau de migration a été sélectionné pour les communications Corosync.

**CAPTURE 04 — Création du cluster**

<img width="645" height="242" alt="Screenshot 2026-10-27 153806" src="https://github.com/user-attachments/assets/8c8b568d-3f62-4c82-924c-5dd0b17c6623" />

### 5.2 Vérification du cluster

Après la création :

```bash
pvecm status
```

Le résultat indiquait notamment :

```text
Name: cluster-6
Nodes: 1
Quorate: Yes
```

Le cluster fonctionnait avec un premier nœud.


---

## 6. Ajout du deuxième hyperviseur

### 6.1 Vérification des machines virtuelles

Avant de joindre `pve` au cluster, nous avons vérifié qu'il ne contenait aucune machine virtuelle ni aucun conteneur.

Commandes :

```bash
qm list
pct list
```

Les deux commandes ne retournaient aucune machine.

### 6.2 Récupération des informations du cluster

Sur `hyp06` :

`Datacenter → Cluster → Join Information`

Les informations de connexion ont été copiées avec `Copy Information`.

### 6.3 Ajout de pve

Sur le deuxième hyperviseur :

`Datacenter → Cluster → Join Cluster`

Les informations copiées depuis `hyp06` ont été collées.

Paramètres utilisés :

- Cluster existant : `cluster-6`
- Serveur distant : `hyp06`
- Adresse de migration du deuxième nœud : `10.250.1.106`
- Authentification : compte root du premier hyperviseur

La tâche d'ajout a affiché notamment :

```text
Login succeeded
Join request OK
```

Le deuxième hyperviseur a ensuite rejoint le cluster.

**CAPTURE 05 — Ajout de pve**

<img width="804" height="507" alt="Screenshot 2026-10-27 154332" src="https://github.com/user-attachments/assets/4dc4b4bf-a542-4588-81e7-6f527e50373b" />

### 6.4 Vérification finale du cluster

La commande suivante a été exécutée sur les deux hyperviseurs :

```bash
pvecm status
```

Résultat obtenu :

```text
Name: cluster-6
Nodes: 2
Quorate: Yes
```

Membres du cluster :

```text
10.250.1.6
10.250.1.106
```

Le cluster dispose de deux nœuds et du quorum.

**CAPTURE 06 — Cluster avec deux nœuds**

<img width="1910" height="600" alt="Screenshot 2026-10-27 155204" src="https://github.com/user-attachments/assets/619fc0a7-74e5-4e65-9005-2c44bdbd3eff" />

## 7. Configuration du réseau de migration

Le réseau de migration a été configuré au niveau du Datacenter.

Chemin :

`Datacenter → Options → Migration Settings → Edit`

Paramètres :

| Paramètre | Valeur |
|---|---|
| Type | Secure |
| Network | 10.250.1.0/24 |

Dans la liste déroulante, l'interface `migration` associée à `10.250.1.6/24` a été sélectionnée.

Cette configuration permet à Proxmox d'utiliser le réseau dédié pour les transferts liés aux migrations des machines virtuelles.  

**CAPTURE 07 — Migration Settings**  

<img width="346" height="148" alt="image" src="https://github.com/user-attachments/assets/d6050811-f3e3-4c00-bc2f-0b8c12e7077d" />


## 8. Configuration du stockage SAN iSCSI

### 8.1 Présentation du SAN

Le serveur SAN est fourni par l'infrastructure EPHEC.

L'hyperviseur physique utilisé étant `hyp-02`, l'adresse du portail iSCSI est :

```text
10.250.0.202
```

Le groupe utilise la cible iSCSI suivante :

```text
iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group06
```

### 8.2 Ajout du stockage iSCSI

Chemin :

`Datacenter → Storage → Add → iSCSI`

Configuration :

| Paramètre | Valeur |
|---|---|
| ID | san-iscsi |
| Portal | 10.250.0.202 |
| Target | iqn.2005-10.org.freenas.ctl:iqn.2024-10.local:group06 |
| Nodes | All (No restrictions) |
| Enable | Activé |
| Use LUNs directly | Désactivé |

Le stockage a été ajouté au Datacenter.

**CAPTURE 08 — Configuration iSCSI**  

<img width="607" height="253" alt="image" src="https://github.com/user-attachments/assets/07e02c4a-1cba-478a-9b4c-9af338a4f661" />

---

## 9. Configuration du stockage LVM partagé

### 9.1 Identification du disque iSCSI

Avant de configurer le LVM, les disques ont été examinés avec :

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,WWN,MOUNTPOINTS
```

Un disque iSCSI de 500 GiB a été détecté :

```text
sda 500G disk LVM2_member iSCSI Disk
```

La présence de `LVM2_member` indiquait qu'un volume physique LVM existait déjà sur le disque.

### 9.2 Identification du Volume Group existant

Commandes utilisées :

```bash
pvs
vgs
```

Résultat :

```text
PV         VG      PSize    PFree
/dev/sda   ezeqdfg 499.99g  499.99g
```

Le Volume Group `ezeqdfg` existait déjà et ne contenait aucun volume logique.

Afin d'éviter de réinitialiser le disque SAN, nous avons choisi de réutiliser ce Volume Group.

### 9.3 Vérification sur les deux hyperviseurs

La commande suivante a été exécutée sur `hyp06` et `pve` :

```bash
pvs -o pv_name,vg_name,pv_uuid
```

Les deux serveurs ont retourné le même UUID pour le disque SAN :

```text
8HyJ1m-KcBW-KbNH-viD1-qD5Z-pdmt-aSc19M
```

Cette correspondance confirme que les deux hyperviseurs détectent le même volume physique LVM.

### 9.4 Ajout du stockage LVM dans Proxmox

Chemin :

`Datacenter → Storage → Add → LVM`

Configuration :

| Paramètre | Valeur |
|---|---|
| ID | san-lvm |
| Base storage | Existing volume group |
| Volume group | ezeqdfg |
| Content | Disk image, Container |
| Nodes | All (No restrictions) |
| Enable | Activé |
| Shared | Activé |
| Wipe Removed Volumes | Désactivé |

Le Volume Group existant a été enregistré dans Proxmox sans être recréé.

Cette méthode diffère légèrement de la procédure de création d'un nouveau Volume Group décrite dans l'énoncé, car le LUN possédait déjà un Volume Group.

**CAPTURE 09 — Configuration du LVM partagé**

<img width="607" height="271" alt="image" src="https://github.com/user-attachments/assets/fdaf487d-7312-4dae-b778-92834cf46f80" />

### 9.5 Vérification des stockages

Après l'ajout, deux nouveaux stockages étaient présents :

| ID | Type | Shared |
|---|---|---|
| san-iscsi | iSCSI | Yes |
| san-lvm | LVM | Yes |

**CAPTURE 10 — Liste des stockages**
<img width="1402" height="126" alt="image" src="https://github.com/user-attachments/assets/bcc28bda-8d91-4bcc-8aa4-9e3c895a46e9" />


---

## 10 Migration  

### 10.1 Préparation de la migration
Pour faire notre migration, nous avons du supprimer un disque sur la VM100 car il nous empêchait de faire ma migration de notre hyp06 vers notre pve.

### 10.2 Validation de la migration
<img width="1910" height="679" alt="image" src="https://github.com/user-attachments/assets/d9d2a293-e9a6-4fff-8427-c3f2b5559695" />
