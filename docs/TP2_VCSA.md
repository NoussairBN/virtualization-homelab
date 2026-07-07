# TP2 : Déploiement et Configuration de VCSA (vCenter Server Appliance)

L'appliance vCenter Server (VCSA) est le chef d'orchestre de notre infrastructure virtuelle. Elle s'installe sous la forme d'une machine virtuelle Linux préconfigurée, déployée directement sur l'hôte ESXi préparé lors du TP1.

Le processus d'installation de VCSA est strict et se divise obligatoirement en deux phases (Stages).

---

## 🚀 Phase 1 : Déploiement de l'Appliance (Stage 1)

Durant cette première phase, l'installeur (lancé depuis le PC Windows) envoie l'image système (OVF) au serveur ESXi pour créer la machine virtuelle.

1. **Lancement de l'installeur** : Depuis le dossier `vcsa-ui-installer/win32` du support d'installation de vCenter, nous exécutons `installer.exe` et sélectionnons l'option **Install**.

![Lancement Installer VCSA](../assets/images/Screenshot%202026-05-09%20161420.png)

2. **Cible de Déploiement** : L'installeur nous demande où créer la VM. Nous renseignons l'adresse IP de notre hôte ESXi (`192.168.1.120`) ainsi que le mot de passe `root` défini au TP1.

![Cible ESXi](../assets/images/Screenshot%202026-05-09%20162249.png)

3. **Nom de l'Appliance et Mot de Passe** : Nous donnons un nom à la VM (par exemple `vCenter`) et définissons le mot de passe du compte `root` de cette nouvelle machine Linux. (À ne pas confondre avec le futur compte administrateur du domaine vSphere).

![Configuration VCSA](../assets/images/Screenshot%202026-05-09%20162441.png)

4. **Taille de Déploiement et Stockage** : Pour un environnement de laboratoire, la taille **Tiny** (12 Go de RAM) est largement suffisante. Nous choisissons d'installer la VM sur le `datastore1` de l'hôte ESXi.

5. **Configuration Réseau (Étape Critique)** :
   C'est l'étape où les erreurs sont les plus fréquentes (voir le document Troubleshooting).
   - **FQDN** : Laissé vide pour éviter les résolutions DNS impossibles en labo.
   - **IP address** : `192.168.1.121`
   - **Subnet Mask** : `255.255.255.0`
   - **Default Gateway** : `192.168.1.1`
   - **DNS Servers** : `192.168.1.2` (Le relais virtuel de VMware Workstation).

![Configuration Réseau VCSA](../assets/images/Screenshot%202026-05-09%20170611.png)

Après validation, le déploiement commence. Les fichiers sont copiés via le réseau vers le Datastore de l'ESXi.

![Progression Stage 1](../assets/images/Screenshot%202026-05-09%20170807.png)

Une fois la barre à 100%, la Phase 1 est terminée. La VM est allumée sur l'ESXi, mais elle ne possède aucun service configuré.

![Fin Stage 1](../assets/images/Screenshot%202026-05-09%20171212.png)

---

## 🛠️ Phase 2 : Configuration du vCenter (Stage 2)

La Phase 2 configure la base de données, les certificats et l'annuaire d'authentification de l'Appliance.

![Début Stage 2](../assets/images/Screenshot%202026-05-09%20171805.png)

1. **Synchronisation du Temps** : Nous choisissons de synchroniser l'heure directement avec l'hôte ESXi pour garantir l'homogénéité temporelle (indispensable pour que les certificats générés ne soient pas rejetés).

2. **Configuration du Domaine SSO (Single Sign-On)** :
   Nous créons un nouveau domaine d'authentification propre à notre infrastructure virtuelle :
   - **SSO domain name** : `vsphere.local`
   - **SSO username** : `administrator`
   - **SSO password** : Un mot de passe très robuste.

![Configuration SSO](../assets/images/Screenshot%202026-05-09%20172601.png)

Après avoir confirmé les avertissements (notamment sur l'impossibilité d'interrompre le processus), l'installation configure les dizaines de services internes de vCenter (vpxd, postgresql, etc.).
L'opération se termine avec un succès complet !

![Succès Stage 2](../assets/images/Screenshot%202026-05-09%20172810.png)

---

## 🌐 Prise en Main du vSphere Client

Le chef d'orchestre est en ligne. Depuis le PC hôte, nous ouvrons un navigateur vers l'adresse du vCenter : `https://192.168.1.121:443`.

Nous nous connectons avec l'identifiant global SSO fraîchement créé : `administrator@vsphere.local`.

![Login vSphere Client](../assets/images/Screenshot%202026-05-09%20181438.png)

### Ajout de l'hôte ESXi à l'inventaire

Le vCenter est vide par défaut. Pour commencer à administrer l'infrastructure, nous créons un `Datacenter` virtuel, puis nous cliquons sur **Add Host** pour y attacher notre ESXi (`192.168.1.120`).

Une fois ajouté, nous avons une vue centralisée et complète sur notre hyperviseur et ses futures machines virtuelles. Le déploiement est un succès total !

![Ajout de l'Hôte](../assets/images/Screenshot%202026-05-09%20183206.png)
