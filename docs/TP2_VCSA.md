# TP2 : Déploiement et Configuration de VCSA (vCenter Server Appliance)

L'appliance vCenter Server (VCSA) est le cœur de l'infrastructure vSphere, offrant une gestion centralisée des hôtes ESXi et de leurs machines virtuelles. Son déploiement se déroule obligatoirement en deux phases distinctes.

## Phase 1 : Déploiement de la Machine Virtuelle (Stage 1)

Durant cette phase, le programme d'installation copie l'image (OVA/OVF) de VCSA sur l'hôte ESXi pour créer la machine virtuelle.

1. Exécution de `installer.exe` depuis le dossier `win32` de l'image ISO montée sur le poste de travail.
2. Définition de l'hôte cible : L'hôte ESXi (`192.168.1.120`) et ses identifiants `root`.
3. Nom de l'appliance et mot de passe `root` (pour gérer l'OS Linux de VCSA).
4. Sélection de la taille de déploiement (généralement "Tiny" pour un environnement de labo).
5. Choix du Datastore sur l'hôte ESXi.
6. **Configuration Réseau** :
   - FQDN : *Laissé vide (astuce pour éviter les échecs de résolution DNS en labo)*.
   - Adresse IP (Statique) : `192.168.1.121`.
   - Masque : `255.255.255.0`.
   - Passerelle : `192.168.1.1`.
   - DNS : `192.168.1.2` (Serveur DNS du routeur virtuel NAT de VMware Workstation).

## Phase 2 : Configuration de l'Appliance (Stage 2)

Une fois la VM déployée, la phase 2 permet de configurer les services essentiels, notamment le Single Sign-On (SSO). **Cette phase est critique et échoue souvent si le DNS ou l'heure ne sont pas correctement configurés** (voir le document Troubleshooting).

1. **Synchronisation Temporelle** : Il est recommandé de synchroniser l'heure avec l'hôte ESXi pour éviter tout décalage temporel invalidant les certificats de sécurité.
2. **Accès SSH** : Activé pour faciliter les diagnostics futurs.
3. **Configuration SSO** :
   - Création d'un nouveau domaine SSO (Single Sign-On).
   - Nom de domaine : `vsphere.local`.
   - Identifiant de l'administrateur : `administrator`.
   - Définition d'un mot de passe robuste.
4. Validation et attente de la finalisation des services.

## Accès au vSphere Client

Une fois l'installation réussie, le client web (vSphere Client) est accessible via l'URL :
**`https://192.168.1.121:443`**

Pour s'y connecter, il faut impérativement utiliser le compte SSO défini à la phase 2 et non le compte root de la machine :
- **Utilisateur** : `administrator@vsphere.local`
- **Mot de passe** : Le mot de passe SSO associé.

Depuis cette interface, il est alors possible d'ajouter l'hôte ESXi initial à l'inventaire du vCenter (Création d'un Datacenter, puis "Add Host").
