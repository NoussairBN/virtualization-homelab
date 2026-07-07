# TP2 : vSphere - Déploiement VCSA, Clusters, et vMotion

L'appliance vCenter Server (VCSA) est le chef d'orchestre de notre infrastructure virtuelle. Une fois déployé, il nous permet de configurer des fonctionnalités d'entreprise avancées comme la Haute Disponibilité (HA), l'équilibrage de charge (DRS) et la migration à chaud (vMotion).

---

## 1. Déploiement de l'Appliance VCSA

Le processus d'installation de VCSA est strict et se divise obligatoirement en deux phases (Stages). 

### Phase 1 : Déploiement (Stage 1)
Durant cette première phase, l'installeur envoie l'image système au serveur ESXi pour créer la machine virtuelle.
Lors de l'installation, nous devons spécifier **l'hôte cible** (notre ESXi fraîchement installé) qui hébergera la VM vCenter.

![Cible de Déploiement VCSA](../../assets/images/VCSA_01_Deployment_Target.png)

Une fois l'installation terminée, la machine virtuelle Linux de l'appliance est allumée. Sa console peut être vue depuis l'interface ESXi, bien que l'administration principale se fera désormais via une page web.

![Console DCUI du VCSA](../../assets/images/VCSA_03_Console_DCUI.png)

### Phase 2 : Configuration (Stage 2)
La Phase 2 configure la base de données, les certificats et l'annuaire d'authentification (`vsphere.local`). 
Lorsque cette étape affiche un succès total, notre vCenter est opérationnel.

![Succès du Déploiement](../../assets/images/VCSA_02_Install_Complete.png)

---

## 2. Configuration Initiale du vCenter (Ajout de l'Hôte)

Le vCenter est vide par défaut. Pour commencer à administrer l'infrastructure, nous devons y ajouter notre hôte ESXi.

1. **Nom et Emplacement** : Nous cliquons sur "Add Host" et renseignons le nom ou l'IP de notre hôte.
![Ajout d'hôte : Nom](../../assets/images/vCenter_02_Add_Host_Name.png)

2. **Identifiants de Connexion** : Nous devons fournir les accès `root` pour que vCenter puisse prendre le contrôle de l'ESXi.
![Ajout d'hôte : Identifiants](../../assets/images/vCenter_03_Add_Host_Credentials.png)
![Ajout d'hôte : Résumé](../../assets/images/vCenter_04_Add_Host_Summary.png)
![Ajout d'hôte : Terminé](../../assets/images/vCenter_01_Add_Host.png)

3. **Gestion du Cycle de Vie (Lifecycle Management)** : vSphere propose d'utiliser des images (vLCM) ou des baselines (VUM) pour gérer les mises à jour des hôtes.
![Lifecycle vLCM](../../assets/images/vCenter_05_Host_Lifecycle_Image.png)
![Lifecycle VUM](../../assets/images/vCenter_06_Host_Lifecycle_VUM.png)

4. **Attribution de la Licence** : Enfin, nous lui attribuons une licence d'évaluation valide pour valider l'intégration.
![Licence d'évaluation](../../assets/images/vCenter_07_Add_Host_License.png)

---

## 3. Configuration du Cluster (HA & DRS)

Pour garantir la résilience de notre infrastructure, nous regroupons nos hôtes dans un **Cluster**.

1. **Création du Cluster** : Lors de la création, nous activons les deux fonctionnalités maîtresses de vSphere : **DRS** (Distributed Resource Scheduler) et **vSphere HA** (High Availability).
![Création du Cluster](../../assets/images/Cluster_01_New_Cluster_Basics.png)

2. **Configuration vLCM (Image de base)** : Si nous utilisons la nouvelle méthode de mise à jour, nous pouvons configurer une image de base vide.
![Image Setup](../../assets/images/Cluster_02_Image_Setup_Empty.png)
*(Note: vSphere prévient que l'ancienne méthode VUM est dépréciée par rapport à vLCM).*
![VUM Warning](../../assets/images/Cluster_03_Basics_VUM_Warning.png)
![Résumé Cluster](../../assets/images/Cluster_04_Review.png)

3. **Le Quickstart du Cluster** : L'assistant Quickstart valide les premières étapes.
![Quickstart validé](../../assets/images/Cluster_05_Quickstart_Basics.png)
![Avertissement Quickstart Add Host](../../assets/images/Cluster_07_Quickstart_Add_Host_Warning.png)

4. **Ajout des hôtes au Cluster** : Nous déplaçons notre hôte ESXi dans le cluster, en choisissant de placer toutes ses VMs actuelles dans le pool de ressources racine du cluster.
![Déplacement de l'hôte](../../assets/images/Cluster_06_Move_Host.png)

5. **Paramétrage Avancé du Cluster** :
   - **DRS (Distributed Resource Scheduler)** : Nous configurons le DRS en mode **Fully Automated**, permettant à vCenter de migrer les VMs automatiquement si un hôte manque de ressources.
   ![Configuration DRS](../../assets/images/Cluster_08_DRS_Automation.png)
   - **HA (High Availability)** : Nous définissons les réponses de basculement. Si un hôte subit une panne de courant, le cluster HA s'assurera de redémarrer les VMs sur les autres hôtes survivants.
   ![Configuration HA](../../assets/images/Cluster_09_HA_Failures_Responses.png)

---

## 4. Gestion des Machines Virtuelles et vMotion

L'un des avantages de vSphere est la gestion unifiée des VMs.

### Gestion d'une VM (Ubuntu)
Une fois une machine virtuelle Ubuntu installée, le client vSphere affiche un résumé très détaillé de son état de santé.
*(L'alerte jaune indique généralement que les VMware Tools ne sont pas encore installés).*
![Résumé VM Ubuntu](../../assets/images/VM_01_Ubuntu_Summary.png)

Pour son utilisation, nous devons gérer ses disques durs virtuels. Ici, nous voyons qu'un disque a été provisionné en format **Thick Provision Lazy Zeroed** (l'espace est réservé sur le datastore, mais les blocs ne sont effacés qu'à la première écriture).
![Disque Thick Lazy](../../assets/images/VM_06_Disk_Thick_Lazy.png)

Nous gérons également son lecteur CD/DVD. Par exemple, pour installer l'OS, nous connectons un fichier ISO Datastore (ici `ubuntu.iso`).
![Edit Settings CDROM ISO](../../assets/images/VM_03_Edit_Settings_CDROM.png)
Puis, une fois l'installation terminée, nous pouvons repasser le lecteur en mode **Client Device** pour le libérer.
![Edit Settings CDROM Client Device](../../assets/images/VM_04_Edit_Settings_Client_Device.png)

Ensuite, nous pouvons utiliser l'OS invité sans problème (ex: naviguer en FTP sous Ubuntu).
![Utilisation Ubuntu FTP](../../assets/images/VM_07_Ubuntu_FTP_Browser.png)

### vMotion : Migration à chaud d'une VM

**Prérequis Réseau** : Pour que vMotion fonctionne, le service doit être explicitement activé sur une interface réseau (VMkernel vmk0) de l'hôte ESXi.
![Configuration vmk0 vMotion](../../assets/images/Network_01_vmk0_vMotion.png)

Une fois activé, nous pouvons effectuer un clic droit sur la VM et choisir **Migrate**.
![Menu Migrate](../../assets/images/VM_02_Migrate_Menu.png)

L'assistant de migration propose plusieurs options :
- Changer la ressource de calcul (changer d'hôte).
![Migrate Compute](../../assets/images/vMotion_01_Migrate_Compute.png)
- Changer les deux à la fois (Compute et Storage), idéal pour déplacer une VM sans interruption de service vers un autre Datastore et un autre hôte.
![Migrate Compute & Storage](../../assets/images/vMotion_02_Migrate_Compute_Storage.png)

Nous sélectionnons le stockage cible (le vCenter effectue un contrôle de compatibilité en temps réel).
![Select Storage Success](../../assets/images/vMotion_03_Select_Storage_Success.png)
Nous sélectionnons le réseau de destination.
![Select Network Success](../../assets/images/vMotion_04_Select_Network_Success.png)

Nous vérifions le résumé final et lançons l'opération vMotion.
![Ready to complete vMotion](../../assets/images/vMotion_05_Ready_to_Complete.png)

La tâche "Relocate virtual machine" s'affiche dans le panneau des tâches récentes du vCenter, déplaçant les données à chaud.
![Tâche Relocate VM](../../assets/images/VM_05_Relocate_Task.png)
