**Recueil des besoins – Ferme de calcul Raspberry Pi**

## **Chapitre 1 – Objectif et portée**

Le projet consiste à monter une petite ferme de calcul à partir de cinq cartes Raspberry Pi : une Rpi4 et quatre Rpi0. Cette ferme est un système réparti : un utilisateur s'y connecte en SSH, dépose son programme, le compile, puis le fait exécuter sur les nœuds de calcul sans avoir à choisir lui-même où il tourne.

La Rpi4 sert de point d'entrée et de chef d'orchestre. Les quatre Rpi0 font les calculs. L'ordonnanceur SLURM reçoit les « jobs », les place sur une Rpi0 libre et garde la trace de leur exécution. *Dans un premier temps, on lance un programme à la main sur une Rpi0 ; dans un second temps, SLURM le fait automatiquement.*

Le projet comprend aussi tout ce qui permet de reconstruire et faire évoluer le cluster : fichiers de configuration, script pour les déployer sur les nœuds, documentation technique en Markdown et historique Git. Le cluster doit pouvoir resservir plus tard pour les TP.

**Livrables (déposés sur le dépôt Git) :** ce recueil des besoins, les spécifications, les tests d'acceptation, les fichiers de configuration, le script de déploiement et la documentation technique. Une démonstration orale a lieu le vendredi 18 décembre 2026 de 14 h à 16 h.

## 

## 

## 

## 

## 

## 

## 

## 

## **Chapitre 2 – Terminologie employée / Glossaire**

**Ferme de calcul (cluster)** : ensemble de machines reliées en réseau qui se partagent l'exécution de programmes. Ici : 1 Rpi4 \+ 4 Rpi0.

**Nœud** : une des cartes Raspberry Pi du cluster.

**Nœud frontal / maître** : la Rpi4. C'est la seule machine où l'utilisateur se connecte. Elle fait tourner le contrôleur SLURM et héberge les fichiers des utilisateurs.

**Nœud de calcul** : une Rpi0. Elle exécute les jobs que SLURM lui confie. L'utilisateur n'a pas à s'y connecter.

**Job** : programme qu'un utilisateur demande d'exécuter sur le cluster.

**Script de soumission** : petit script shell qui indique à SLURM quoi lancer et avec quelles ressources (nom du job, fichier de sortie, nœud souhaité…).

**SLURM** : ordonnanceur de tâches. Il reçoit les jobs, les met en file d'attente, les place sur les nœuds libres et garde leur historique.

**Commandes SLURM** : sbatch (soumettre un script), srun (lancer directement), squeue (voir la file d'attente), sacct (historique des jobs), scancel (annuler), sinfo (état des nœuds), scontrol (administration).

**File d'attente** : liste des jobs en attente d'un nœud libre.

**Job array** : soumission en une seule commande d'une série de jobs identiques numérotés (par exemple 40 exécutions).

**Trace d'exécution** : fichiers de sortie d'un job (sortie standard et erreurs), écrits dans le répertoire de l'utilisateur.

**Répertoire partagé (NFS)** : dossier de la Rpi4 visible depuis les Rpi0, pour que les nœuds de calcul trouvent les exécutables et y écrivent les traces.

 

## **Chapitre 3 – Les cas d'utilisation**

Chaque cas suit le même format : portée, description, niveau, acteur principal, scénarios nominal, alternatif et exceptionnel (rejoués depuis le début), pré-conditions et post-conditions.

Trois acteurs interviennent : l'**utilisateur** (qui soumet des jobs), l'**administrateur** (qui gère le cluster) et **SLURM** (qui place et exécute les jobs).

### **Accès et fichiers**

| Cas d’utilisation : | Se connecter au cluster en ssh |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | Un utilisateur veut ouvrir une session sur le cluster pour y travailler |
| Niveau | Utilisateur 🌊  |
| Acteur principal | Utilisateur |
| Scénario nominal | L’utilisateur ouvre un terminal sur son poste l’utilisateur lance ssh pi@ L’utilisateur saisit le mot de passe Un terminal s’ouvre sur la Rpi4 |
| Scénario alternatif |  |
| Scénario exceptionnel | L’utilisateur se trompe de mot de passe l’utilisateur lance ssh pi@ L’utilisateur saisit le mauvais mot de passe La connexion est refusée et le mot de passe est redemandé La rpi est injoignable l’utilisateur lance ssh pi@ La Rpi4 ne répond pas Le terminal affiche une erreur de connexion |
| Pré-conditions |  |
| Post-Conditions | L’utilisateur a un terminal ouvert sur la rpi4 |

| Cas d’utilisation : | Déposer des fichiers sur le cluster |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | Un utilisateur veut copier ses sources de son pc vers le cluster |
| Niveau | Utilisateur 🌊  |
| Acteur principal | Utilisateur |
| Scénario nominal | L’utilisateur lance scp (ou sftp) depuis son poste vers la Rpi4 Les fichier sont copiés sur la Rpi4 |
| Scénario alternatif | L'utilisateur envoie une archive (.tar.gz ou .zip) via scp puis se connecte en SSH sur la Rpi4 pour l'extraire et compiler son programme. |
| Scénario exceptionnel | L’espace disque est plein L’utilisateur lance la copie La carte SD de la Rpi4 n’a plus de place  La copie échoue |
| Pré-conditions | L'utilisateur a accès au réseau de la Rpi4 et dispose d’un accès SSH valide. |
| Post-Conditions | Les fichiers sont présents dans le répertoire de l'utilisateur sur la Rpi4 et accessibles depuis les nœuds via NFS |

### **Soumissions et suivis de jobs**

| Cas d’utilisation : | Lancer un job |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | Un utilisateur veut faire exécuter son programme sur le cluster sans choisir lui-même la machine |
| Niveau | Utilisateur 🌊  |
| Acteur principal | Utilisateur |
| Scénario nominal | L’utilisateur écrit un script de soumission L’utilisateur précise les ressources dont il a besoin Le job s’exécute sur une des Rpi0 |
| Scénario alternatif | Toutes les Rpi0 sont occupées L’utilisateur soumet son job Le job reste en attente (état PENDING) Le job démarre dès qu’une Rpi0 se libère |
| Scénario exceptionnel | Le programme plante pendant l'exécution L’utilisateur soumet son job Le programme s’arrête en erreur Le job passe en statut FAILED Le job dépasse son temps limite L’utilisateur soumet un job avec un temps maximal Le programme s’arrête en erreur SLURM arrête le job et le met en état TIMEOUT |
| Pré-conditions | L'utilisateur est connecté sur la Rpi4, SLURM est installé et au moins une Rpi0 est disponible |
| Post-Conditions | Le job est en file d’attente ou en cours d’exécution |

| Cas d’utilisation : | Lancer une série de jobs  |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | Un utilisateur veut faire exécuter un ou plusieurs programmes sur le cluster et récupérer leurs résultats |
| Niveau | Stratégique ☁️ |
| Acteur principal | Utilisateur |
| Scénario nominal | L'utilisateur se connecte au cluster  L’utilisateur dépose ses fichiers L’utilisateur lance son job SLURM place le job sur l’une des Rpi0 L’utilisateur suit l’avancement L’utilisateur récupère le résultat |
| Scénario alternatif | L’utilisateur lance une séries de jobs L’utilisateur se connecte au cluster L’utilisateur dépose ses fichiers L’utilisateur lance plusieurs jobs en une fois SLURM les répartit sur les 4 Rpi0 L’utilisateur vérifie que ses jobs soient terminés  L’utilisateur récupère les traces de ses jobs |
| Scénario exceptionnel | Certains job échoue L’utilisateur se connecte, dépose ses fichiers et lance ses jobs Quelques jobs échouent L’utilisateur lit les traces pour trouver les erreurs |
| Pré-conditions | L'utilisateur est connecté sur la Rpi4, SLURM est installé et au moins une Rpi0 est disponible |
| Post-Conditions | Les jobs se sont exécutés et l'utilisateur a récupéré leurs traces |

| Cas d’utilisation : | Suivre l’état de ses jobs |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | Un utilisateur veut consulter l'état d'avancement de ses jobs en attente, en cours d'exécution ou terminés.  |
| Niveau | Utilisateur 🌊  |
| Acteur principal | Utilisateur |
| Scénario nominal | L'utilisateur est connecté en SSH sur la Rpi4 L'utilisateur saisit une commande de suivi SLURM (par exemple pour la file d'attente ou pour l'historique). SLURM affiche l'état des jobs (en attente, en cours, terminé ou en erreur) et le nœud Rpi0 associé. |
| Scénario alternatif | L'utilisateur consulte l'état global des nœuds via sinfo ou annule un job bloqué. |
| Scénario exceptionnel | Aucun job actif ou service d'historique/ordonnanceur indisponible : L'utilisateur lance squeue ou sacct. La file est vide ou SLURM ne répond pas. Le terminal affiche une liste vide ou un message d'erreur de connexion au démon  |
| Pré-conditions | L'utilisateur est connecté sur la Rpi4 et SLURM est installé. |
| Post-Conditions | L'utilisateur connaît l'état actuel ou passé de ses jobs. |

| Cas d’utilisation : | Récupérer la trace de l’exécution |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | Un utilisateur veut consulter ou rapatrier les fichiers de sortie standard et d'erreur générés par l'exécution de ses jobs. |
| Niveau | Utilisateur 🌊  |
| Acteur principal | Utilisateur |
| Scénario nominal | Le job s'est exécuté sur une Rpi0 et a écrit ses traces dans le répertoire partagé NFS de la Rpi4. Depuis la Rpi4, l'utilisateur consulte les fichiers de trace (par exemple avec cat ou less). Si nécessaire, l'utilisateur copie les fichiers de trace vers son poste local avec scp. |
| Scénario alternatif | L'utilisateur lit directement les fichiers de sortie pendant que le job tourne (via tail \-f) pour suivre les affichages intermédiaires. |
| Scénario exceptionnel | Fichier de trace absent ou job encore en cours : L'utilisateur cherche ou ouvre le fichier de sortie attendu.  Le fichier n'existe pas encore ou est vide (job non démarré ou chemin de sortie mal configuré dans le script).  Le système affiche une erreur « fichier introuvable » ou une sortie incomplète. |
| Pré-conditions | Un job a été soumis et le répertoire partagé NFS est monté entre la Rpi4 et les Rpi0. |
| Post-Conditions | L'utilisateur a consulté ou récupéré les traces d'exécution (sortie standard et erreurs) de son job. |

| Cas d’utilisation : | Répartir les jobs sur les noeuds  |
| :---- | :---- |
| Portée  | Sous-partie 🔩 |
| Description | SLURM choisit sur quelle Rpi0 lancer chaque job |
| Niveau | Sous-fonction 🐟 |
| Acteur principal | SLURM |
| Scénario nominal | SLURM reçoit un job SLURM cherche une Rpi0 libre SLURM envoie le job sur une Rpi0 La Rpi0 exécute  SLURM enregistre l'état final dans l'historique |
| Scénario alternatif | L'utilisateur a précisé un nœud ou une contrainte dans le script de soumission : SLURM place le job sur la Rpi0 correspondante dès qu'elle est disponible |
| Scénario exceptionnel | Toutes les Rpi0 sont indisponibles (DOWN / DRAIN) ou éteintes :  SLURM reçoit le job.  Aucune Rpi0 opérationnelle n'est disponible pour l'accueillir.  Le job reste en attente (PD) ou est rejeté selon la file/partition configurée.  |
| Pré-conditions | Au moins un job est en attente et SLURM est actif sur la Rpi4 et les Rpi0. |
| Post-Conditions | Chaque job éligible est exécuté sur une Rpi0 en service, les états/traces sont mis à jour et les ressources sont libérées à la fin. |

| Cas d’utilisation : | Gérer la file d'attente et l'historique des jobs |
| :---- | :---- |
| Portée  | Sous-partie 🔩 |
| Description | SLURM maintient la file d'attente des jobs soumis, gère leur cycle de vie (attente, exécution, fin ou annulation) et conserve l'historique de leurs exécutions. |
| Niveau | Sous-fonction 🐟 |
| Acteur principal | SLURM |
| Scénario nominal | SLURM enregistre un nouveau job en file d'attente dès sa soumission.  Lorsque les ressources le permettent, SLURM fait passer le job de l'état en attente à l'état en cours d'exécution sur une Rpi0. À la fin du traitement sur la Rpi0, SLURM met à jour l'état final du job (terminé ou en échec) et enregistre ses informations d'exécution dans l'historique. |
| Scénario alternatif | Un job est annulé avant ou pendant son exécution (scancel) : SLURM retire le job de la file active, libère les ressources associées et marque l'état annulé dans l'historique.  |
| Scénario exceptionnel | Redémarrage inattendu du contrôleur ou perte temporaire d'un nœud de calcul : Le démon redémarre ou perd le contact avec une Rpi0. SLURM recharge l'état des jobs persistés ou marque le nœud indisponible. Les jobs concernés sont marqués en erreur ou replacés en attente selon leur état au moment de l'incident.  |
| Pré-conditions | Le service SLURM est démarré sur la Rpi4 et au moins un job a été soumis ou existe dans l'historique. |
| Post-Conditions | La file d'attente reflète l'état réel des jobs et l'historique d'exécution est à jour. |

| Cas d’utilisation : | Démarrer et arrêter les nœuds de calcul |
| :---- | :---- |
| Portée  | Système |
| Description | L'administrateur allume ou éteint les nœuds de calcul (Rpi0) depuis la Rpi4 pour préparer le cluster ou couper l'alimentation proprement. |
| Niveau | Utilisateur |
| Acteur principal | Administrateur |
| Scénario nominal | L'administrateur se connecte en SSH sur la Rpi4. L'administrateur démarre ou arrête les nœuds Rpi0 (par exemple via l'outil du Cluster HAT ou le script de déploiement/gestion du cluster). Les nœuds Rpi0 démarrent et montent sur le réseau, ou s'éteignent proprement sans coupure brutale. |
| Scénario alternatif | L'administrateur n'agit que sur un seul nœud (p1 par exemple) plutôt que sur l'ensemble des quatre Rpi0. |
| Scénario exceptionnel | Un nœud Rpi0 ne répond pas à l'arrêt ou ne démarre pas : L'administrateur lance la commande d'allumage ou d'extinction. Le nœud reste bloqué ou n'apparaît pas sur le réseau. L'administrateur coupe l'alimentation du nœud concerné, vérifie la carte SD / le montage matériel et relance le démarrage.  |
| Pré-conditions | L'administrateur a accès à la Rpi4 et l'alimentation du contrôleur est opérationnelle. |
| Post-Conditions | Les nœuds Rpi0 ciblés sont allumés et joignables ou éteints en toute sécurité. |

| Cas d’utilisation : | Déployer ou mettre à jour la configuration du cluster  |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | L'administrateur déploie les fichiers de configuration (SLURM, NFS, réseau, clés/utilisateurs) et les scripts sur la Rpi4 et les Rpi0 depuis le dépôt Git. |
| Niveau | Utilisateur |
| Acteur principal | Administrateur |
| Scénario nominal | L'administrateur récupère ou met à jour les fichiers de configuration et le script de déploiement depuis le dépôt Git sur la Rpi4. L'administrateur exécute le script de déploiement sur la Rpi4 et les Rpi0 joignables. Les services concernés (SLURM, NFS, réseau) sont rechargés ou redémarrés avec la nouvelle configuration. |
| Scénario alternatif | L'administrateur n'applique qu'une modification ciblée (par exemple un ajustement de slurm.conf ou d'un export NFS) sans rejouer tout le déploiement. |
| Scénario exceptionnel | Erreur de syntaxe ou échec de redémarrage d'un service sur un nœud : L'administrateur lance le déploiement. Un service (slurmctld, slurmd, nfs) refuse de démarrer ou un nœud est injoignable. Le script signale l'erreur, l'administrateur corrige le fichier dans le dépôt et relance le déploiement. |
| Pré-conditions | Le dépôt Git est accessible, la Rpi4 est joignable et les nœuds Rpi0 visés sont démarrés. |
| Post-Conditions | La configuration du cluster correspond à la version validée sur Git et les services actifs utilisent les paramètres à jour. |

| Cas d’utilisation : | Superviser l'état du cluster et intervenir sur un nœud |
| :---- | :---- |
| Portée  | Système ⬛  |
| Description | L'administrateur vérifie la santé globale du cluster (Rpi4, Rpi0, réseau, partage NFS et ordonnanceur SLURM) et remet en service un nœud en défaut. |
| Niveau | Utilisateur |
| Acteur principal | Administrateur |
| Scénario nominal | L'administrateur se connecte sur la Rpi4. L'administrateur contrôle l'état des nœuds SLURM (sinfo), de la file d'attente (squeue) et de la connectivité réseau / NFS des Rpi0. Tous les nœuds apparaissent disponibles et opérationnels pour exécuter les jobs. |
| Scénario alternatif | Un nœud Rpi0 est passé en état DOWN ou DRAIN dans SLURM : l'administrateur vérifie les logs du nœud, corrige le souci puis le remet en service (scontrol update NodeName=... State=RESUME). |
| Scénario exceptionnel | Perte de communication avec une Rpi0 ou partition NFS non montée :  L'administrateur constate l'absence ou l'erreur d'un nœud lors de la supervision.  Le job ne peut plus s'exécuter sur ce nœud ou n'accède plus au répertoire partagé.  L'administrateur redémarre le service ou le nœud concerné et vérifie le rétablissement du lien avant de laisser la production reprendre. |
| Pré-conditions | L'administrateur est connecté sur la Rpi4 et les outils d'administration (SLURM, commandes réseau/système) sont disponibles. |
| Post-Conditions | L'administrateur a un diagnostic clair de l'état du cluster et les nœuds opérationnels sont prêts à accueillir des jobs. |

## 

## **Chapitre 4 – La technologie employée**

Sur le plan matériel, la ferme repose sur l'association d'un Raspberry Pi 4 et d'un Cluster HAT qui accueille quatre Raspberry Pi Zero placés chacun sur un emplacement dédié. Ce choix permet de séparer clairement les rôles : le Raspberry Pi 4 sert de point d'entrée unique et de nœud maître, là où les utilisateurs arrivent et où tournent les services d'orchestration, tandis que les quatre Raspberry Pi Zero restent légers pour consacrer leurs ressources au calcul. La liaison physique entre le Raspberry Pi 4 et le Cluster HAT est essentielle, car elle assure à la fois l'alimentation et la remontée des données USB des cartes Zero vers le nœud maître.

Côté système d'exploitation et réseau, l'ensemble utilise des images ClusterCTRL construites sur la base de Debian Buster, avec une image dédiée au contrôleur et une image par nœud de calcul. Grâce au mode gadget USB, chaque Raspberry Pi Zero apparaît comme une interface réseau virtuelle côté Raspberry Pi 4, ce qui permet de regrouper les nœuds dans un réseau interne piloté par des ponts réseau. Autour de ce réseau local au cluster, le partage de fichiers en NFS joue un rôle clé en exposant un espace commun depuis le Raspberry Pi 4 afin que les nœuds puissent récupérer les programmes et déposer les traces d'exécution sans duplication manuelle.

Pour l'accès et l'exploitation au quotidien, SSH constitue la brique centrale d'échange, aussi bien pour ouvrir une session sur le Raspberry Pi 4 que pour transférer des fichiers ou permettre au nœud maître de dialoguer avec les Raspberry Pi Zero sans friction grâce aux clés cryptographiques Ed25519. Lorsque l'équipe travaille à distance hors du réseau local, Tailscale vient compléter ce dispositif en créant un réseau privé chiffré entre les postes des membres du groupe et le Raspberry Pi 4 via un compte partagé. Enfin, SLURM assure l'ordonnancement des jobs et des séries de jobs en gérant la file d'attente, le placement sur les nœuds disponibles et l'historique d'exécution, tandis que Git et la documentation Markdown garantissent la traçabilité, la reproductibilité et la réutilisation du cluster pour les TP et la démonstration.

## **Chapitre 5 – Autres exigences**

Au-delà des fonctionnalités attendues par les utilisateurs et de la mise en œuvre technique de l'ordonnancement, le cluster doit répondre à des exigences qui garantissent sa fiabilité, sa sécurité, sa maintenabilité et sa capacité à servir durablement dans un cadre pédagogique. Sur le plan de la fiabilité et de la continuité de service, le système doit supporter le démarrage et l'arrêt contrôlé des nœuds de calcul sans dégrader les cartes mémoire, maintenir une liaison physique et réseau stable entre le contrôleur et les nœuds, et gérer proprement les incidents courants tels qu'un nœud indisponible, une saturation d'espace disque ou un redémarrage de service, afin que les jobs en attente ou les exécutions suivantes ne soient pas compromis.

La sécurité et le contrôle d'accès constituent un autre pilier indispensable, en particulier parce que le point d'entrée est exposé via SSH et accessible à distance depuis l'extérieur du réseau local. L'accès au nœud maître doit reposer sur des authentifications maîtrisées et des connexions chiffrées, avec un partage d'accès encadré entre les membres du groupe, tandis que les échanges internes entre le nœud maître et les nœuds de calcul doivent rester fiables et cohérents pour éviter toute dérive de configuration ou conflit d'empreinte après une réinitialisation. La cohérence de l'environnement système, notamment la synchronisation de l'horloge et la stabilité des dépôts logiciels utilisés sur une base système ancienne, fait également partie des exigences opérationnelles pour éviter les erreurs de certificats ou d'installation.

Enfin, la reproductibilité, la documentation et la maintenabilité sont primordiales pour que le projet dépasse le stade d'un montage ponctuel. Toutes les configurations, scripts de déploiement, spécifications, cas d'utilisation, tests d'acceptation et notes techniques doivent être structurés et versionnés dans un dépôt Git afin de pouvoir reconstruire l'environnement à l'identique, corriger ou faire évoluer le cluster facilement, et permettre à d'autres étudiants ou enseignants de le réutiliser lors de futurs travaux pratiques. Ces exigences s'accompagnent enfin d'une contrainte de délais et de présentation, puisque l'ensemble des livrables et une démonstration fonctionnelle du cluster doivent être prêts pour l'échéance fixée mi-décembre.

## **Chapitre 6 – Tests d'acceptation**

Ce chapitre définit l'ensemble des tests d'acceptation du cluster (un Raspberry Pi 4 nœud frontal/maître et quatre Raspberry Pi Zero nœuds de calcul sur Cluster HAT, avec réseau interne, partage NFS, accès SSH/Tailscale, ordonnancement SLURM et livrables Git). Conformément au cadrage du projet, ces tests valident le comportement réel du système du point de vue des utilisateurs, de l'administrateur et de l'ordonnanceur.

## 6.1 Stratégie, environnement et critères de validation

Chaque test d'acceptation suit un protocole reproductible structuré autour d'un identifiant, d'un objectif associé au cas d'utilisation couvert, des prérequis nécessaires, d'une procédure d'exécution détaillée, d'un résultat attendu et d'un critère d'acceptation précis. Un test n'est validé (\`PASS\`) que si le résultat observé concorde entièrement avec le résultat attendu, sans provoquer de dégradation non maîtrisée ni de régression sur le reste du cluster.

Pour assurer une qualification rigoureuse, la campagne de recette s'articule d'abord autour de l'infrastructure matérielle, réseau et d'accès. Elle vérifie le démarrage du contrôleur et des quatre nœuds Zero, la remontée des interfaces virtuelles via la liaison USB de données du Cluster HAT, le routage des ponts réseau, l'accès SSH en local comme à distance via Tailscale, ainsi que l'authentification sans mot de passe par clé Ed25519.

Elle contrôle ensuite le partage de fichiers et la cohérence des environnements sur l'ensemble des machines. Cela inclut le montage NFS et les accès concurrents ou séquentiels au répertoire partagé entre le Raspberry Pi 4 et les Raspberry Pi Zero, la synchronisation horaire, ainsi que la disponibilité homogène des outils et exécutables.

L'ordonnancement et l'exécution distribuée font l'objet d'un troisième volet consacré à SLURM. La recette évalue la soumission de jobs unitaires et de séries de jobs (\`job array\`), le placement automatique des tâches sur les nœuds disponibles, le suivi de la file d'attente et de l'historique, puis la collecte des sorties standard et d'erreur.

La robustesse du système est éprouvée à travers l'étude de la résilience, des erreurs et des cas limites. Les scénarios couvrent notamment un mot de passe invalide, un hôte injoignable, une saturation disque, un changement de clé d'hôte après reflashage, l'arrêt ou l'indisponibilité d'un nœud, ainsi que le redémarrage des services.

Enfin, la campagne intègre les dimensions de sécurité, d'exploitation, de reproductibilité et de démonstration. Elle examine le contrôle des accès, la propreté de la configuration réseau, la reproductibilité du déploiement depuis le dépôt Git et la complétude de la documentation Markdown, avant de conclure par une recette de démonstration prévue le 18 décembre 2026 de 14 h à 16 h sous forme d'un scénario complet, rejouable en direct devant le jury dans un créneau maîtrisé.

## 6.2 Tableaux des tests d'acceptation

| Catégorie / CU lié |  Matériel & Réseau : Démarrage du cluster  |
| :---- | :---- |
| ID | TA-01 |
| Prérequis |  RPi 4 alimenté, câble USB de données branché entre RPi 4 et port micro-USB du Cluster HAT, 4 RPi Zero sur p1–p4. |
| Procédure de test |  Démarrer le contrôleur puis allumer les quatre nœuds Zero (p1 à p4) et attendre la stabilisation réseau (20 à 30 s). |
| Résultat attendu |  Les quatre nœuds démarrent, leurs interfaces réseau virtuelles sont actives sur le pont principal et chaque IP de nœud répond au ping. |
| Critère d'acceptation | 4/4 nœuds joignables avec 0 % de perte de paquets après initialisation. |

| Catégorie / CU lié |  Connexion SSH locale vers le RPi 4 |
| :---- | :---- |
| ID | TA-02 |
| Prérequis | Poste client sur le réseau de la RPi 4, service SSH actif, horloge système cohérente. |
| Procédure de test | Ouvrir un terminal sur le poste client et lancer ssh pi@\<IP\_RPI4\> avec le mot de passe valide. |
| Résultat attendu | La connexion est établie et un shell interactif s'ouvre sur le nœud maître (Rpi4). |
| Critère d'acceptation | Prompt Rpi4 obtenu en moins de 5 s sans erreur d'authentification ou d'horloge. |

| Catégorie / CU lié | Connexion SSH via Tailscale |
| :---- | :---- |
| ID | TA-03 |
| Prérequis | RPi 4 rattaché au compte Tailscale partagé et poste client invité/connecté sur le même réseau Tailscale. |
| Procédure de test | Depuis un réseau extérieur au réseau local du RPi 4, initier une connexion SSH vers l'adresse/nom Tailscale du RPi 4\. |
| Résultat attendu | Le tunnel chiffré s'établit et la session SSH aboutit sur le RPi 4 malgré l'absence d'accès LAN direct. |
| Critère d'acceptation | Connexion SSH fonctionnelle et stable depuis l'extérieur du réseau local. |

| Catégorie / CU lié | SSH par clé Ed25519 vers p1–p4  |
| :---- | :---- |
| ID | TA-04 |
| Prérequis | Paire de clés Ed25519 générée sur le RPi 4, clé publique déployée sur p1–p4 et alias configurés. |
| Procédure de test | Exécuter une commande distante non interactive (hostname) successivement sur p1, p2, p3 et p4. |
| Résultat attendu | Chaque commande s'exécute immédiatement et retourne le nom d'hôte correspondant (p1 à p4). |
| Critère d'acceptation | Aucune demande de mot de passe ni d'intervention manuelle sur les 4 nœuds. |

| Catégorie / CU lié | Dépôt de sources et données  |
| :---- | :---- |
| ID | TA-05  |
| Prérequis | Session réseau active vers le RPi 4 et espace disque disponible sur la carte SD du RPi 4\. |
| Procédure de test | Transférer un fichier source/script et une archive depuis le poste client vers le répertoire utilisateur sur la RPi 4 via scp ou sftp. |
| Résultat attendu | Les fichiers sont copiés intégralement sur la RPi 4 et peuvent être extraits/compilés localement.    |
| Critère d'acceptation | Intégrité des fichiers vérifiée (taille/contenu conformes) sans erreur de transfert. |

| Catégorie / CU lié | Visibilité NFS sur les RPi Zero  |
| :---- | :---- |
| ID | TA-06 |
| Prérequis | Répertoire utilisateur partagé en NFS depuis la RPi 4 et monté sur les nœuds p1–p4. |
| Procédure de test | Créer ou compiler un programme/binaire dans le répertoire partagé sur la RPi 4, puis vérifier sa présence et son exécution depuis un nœud Rpi0. |
| Résultat attendu | Le fichier est immédiatement visible côté Rpi0 sans copie manuelle et les fichiers créés côté Rpi0 apparaissent sur la RPi 4\. |
| Critère d'acceptation | Lecture et écriture fonctionnelles sur le partage NFS depuis les nœuds de calcul. |

| Catégorie / CU lié | Soumission d'un job unitaire |
| :---- | :---- |
| ID | TA-07  |
| Prérequis | Services SLURM opérationnels, au moins une Rpi0 disponible et script de soumission valide présent dans le dossier partagé. |
| Procédure de test | Connecté sur la RPi 4, soumettre un job unique via sbatch (ou srun) sans spécifier manuellement le nœud. |
| Résultat attendu | SLURM accepte le job, l'attribue à une Rpi0 libre et exécute le programme sur ce nœud. |
| Critère d'acceptation | Le job passe par l'état d'exécution et se termine normalement avec code de sortie 0\. |

| Catégorie / CU lié | Soumission d'une série de jobs |
| :---- | :---- |
| ID | TA-08 |
| Prérequis | Cluster SLURM actif et script de job array (ex. série de tâches numérotées) ou lot de scripts prêt. |
| Procédure de test | Soumettre une série de jobs (par exemple un job array de plusieurs exécutions) depuis la RPi 4\. |
| Résultat attendu | SLURM répartit les tâches de la série sur les Rpi0 disponibles au fur et à mesure de la libération des ressources.    |
| Critère d'acceptation | Toutes les tâches de la série sont prises en charge, exécutées et tracées individuellement. |

| Catégorie / CU lié | Mise en attente |
| :---- | :---- |
| ID | TA-09 |
| Prérequis | Toutes les Rpi0 (ou cœurs alloués) occupées par des jobs actifs de durée connue. |
| Procédure de test | Soumettre un job supplémentaire lorsque toutes les ressources de calcul sont déjà mobilisées. |
| Résultat attendu | SLURM maintient le nouveau job en file d'attente puis le démarre automatiquement dès qu'un nœud se libère. |
| Critère d'acceptation | Aucun job perdu : passage automatique de l'état en attente à l'état en cours puis terminé. |

| Catégorie / CU lié | Suivi des jobs et de l'état des nœuds |
| :---- | :---- |
| ID | TA-10 |
| Prérequis | Jobs en cours, en attente ou récemment terminés dans le système SLURM. |
| Procédure de test | Exécuter squeue, sinfo et sacct depuis la RPi 4, puis tester l'annulation d'un job en attente/cours via scancel.    |
| Résultat attendu | Les commandes affichent l'état fidèle des nœuds, de la file active et de l'historique, *scancel* stoppe le job ciblé et libère les ressources. |
| Critère d'acceptation | Cohérence totale entre l'état réel des nœuds/jobs et les sorties SLURM |

| Catégorie / CU lié | Récupération des traces d'exécution |
| :---- | :---- |
| ID | TA-11 |
| Prérequis | Un job (unitaire ou série) s'est exécuté et a produit des sorties standard/erreur dans le répertoire partagé. |
| Procédure de test | Consulter les fichiers de trace sur la RPi 4 et les rapatrier vers le poste utilisateur. |
| Résultat attendu | Les fichiers de sortie standard et d'erreur contiennent les résultats attendus du calcul et l'identification/trace d'exécution. |
| Critère d'acceptation | Traces complètes, lisibles et exploitables sans perte de sortie. |

| Catégorie / CU lié | Erreur d'authentification et hôte injoignable |
| :---- | :---- |
| ID | TA-12  |
| Prérequis | RPi 4 accessible sur le réseau : test d'une adresse IP inexistante ou d'un nœud éteint. |
| Procédure de test | Saisir un mauvais mot de passe SSH sur la RPi 4, puis tenter une connexion SSH vers une IP/nœud injoignable. |
| Résultat attendu | Le mot de passe erroné est rejeté et est re-demandé. La cible injoignable produit une erreur de connexion claire. |
| Critère d'acceptation | Aucun accès non autorisé accordé : messages d'erreur explicites et immédiats. |

| Catégorie / CU lié | Saturation disque lors d'un dépôt |
| :---- | :---- |
| ID | TA-13 |
| Prérequis | Carte SD de la RPi 4 pleine ou quota/espace insuffisant simulé/atteint. |
| Procédure de test | Tenter de copier un fichier volumineux vers la RPi 4 via scp ou sftp. |
| Résultat attendu | La copie échoue proprement avec un message d'erreur d'espace disque insuffisant. |
| Critère d'acceptation | Le système reste stable et aucun fichier tronqué n'est laissé sans signalement d'erreur. |

| Catégorie / CU lié | Changement de clé d'hôte après reflashage |
| :---- | :---- |
| ID | TA-14 |
| Prérequis | Un nœud Rpi0 (ex. p1) a été reflashé et redémarré avec une nouvelle clé d'hôte, tandis que l'ancienne empreinte figure côté RPi 4\. |
| Procédure de test | Tenter une connexion SSH vers le nœud reflashé, purger l'ancienne empreinte connue, puis reconnecter le nœud. |
| Résultat attendu | SSH signale le changement d'empreinte avant purge, puis la connexion réussit et enregistre la nouvelle clé après nettoyage. |
| Critère d'acceptation | SSH signale le changement d'empreinte avant purge, puis la connexion réussit et enregistre la nouvelle clé après nettoyage. |

| Catégorie / CU lié | Indisponibilité ou arrêt d'un nœud de calcul |
| :---- | :---- |
| ID | TA-15 |
| Prérequis | Cluster opérationnel avec 4 Rpi0 actives. |
| Procédure de test | Éteindre un nœud Rpi0 (ou couper son alimentation), soumettre des jobs, puis rallumer et remettre le nœud en service. |
| Résultat attendu | SLURM n'envoie pas de nouveaux jobs vers le nœud indisponible, les autres Rpi0 continuent le calcul et le nœud redevient opérationnel après relance. |
| Critère d'acceptation | Zéro crash du contrôleur Rpi4 et reprise nominale du nœud après remise en service. |

