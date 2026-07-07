# Laboratoire VMware vSphere : ESXi & vCenter Server Appliance (VCSA)

Bienvenue dans le dépôt documentant mon travail pratique (TP) sur le déploiement et la configuration d'une infrastructure virtuelle VMware vSphere. Ce projet a été réalisé en environnement de laboratoire (VMware Workstation) et documente l'installation des composants clés ainsi que la résolution de divers défis techniques (réseau, DNS).

## 🎯 Objectifs du Projet

L'objectif principal de ce projet est de concevoir et de déployer une infrastructure virtuelle fonctionnelle basée sur VMware vSphere :
1. **Hyperviseur Bare-Metal** : Installation et configuration de VMware ESXi.
2. **Gestion Centralisée** : Déploiement et configuration de l'appliance vCenter Server (VCSA).
3. **Architecture Réseau** : Comprendre et appliquer les concepts de virtualisation réseau (NAT, VMnet8) pour assurer la communication entre les différents composants.

## 🗂️ Structure du Dépôt

La documentation de ce projet est divisée en plusieurs parties :

- 📘 [**TP1 : Installation et Configuration d'ESXi**](docs/TP1_ESXi.md)
  - Déploiement de l'hyperviseur ESXi sur VMware Workstation.
  - Configuration du réseau de gestion (IP statique, DNS).
  - Accès à l'interface DCUI et au client web (Host Client).
  
- 📗 [**TP2 : Installation et Configuration de VCSA**](docs/TP2_VCSA.md)
  - Phase 1 : Déploiement de l'appliance VCSA sur l'hôte ESXi.
  - Phase 2 : Configuration du domaine SSO (Single Sign-On) et synchronisation temporelle.
  - Accès à l'interface vSphere Client.

- 🛠️ [**Troubleshooting et Réseautage**](docs/Troubleshooting_and_Networking.md)
  - Une section détaillée dédiée à la résolution des problèmes rencontrés lors du laboratoire.
  - Diagnostic des erreurs d'installation de la phase 2 de VCSA (Problèmes de résolution DNS).
  - Compréhension des architectures réseau VMware Workstation (NAT vs Bridged) et configuration du sous-réseau `192.168.1.0/24`.

## ⚙️ Environnement Technique

- **Hyperviseur de Type 2** : VMware Workstation Pro (Utilisé pour simuler les serveurs physiques).
- **Hyperviseur de Type 1** : VMware ESXi.
- **Serveur de Gestion** : VMware vCenter Server Appliance (VCSA).
- **Plan d'adressage (Réseau NAT VMnet8)** :
  - Sous-réseau : `192.168.1.0/24`
  - Passerelle/Routeur virtuel NAT : `192.168.1.2`
  - Hôte ESXi : `192.168.1.120`
  - Serveur vCenter (VCSA) : `192.168.1.121`

---
*Ce dépôt sert de portfolio pour démontrer mes compétences en administration système et réseau, ainsi qu'en résolution de problèmes d'infrastructure.*
