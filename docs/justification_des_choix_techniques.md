# **Justification des choix techniques SAE**

INF3FA-2026/2027

---

## **Sommaire**

| Sommaire |
| --- |
| [1. Choix matériels et système](#1-choix-matériels-et-système) |
| [I. Architecture maître / nœuds (RPi 4 vs RPi Zero)](#i-architecture-maître--nœuds-rpi-4-vs-rpi-zero) |
| [II. Choix de Java 8](#ii-choix-de-java-8) |
| [III. Images système ClusterCTRL (`CNAT Lite`) basées sur Buster](#iii-images-système-clusterctrl-cnat-lite-basées-sur-buster) |
| [IV. Modification des dépôts APT vers les archives officielles](#iv-modification-des-dépôts-apt-vers-les-archives-officielles) |
| [2. Choix réseau et sécurité](#2-choix-réseau-et-sécurité) |
| [I. Séparation des réseaux internes (`brint` et `br0`)](#i-séparation-des-réseaux-internes-brint-et-br0) |
| [II. Accès distant via Tailscale (VPN maillé)](#ii-accès-distant-via-tailscale-vpn-maillé) |
| [III. Authentification SSH interne par clés Ed25519 et fichier `~/.ssh/config`](#iii-authentification-ssh-interne-par-clés-ed25519-et-fichier-sshconfig) |
| [3. Choix d'orchestration et d'exploitation](#3-choix-dorchestration-et-dexploitation) |
| [I. Synchronisation horaire avec Chrony](#i-synchronisation-horaire-avec-chrony) |
| [II. Stockage partagé via NFS](#ii-stockage-partagé-via-nfs) |
| [III. Authentification des jobs avec MUNGE](#iii-authentification-des-jobs-avec-munge) |
| [IV. Orchestration des ressources avec SLURM (`slurmctld` / `slurmd`)](#iv-orchestration-des-ressources-avec-slurm-slurmctld--slurmd) |
| [V. Script d'automatisation `create_cluster_user` et isolation des droits](#v-script-dautomatisation-create_cluster_user-et-isolation-des-droits) |

---

## **1. Choix matériels et système**

### **I. Architecture maître / nœuds (RPi 4 vs RPi Zero)**

Le cluster repose sur une séparation stricte des rôles entre le **Raspberry Pi 4** (4 cœurs, 4 Go de RAM, 32 Go de stockage) et les quatre **Raspberry Pi Zero** (1 cœur, 256 Mo de RAM, 16 Go de stockage).

* **Justification :** Les ressources matérielles des RPi Zero étant très limitées, il est préférable de concentrer l'accès utilisateur, les services réseau et les outils d'administration sur le RPi 4. Les RPi Zero sont ainsi entièrement dédiés à l'exécution des calculs distribués sans risque de saturation mémoire.

### **II. Choix de Java 8**

Malgré l'existence de versions plus récentes comme Java 11, l'ensemble des cinq Raspberry Pi a été configuré avec **Java 8**.

* **Justification :** L'architecture 32 bits `armv6l` des Raspberry Pi Zero n'est pas compatible avec Java 11. Afin d'éviter toute erreur de compatibilité ou de comportement divergent lors de l'exécution de programmes entre le contrôleur (`armv7l`) et les nœuds (`armv6l`), le choix a été fait d'uniformiser la version de Java sur tout le cluster.

### **III. Images système ClusterCTRL (`CNAT Lite`) basées sur Buster**

Les images standards installées via *Raspberry Pi Imager* ont été remplacées par les images spécifiques **ClusterCTRL (`CNAT Lite`)**.

* **Justification :** Ces images intègrent nativement la gestion du *Cluster HAT v2.5* ainsi que le support des interfaces réseau virtuelles (*USB Gadget*) permettant de communiquer avec les RPi Zero via un simple câble USB.

### **IV. Modification des dépôts APT vers les archives officielles**

La distribution *Raspberry Pi OS Buster* n'étant plus maintenue, les dépôts d'origine bloquaient l'installation de nouveaux paquets. Les fichiers `sources.list` du système ont donc été modifiés pour pointer vers les serveurs d'archives officiels.

* **Justification :** Cette décision pragmatique permet de conserver la stabilité des images ClusterCTRL dédiées à Buster tout en rétablissant la possibilité d'installer et de mettre à jour les paquets indispensables au projet (notamment *Tailscale*, *Chrony*, *NFS*, *MUNGE* et *SLURM*).

---

## **2. Choix réseau et sécurité**

### **I. Séparation des réseaux internes (`brint` et `br0`)**

Le fichier `/etc/network/interfaces.d/clusterctrl` configure deux ponts réseau distincts : **`brint`** (`172.19.180.254/24`) pour le réseau interne et **`br0`** (`172.19.181.254/24`) regroupant les interfaces `ethpi1` à `ethpi4` des nœuds `p1` à `p4`.

* **Justification :** Cette architecture structure clairement la communication entre le contrôleur et les nœuds de calcul. L'attribution d'adresses IP statiques prévisibles (`172.19.181.<N° du RPi Zero>`) sur `br0` et l'isolement de `brint` évitent les conflits de routage (tels que ceux rencontrés avec les fichiers de sauvegarde `brint.save`).

### **II. Accès distant via Tailscale (VPN maillé)**

Pour permettre la connexion SSH au RPi 4 depuis l'extérieur du réseau local, nous avons opté pour le logiciel **Tailscale**.

* **Justification :** Tailscale crée un réseau privé virtuel (VPN maillé) chiffré qui attribue des adresses IP privées virtuelles aux machines autorisées. Ce choix évite d'avoir à exposer des ports SSH sur Internet ou de dépendre d'une adresse IP publique fixe, tout en permettant à chaque membre du groupe d'accéder facilement au cluster dès qu'il est connecté à Internet.

### **III. Authentification SSH interne par clés Ed25519 et fichier `~/.ssh/config`**

Les connexions SSH entre le RPi 4 et les nœuds `p1` à `p4` reposent sur une paire de clés cryptographiques **Ed25519**, complétée par des alias dans `~/.ssh/config`.

* **Justification :**
  * **Sécurité et performance :** L'algorithme Ed25519 offre un excellent niveau de sécurité cryptographique tout en étant rapide à traiter pour les processeurs modestes des RPi Zero.
  * **Automatisation :** La suppression de la demande de mot de passe est indispensable pour administrer le cluster à distance et exécuter des tâches non interactives (script `create_cluster_user`, déploiement distribué MPI/SLURM).
  * **Ergonomie :** Les alias (`p1` à `p4`) dans `~/.ssh/config` centralisent les paramètres de connexion et réduisent les risques d'erreur de saisie lors des manipulations.

---

## **3. Choix d'orchestration et d'exploitation**

### **I. Synchronisation horaire avec Chrony**

Les Raspberry Pi Zero ont été configurés avec **Chrony** pour utiliser le RPi 4 comme serveur de temps local.

* **Justification :** Une synchronisation horaire à la seconde près entre tous les nœuds est un prérequis critique. D'une part, elle garantit la validité des certificats lors des requêtes HTTPS ; d'autre part, elle est indispensable au bon fonctionnement de **MUNGE**, qui rejette systématiquement les jetons d'authentification s'il détecte un décalage horaire entre le contrôleur et un nœud.

### **II. Stockage partagé via NFS**

Un répertoire commun (`/home/pi/shared`) est exporté par le RPi 4 et monté sur chaque RPi Zero via **NFS** (avec automatisation recommandée dans `/etc/fstab`).

* **Justification :** Sans système de fichiers partagé, il faudrait transférer manuellement les scripts et récupérer les fichiers de résultats sur chaque nœud après chaque exécution. NFS centralise le stockage sur le RPi 4 et rend les données immédiatement accessibles en lecture et en écriture à l'ensemble du cluster.

### **III. Authentification des jobs avec MUNGE**

Le service **MUNGE** a été déployé sur les cinq machines avec une clé secrète partagée.

* **Justification :** SLURM s'appuie sur MUNGE pour vérifier l'authenticité des communications internes. Ce choix garantit que les jobs reçus par les nœuds de calcul proviennent légitimement du contrôleur (RPi 4) et empêche l'injection de tâches depuis une machine externe non autorisée.

### **IV. Orchestration des ressources avec SLURM (`slurmctld` / `slurmd`)**

L'orchestration des calculs est confiée à **SLURM**, avec le gestionnaire complet `slurmctld` sur le RPi 4 et le client léger `slurmd` sur les RPi Zero.

* **Justification :** Cette répartition client/serveur respecte les contraintes matérielles du cluster : le démon `slurmd` consomme très peu de mémoire sur les RPi Zero (256 Mo de RAM), tandis que le RPi 4 gère la planification, la répartition de charge et la file d'attente des tâches (vérifiables via `sinfo` et `squeue`).

### **V. Script d'automatisation `create_cluster_user` et isolation des droits**

Pour rendre le cluster exploitable par des utilisateurs finaux, nous avons développé le script Bash `create_cluster_user` dans `/usr/local/bin/`.

* **Justification :**
  * **Cohérence des identifiants (UID) :** Le script récupère l'UID attribué sur le RPi 4 et le réplique à l'identique sur les quatre nœuds. Cette correspondance stricte est indispensable pour que les permissions de fichiers sur le partage NFS fonctionnent correctement.
  * **Confidentialité et administration :** Le répertoire personnel de chaque client sur le NFS est isolé avec `chmod 700` afin de protéger ses scripts des autres utilisateurs. En parallèle, l'application d'ACL (`setfacl`) accorde des droits complets à l'administrateur (`pi`), facilitant la maintenance et le support technique sans compromettre la séparation entre clients.