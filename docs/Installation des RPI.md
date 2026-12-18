# **Rapport d'installation SAE**

INF3FA-2026/2027

---

## **Sommaire**

| Sommaire |
| --- |
| [1\. Présentation du matériel](#1-présentation-du-matériel) |
| [1\. Matériel fourni](#i-matériel-fourni) |
| [II. Informations sur le Cluster](#ii-informations-sur-le-cluster) |
| [A. Information sur le Rpi4](#a-information-sur-le-rpi4) |
| [B. Information sur le Rpi Zero](#b-information-sur-le-rpi-zero) |
| [2\. Installation du cluster](#2-installation-du-cluster) |
| [I. Installation des images](#i-installation-des-images) |
| [II. Architecture réseau interne (br0 et brint)](#ii-architecture-réseau-interne-br0-et-brint) |
| [III. Installation de la connexion ssh vers le Rpi4](#iii-installation-de-la-connexion-ssh-vers-le-rpi-4) |
| [IV. Installation de la connexion ssh entre le Rpi4 et les noeuds de calcul (Rpi0)](#iv-installation-de-la-connexion-ssh-entre-le-rpi-4-et-les-nœuds-de-calcul-rpi-zero) |
| [V. Problèmes et solutions rencontrées](#v-problèmes-et-solutions-rencontrées) |
| [3\. Installation d'un gestionnaire de ressources (SLURM)](#3-installation-dun-gestionnaire-de-ressources-slurm) |
| [I. Pré-requis](#i-pré-requis) |
| [II. Installation du serveur NFS](#ii-installation-du-serveur-nfs) |
| [III. Configuration de MUNGE](#iii-configuration-de-munge) |
| [IV. Installation de SLURM](#iv-installation-de-slurm) |
| [V. Configuration du cluster pour les clients](#v-configuration-du-cluster-pour-les-clients) |

---

## **1. Présentation du matériel**

### **I. Matériel fourni**

* 1 Cluster composé de: 1 Rpi4 et 4 Rpi Zero
* 1 câble HDMI vers Micro USB
* 1 câble d'alimentation
* 5 cartes SD

### **II. Informations sur le Cluster**

Le cluster est composé d'un Raspberry Pi 4, élément principal faisant la liaison avec les 4 Raspberry Pi Zero (cluster HAT \[Hardware Attached on the Top\]).\
Chaque RPi possède une carte SD sur laquelle une image (son OS) a été flashée.\
Le RPi4 sert d'accès aux utilisateurs et permet de les mettre en relation avec les nœuds de calcul représentés par les RPi Zero. De ce fait, le RPi4 est plus lourd et concentre l'essentiel des logiciels nécessaires au déroulement du projet pour éviter de surcharger les RPi Zero.\
Les RPi Zero doivent être insérés à un emplacement dédié sur le cluster marqué par un identifiant (P1, P2, P3, P4)

#### **A. Information sur le Rpi4**

* Processeur : 4 coeurs
* Architecture: 32 bits / armv7l
* Mémoire vive: 4Go
* Stockage: Carte SD (32Go)

#### **B. Information sur le Rpi Zero**

* Processeur : 1 coeur
* Architecture: 32 bits / armv6l
* Mémoire vive: 256 Mo
* Stockage: Carte SD (16Go)

**Spécification:** L'architecture sur armv6l ne permettant pas d'utiliser java11, nous sommes contraints d'utiliser java8 sur les 5 Rpi pour s'assurer qu'il n'y ait pas de souci de compatibilité

---

## 2. Installation du cluster

### I. Installation des images

Les images des Raspberry Pi ont initialement été installées depuis **Raspberry Pi Imager**, puis ont été remplacées par les images spécifiques suivantes :

* **CNAT Lite Controller (RPi 4) :** [2020-12-02-1-ClusterCTRL-armhf-lite-CNAT.zip](http://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-CNAT.zip)
* **Nœud P1 :** [2020-12-02-1-ClusterCTRL-armhf-lite-p1.zip](http://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-p1.zip) *(et de même pour les cartes P2 à P4)*

> [!IMPORTANT]
> Pour assurer la remontée des interfaces réseau virtuelles (*USB Gadget*) des Raspberry Pi Zero vers le Raspberry Pi 4, un câble USB de données doit impérativement relier un port USB du Raspberry Pi 4 au port micro-USB du Cluster HAT (v2.5).

Pour obtenir l’adresse IP du RPi 4 :

```bash
hostname -I
```

> [!WARNING]
> Penser à configurer l’heure et la date sur le système, sans quoi les requêtes HTTPS échoueront.

### II. Architecture réseau interne (br0 et brint)

Une fois le contrôleur démarré et les nœuds alimentés (via `sudo clusterhat on`), le système gère deux ponts réseau distincts configurés dans `/etc/network/interfaces.d/clusterctrl` :

* **`brint`** (`172.19.180.254/24`) : pont réservé au réseau interne.
* **`br0`** (`172.19.181.254/24`) : pont principal regroupant les interfaces Ethernet virtuelles `ethpi1`, `ethpi2`, `ethpi3` et `ethpi4`, associées respectivement aux nœuds `p1` à `p4` avec l’IP `172.19.181.<N° du RPi Zero>`.

Après un délai d'initialisation d'environ 20 à 30 secondes suivant l'allumage des nœuds, la présence des interfaces et la connectivité IP se vérifient depuis le RPi 4 :

```bash
brctl show
ping -c 3 172.19.181.1
ping -c 3 172.19.181.2
ping -c 3 172.19.181.3
ping -c 3 172.19.181.4
```

### III. Installation de la connexion SSH vers le RPi 4

Pour permettre une connexion SSH depuis des appareils extérieurs au réseau local du RPi 4, nous avons utilisé le logiciel **Tailscale**.

Ce VPN maillé permet d’attribuer des IP privées virtuelles aux appareils connectés et leur permet d'échanger de manière sécurisée s’ils sont liés au même réseau. Il a donc fallu configurer le RPi 4 sur le tableau d’administration d’un des membres du groupe, qui a ensuite partagé l'accès aux autres membres.

### IV. Installation de la connexion SSH entre le RPi 4 et les nœuds de calcul (RPi Zero)

Afin de simplifier l'administration du cluster et de préparer l'exécution de tâches distribuées (MPI / SLURM), une authentification par paire de clés cryptographiques **Ed25519** a été mise en place depuis le RPi 4 vers les quatre nœuds :

1. **Génération et déploiement de la clé publique sur chaque nœud :**

    ```bash
    ssh-keygen -t ed25519 -f ~/.ssh/id_ed2551
    for i in 1 2 3 4; do ssh-copy-id -i ~/.ssh/id_ed2551.pub pi@172.19.181.$i; done
    ```

2. **Création des alias et association explicite de la clé dans `~/.ssh/config` :**

    Le fichier de configuration SSH centralise les paramètres de connexion pour utiliser directement les noms d'hôtes `p1` à `p4` :

    ```text
    Host p1
        HostName 172.19.181.1
        User pi
        IdentityFile ~/.ssh/id_ed2551

    Host p2
        HostName 172.19.181.2
        User pi
        IdentityFile ~/.ssh/id_ed2551

    Host p3
        HostName 172.19.181.3
        User pi
        IdentityFile ~/.ssh/id_ed2551

    Host p4
        HostName 172.19.181.4
        User pi
        IdentityFile ~/.ssh/id_ed2551
    ```

3. **Validation en mode non interactif :**

```bash
for h in p1 p2 p3 p4; do ssh -o BatchMode=yes "$h" hostname; done
```

La commande retourne `p1`, `p2`, `p3` et `p4` sans demande de mot de passe.

### V. Problèmes et solutions rencontrées

#### 1. Incompatibilité des images système d'origine

* **Problème :** Les images standards installées au départ ne permettaient pas le fonctionnement attendu du Cluster HAT.
* **Résolution :** En s’inspirant d’un manuel réalisé par de précédents étudiants (fourni par M. Hoguin), nous avons remplacé les images par celles recommandées dans [ce tutoriel de Xavier Geerinck](https://xaviergeerinck.com/2021/01/23/creating-a-raspberry-pi-cluster--1-raspberry-pi---4-pi-zeros--with-cluster-hat/).

#### 2. Dépôts APT obsolètes pour l'installation de Tailscale

* **Problème :** L’utilisation d’une version de Raspberry Pi OS qui n’est plus maintenue (*Buster*) rendait les dépôts d'origine inutilisables et bloquait les installations via `apt`.
* **Résolution :** Modification des fichiers `sources.list` du système pour pointer vers les serveurs d'archives officiels.

#### 3. Absence de détection des Raspberry Pi Zero (`ethpiX` inexistants)

* **Problème :** Le Cluster HAT était uniquement alimenté via le port GPIO du Raspberry Pi 4, sans liaison USB de données.
* **Résolution :** Branchement d'un câble USB entre un port USB du Raspberry Pi 4 et le port micro-USB du Cluster HAT. Les interfaces `ethpi1` à `ethpi4` sont alors apparues automatiquement dans le pont `br0` après l'allumage des nœuds.

#### 4. Erreurs *Destination Host Unreachable* et *No route to host* vers `172.19.181.1 - 4`

* **Problème :** La présence de fichiers de configuration en doublon/sauvegarde (`brint` et `brint.save`) dans `/etc/network/interfaces.d/` attribuait le sous-réseau `172.19.181.254/24` à l'interface `brint` (vide), détournant les paquets destinés aux nœuds hors du pont `br0`.
* **Résolution :** Suppression des fichiers `brint` et `brint.save` hors de `/etc/network/interfaces.d/` afin de ne conserver que le fichier propre `/etc/network/interfaces.d/clusterctrl` (`brint` en `172.19.180.254`). Vérification du routage via `ip route get 172.19.181.X` (et correction ponctuelle par `sudo ip route replace 172.19.181.X dev br0` si besoin). L'ajout d'un script de temporisation dans `/etc/rc.local` s'est avéré inutile une fois ce conflit corrigé.

#### 5. Avertissement SSH `REMOTE HOST IDENTIFICATION HAS CHANGED`

* **Problème :** Après le reflashage d'un nœud (notamment **p1**), sa nouvelle clé d'hôte ECDSA ne correspondait plus à l'empreinte enregistrée dans `/home/pi/.ssh/known_hosts`.
* **Résolution :** Suppression de l'ancienne empreinte, puis reconnexion pour enregistrer la nouvelle clé :

```bash
ssh-keygen -f "/home/pi/.ssh/known_hosts" -R "172.19.181.1"
```

---

---

## **3. Installation d'un gestionnaire de ressources (SLURM)**

### **I. Pré-requis**

Pour s'assurer que MUNGE fonctionne correctement, il est impératif que tous les rpi soient configurés sur la même heure.\
Pour cela on configure chrony de sorte à ce que chaque rpio utilise le rpi4 comme serveur de temps, ainsi ils seront tous synchronisés à la seconde près.

### **II. Installation du serveur NFS**

Pour installer un serveur NFS entre le rpi4 et ses 4 noeuds on doit :

1. Créer un dossier (`shared`) sur tous les rpi (de préférence au même emplacement et avec le même nom)
2. Le déclarer sur le rpi4 comme un répertoire de partage réseau (depuis le fichier `/etc/exports`)
3. Sur les noeuds: Le monter avec `mount -t nfs` en précisant le répertoire distant puis le répertoire local
4. Optionnel mais recommandé: Automatiser le montage depuis le fichier `/etc/fstab`
5. Maintenant tous les rpi peuvent voir les modifications et les créations des autres machines sur ce répertoire.

### **III. Configuration de MUNGE**

La configuration de Munge se fait en suivant ces étapes :

1. Installer les packages `munge` et `libmunge-dev` sur tous les rpi
2. Générer une clé munge depuis le rpi4 et la transférer sur les rpi Zero.
3. Redémarrer munge avec `systemctl`

MUNGE est nécessaire au fonctionnement de SLURM pour qu'il puisse vérifier que les jobs sont réellement envoyés depuis le Rpi4 et pas depuis un appareil externe.

### **IV. Installation de SLURM**

Pour utiliser slurm on a le gestionnaire complet `slurmctrld` sur le rpi4 et le client léger `slurmd` sur les rpi Zero :

1. Dans `/etc`, cherchez le répertoire `/slurm` ou `/slurm-llnl` et créez le fichier `slurm.conf` (pensez à bien configurer la mémoire max des noeuds sinon slurm ne démarrera pas)
2. Démarrez le service `slurmd` (sur les rpi Zero) ou `slurmdctld` (sur le rpi4) et s'il y a échec pensez à ajouter le répertoire dans `/var` ou à regarder les spécifications propre à votre version de slurm.
3. Utilisez `sinfo` pour vérifier que slurm détecte correctement tous les noeuds
4. Dans `~/share` créez un fichier python avec un calcul séquentiel et un job (`fichier.sh`) qui va appeler ce script puis exécuter ce dernier en utilisant `sbatch`.
5. Observez dans le fichier retourné que l'exécution s'est déroulée normalement
6. Optionnel: Pour tester slurm, ajoutez `time.sleep()` à votre fichier python pour occuper plus longtemps un noeud de calcul et utilisez `squeue` sur votre console pour observer l'état du job
7. Optionnel 2: lancez plusieurs fois votre job et observez si slurm répartit bien les jobs ou les met en attente si un ou plusieurs noeuds sont occupés en plus de les libérer immédiatement une fois libres

### **V. Configuration du cluster pour les clients**

Pour rendre le projet exploitable, les installations précédentes ne sont pas suffisantes, il est aussi nécessaire que les clients disposent d'un compte propre à eux et prêt à utiliser SLURM.

Pour cela nous avons créé la commande `create_cluster_user` qui permet la création d'un compte sur le cluster (et une réplication sur les nœuds) ayant accès à un dossier personnel sur le serveur NFS. Le client peut dès sa connexion utiliser le répertoire partagé pour exécuter des jobs et observer leur résultat. De plus, ses scripts sont protégés car seul lui et l'administrateur peuvent accéder à son répertoire sur le NFS.

Voici le code de `create_cluster_user` sur `/usr/local/bin/`:

```bash
#!/bin/bash
set -e

# Si le paramètre est manquant
if [ -z "$1" ]; then
    echo "Paramètre manquant."
    exit 1
fi

# LES VARIABLES
USER_NAME="$1"
GROUP NAME="cluster users"
SHARED_DIR="/home/pi/shared"
USER_DIR="$SHARED_DIR/$USER_NAME"
NODES=("p1" "p2" "p3" "p4")

# Permet de vérifier si l'utilisateur existe déjà sur le cluster
if id "$USER_NAME" &>/dev/null; then
    echo "Erreur : l'utilisateur '$USER_NAME' existe déjà sur le cluster."
    exit 1
fi

# Création du compte
sudo adduser --gecos "" "$USER_NAME"
sudo usermod -aG "$GROUP_NAME" "$USER_NAME"

# Récupérer l'UID attribué automatiquement sur le cluster
USER_UID=$(id -u "$USER_NAME")
echo "UID attribué: $USER_UID"

# Réplique la création sur les noeuds
for host in "${NODES[@]}"; do
    sudo -u pi ssh pi@"$host" "sudo adduser --uid $USER_UID --disabled-password --gecos " $USER_NAME && sudo usermod -aG $GROUP_NAME $USER_NAME"
done

# Création et isolation d'un dossier personnel sur le NFS
sudo mkdir -p "$USER_DIR"
sudo chown "$USER_NAME":"$GROUP_NAME" "$USER_DIR"
sudo chmod 700 "$USER_DIR"

# Donne tous les droits à 'pi' sur ce dossier et les futurs fichiers
sudo setfacl -R -m u:pi:rwx "$USER_DIR"
sudo setfacl -R -d -m u:pi:rwx "$USER_DIR"

echo "Terminé !"
echo "L'utilisateur '$USER_NAME' (UID $USER_UID) a été créé."
```
