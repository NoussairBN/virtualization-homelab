# Laboratoire VMware vSphere : Déploiement Complet (ESXi & VCSA)

![Architecture VMware vSphere](../../assets/images/Screenshot 2026-04-30 214111.png)
*(Note: L'image ci-dessus illustre le début de notre environnement)*

Bienvenue dans le dépôt officiel documentant l'intégralité de mon travail pratique (TP) portant sur la conception, le déploiement et la sécurisation d'une infrastructure de virtualisation basée sur **VMware vSphere 7.0/8.0**. 

Ce projet a été réalisé de A à Z au sein d'un environnement simulé (VMware Workstation) et met en exergue mes compétences en administration système, en configuration réseau, ainsi qu'en résolution de problèmes d'infrastructure critiques.

---

## 🎯 Objectifs et Périmètre du Projet

La virtualisation est la fondation des datacenters modernes et du Cloud Computing. L'objectif de ce projet est de construire un environnement vSphere fonctionnel et résilient, de la couche matérielle (Bare-Metal) jusqu'à la couche de gestion centralisée.

1. **Couche Hyperviseur (ESXi)** : Installation, configuration réseau et gestion du stockage (Datastores) d'un hôte bare-metal virtuel.
2. **Couche Management (VCSA)** : Déploiement complexe en deux phases de l'appliance vCenter Server pour administrer le datacenter.
3. **Couche Réseau et Sécurité (SSO)** : Mise en place d'un domaine d'authentification local (`vsphere.local`) et gestion experte du réseau virtuel (NAT, DHCP, routage interne).

## 🗂️ Documentation Détaillée et Rapports PDF

La documentation a été minutieusement segmentée pour faciliter la lecture et la reproductibilité des maquettes. Vous trouverez les documents Markdown enrichis ainsi que les rapports officiels au format PDF :

### 📄 Rapports PDF
* [**Rapport Final : Installation et Configuration vSphere**](docs/rapports/Rapport_Final_Projet_vSphere.pdf)
* [**Compte-Rendu : Installation ESXi (TP1)**](docs/rapports/Rapport_TP1_Installation_ESXi.pdf)
* *Sujets originaux : [Sujet TP1](docs/sujets/TP1_Sujet.pdf) | [Sujet TP2](docs/sujets/TP2_Sujet.pdf)*

### 📝 Manuels d'Installation (Markdown avec captures d'écran)
- 📘 [**Guide Étape par Étape : Déploiement ESXi (TP1)**](docs/TP1_ESXi.md)
- 📗 [**Guide Étape par Étape : Déploiement VCSA (TP2)**](docs/TP2_VCSA.md)
- 🛠️ [**Carnet de Résolution d'Incidents & Réseau**](docs/Troubleshooting_and_Networking.md)

---

## ⚙️ Architecture Technique et Topologie Réseau

Pour garantir l'isolation du laboratoire et sa stabilité (même lors de changements de connexions Wi-Fi physiques), l'architecture repose sur un réseau virtuel NAT (VMnet8).

### Ressources Allouées (Simulées sur VMware Workstation)
- **Hôte ESXi (Machine Virtuelle)**
  - CPU : 2 vCPU minimum (Exigence ESXi)
  - RAM : 8 à 12 Go (Nécessaire pour héberger VCSA ensuite)
  - Disque : 40 Go (Installation) + 100 Go (Datastore pour les futures VMs)
- **Appliance VCSA (Déployée sur l'ESXi)**
  - Taille de déploiement : *Tiny* (Jusqu'à 10 hôtes, 100 VMs)
  - RAM requise : 12 Go alloués dynamiquement.

### Plan d'Adressage IP (Sous-réseau : `192.168.1.0/24`)

| Composant | Rôle | Adresse IP (Statique) | Port(s) principal(aux) |
| :--- | :--- | :--- | :--- |
| **Passerelle NAT (VMware)** | Routeur & Relais DNS | `192.168.1.2` | 53 (DNS) |
| **Hôte ESXi** | Hyperviseur bare-metal | `192.168.1.120` | 443 (Host Client) |
| **vCenter Server (VCSA)** | Management & SSO | `192.168.1.121` | 443 (vSphere Client), 5480 (VAMI) |

*Note : La machine physique (PC Windows) accède à cet environnement via l'interface virtuelle `192.168.1.1` (VMnet8).*

---
> 💡 *N'hésitez pas à parcourir les fichiers Markdown (notamment le TP2 et le Troubleshooting) pour découvrir les captures d'écran du processus d'installation complet et l'analyse approfondie des erreurs rencontrées en phase de laboratoire.*
