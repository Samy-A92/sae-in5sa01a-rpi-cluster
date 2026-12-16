[rapport_d_installation_github.md](https://github.com/user-attachments/files/36436637/rapport_d_installation_github.md)
# Rapport d’installation — Cluster Raspberry Pi (RPi 4 & RPi Zero)

## Sommaire

- [1. Présentation du matériel](#1-présentation-du-matériel)
  - [I. Matériel fourni](#i-matériel-fourni)
  - [II. Informations sur le Cluster](#ii-informations-sur-le-cluster)
- [2. Installation du cluster](#2-installation-du-cluster)
  - [I. Installation des images](#i-installation-des-images)
  - [II. Architecture réseau interne (br0 et brint)](#ii-architecture-réseau-interne-br0-et-brint)
  - [III. Installation de la connexion SSH vers le RPi 4](#iii-installation-de-la-connexion-ssh-vers-le-rpi-4)
  - [IV. Installation de la connexion SSH entre le RPi 4 et les nœuds de calcul (RPi Zero)](#iv-installation-de-la-connexion-ssh-entre-le-rpi-4-et-les-nœuds-de-calcul-rpi-zero)
  - [V. Problèmes et solutions rencontrées](#v-problèmes-et-solutions-rencontrées)
- [3. Installation d’un gestionnaire de ressources (SLURM)](#3-installation-dun-gestionnaire-de-ressources-slurm)
  - [I. Prérequis](#i-prérequis)
  - [II. Installation du serveur NFS](#ii-installation-du-serveur-nfs)
  - [III. Configuration de MUNGE](#iii-configuration-de-munge)
  - [IV. Installation de SLURM](#iv-installation-de-slurm)

---

## 1. Présentation du matériel

### I. Matériel fourni

- 1 Cluster composé de : 1 Raspberry Pi 4 et 4 Raspberry Pi Zero
- 1 câble *HDMI vers Micro-HDMI / Micro-USB*
- 1 câble d’alimentation
- 5 cartes SD

### II. Informations sur le Cluster

Le cluster est composé d’un **Raspberry Pi 4** (nœud maître), élément principal faisant la liaison avec les **4 Raspberry Pi Zero** via un **Cluster HAT** (*Hardware Attached on Top*).

- Chaque Raspberry Pi possède une carte SD sur laquelle une image système (OS) a été flashée.
- Le **RPi 4** sert de point d'accès aux utilisateurs et permet de les mettre en relation avec les nœuds de calcul représentés par les **RPi Zero**. De ce fait, le RPi 4 est plus performant et concentre l’essentiel des logiciels nécessaires au déroulement du projet afin d'éviter de surcharger les RPi Zero.
- Les RPi Zero doivent être insérés à des emplacements dédiés sur le Cluster HAT, identifiés de `P1` à `P4`.

---

## 2. Installation du cluster

### I. Installation des images

Les images des Raspberry Pi ont initialement été installées depuis **Raspberry Pi Imager**, puis ont été remplacées par les images spécifiques suivantes :

- **CNAT Lite Controller (RPi 4) :** [2020-12-02-1-ClusterCTRL-armhf-lite-CNAT.zip](http://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-CNAT.zip)
- **Nœud P1 :** [2020-12-02-1-ClusterCTRL-armhf-lite-p1.zip](http://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-p1.zip) *(et de même pour les cartes P2 à P4)*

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

- **`brint`** (`172.19.180.254/24`) : pont réservé au réseau interne.
- **`br0`** (`172.19.181.254/24`) : pont principal regroupant les interfaces Ethernet virtuelles `ethpi1`, `ethpi2`, `ethpi3` et `ethpi4`, associées respectivement aux nœuds `p1` à `p4` avec l’IP `172.19.181.<N° du RPi Zero>`.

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
- **Problème :** Les images standards installées au départ ne permettaient pas le fonctionnement attendu du Cluster HAT.
- **Résolution :** En s’inspirant d’un manuel réalisé par de précédents étudiants (fourni par M. Hoguin), nous avons remplacé les images par celles recommandées dans [ce tutoriel de Xavier Geerinck](https://xaviergeerinck.com/2021/01/23/creating-a-raspberry-pi-cluster--1-raspberry-pi---4-pi-zeros--with-cluster-hat/).

#### 2. Dépôts APT obsolètes pour l'installation de Tailscale
- **Problème :** L’utilisation d’une version de Raspberry Pi OS qui n’est plus maintenue (*Buster*) rendait les dépôts d'origine inutilisables et bloquait les installations via `apt`.
- **Résolution :** Modification des fichiers `sources.list` du système pour pointer vers les serveurs d'archives officiels.

#### 3. Absence de détection des Raspberry Pi Zero (`ethpiX` inexistants)
- **Problème :** Le Cluster HAT était uniquement alimenté via le port GPIO du Raspberry Pi 4, sans liaison USB de données.
- **Résolution :** Branchement d'un câble USB entre un port USB du Raspberry Pi 4 et le port micro-USB du Cluster HAT. Les interfaces `ethpi1` à `ethpi4` sont alors apparues automatiquement dans le pont `br0` après l'allumage des nœuds.

#### 4. Erreurs *Destination Host Unreachable* et *No route to host* vers `172.19.181.1 - 4`
- **Problème :** La présence de fichiers de configuration en doublon/sauvegarde (`brint` et `brint.save`) dans `/etc/network/interfaces.d/` attribuait le sous-réseau `172.19.181.254/24` à l'interface `brint` (vide), détournant les paquets destinés aux nœuds hors du pont `br0`.
- **Résolution :** Suppression des fichiers `brint` et `brint.save` hors de `/etc/network/interfaces.d/` afin de ne conserver que le fichier propre `/etc/network/interfaces.d/clusterctrl` (`brint` en `172.19.180.254`). Vérification du routage via `ip route get 172.19.181.X` (et correction ponctuelle par `sudo ip route replace 172.19.181.X dev br0` si besoin). L'ajout d'un script de temporisation dans `/etc/rc.local` s'est avéré inutile une fois ce conflit corrigé.

#### 5. Avertissement SSH `REMOTE HOST IDENTIFICATION HAS CHANGED`
- **Problème :** Après le reflashage d'un nœud (notamment **p1**), sa nouvelle clé d'hôte ECDSA ne correspondait plus à l'empreinte enregistrée dans `/home/pi/.ssh/known_hosts`.
- **Résolution :** Suppression de l'ancienne empreinte, puis reconnexion pour enregistrer la nouvelle clé :

```bash
ssh-keygen -f "/home/pi/.ssh/known_hosts" -R "172.19.181.1"
```

---

## 3. Installation d’un gestionnaire de ressources (SLURM)

### I. Prérequis

Pour s’assurer que **MUNGE** fonctionne correctement, il est impératif que **tous les Raspberry Pi soient synchronisés sur la même heure**.  
Pour cela, on configure **chrony** de sorte que chaque RPi Zero utilise le **RPi 4 comme serveur de temps** (NTP), garantissant une synchronisation à la seconde près.

### II. Installation du serveur NFS

Pour mettre en place un partage réseau NFS entre le RPi 4 et ses 4 nœuds de calcul :

1. Créer un dossier partagé sur tous les Raspberry Pi (au même emplacement et avec le même nom).
2. Le déclarer sur le RPi 4 comme répertoire de partage réseau dans le fichier `/etc/exports`.
3. Sur les nœuds (RPi Zero), monter le répertoire distant avec la commande `mount -t nfs` en précisant le chemin distant puis le point de montage local.
4. *(Optionnel mais recommandé)* Automatiser le montage au démarrage en ajoutant l'entrée correspondante dans le fichier `/etc/fstab`.

### III. Configuration de MUNGE

*(Section à compléter)*

### IV. Installation de SLURM

*(Section à compléter)*
