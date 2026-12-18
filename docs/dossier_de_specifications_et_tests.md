# Dossier de spécifications et tests d'acceptation – Ferme de calcul Raspberry Pi

## Sommaire

- [Chapitre 1 – Objectif et portée](#chapitre-1--objectif-et-portée)
- [Chapitre 2 – Terminologie employée / Glossaire](#chapitre-2--terminologie-employée--glossaire)
- [Chapitre 3 – Les cas d'utilisation](#chapitre-3--les-cas-dutilisation)
  - [Accès et fichiers](#accès-et-fichiers)
  - [Soumissions et suivis de jobs](#soumissions-et-suivis-de-jobs)
  - [Administration et supervision](#administration-et-supervision)
- [Chapitre 4 – La technologie employée](#chapitre-4--la-technologie-employée)
- [Chapitre 5 – Autres exigences](#chapitre-5--autres-exigences)
- [Chapitre 6 – Tests d'acceptation](#chapitre-6--tests-dacceptation)
  - [6.1 Stratégie, environnement et critères de validation](#61-stratégie-environnement-et-critères-de-validation)
  - [6.2 Tableaux des tests d'acceptation](#62-tableaux-des-tests-dacceptation)

---

## Chapitre 1 – Objectif et portée

Le projet consiste à monter une petite ferme de calcul à partir de cinq cartes Raspberry Pi : une **RPi 4** et quatre **RPi Zero**. Cette ferme est un système réparti : un utilisateur s'y connecte en SSH, dépose son programme, le compile, puis le fait exécuter sur les nœuds de calcul sans avoir à choisir lui-même où il tourne.

La **RPi 4** sert de point d'entrée et de chef d'orchestre. Les quatre **RPi Zero** font les calculs. L'ordonnanceur **SLURM** reçoit les « jobs », les place sur une RPi Zero libre et garde la trace de leur exécution. *Dans un premier temps, on lance un programme à la main sur une RPi Zero ; dans un second temps, SLURM le fait automatiquement.*

Le projet comprend aussi tout ce qui permet de reconstruire et faire évoluer le cluster : fichiers de configuration, script pour les déployer sur les nœuds, documentation technique en Markdown et historique Git. Le cluster doit pouvoir resservir plus tard pour les TP.

> [!NOTE]
> **Livrables (déposés sur le dépôt Git) :** ce recueil des besoins, les spécifications, les tests d'acceptation, les fichiers de configuration, le script de déploiement et la documentation technique.  
> **Démonstration orale :** vendredi 18 décembre 2026 de 14 h à 16 h.

---

## Chapitre 2 – Terminologie employée / Glossaire

- **Ferme de calcul (cluster)** : ensemble de machines reliées en réseau qui se partagent l'exécution de programmes. Ici : 1 RPi 4 + 4 RPi Zero.
- **Nœud** : une des cartes Raspberry Pi du cluster.
- **Nœud frontal / maître** : la RPi 4. C'est la seule machine où l'utilisateur se connecte. Elle fait tourner le contrôleur SLURM et héberge les fichiers des utilisateurs.
- **Nœud de calcul** : une RPi Zero. Elle exécute les jobs que SLURM lui confie. L'utilisateur n'a pas à s'y connecter.
- **Job** : programme qu'un utilisateur demande d'exécuter sur le cluster.
- **Script de soumission** : petit script shell qui indique à SLURM quoi lancer et avec quelles ressources (nom du job, fichier de sortie, nœud souhaité…).
- **SLURM** : ordonnanceur de tâches. Il reçoit les jobs, les met en file d'attente, les place sur les nœuds libres et garde leur historique.
- **Commandes SLURM** :
  - `sbatch` : soumettre un script
  - `srun` : lancer directement
  - `squeue` : voir la file d'attente
  - `sacct` : historique des jobs
  - `scancel` : annuler un job
  - `sinfo` : état des nœuds
  - `scontrol` : administration
- **File d'attente** : liste des jobs en attente d'un nœud libre.
- **Job array** : soumission en une seule commande d'une série de jobs identiques numérotés (par exemple 40 exécutions).
- **Trace d'exécution** : fichiers de sortie d'un job (sortie standard et erreurs), écrits dans le répertoire de l'utilisateur.
- **Répertoire partagé (NFS)** : dossier de la RPi 4 visible depuis les RPi Zero, pour que les nœuds de calcul trouvent les exécutables et y écrivent les traces.

---

## Chapitre 3 – Les cas d'utilisation

Chaque cas suit le même format : portée, description, niveau, acteur principal, scénarios nominal, alternatif et exceptionnel (rejoués depuis le début), pré-conditions et post-conditions.

Trois acteurs interviennent : l'**utilisateur** (qui soumet des jobs), l'**administrateur** (qui gère le cluster) et **SLURM** (qui place et exécute les jobs).

### Accès et fichiers

#### CU-01 : Se connecter au cluster en SSH

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | Un utilisateur veut ouvrir une session sur le cluster pour y travailler. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Utilisateur |
| **Scénario nominal** | 1. L’utilisateur ouvre un terminal sur son poste.<br>2. Il lance `ssh pi@<IP_RPI4>`.<br>3. Il saisit le mot de passe.<br>4. Un terminal s’ouvre sur la RPi 4. |
| **Scénario alternatif** | — |
| **Scénario exceptionnel** | **Mot de passe erroné :** la connexion est refusée et le mot de passe est redemandé.<br>**RPi injoignable :** la RPi 4 ne répond pas et le terminal affiche une erreur de connexion. |
| **Pré-conditions** | — |
| **Post-conditions** | L’utilisateur a un terminal ouvert sur la RPi 4. |

#### CU-02 : Déposer des fichiers sur le cluster

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | Un utilisateur veut copier ses sources de son PC vers le cluster. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Utilisateur |
| **Scénario nominal** | 1. L’utilisateur lance `scp` (ou `sftp`) depuis son poste vers la RPi 4.<br>2. Les fichiers sont copiés sur la RPi 4. |
| **Scénario alternatif** | L'utilisateur envoie une archive (`.tar.gz` ou `.zip`) via `scp`, puis se connecte en SSH sur la RPi 4 pour l'extraire et compiler son programme. |
| **Scénario exceptionnel** | **Espace disque plein :** la carte SD de la RPi 4 n’a plus de place, la copie échoue. |
| **Pré-conditions** | L'utilisateur a accès au réseau de la RPi 4 et dispose d’un accès SSH valide. |
| **Post-conditions** | Les fichiers sont présents dans le répertoire de l'utilisateur sur la RPi 4 et accessibles depuis les nœuds via NFS. |

---

### Soumissions et suivis de jobs

#### CU-03 : Lancer un job

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | Un utilisateur veut faire exécuter son programme sur le cluster sans choisir lui-même la machine. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Utilisateur |
| **Scénario nominal** | 1. L’utilisateur écrit un script de soumission.<br>2. Il précise les ressources dont il a besoin.<br>3. Le job s’exécute sur une des RPi Zero. |
| **Scénario alternatif** | **Toutes les RPi Zero sont occupées :** le job reste en attente (état `PENDING`) et démarre dès qu’une RPi Zero se libère. |
| **Scénario exceptionnel** | **Le programme plante :** il s’arrête en erreur et le job passe en statut `FAILED`.<br>**Dépassement du temps limite :** SLURM arrête le job et le met en état `TIMEOUT`. |
| **Pré-conditions** | L'utilisateur est connecté sur la RPi 4, SLURM est installé et au moins une RPi Zero est disponible. |
| **Post-conditions** | Le job est en file d’attente ou en cours d’exécution. |

#### CU-04 : Lancer une série de jobs

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | Un utilisateur veut faire exécuter un ou plusieurs programmes sur le cluster et récupérer leurs résultats. |
| **Niveau** | Stratégique ☁️ |
| **Acteur principal** | Utilisateur |
| **Scénario nominal** | 1. L'utilisateur se connecte au cluster et dépose ses fichiers.<br>2. Il lance son job.<br>3. SLURM place le job sur l’une des RPi Zero.<br>4. L’utilisateur suit l’avancement et récupère le résultat. |
| **Scénario alternatif** | **Série de jobs :** l’utilisateur lance plusieurs jobs en une fois (`job array`), SLURM les répartit sur les 4 RPi Zero. L’utilisateur vérifie que ses jobs sont terminés et récupère leurs traces. |
| **Scénario exceptionnel** | **Certains jobs échouent :** l’utilisateur lit les traces pour identifier les erreurs. |
| **Pré-conditions** | L'utilisateur est connecté sur la RPi 4, SLURM est installé et au moins une RPi Zero est disponible. |
| **Post-conditions** | Les jobs se sont exécutés et l'utilisateur a récupéré leurs traces. |

#### CU-05 : Suivre l’état de ses jobs

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | Un utilisateur veut consulter l'état d'avancement de ses jobs en attente, en cours d'exécution ou terminés. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Utilisateur |
| **Scénario nominal** | 1. L'utilisateur saisit une commande de suivi SLURM (`squeue` pour la file d'attente ou `sacct` pour l'historique).<br>2. SLURM affiche l'état des jobs et le nœud RPi Zero associé. |
| **Scénario alternatif** | L'utilisateur consulte l'état global des nœuds via `sinfo` ou annule un job bloqué via `scancel`. |
| **Scénario exceptionnel** | **Aucun job actif ou service indisponible :** le terminal affiche une liste vide ou un message d'erreur de connexion au démon. |
| **Pré-conditions** | L'utilisateur est connecté sur la RPi 4 et SLURM est installé. |
| **Post-conditions** | L'utilisateur connaît l'état actuel ou passé de ses jobs. |

#### CU-06 : Récupérer la trace de l’exécution

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | Un utilisateur veut consulter ou rapatrier les fichiers de sortie standard et d'erreur générés par l'exécution de ses jobs. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Utilisateur |
| **Scénario nominal** | 1. Le job s'est exécuté sur une RPi Zero et a écrit ses traces dans le répertoire partagé NFS de la RPi 4.<br>2. Depuis la RPi 4, l'utilisateur consulte les fichiers de trace (`cat` ou `less`).<br>3. Si nécessaire, il les copie vers son poste local avec `scp`. |
| **Scénario alternatif** | L'utilisateur lit directement les fichiers de sortie pendant que le job tourne (via `tail -f`) pour suivre les affichages intermédiaires. |
| **Scénario exceptionnel** | **Fichier absent ou job encore en cours :** le fichier n'existe pas encore ou est vide (job non démarré ou chemin mal configuré). Le système affiche « fichier introuvable » ou une sortie incomplète. |
| **Pré-conditions** | Un job a été soumis et le répertoire partagé NFS est monté entre la RPi 4 et les RPi Zero. |
| **Post-conditions** | L'utilisateur a consulté ou récupéré les traces d'exécution (sortie standard et erreurs) de son job. |

#### CU-07 : Répartir les jobs sur les nœuds

| Champ | Détail |
| :--- | :--- |
| **Portée** | Sous-partie 🔩 |
| **Description** | SLURM choisit sur quelle RPi Zero lancer chaque job. |
| **Niveau** | Sous-fonction 🐟 |
| **Acteur principal** | SLURM |
| **Scénario nominal** | 1. SLURM reçoit un job et cherche une RPi Zero libre.<br>2. Il envoie le job sur cette RPi Zero.<br>3. La RPi Zero exécute le job.<br>4. SLURM enregistre l'état final dans l'historique. |
| **Scénario alternatif** | L'utilisateur a précisé un nœud ou une contrainte dans le script de soumission : SLURM place le job sur la RPi Zero correspondante dès qu'elle est disponible. |
| **Scénario exceptionnel** | **Toutes les RPi Zero sont indisponibles (`DOWN` / `DRAIN`) ou éteintes :** le job reste en attente (`PD`) ou est rejeté selon la file/partition configurée. |
| **Pré-conditions** | Au moins un job est en attente et SLURM est actif sur la RPi 4 et les RPi Zero. |
| **Post-conditions** | Chaque job éligible est exécuté sur une RPi Zero en service, les états/traces sont mis à jour et les ressources sont libérées à la fin. |

#### CU-08 : Gérer la file d'attente et l'historique des jobs

| Champ | Détail |
| :--- | :--- |
| **Portée** | Sous-partie 🔩 |
| **Description** | SLURM maintient la file d'attente des jobs soumis, gère leur cycle de vie et conserve l'historique de leurs exécutions. |
| **Niveau** | Sous-fonction 🐟 |
| **Acteur principal** | SLURM |
| **Scénario nominal** | 1. SLURM enregistre un nouveau job en file d'attente dès sa soumission.<br>2. Lorsque les ressources le permettent, il le passe à l'état en cours d'exécution sur une RPi Zero.<br>3. À la fin du traitement, SLURM met à jour l'état final et enregistre ses informations dans l'historique. |
| **Scénario alternatif** | **Annulation (`scancel`) :** SLURM retire le job de la file active, libère les ressources associées et marque l'état annulé dans l'historique. |
| **Scénario exceptionnel** | **Redémarrage du contrôleur ou perte temporaire d'un nœud :** SLURM recharge l'état des jobs persistés ou marque le nœud indisponible. Les jobs concernés sont marqués en erreur ou replacés en attente. |
| **Pré-conditions** | Le service SLURM est démarré sur la RPi 4 et au moins un job a été soumis ou existe dans l'historique. |
| **Post-conditions** | La file d'attente reflète l'état réel des jobs et l'historique d'exécution est à jour. |

---

### Administration et supervision

#### CU-09 : Démarrer et arrêter les nœuds de calcul

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | L'administrateur allume ou éteint les nœuds de calcul (RPi Zero) depuis la RPi 4 pour préparer le cluster ou couper l'alimentation proprement. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Administrateur |
| **Scénario nominal** | 1. L'administrateur se connecte en SSH sur la RPi 4.<br>2. Il démarre ou arrête les nœuds RPi Zero (via l'outil Cluster HAT ou le script de gestion).<br>3. Les nœuds démarrent et montent sur le réseau, ou s'éteignent proprement. |
| **Scénario alternatif** | L'administrateur n'agit que sur un seul nœud (`p1` par exemple) plutôt que sur l'ensemble des quatre RPi Zero. |
| **Scénario exceptionnel** | **Un nœud ne répond pas :** l'administrateur coupe l'alimentation du nœud concerné, vérifie la carte SD / le montage matériel et relance le démarrage. |
| **Pré-conditions** | L'administrateur a accès à la RPi 4 et l'alimentation du contrôleur est opérationnelle. |
| **Post-conditions** | Les nœuds RPi Zero ciblés sont allumés et joignables ou éteints en toute sécurité. |

#### CU-10 : Déployer ou mettre à jour la configuration du cluster

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | L'administrateur déploie les fichiers de configuration (SLURM, NFS, réseau, clés/utilisateurs) et les scripts sur la RPi 4 et les RPi Zero depuis le dépôt Git. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Administrateur |
| **Scénario nominal** | 1. L'administrateur récupère ou met à jour les fichiers et le script de déploiement depuis Git sur la RPi 4.<br>2. Il exécute le script sur la RPi 4 et les RPi Zero joignables.<br>3. Les services concernés (SLURM, NFS, réseau) sont rechargés ou redémarrés. |
| **Scénario alternatif** | L'administrateur n'applique qu'une modification ciblée (par exemple un ajustement de `slurm.conf` ou d'un export NFS) sans rejouer tout le déploiement. |
| **Scénario exceptionnel** | **Erreur de syntaxe ou échec de redémarrage :** un service (`slurmctld`, `slurmd`, `nfs`) refuse de démarrer ou un nœud est injoignable. Le script signale l'erreur ; l'administrateur corrige dans le dépôt et relance. |
| **Pré-conditions** | Le dépôt Git est accessible, la RPi 4 est joignable et les nœuds RPi Zero visés sont démarrés. |
| **Post-conditions** | La configuration du cluster correspond à la version validée sur Git et les services actifs utilisent les paramètres à jour. |

#### CU-11 : Superviser l'état du cluster et intervenir sur un nœud

| Champ | Détail |
| :--- | :--- |
| **Portée** | Système ⬛ |
| **Description** | L'administrateur vérifie la santé globale du cluster (RPi 4, RPi Zero, réseau, NFS et SLURM) et remet en service un nœud en défaut. |
| **Niveau** | Utilisateur 🌊 |
| **Acteur principal** | Administrateur |
| **Scénario nominal** | 1. L'administrateur se connecte sur la RPi 4.<br>2. Il contrôle l'état des nœuds SLURM (`sinfo`), de la file (`squeue`) et de la connectivité réseau/NFS.<br>3. Tous les nœuds apparaissent disponibles et opérationnels. |
| **Scénario alternatif** | **Nœud en `DOWN` ou `DRAIN` :** l'administrateur vérifie les logs du nœud, corrige le souci puis le remet en service (`scontrol update NodeName=... State=RESUME`). |
| **Scénario exceptionnel** | **Perte de communication ou NFS non monté :** l'administrateur redémarre le service ou le nœud concerné et vérifie le rétablissement du lien avant la reprise. |
| **Pré-conditions** | L'administrateur est connecté sur la RPi 4 et les outils d'administration sont disponibles. |
| **Post-conditions** | L'administrateur a un diagnostic clair de l'état du cluster et les nœuds opérationnels sont prêts à accueillir des jobs. |

---

## Chapitre 4 – La technologie employée

Sur le plan matériel, la ferme repose sur l'association d'un **Raspberry Pi 4** et d'un **Cluster HAT** qui accueille quatre **Raspberry Pi Zero** placés chacun sur un emplacement dédié. Ce choix permet de séparer clairement les rôles : le Raspberry Pi 4 sert de point d'entrée unique et de nœud maître, là où les utilisateurs arrivent et où tournent les services d'orchestration, tandis que les quatre Raspberry Pi Zero restent légers pour consacrer leurs ressources au calcul. La liaison physique entre le Raspberry Pi 4 et le Cluster HAT est essentielle, car elle assure à la fois l'alimentation et la remontée des données USB des cartes Zero vers le nœud maître.

Côté système d'exploitation et réseau, l'ensemble utilise des images **ClusterCTRL** construites sur la base de **Debian Buster**, avec une image dédiée au contrôleur et une image par nœud de calcul. Grâce au mode gadget USB, chaque Raspberry Pi Zero apparaît comme une interface réseau virtuelle côté Raspberry Pi 4, ce qui permet de regrouper les nœuds dans un réseau interne piloté par des ponts réseau. Autour de ce réseau local au cluster, le partage de fichiers en **NFS** joue un rôle clé en exposant un espace commun depuis le Raspberry Pi 4 afin que les nœuds puissent récupérer les programmes et déposer les traces d'exécution sans duplication manuelle.

Pour l'accès et l'exploitation au quotidien, **SSH** constitue la brique centrale d'échange, aussi bien pour ouvrir une session sur le Raspberry Pi 4 que pour transférer des fichiers ou permettre au nœud maître de dialoguer avec les Raspberry Pi Zero sans friction grâce aux clés cryptographiques **Ed25519**. Lorsque l'équipe travaille à distance hors du réseau local, **Tailscale** vient compléter ce dispositif en créant un réseau privé chiffré entre les postes des membres du groupe et le Raspberry Pi 4 via un compte partagé. Enfin, **SLURM** assure l'ordonnancement des jobs et des séries de jobs en gérant la file d'attente, le placement sur les nœuds disponibles et l'historique d'exécution, tandis que **Git** et la documentation **Markdown** garantissent la traçabilité, la reproductibilité et la réutilisation du cluster pour les TP et la démonstration.

---

## Chapitre 5 – Autres exigences

Au-delà des fonctionnalités attendues par les utilisateurs et de la mise en œuvre technique de l'ordonnancement, le cluster doit répondre à des exigences qui garantissent sa fiabilité, sa sécurité, sa maintenabilité et sa capacité à servir durablement dans un cadre pédagogique. Sur le plan de la fiabilité et de la continuité de service, le système doit supporter le démarrage et l'arrêt contrôlé des nœuds de calcul sans dégrader les cartes mémoire, maintenir une liaison physique et réseau stable entre le contrôleur et les nœuds, et gérer proprement les incidents courants tels qu'un nœud indisponible, une saturation d'espace disque ou un redémarrage de service, afin que les jobs en attente ou les exécutions suivantes ne soient pas compromis.

La sécurité et le contrôle d'accès constituent un autre pilier indispensable, en particulier parce que le point d'entrée est exposé via SSH et accessible à distance depuis l'extérieur du réseau local. L'accès au nœud maître doit reposer sur des authentifications maîtrisées et des connexions chiffrées, avec un partage d'accès encadré entre les membres du groupe, tandis que les échanges internes entre le nœud maître et les nœuds de calcul doivent rester fiables et cohérents pour éviter toute dérive de configuration ou conflit d'empreinte après une réinitialisation. La cohérence de l'environnement système, notamment la synchronisation de l'horloge et la stabilité des dépôts logiciels utilisés sur une base système ancienne, fait également partie des exigences opérationnelles pour éviter les erreurs de certificats ou d'installation.

Enfin, la reproductibilité, la documentation et la maintenabilité sont primordiales pour que le projet dépasse le stade d'un montage ponctuel. Toutes les configurations, scripts de déploiement, spécifications, cas d'utilisation, tests d'acceptation et notes techniques doivent être structurés et versionnés dans un dépôt Git afin de pouvoir reconstruire l'environnement à l'identique, corriger ou faire évoluer le cluster facilement, et permettre à d'autres étudiants ou enseignants de le réutiliser lors de futurs travaux pratiques. Ces exigences s'accompagnent enfin d'une contrainte de délais et de présentation, puisque l'ensemble des livrables et une démonstration fonctionnelle du cluster doivent être prêts pour l'échéance fixée mi-décembre.

---

## Chapitre 6 – Tests d'acceptation

Ce chapitre définit l'ensemble des tests d'acceptation du cluster (un Raspberry Pi 4 nœud frontal/maître et quatre Raspberry Pi Zero nœuds de calcul sur Cluster HAT, avec réseau interne, partage NFS, accès SSH/Tailscale, ordonnancement SLURM et livrables Git). Conformément au cadrage du projet, ces tests valident le comportement réel du système du point de vue des utilisateurs, de l'administrateur et de l'ordonnanceur.

### 6.1 Stratégie, environnement et critères de validation

Chaque test d'acceptation suit un protocole reproductible structuré autour d'un identifiant, d'un objectif associé au cas d'utilisation couvert, des prérequis nécessaires, d'une procédure d'exécution détaillée, d'un résultat attendu et d'un critère d'acceptation précis. Un test n'est validé (`PASS`) que si le résultat observé concorde entièrement avec le résultat attendu, sans provoquer de dégradation non maîtrisée ni de régression sur le reste du cluster.

Pour assurer une qualification rigoureuse, la campagne de recette s'articule autour de cinq axes :

1. **Infrastructure matérielle, réseau et accès :** démarrage du contrôleur et des quatre nœuds Zero, remontée des interfaces virtuelles via la liaison USB de données du Cluster HAT, routage des ponts réseau, accès SSH local et distant via Tailscale, authentification sans mot de passe par clé Ed25519.
2. **Partage de fichiers et cohérence des environnements :** montage NFS, accès concurrents ou séquentiels au répertoire partagé entre la RPi 4 et les RPi Zero, synchronisation horaire et disponibilité homogène des outils et exécutables.
3. **Ordonnancement et exécution distribuée (SLURM) :** soumission de jobs unitaires et de séries de jobs (`job array`), placement automatique sur les nœuds disponibles, suivi de la file d'attente et de l'historique, collecte des sorties standard et d'erreur.
4. **Résilience, erreurs et cas limites :** mot de passe invalide, hôte injoignable, saturation disque, changement de clé d'hôte après reflashage, arrêt ou indisponibilité d'un nœud, redémarrage des services.
5. **Sécurité, reproductibilité et démonstration :** contrôle des accès, propreté de la configuration réseau, reproductibilité du déploiement depuis Git, complétude de la documentation Markdown et scénario de démonstration rejouable en direct le **18 décembre 2026 de 14 h à 16 h**.

### 6.2 Tableaux des tests d'acceptation

| ID | Catégorie / CU lié | Prérequis | Procédure de test | Résultat attendu | Critère d'acceptation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TA-01** | Matériel & Réseau : Démarrage du cluster | RPi 4 alimenté, câble USB de données branché entre RPi 4 et port micro-USB du Cluster HAT, 4 RPi Zero sur `p1`–`p4`. | Démarrer le contrôleur puis allumer les quatre nœuds Zero (`p1` à `p4`) et attendre la stabilisation réseau (20 à 30 s). | Les quatre nœuds démarrent, leurs interfaces réseau virtuelles sont actives sur le pont principal et chaque IP répond au ping. | 4/4 nœuds joignables avec 0 % de perte de paquets après initialisation. |
| **TA-02** | Connexion SSH locale vers le RPi 4 | Poste client sur le réseau de la RPi 4, service SSH actif, horloge système cohérente. | Ouvrir un terminal sur le poste client et lancer `ssh pi@<IP_RPI4>` avec le mot de passe valide. | La connexion est établie et un shell interactif s'ouvre sur le nœud maître (RPi 4). | Prompt RPi 4 obtenu en moins de 5 s sans erreur d'authentification ou d'horloge. |
| **TA-03** | Connexion SSH via Tailscale | RPi 4 rattaché au compte Tailscale partagé et poste client invité/connecté sur le même réseau Tailscale. | Depuis un réseau extérieur au LAN du RPi 4, initier une connexion SSH vers l'adresse/nom Tailscale du RPi 4. | Le tunnel chiffré s'établit et la session SSH aboutit sur le RPi 4 malgré l'absence d'accès LAN direct. | Connexion SSH fonctionnelle et stable depuis l'extérieur du réseau local. |
| **TA-04** | SSH par clé Ed25519 vers `p1`–`p4` | Paire de clés Ed25519 générée sur le RPi 4, clé publique déployée sur `p1`–`p4` et alias configurés. | Exécuter une commande distante non interactive (`hostname`) successivement sur `p1`, `p2`, `p3` et `p4`. | Chaque commande s'exécute immédiatement et retourne le nom d'hôte correspondant (`p1` à `p4`). | Aucune demande de mot de passe ni d'intervention manuelle sur les 4 nœuds. |
| **TA-05** | Dépôt de sources et données | Session réseau active vers le RPi 4 et espace disque disponible sur la carte SD du RPi 4. | Transférer un fichier source/script et une archive depuis le poste client vers le répertoire utilisateur sur la RPi 4 via `scp` ou `sftp`. | Les fichiers sont copiés intégralement sur la RPi 4 et peuvent être extraits/compilés localement. | Intégrité des fichiers vérifiée (taille/contenu conformes) sans erreur de transfert. |
| **TA-06** | Visibilité NFS sur les RPi Zero | Répertoire utilisateur partagé en NFS depuis la RPi 4 et monté sur les nœuds `p1`–`p4`. | Créer ou compiler un programme/binaire dans le répertoire partagé sur la RPi 4, puis vérifier sa présence et son exécution depuis un nœud RPi Zero. | Le fichier est immédiatement visible côté RPi Zero sans copie manuelle et les fichiers créés côté RPi Zero apparaissent sur la RPi 4. | Lecture et écriture fonctionnelles sur le partage NFS depuis les nœuds de calcul. |
| **TA-07** | Soumission d'un job unitaire | Services SLURM opérationnels, au moins une RPi Zero disponible et script de soumission valide dans le dossier partagé. | Connecté sur la RPi 4, soumettre un job unique via `sbatch` (ou `srun`) sans spécifier manuellement le nœud. | SLURM accepte le job, l'attribue à une RPi Zero libre et exécute le programme sur ce nœud. | Le job passe par l'état d'exécution et se termine normalement avec code de sortie `0`. |
| **TA-08** | Soumission d'une série de jobs | Cluster SLURM actif et script de `job array` (ex. série de tâches numérotées) ou lot de scripts prêt. | Soumettre une série de jobs (par exemple un `job array` de plusieurs exécutions) depuis la RPi 4. | SLURM répartit les tâches de la série sur les RPi Zero disponibles au fur et à mesure de la libération des ressources. | Toutes les tâches de la série sont prises en charge, exécutées et tracées individuellement. |
| **TA-09** | Mise en attente | Toutes les RPi Zero (ou cœurs alloués) occupées par des jobs actifs de durée connue. | Soumettre un job supplémentaire lorsque toutes les ressources de calcul sont déjà mobilisées. | SLURM maintient le nouveau job en file d'attente puis le démarre automatiquement dès qu'un nœud se libère. | Aucun job perdu : passage automatique de l'état en attente à l'état en cours puis terminé. |
| **TA-10** | Suivi des jobs et de l'état des nœuds | Jobs en cours, en attente ou récemment terminés dans le système SLURM. | Exécuter `squeue`, `sinfo` et `sacct` depuis la RPi 4, puis tester l'annulation d'un job en attente/cours via `scancel`. | Les commandes affichent l'état fidèle des nœuds, de la file active et de l'historique ; `scancel` stoppe le job ciblé et libère les ressources. | Cohérence totale entre l'état réel des nœuds/jobs et les sorties SLURM. |
| **TA-11** | Récupération des traces d'exécution | Un job (unitaire ou série) s'est exécuté et a produit des sorties standard/erreur dans le répertoire partagé. | Consulter les fichiers de trace sur la RPi 4 et les rapatrier vers le poste utilisateur. | Les fichiers de sortie standard et d'erreur contiennent les résultats attendus du calcul et l'identification/trace d'exécution. | Traces complètes, lisibles et exploitables sans perte de sortie. |
| **TA-12** | Erreur d'authentification et hôte injoignable | RPi 4 accessible sur le réseau : test d'une adresse IP inexistante ou d'un nœud éteint. | Saisir un mauvais mot de passe SSH sur la RPi 4, puis tenter une connexion SSH vers une IP/nœud injoignable. | Le mot de passe erroné est rejeté et redemandé. La cible injoignable produit une erreur de connexion claire. | Aucun accès non autorisé accordé : messages d'erreur explicites et immédiats. |
| **TA-13** | Saturation disque lors d'un dépôt | Carte SD de la RPi 4 pleine ou quota/espace insuffisant simulé/atteint. | Tenter de copier un fichier volumineux vers la RPi 4 via `scp` ou `sftp`. | La copie échoue proprement avec un message d'erreur d'espace disque insuffisant. | Le système reste stable et aucun fichier tronqué n'est laissé sans signalement d'erreur. |
| **TA-14** | Changement de clé d'hôte après reflashage | Un nœud RPi Zero (ex. `p1`) a été reflashé et redémarré avec une nouvelle clé d'hôte, tandis que l'ancienne empreinte figure côté RPi 4. | Tenter une connexion SSH vers le nœud reflashé, purger l'ancienne empreinte connue, puis reconnecter le nœud. | SSH signale le changement d'empreinte avant purge, puis la connexion réussit et enregistre la nouvelle clé après nettoyage. | SSH signale le changement d'empreinte avant purge, puis la connexion réussit et enregistre la nouvelle clé après nettoyage. |
| **TA-15** | Indisponibilité ou arrêt d'un nœud de calcul | Cluster opérationnel avec 4 RPi Zero actives. | Éteindre un nœud RPi Zero (ou couper son alimentation), soumettre des jobs, puis rallumer et remettre le nœud en service. | SLURM n'envoie pas de nouveaux jobs vers le nœud indisponible, les autres RPi Zero continuent le calcul et le nœud redevient opérationnel après relance. | Zéro crash du contrôleur RPi 4 et reprise nominale du nœud après remise en service. |