# Résolution des Problèmes et Architecture Réseau (Troubleshooting)

Ce document récapitule les problèmes techniques majeurs rencontrés lors du laboratoire (issus des logs de conversation) et détaille l'investigation et les solutions apportées. C'est une excellente démonstration de dépannage en environnement de virtualisation.

---

## 1. L'Erreur Fatale : Échec de l'Installation VCSA (Phase 2)

Le problème le plus bloquant a été rencontré lors de la configuration du vCenter. La **Phase 1 (Déploiement)** s'est déroulée avec succès, mais la **Phase 2 (Configuration SSO et Services)** s'est soldée par une erreur fatale, forçant l'installeur à s'interrompre.

### Diagnostic et Investigation (Méthode de l'Ingénieur)
Pour comprendre l'échec de la Phase 2, plusieurs tests réseau ont été lancés depuis l'hôte Windows vers le réseau virtuel :

1. **Test de Connectivité (Ping)**
   ```cmd
   C:\Windows\System32>ping 192.168.1.121
   Reply from 192.168.1.121: bytes=32 time<1ms TTL=64
   ```
   *Résultat* : Le VCSA était bien allumé et joignable sur le réseau.

2. **Test du Relais DNS (nslookup)**
   L'installation de la Phase 2 vérifie impérativement les certificats et tente de résoudre le nom de l'appliance. Le serveur DNS renseigné lors de la Phase 1 était `192.168.1.1` (La passerelle vers la machine hôte).
   ```cmd
   C:\Windows\System32>nslookup google.com 192.168.1.1
   Server:  UnKnown
   Address:  192.168.1.1
   *** UnKnown can't find google.com: No response from server
   ```
   *Résultat (La cause racine)* : Le serveur DNS `192.168.1.1` ne fournissait aucune réponse. La carte réseau virtuelle VMnet8 de Windows ne possède pas de service DNS. L'installation de vCenter effectuait donc un "Timeout DNS" et plantait.

### La Solution Appliquée
Pour corriger cela, la VM vCenter corrompue a été supprimée de l'ESXi (Clic droit > Supprimer du disque), et l'installation de la Phase 1 a été relancée avec deux ajustements vitaux :
1. **Champ FQDN** : Laissé totalement **vide**. Cela empêche le script d'installation de chercher à valider un nom de domaine inexistant.
2. **Serveurs DNS** : Remplacé par **`192.168.1.2`**. Dans VMware Workstation (mode NAT), l'adresse `.2` abrite le véritable moteur de routage interne et le relais DNS.

---

## 2. Problème de Connexion à l'ESXi : Le Piège du Wi-Fi

Un autre incident intéressant s'est produit : l'interface web de l'ESXi (`192.168.1.120`) affichait une erreur `ERR_CONNECTION_TIMED_OUT` dans le navigateur, malgré le fait que la VM semblait fonctionner parfaitement dans VMware Workstation.

### L'Explication : Le Changement de Réseau Physique
Ce problème survient typiquement lors d'un changement de connexion physique (ex: passage du Wi-Fi de l'école à celui de la maison).
Si la VM ESXi était configurée en mode **Bridged (Pont)**, elle attendait d'être directement connectée au routeur physique. Le changement de lieu a changé le sous-réseau physique, isolant ainsi l'ESXi dont l'IP était fixée à `192.168.1.120`.

### Le Mode "NAT" (VMnet8) et le bouton "Restore Defaults"
L'infrastructure a été basculée en mode **NAT (Network Address Translation)** pour l'isoler du Wi-Fi instable.
Cependant, l'utilisation du bouton *Restore defaults* dans le Virtual Network Editor de VMware a causé un autre problème : il a supprimé le sous-réseau `192.168.1.0/24` pour générer une nouvelle plage aléatoire (ex: `192.168.227.0/24`).

**Correction :** 
Il a fallu ouvrir le *Virtual Network Editor*, sélectionner *VMnet8*, et forcer manuellement le champ **Subnet IP** à `192.168.1.0` pour que le PC hôte puisse à nouveau "parler" avec l'ESXi.

---

## 3. Gestion des Identifiants (Rappel de Sécurité)

Dans cette infrastructure, la gestion stricte des identifiants est primordiale pour ne pas se retrouver bloqué :

| Interface ciblée | Compte à utiliser | Contexte |
| :--- | :--- | :--- |
| **ESXi (DCUI & Web)** | `root` | Administration du serveur physique bare-metal. |
| **VCSA (Console OS / VAMI :5480)** | `root` | Administration du système d'exploitation Linux Appliance. |
| **vCenter (vSphere Client :443)** | `administrator@vsphere.local` | Administration globale de l'infrastructure vSphere (SSO). |

*(Une tentative de connexion au vSphere Client avec le compte `root` affichera inévitablement une erreur "Invalid credentials").*
