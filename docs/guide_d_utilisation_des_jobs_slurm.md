# Guide d'utilisation : soumettre, suivre et récupérer un job SLURM

Ce document explique le cycle de vie d'un job sur le cluster **SAE IN5SA01A** (`RPi 4` contrôleur + `p1`–`p4` en `armv6l`), la marche à suivre pour lancer ou retrouver ses résultats, ainsi que les contraintes d'exécution connues (notamment Java). Pour l'installation réseau, SSH/Tailscale et l'architecture matérielle, se référer au rapport d'installation.

## 1. Fonctionnement interne (flux d'exécution)

Le répertoire `/home/pi/shared` est exporté en **NFS** depuis le `RPi 4` et monté sur les nœuds `p1`–`p4`. L'authentification des ordres entre démons repose sur **MUNGE**, avec une synchronisation horaire assurée par `chrony` (le `RPi 4` servant de référence pour le serveur temporel).

```text
[RPi 4 : Contrôleur]                         [p1 : Nœud de calcul]
        │                                             │
1. Vous lancez : sbatch mon_job.sh                    │
   (qui appelle python3 /home/pi/shared/<nom>/test.py)│
        │                                             │
2. slurmctld vérifie que p1 est libre                 │
   et envoie l'ordre (signé par MUNGE) ──────────────►│
        │                                             │ 3. slurmd valide le jeton MUNGE
        │                                             │    et lance python3 /home/pi/shared/<nom>/test.py
        │                                             │    (lu via NFS depuis le RPi 4)
        │                                             │
        │                                             │ 4. p1 écrit la sortie console
        │                                             │    dans /home/pi/shared/<nom>/slurm-1.out
        │                                             │    (stocké physiquement sur le RPi 4)
        │                                             │
5. slurmctld marque le job terminé ◄──────────────────│ (fin d'exécution)
        │
6. Vous lisez le résultat sur le RPi 4 :
   cat /home/pi/shared/<nom>/slurm-1.out
```

## 2. Préparer son espace et soumettre un job

1. **Compte et dossier dédié :** si vous n'avez pas encore de compte isolé sur le cluster, l'administrateur le crée via `sudo create_cluster_user <utilisateur>` (réplication de l'UID sur `p1`–`p4` et dossier personnel sous `/home/pi/shared/<utilisateur>`, avec accès réservé à l'utilisateur, à `pi` via ACL pour l'administration).
3. **Dépôt des fichiers :** placez votre script ou programme (par exemple `test.py` ou un `.jar`) et votre script de soumission `mon_job.sh` dans le répertoire partagé (`/home/pi/shared` ou votre sous-dossier dédié).
4. **Soumission :** connectez-vous en SSH sur le `RPi 4` puis lancez :

```bash
sbatch mon_job.sh
```

## 3. Suivre, annuler et retrouver un job

- **État des nœuds SLURM :** `sinfo`
- **File d'attente et jobs actifs :** `squeue`
- **Historique des jobs :** `sacct`
- **Annuler un job :** `scancel <job_id>`
- **Traces d'exécution :** par défaut, SLURM écrit les sorties dans le répertoire partagé sous la forme `slurm-<job_id>.out` (et erreurs associées selon les directives `#SBATCH` de votre script). Consultez-les directement sur le `RPi 4` (ex. `cat /home/pi/shared/slurm-1.out` ou `tail -f`).

## 4. Contrainte connue : Java 8 obligatoire (ARMv6)

Les nœuds `p1`–`p4` tournent sur architecture **32 bits `armv6l`** (et le `RPi 4` en `armv7l` dans cette configuration). **Java 11 n'est pas supporté** sur les Raspberry Pi Zero et provoque l'erreur d'initialisation de VM suivante :

```text
Error occurred during initialization of VM
Server VM is only supported on ARMv7+ VFP
```

Utilisez **Java 8** sur l'ensemble des cartes (`RPi 4` et `p1`–`p4`) pour garantir la compatibilité des exécutables et scripts de TP.
