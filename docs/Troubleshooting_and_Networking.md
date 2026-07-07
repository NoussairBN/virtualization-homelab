# Résolution des Problèmes et Architecture Réseau (Troubleshooting)

Ce document récapitule les problèmes majeurs rencontrés lors du déploiement de l'infrastructure vSphere (notamment l'échec d'installation de VCSA) et explique les mécanismes réseau sous-jacents de VMware Workstation qui permettent de les résoudre.

## 1. L'Erreur d'Installation de VCSA (Échec de la Phase 2)

Le problème classique rencontré lors de l'installation de l'appliance vCenter est un plantage durant la **Phase 2 (Stage 2)**. Dans ce scénario, la machine virtuelle est bien créée (Phase 1 réussie), mais la configuration des services échoue.

### Diagnostic avec nslookup
L'utilisation de l'outil `nslookup` (ex: `nslookup google.com 192.168.1.1`) a révélé le problème principal :
Le serveur DNS défini (`192.168.1.1`) ne fournissait aucune réponse (`No response from server`). En effet, cette adresse correspondait à l'interface virtuelle (VMnet8) de la machine hôte Windows qui ne possédait pas de service DNS natif. 

Le programme d'installation de la Phase 2 tentant de valider les certificats et le domaine SSO (Single Sign-On), il restait bloqué par un "timeout" DNS, ce qui causait l'échec de la configuration.

### Solution Apportée
Pour résoudre ce problème lors de la nouvelle tentative d'installation (après avoir supprimé la VM échouée sur l'ESXi) :
1. **Champ FQDN** : Laissé totalement **vide** ou configuré avec l'adresse IP (`192.168.1.121`) pour esquiver les contrôles de nommage.
2. **Serveurs DNS** : Modifié de `192.168.1.1` à **`192.168.1.2`**. (L'adresse `.2` correspond au véritable moteur de routage et de relais DNS virtuel de VMware Workstation en mode NAT).

## 2. Comprendre le Réseau Virtuel de VMware (Bridged vs NAT)

Les problèmes de connectivité rencontrés avec l'hôte ESXi (ex: `ERR_CONNECTION_TIMED_OUT` sur le port 443) suite à un changement de réseau Wi-Fi physique mettent en évidence l'importance du choix du type de réseau virtuel.

### Le Mode "Bridged" (VMnet0)
Dans ce mode, la machine virtuelle (ESXi) est connectée directement au réseau physique (comme une carte Wi-Fi).
- **Problème** : Si le réseau Wi-Fi physique change (ex: passage de l'école à la maison), l'adresse IP statique configurée (ex: `192.168.1.120`) ne correspond plus au nouveau sous-réseau, isolant ainsi la machine virtuelle.

### Le Mode "NAT" (VMnet8) - Recommandé
Le mode NAT (Network Address Translation) crée une "bulle" virtuelle isolée à l'intérieur du PC physique.
- **Avantage** : Les machines virtuelles peuvent communiquer entre elles indépendamment du réseau physique. Elles ont également accès à Internet (via la traduction d'adresse de l'hôte), mais restent protégées des connexions entrantes.
- **Problème avec "Restore defaults"** : La réinitialisation des paramètres réseau de VMware a supprimé le réseau `192.168.1.0/24` pour générer une nouvelle plage aléatoire. Il a fallu forcer manuellement le sous-réseau à `192.168.1.0` via l'éditeur réseau virtuel (*Virtual Network Editor*) pour rétablir la communication avec l'ESXi dont l'IP statique était restée `192.168.1.120`.

## 3. Les Différents Mots de Passe

Une confusion fréquente concerne les différents comptes et mots de passe utilisés dans l'environnement vSphere :
- **Compte `root` de l'ESXi** : Créé lors de l'installation de l'hyperviseur pour administrer le serveur physique.
- **Compte `root` de la VCSA** : Défini lors de la Phase 1 pour administrer l'OS Linux de l'appliance vCenter (ex: via la console ou l'interface VAMI sur le port `5480`).
- **Compte SSO `administrator@vsphere.local`** : Créé lors de la Phase 2 pour gérer globalement l'infrastructure via le vSphere Client (sur le port `443`). C'est l'identifiant principal à utiliser une fois l'installation terminée.
