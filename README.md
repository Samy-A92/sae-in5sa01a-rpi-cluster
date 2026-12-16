# SAE IN5SA01A — Ferme de calcul Raspberry Pi

Infrastructure de ferme de calcul répartie construite autour d'un **Raspberry Pi 4** (nœud frontal / maître) et de **quatre Raspberry Pi Zero** (`p1` à `p4`) montés sur un **Cluster HAT**, pour la **SAE IN5SA01A** (accès SSH, partage NFS, ordonnancement **SLURM** et exécution de jobs parallèles).

## Architecture générale

- **Nœud frontal / maître (`Rpi4`) :** point d'entrée unique des utilisateurs (SSH local et accès distant via Tailscale), hébergement des fichiers utilisateurs, partage **NFS** et contrôleur **SLURM**.
- **Nœuds de calcul (`p1` à `p4` — Raspberry Pi Zero) :** nœuds légers dédiés à l'exécution des jobs confiés par SLURM, reliés via le Cluster HAT et le réseau interne (`br0` / `brint`).
- **Workflow utilisateur :** connexion SSH sur le RPi 4, dépôt des sources/scripts (`scp` / `sftp`), soumission des jobs (`sbatch`, `srun`), suivi (`squeue`, `sacct`, `sinfo`) et récupération des traces dans le répertoire partagé.

## Structure du dépôt et branches

- `main` : version de référence validée à chaque jalon du projet.
- `feat/cluster-network-ssh` : configuration réseau (`br0` / `brint`), USB gadget, accès SSH / Tailscale et clés Ed25519.
- `feat/slurm-setup` : configuration NFS, MUNGE et SLURM (`slurmctld`, `slurmd`).
- `feat/parallel-computing` : scripts de test, jobs unitaires, séries de jobs (`job array`) et benchmarks.
- `docs/sae-report` : recueil des besoins, spécifications, tests d'acceptation et documentation technique Markdown.

## Livrables et démonstration

- **Livrables attendus :** recueil des besoins, spécifications, tests d'acceptation, fichiers de configuration, script de déploiement et documentation technique en Markdown.
- **Démonstration orale :** **vendredi 18 décembre 2026, de 14 h à 16 h**.
