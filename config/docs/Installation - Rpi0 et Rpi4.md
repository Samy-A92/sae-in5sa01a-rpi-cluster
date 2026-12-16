

# Rapport d’installation

# Sommaire

[**1\. Présentation du matériel	3**](#présentation-du-matériel)

[I. Matériel fourni	3](#matériel-fourni)

[II. Informations sur le Cluster	3](#informations-sur-le-cluster)

[**2\. Installation	4**](#installation-du-cluster)

[I. Installation des images	4](#installation-des-images)

[II. Installation de la connexion ssh vers le Rpi4	4](#installation-de-la-connexion-ssh-vers-le-rpi4)

[III. Installation de la connexion ssh entre le Rpi4 et les noeuds de calculs (Rpi0)	4](#installation-de-la-connexion-ssh-entre-le-rpi4-et-les-noeuds-de-calculs-\(rpi0\))

[IV. Problèmes et solutions rencontrées	4](#problèmes-et-solutions-rencontrées)

1. # Présentation du matériel {#présentation-du-matériel}

   

1. ## Matériel fourni {#matériel-fourni}

- 1 Cluster composé de : 1 Rpi4 et 4 Rpi Zero  
- 1 cable *HDMI vers Micro USB*  
- 1 câble d’alimentation  
- 5 cartes SD

2. ## Informations sur le Cluster {#informations-sur-le-cluster}

   Le cluster est composé d’un Rasberry Pi 4, élément principal faisant la liaison avec les 4 Rasberry Pi Zero (cluster HAT \[Hardware Attached on the Top\]).

   

   Chaque RPi possède une carte SD sur laquelle une image (son OS) a été flashée. 

   

   Le RPi4 sert d’accès aux utilisateurs et permet de les mettre en relation avec les nœuds de calcul représentés par les RPi Zero. De ce fait, le RPi4 est plus lourd et concentre l’essentiel des logiciels nécessaires au déroulement du projet pour éviter de surcharger les RPi Zero.

   

   Les RPi Zero doivent être insérés à un emplacement dédié sur le cluster marqué par un identifiant (P1, P2, P3, P4)

# 

2. # Installation du cluster {#installation-du-cluster}

   

1. ## Installation des images {#installation-des-images}

Les images des Rpi ont à l’origine été installé depuis Pi Imager

Les images d’origine ont été remplacés par les images suivantes : 

- **CNAT Lite Controller:** [http\://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-CNAT.zip](http://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-CNAT.zip) pour le Cluster  
- **P1:** [http\://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-p1.zip](http://dist.8086.net/clusterctrl/buster/2020-12-02/2020-12-02-1-ClusterCTRL-armhf-lite-p1.zip) pour la carte P1 et de même pour les cartes P2 à P4…

Pour assurer la remontée des interfaces réseau virtuelles (USB Gadget) des Raspberry Pi Zero vers le Raspberry Pi 4, un câble USB de données doit impérativement relier un port USB du Raspberry Pi 4 au port micro-USB du Cluster HAT (v2.5).

Pour obtenir l’IP du Rpi4 : hostname \-I  
/\!\\ Penser à configurer l’heure et la date, sinon les requêtes https ne marcheront pas  
Depuis cette interface graphique on cherche à se connecter aux Rpi Zero par une connexion ssh

2. ## Architecture réseau interne (br0 et brint)

Une fois le contrôleur démarré et les nœuds alimentés (via sudo clusterhat on), le système gère deux ponts réseau distincts configurés dans */etc/network/interfaces.d/clusterctrl* :

- **brint** (172.19.180.254/24) : pont réservé au réseau interne.

- **br0** (172.19.181.254/24) : pont principal regroupant les interfaces Ethernet virtuelles ethpi1, ethpi2, ethpi3 et ethpi4 associées respectivement aux nœuds p1 à p4 avec l’ip 172.19.181. \+ N° du Raspberry Pi 0\.

Après un délai d'initialisation d'environ 20 à 30 secondes suivant l'allumage des nœuds, la présence des interfaces et la connectivité IP se vérifient depuis le RPI4:

| brctl show ping \-c 3 172.19.181.1 ping \-c 3 172.19.181.2 ping \-c 3 172.19.181.3 ping \-c 3 172.19.181.4 |
| :---- |

3. ## Installation de la connexion ssh vers le Rpi4 {#installation-de-la-connexion-ssh-vers-le-rpi4}

Pour permettre une connexion ssh depuis des appareils extérieurs au réseau local du Rpi4 nous avons utilisé le logiciel **Tailscale**. Ce logiciel permet d’attribuer des IP publics aux appareils qu’on connecte et les permet d’échanger ensemble seulement s’ils sont liés au même compte. Il a donc fallu configurer les connexions du Pi sur le tableau d’administration d’un des membres du groupe qui a pu par la suite inviter les autres membres à ajouter le Rpi dans la liste de leurs connexions.

4. ## Installation de la connexion ssh entre le Rpi4 et les noeuds de calculs (Rpi0) {#installation-de-la-connexion-ssh-entre-le-rpi4-et-les-noeuds-de-calculs-(rpi0)}

Afin de simplifier l'administration du cluster et de préparer l'exécution de tâches distribuées (MPI / SLURM), une authentification par paire de clés cryptographiques Ed25519 a été mise en place depuis Rpi4 vers les quatre nœuds :

1. Génération et déploiement de la clé publique sur chaque nœud :

| ssh-keygen \-t ed25519 \-f \~/.ssh/id\_ed2551 for i in 1 2 3 4; do ssh-copy-id \-i \~/.ssh/id\_ed2551.pub pi@172.19.181.\$i; done |
| :---- |

2. Création des alias et association explicite de la clé dans \~/.ssh/config :

Le fichier de configuration ssh centralise les paramètres de connexion pour utiliser directement les noms d'hôtes p1 à p4 :

| Host p1     HostName 172.19.181.1     User pi     IdentityFile \~/.ssh/id\_ed2551 Host p2     HostName 172.19.181.2     User pi     IdentityFile \~/.ssh/id\_ed2551 Host p3     HostName 172.19.181.3     User pi     IdentityFile \~/.ssh/id\_ed2551 Host p4     HostName 172.19.181.4     User pi     IdentityFile \~/.ssh/id\_ed2551 |
| :---- |

3. Validation en mode non interactif :

| for h in p1 p2 p3 p4; do ssh \-o BatchMode=yes "\$h" hostname; done |
| :---- |

La commande retourne p1, p2, p3 et p4 sans demande de mot de passe.

5. ## Problèmes et solutions rencontrées {#problèmes-et-solutions-rencontrées}

En s’inspirant d’un manuel d’utilisation réalisé par de précédents étudiants et fourni par Monsieur Hoguin on remplace les images trouvés à l’origine par celles fournis sur le site suivant : [https\://xaviergeerinck.com/2021/01/23/creating-a-raspberry-pi-cluster--1-raspberry-pi---4-pi-zeros--with-cluster-hat/](https://xaviergeerinck.com/2021/01/23/creating-a-raspberry-pi-cluster--1-raspberry-pi---4-pi-zeros--with-cluster-hat/). 

Pour l’installation de Tailscale, l’utilisation d’une version qui n’est plus maintenue de Raspberry Pi OS a rendu l’exploitation de sa bibliothèque d’origine inutilisable (et les installations via apt impossible). Nous avons donc modifier des fichiers systèmes pour mettre à jour l’URL de la librairie puisque le fabricant l’a déplacé dans un répertoire d’archives.

Absence de détection des Raspberry Pi Zero (ethpiX inexistants) :

- Le Cluster HAT était uniquement alimenté via le GPIO du Raspberry Pi 4 sans liaison USB de données.

Résolution : Branchement d'un câble USB entre un port USB du Raspberry Pi 4 et le port micro-USB du Cluster HAT. Les interfaces ethpi1 à ethpi4 sont alors apparues automatiquement dans le pont br0 après l'allumage des nœuds.

Erreurs *Destination Host Unreachable* et *No route to host* vers 172.19.181.1 \- 4 :

- La présence de fichiers de configuration en doublon/sauvegarde (brint et brint.save) dans */etc/network/interfaces.d/* attribuait le sous-réseau *172.19.181.254/24* à l'interface brint (vide), détournant les paquets destinés aux nœuds hors du pont br0.

Résolution : Suppression des fichiers brint et brint.save hors de */etc/network/interfaces.d/* afin de ne conserver que le fichier propre /*etc/network/interfaces.d/clusterctrl* (brint en 172.19.180.254). Vérification du routage via ip route get 172.19.181.X (et correction ponctuelle par sudo ip route replace 172.19.181.X dev br0 si besoin). L'ajout d'un script de temporisation dans /etc/rc.local s'est avéré inutile une fois ce conflit corrigé.

Avertissement SSH REMOTE HOST IDENTIFICATION HAS CHANGED : 

- Après le reflashage d'un nœud (notamment **p1**), sa nouvelle clé d'hôte ECDSA ne correspondait plus à l'empreinte enregistrée dans */home/pi/.ssh/known\_hosts*.

Résolution : Suppression de l'ancienne empreinte, puis reconnexion pour enregistrer la nouvelle clé.

| ssh-keygen \-f "/home/pi/.ssh/known\_hosts" \-R "172.19.181.1" |
| :---- |

3. #  Installation d’un gestionnaire de ressources (SLURM)

   1. ## Pré-requis

      Pour s’assurer que MUNGE fonctionne correctement, il est impératif que **tous les rpi soient configurés sur la même heure**.  
      Pour cela on configure **chrony** de sorte à ce que chaque rpi0 utilise le **rpi4 comme serveur de temps**, ainsi ils seront tous synchronisés à la seconde près.

   2. ## Installation du serveur NFS

      Pour installer un serveur NFS entre le rpi4 et ses 4 noeuds on doit :   
1. Créer un dossier sur tout les rpi (de préférence au même emplacement et avec le même nom)  
2. Le déclarer sur le rpi4 comme un répertoire de partage réseau (depuis le fichier /etc/exports)  
3. Sur les noeuds : Le monter avec **mount \-t nfs** en précisant le répertoire distant puis le répertoire local  
4. Optionnel mais recommandé : Automatiser le montage depuis le fichier **/etc/fstab**   
5. 

   3. ## Configuration de MUNGE

   4. ## Installation de SLURM

      