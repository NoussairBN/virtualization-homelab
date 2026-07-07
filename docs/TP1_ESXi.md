# TP1 : Installation et Configuration de VMware ESXi

Ce document décrit les étapes de l'installation et de la configuration de base de l'hyperviseur VMware ESXi dans un environnement de laboratoire simulé via VMware Workstation.

## 1. Préparation de l'Environnement

La première étape consiste à créer une machine virtuelle dans VMware Workstation qui fera office de serveur physique bare-metal pour accueillir l'hyperviseur ESXi.
- **Type de système d'exploitation invité** : VMware ESXi.
- **Réseau** : Mode NAT (VMnet8) pour assurer l'isolation tout en permettant la communication entre les différents composants (ESXi, VCSA, PC hôte).

## 2. Installation d'ESXi

1. Démarrage de la machine virtuelle sur l'image ISO de VMware ESXi.
2. Acceptation du contrat de licence (EULA).
3. Sélection du disque de destination pour l'installation (Datastore local).
4. Choix de la disposition du clavier.
5. Définition du mot de passe pour le compte `root` (Administrateur du système).
6. Lancement de l'installation et redémarrage de la machine.

## 3. Configuration Post-Installation (DCUI)

L'interface DCUI (Direct Console User Interface) permet d'effectuer les configurations initiales nécessaires directement depuis la console de l'hôte ESXi.

### Configuration Réseau

Pour assurer la stabilité de l'hyperviseur et sa communication avec le vCenter, une adresse IP statique doit être configurée :
- **Adresse IP** : `192.168.1.120`
- **Masque de sous-réseau** : `255.255.255.0`
- **Passerelle par défaut** : `192.168.1.2` (Passerelle du réseau NAT VMnet8)

## 4. Accès au VMware Host Client

Une fois le réseau configuré, l'hôte ESXi est administrable via son interface web (Host Client).
- **URL** : `https://192.168.1.120`
- **Identifiants** : `root` et le mot de passe défini lors de l'installation.

Depuis cette interface, il est possible de gérer les datastores, de créer des machines virtuelles clientes (comme l'appliance vCenter qui fera l'objet du TP2) et de superviser l'utilisation des ressources (CPU, RAM, Stockage).
