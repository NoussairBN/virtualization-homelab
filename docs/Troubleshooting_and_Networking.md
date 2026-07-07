# 🛠️ Résolution des Problèmes et Architecture Réseau (Troubleshooting)

L'administration d'une infrastructure vSphere nécessite souvent de dépanner des problèmes matériels virtuels ou de réseau. Ce document recense les erreurs rencontrées lors du laboratoire et les solutions pour les contourner.

---

## 1. Problèmes d'Architecture Réseau (DNS & VCSA)

L'erreur la plus bloquante (bien qu'il n'y ait pas de capture visuelle directe, elle a été retracée dans les logs de ligne de commande Windows) est l'échec de la Phase 2 de VCSA causée par un problème DNS.

L'utilisation de la commande `nslookup google.com 192.168.1.1` retournait `No response from server`.
**La Solution** : Utiliser l'IP `192.168.1.2` comme serveur DNS, car c'est le routeur virtuel NAT de VMware Workstation qui agit comme relais DNS.

---

## 2. Erreurs Matérielles (Virtualisation Imbriquée)

### L'Erreur Intel VT-x
Lorsqu'on tente de démarrer une machine virtuelle cliente (Windows ou Ubuntu) à l'intérieur de l'ESXi (qui est lui-même une VM), VMware peut afficher cette erreur bloquante :
![Erreur VTX Windows](../../assets/images/Troubleshoot_03_VTX_Error_Windows.png)
![Erreur VTX Ubuntu](../../assets/images/Troubleshoot_04_VTX_Error_Ubuntu.png)

**La Solution** : Il faut éteindre la machine virtuelle ESXi parente dans VMware Workstation, aller dans les paramètres de son processeur virtuel (Processors), et cocher l'option **"Virtualize Intel VT-x/EPT or AMD-V/RVI"**. Cela permet à l'ESXi de propager les instructions de virtualisation CPU à ses propres VMs.

### Erreur "Operating System not found"
Si une VM ne trouve aucun média de démarrage, elle échouera sur un écran noir "Operating System not found".
![OS Not Found Console](../../assets/images/Troubleshoot_12_OS_Not_Found.png)
![OS Not Found Summary](../../assets/images/Troubleshoot_13_OS_Not_Found_Summary.png)

**La Solution** : Il faut s'assurer qu'un ISO est bien monté dans le lecteur CD/DVD virtuel (via le Datastore) ou que l'OS a été installé correctement. Il est aussi parfois nécessaire de forcer le boot BIOS/EFI dans les paramètres de la VM.

### Erreurs de Verrouillage du CD-ROM
Très fréquente lors de l'installation de VMware Tools ou de l'éjection d'un ISO : le système d'exploitation invité (Guest OS) verrouille le lecteur CD-ROM. vSphere remonte des avertissements dans l'interface.
![Alerte CDROM Verrouillé 1](../../assets/images/Troubleshoot_06_CDROM_Locked.png)
![Alerte CDROM Verrouillé 2](../../assets/images/Troubleshoot_07_CDROM_Locked_Alt1.png)
![Alerte CDROM Verrouillé 3](../../assets/images/Troubleshoot_08_CDROM_Locked_Alt2.png)

---

## 3. Erreurs liées à la Gestion du vCenter et du Cluster

### Échec d'Ajout d'Hôte
Si l'hôte ESXi n'arrive pas à être contacté par vCenter (généralement à cause du changement de réseau Bridged/NAT ou d'une faute de frappe dans l'IP), une erreur "Cannot contact the specified host" s'affiche.
![Erreur d'ajout d'hôte](../../assets/images/Troubleshoot_01_Add_Host_Error.png)

### Erreurs vLCM / Image de Base manquante
Lors de l'ajout d'un hôte ou la création d'un cluster en utilisant la nouvelle gestion de cycle de vie basée sur une image unique (vLCM), le processus bloquera si aucune image ESXi de base n'est configurée dans le dépôt (Repository).
![Erreur de cluster vLCM](../../assets/images/Troubleshoot_14_Cluster_Image_Missing.png)
![Erreur ajout hôte vLCM](../../assets/images/Troubleshoot_02_vLCM_Image_Error.png)
**La Solution** : Télécharger et importer l'image de base ESXi de VMware, ou utiliser l'ancienne méthode VUM (Baselines).

### Échec de basculement vSphere HA (Failover)
Dans un cluster, si l'hôte de secours n'a pas assez de ressources ou de réseau compatible pour redémarrer une VM tombée, HA remontera une erreur de *Failover Failed*.
![Erreur HA Failover](../../assets/images/Troubleshoot_15_HA_Failover_Failed.png)

---

## 4. Erreurs vMotion (Migration)

### Incompatibilité CPU (EVC)
Lorsqu'on tente de migrer une VM d'un hôte Intel vers un hôte AMD (ou vers une ancienne génération de CPU), vMotion bloquera avec une erreur de compatibilité matérielle.
![Erreur Compatibilité vMotion](../../assets/images/Troubleshoot_05_Migration_Compatibility.png)
**La Solution** : Activer le mode **EVC** (Enhanced vMotion Compatibility) au niveau du Cluster pour masquer les jeux d'instructions CPU trop récents.

### Échec de Reconfiguration et de Périphériques
Si un fichier de disque dur ou de CD-ROM est stocké localement sur l'hôte source (ex: un ISO sur le Datastore local), la validation de vMotion affiche un avertissement, car l'hôte de destination ne pourra pas y accéder.
![Erreur Migration CDROM Backing](../../assets/images/Troubleshoot_10_Migration_CDROM_Backing.png)
![Avertissement Migration Storage](../../assets/images/Troubleshoot_11_Migration_Storage_Warning.png)

De même, modifier un contrôleur à chaud (comme un contrôleur SATA) peut échouer.
![Erreur Reconfigure VM](../../assets/images/Troubleshoot_09_Reconfigure_VM_Failed.png)
