# SandPandaScheduler

*[English version](README.md)*

**SandPandaScheduler** gère une file d'attente de simulations
[SandPanda](https://github.com/francoisludewig/SandPanda) sur un serveur de calcul Linux.
- On ajoute des simulations avec le nombre de threads qu'elles utilisent.
- Le programme les lance dès que des threads sont libres, sans dépasser le nombre maximal fixé pour la
  machine.
- Il suit ensuite leur fin.

Il est pensé pour les campagnes de simulations (séries de paramètres, de rapports d'aspect, de
secousses) : on prépare toute la campagne, puis une tâche `cron` appelle régulièrement le programme,
qui fait avancer la file.

> SandPandaScheduler fait partie d'une suite de cinq logiciels (voir [L'écosystème SandPanda](#lécosystème-sandpanda)).
> Les détails techniques sont dans l'annexe [docs/TECHNIQUE.md](docs/TECHNIQUE.md).

## Fonctionnalités

- **File d'attente avec priorité** : les simulations sont lancées dans leur ordre d'ajout.
- **Gestion des ressources** : nombre maximal de threads réglable ; chaque simulation déclare son
  nombre de threads, transmis à SandPanda par `OMP_NUM_THREADS`.
- **Suivi** des simulations en cours par leur PID et détection automatique de leur fin.
- **Gestion de la file** : vider la file d'attente, arrêter les simulations en cours, nettoyer
  l'historique, remettre la priorité à zéro.
- **État** : threads utilisés, simulations en cours, en attente et en erreur.
- **Journal** des ajouts, lancements, fins et erreurs dans le journal système (syslog).
- **État persistant** entre deux appels, dans un fichier JSON.

## Compilation

Prérequis : Linux, un compilateur C++20, CMake ≥ 3.5, OpenMP, [nlohmann/json](https://github.com/nlohmann/json).

```bash
sudo apt install nlohmann-json3-dev
git clone https://github.com/francoisludewig/SandPandaScheduler.git
cd SandPandaScheduler
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j
make install        # installe SandPandaSchedule dans ~/.local/bin
```

L'exécutable s'appelle `SandPandaSchedule`. SandPanda doit être installé dans `~/.local/bin`
(voir l'[annexe](docs/TECHNIQUE.md#lancement-des-simulations)).

## Utilisation

```bash
# Nombre maximal de threads utilisables sur la machine
SandPandaSchedule -numberThreads 24

# Ajouter des simulations : "arguments de SandPanda"  identifiant  nombre de threads
SandPandaSchedule -add "-d /data/AR6/G4F25/ -mc 1 100 4 25" AR6_G4F25 4
SandPandaSchedule -add "-d /data/AR6/G6F25/ -mc 1 100 6 25" AR6_G6F25 4

# Faire avancer la file : relever les fins, lancer les simulations en attente
SandPandaSchedule -schedule

# État de la file
SandPandaSchedule -status
```

Un ajout lance immédiatement la simulation si des threads sont libres. Pour que la file avance
d'elle-même, appeler `-schedule` régulièrement avec `cron` (`crontab -e`) :

```
*/10 * * * * $HOME/.local/bin/SandPandaSchedule -schedule
```

| Commande | Effet |
|---|---|
| `-add "args" id n` | ajoute une simulation (arguments de SandPanda, identifiant, nombre de threads) |
| `-schedule` | relève les simulations terminées et lance celles en attente |
| `-status` | affiche les threads, les simulations en cours, en attente, en erreur et le compteur de priorité |
| `-numberThreads n` | fixe le nombre maximal de threads |
| `-flushPending` | vide la file d'attente |
| `-stopRunning` | arrête les simulations en cours (SIGTERM, puis SIGKILL après 10 s) |
| `-clean` | retire de l'historique les simulations terminées et en erreur |
| `-resetPriority` | remet le compteur de priorité à 1 (ou juste après la dernière simulation en attente) |
| `-reset` | `-stopRunning`, `-clean` et `-resetPriority` (la file d'attente est conservée) |
| `-h`, `-help` | aide |

## L'écosystème SandPanda

```mermaid
flowchart LR
    D["SandPandaDesign<br/>conception du dispositif"] -->|"Export/"| S["SandPanda<br/>simulation DEM"]
    Q["SandPandaScheduler<br/>file d'attente"] -->|lance| S
    S -->|"Out/"| V["SandPandaViewer<br/>visualisation"]
    S -->|"Out/"| A["SandPandaAnalytics<br/>post-traitement"]
    S -->|"Start_stop/"| D
```

| Logiciel | Rôle |
|---|---|
| [SandPandaDesign](https://github.com/francoisludewig/SandPandaDesign) | Interface graphique : construction du container, des grains et choix des paramètres |
| [SandPanda](https://github.com/francoisludewig/SandPanda) | Moteur de simulation DEM |
| **SandPandaScheduler** | File d'attente de simulations sur un serveur de calcul |
| [SandPandaViewer](https://github.com/francoisludewig/SandPandaViewer) | Visualisation 3D, export d'images et de vidéos |
| [SandPandaAnalytics](https://github.com/francoisludewig/SandPandaAnalytics) | Post-traitement : compacité, énergie, convection |

## Auteur

François Ludewig.

## Licence

Aucune licence n'est encore définie pour ce dépôt. En l'absence de licence, le code peut être consulté,
mais tous les droits restent réservés à l'auteur.
