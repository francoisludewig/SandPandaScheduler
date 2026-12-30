# SandPandaScheduler — annexe technique

*[English version](TECHNICAL.md)*

Ce document décrit le fonctionnement interne de SandPandaScheduler (branche `main`, version 1.2).
Pour une présentation générale, voir le [README](../README.fr.md).

## Principe

SandPandaScheduler n'est pas un service qui tourne en permanence. Chaque appel :
1. relit l'état sauvegardé ;
2. exécute les commandes demandées ;
3. sauvegarde l'état.

L'avancement automatique de la file repose donc sur des appels réguliers à `-schedule`, par exemple
avec `cron`.

Ordre d'exécution des commandes d'un même appel :
`-flushPending`, `-stopRunning`, `-add`, `-schedule`, `-clean`, `-resetPriority`, `-numberThreads`,
puis `-status` en dernier. La file d'attente est vidée avant l'arrêt des simulations, pour qu'un
`-schedule` ne relance pas aussitôt les simulations en attente.

## État persistant

Fichier `~/.config/SandPandaScheduler/config.json` :

```json
{
    "pending":  [ { "priority": 3, "id": "AR6_G4F25", "sandPandaArgs": "-d ...", "threads_number": 4 } ],
    "running":  [ { "id": "AR6_G2F25", "pid": 12345, "sandPandaArgs": "-d ...", "threads_number": 4 } ],
    "error":    [ { "id": "...", "pid": -1, "sandPandaArgs": "...", "threads_number": 4 } ],
    "next_priotiry": 4,
    "max_number_threads": 24
}
```

- La clé du compteur de priorité s'écrit `next_priotiry` (faute de frappe conservée pour rester
  compatible avec les fichiers existants).
- `max_number_threads` vaut 12 par défaut.
- Les simulations terminées ne sont pas enregistrées dans le fichier.

## Cycle de vie d'une simulation

```mermaid
stateDiagram-v2
    [*] --> EnAttente: -add
    EnAttente --> EnCours: threads libres et PID retrouvé
    EnAttente --> Erreur: PID introuvable après le lancement
    EnCours --> Terminée: processus disparu (-schedule) ou -stopRunning
    Terminée --> [*]: -clean
    Erreur --> [*]: -clean
```

### File d'attente

- **Priorité** : chaque ajout reçoit le numéro de priorité courant, puis le compteur augmente. Les
  simulations sont lancées par numéro croissant, donc dans l'ordre d'ajout.
- **Ressources** : la première simulation de la file est lancée si le nombre de threads libres
  (maximum moins threads des simulations en cours) suffit. On recommence tant que c'est possible.
- **Pas de dépassement dans la file** : si la première simulation demande plus de threads qu'il n'en
  reste, aucune simulation plus petite placée derrière n'est lancée avant elle.

### Lancement des simulations

Chaque simulation est lancée en arrière-plan par :

```
export OMP_NUM_THREADS=<n> ; /home/ludfr/.local/bin/SandPanda <arguments> &
```

Le PID du nouveau processus est retrouvé en comparant la liste des processus `SandPanda`
(`pgrep -x SandPanda`) avant et après le lancement, pendant 2 s au maximum. Les processus déjà suivis
sont exclus. Si aucun nouveau PID n'apparaît, la simulation passe en erreur.

### Détection de fin

Une simulation en cours est considérée comme terminée quand son processus n'existe plus. Un processus
zombie (terminé mais pas encore récupéré par son parent) est détecté en lisant son état dans
`/proc/<pid>/stat`. Une entrée sans PID connu est placée en erreur, pour ne pas bloquer ses threads
indéfiniment.

### Arrêt

`-stopRunning` envoie SIGTERM à chaque simulation en cours, attend jusqu'à 10 s, puis envoie SIGKILL si
le processus est toujours là.

## Journal

Les événements (ajout, lancement avec PID, fin, PID introuvable) sont écrits dans le journal système
avec l'identifiant `SandPandaScheduler` :

```bash
journalctl -t SandPandaScheduler          # systèmes avec systemd
grep SandPandaScheduler /var/log/syslog   # sinon
```

## Architecture

```
Sources/, Includes/
├── main.cpp                         lecture des commandes et ordre d'exécution
├── Configuration/Option.*           analyse de la ligne de commande
├── Model/Simulation.h               une simulation : arguments, identifiant, threads, PID
├── Model/SimulationScheduler.*      lancement, suivi, arrêt, statut, journal
└── Repository/SimulationRepository.*  files (attente, en cours, terminées, erreurs) et fichier JSON
```

## Limites connues

- Le chemin de SandPanda est écrit en dur (`/home/ludfr/.local/bin/SandPanda`). Sur un autre compte,
  il faut le modifier dans `SimulationScheduler.cpp` avant de compiler.
- Fonctionne uniquement sous Linux (`/proc`, `pgrep`, syslog).
- Les PID sont retrouvés par le nom de processus `SandPanda` : un SandPanda lancé à la main au même
  moment peut être pris pour la simulation lancée par le scheduler.
- Aucun verrou n'empêche deux appels simultanés (par exemple un `-add` pendant le passage de `cron`) de
  modifier le fichier d'état en même temps.
