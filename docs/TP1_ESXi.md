# TP1 : Installation et Configuration de VMware ESXi

Ce document décrit pas à pas la première phase de notre projet d'infrastructure : le déploiement de l'hyperviseur bare-metal **VMware ESXi** au sein d'un environnement de laboratoire (VMware Workstation).

## 1. Préparation de la Machine Virtuelle (Hyperviseur Imbriqué)

Dans un environnement de production, ESXi s'installe directement sur le matériel physique d'un serveur (d'où le terme bare-metal). Ici, nous simulons ce serveur matériel en créant une machine virtuelle (Nested Virtualization) sous VMware Workstation.

### Spécifications Matérielles Allouées
- **Processeurs** : Le minimum requis est de 2 cœurs pour faire tourner l'hyperviseur.
- **Mémoire RAM** : 12 Go (nécessaire pour pouvoir héberger confortablement la VCSA lors du TP2).
- **Réseau (VMnet8)** : La carte réseau de cette machine est attachée au réseau `NAT`. Cela permet à l'ESXi de communiquer avec les futures machines de notre laboratoire (comme le vCenter) sur la plage `192.168.1.0/24`, sans que ce réseau ne soit perturbé par le réseau Wi-Fi physique externe de l'ordinateur.

![Configuration Matérielle VM](../assets/images/Screenshot%202026-04-30%20214257.png)
*(Aperçu de la configuration de la VM sur VMware Workstation)*

## 2. Démarrage de l'Installation ESXi

Après avoir inséré (virtuellement) l'image ISO d'installation d'ESXi dans le lecteur CD de la machine, nous démarrons la VM.

1. **Boot sur l'ISO** : L'installateur ESXi se charge en mémoire (fond noir avec chargement des modules kernel).
2. **Acceptation du contrat (EULA)** : Presser `F11` pour accepter les termes.
3. **Sélection du Disque** : L'installateur scanne les périphériques de stockage disponibles et nous propose le disque virtuel de 40 Go créé précédemment. Ce disque accueillera le système d'exploitation ESXi et deviendra le premier Datastore (`datastore1`).

![Sélection du Disque](../assets/images/Screenshot%202026-04-30%20222437.png)

4. **Choix du Clavier** : Configuration de la disposition (Généralement "French").
5. **Définition du Mot de Passe Administrateur (`root`)** : Ce mot de passe est essentiel. Il permettra de se connecter à la console locale (DCUI) et à l'interface web. Il doit respecter les règles de complexité.

![Mot de passe Root](../assets/images/Screenshot%202026-04-30%20223126.png)

6. **Lancement de l'Installation** : Validation avec `F11`. Une fois l'installation terminée, la machine redémarre (il faut s'assurer d'éjecter virtuellement l'ISO pour éviter de redémarrer sur l'installeur).

![Fin d'installation](../assets/images/Screenshot%202026-04-30%20223147.png)

## 3. Configuration Post-Installation : La Console DCUI

Après le redémarrage, l'hyperviseur affiche son écran d'accueil classique jaune et gris : c'est le **DCUI (Direct Console User Interface)**. À ce stade, le serveur a probablement récupéré une adresse IP aléatoire via DHCP. Il faut la fixer en statique.

![Interface DCUI Accueil](../assets/images/Screenshot%202026-04-30%20223554.png)

### Saisie des Paramètres Réseau (IPv4)

En pressant `F2`, on accède aux paramètres système après s'être authentifié en `root`.
Nous naviguons vers le menu **Configure Management Network**.

- **Set static IPv4 address and network configuration** :
  - **Adresse IP** : `192.168.1.120`
  - **Subnet Mask** : `255.255.255.0`
  - **Default Gateway** : `192.168.1.2` (Il s'agit de la passerelle NAT gérée par VMware Workstation).

![Configuration IP](../assets/images/Screenshot%202026-04-30%20223607.png)
![Configuration DNS](../assets/images/Screenshot%202026-04-30%20223624.png)

Après validation et redémarrage du réseau de gestion, l'écran d'accueil du DCUI affiche fièrement la nouvelle adresse IP statique.

![DCUI IP Statique](../assets/images/Screenshot%202026-04-30%20223817.png)

## 4. Prise en Main via le VMware Host Client

Désormais, l'administration du serveur ne se fait plus via la petite console, mais depuis un navigateur web (situé sur la machine hôte Windows) en tapant l'URL : `https://192.168.1.120`.

*(Le navigateur affichera un avertissement de sécurité, ce qui est normal puisque le certificat auto-signé de l'ESXi n'est pas reconnu par les autorités publiques).*

![Avertissement Certificat](../assets/images/Screenshot%202026-04-30%20224030.png)

Après avoir ignoré l'avertissement de sécurité, l'interface du **VMware Host Client** s'affiche. Nous nous connectons avec l'utilisateur `root`.

![Login Host Client](../assets/images/Screenshot%202026-04-30%20224123.png)
![Dashboard Host Client](../assets/images/Screenshot%202026-04-30%20224138.png)

### Vérification du Système

Depuis ce tableau de bord, on peut vérifier la bonne santé du système :
- Utilisation de la mémoire et du CPU.
- Espace de stockage disponible sur le `datastore1` (qui servira dans le TP2 à héberger la VCSA).
- Configuration des commutateurs virtuels (vSwitch0).

Le socle de base de notre infrastructure est désormais prêt ! Nous pouvons passer à la mise en place du cerveau de notre datacenter : l'Appliance vCenter (VCSA).

![Vue Finale ESXi](../assets/images/Screenshot%202026-04-30%20225356.png)
![Validation Datastore](../assets/images/Screenshot%202026-04-30%20231638.png)
