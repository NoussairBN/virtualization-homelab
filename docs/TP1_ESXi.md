# TP1 : Installation et Configuration de VMware ESXi

Ce document décrit pas à pas la première phase de notre projet d'infrastructure : le déploiement de l'hyperviseur bare-metal **VMware ESXi** au sein d'un environnement de laboratoire (VMware Workstation).

## 1. Préparation de la Machine Virtuelle (Hyperviseur Imbriqué)

Dans un environnement de production, ESXi s'installe directement sur le matériel physique d'un serveur (d'où le terme bare-metal). Ici, nous simulons ce serveur matériel en créant une machine virtuelle sous VMware Workstation.
La carte réseau de cette machine est attachée au réseau `NAT`. Cela permet à l'ESXi de communiquer avec les futures machines de notre laboratoire (comme le vCenter) sur la plage `192.168.1.0/24`, sans que ce réseau ne soit perturbé par le réseau Wi-Fi physique externe de l'ordinateur.

## 2. Configuration Post-Installation : La Console DCUI

Après l'installation et le redémarrage, l'hyperviseur affiche son écran d'accueil classique jaune et gris : c'est le **DCUI (Direct Console User Interface)**. À ce stade, le serveur a probablement récupéré une adresse IP aléatoire via DHCP. Il faut la fixer en statique.

### Saisie des Paramètres Réseau (IPv4)

En pressant `F2`, on accède aux paramètres système après s'être authentifié en `root`.
Nous naviguons vers le menu **Configure Management Network**.

- **Set static IPv4 address and network configuration** :
  - Nous assignons ici l'adresse IP statique (ex: `192.168.100.120` ou `192.168.1.120` selon le sous-réseau).

![Configuration IP depuis le DCUI](../../assets/images/ESXi_01_Network_Config.png)

Une fois le réseau configuré, l'hyperviseur est prêt à héberger des machines virtuelles, et plus particulièrement notre Appliance vCenter (VCSA) qui fera l'objet du TP2.
