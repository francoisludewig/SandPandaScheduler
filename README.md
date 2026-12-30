# SandPandaScheduler

*[Version française](README.fr.md)*

**SandPandaScheduler** manages a queue of [SandPanda](https://github.com/francoisludewig/SandPanda)
simulations on a Linux compute server.
- Simulations are added together with the number of threads they use.
- The program starts them as soon as threads are free, without exceeding the maximum set for the
  machine.
- It then tracks when they finish.

It is designed for simulation campaigns (series of parameters, aspect ratios, taps): the whole campaign
is prepared, then a `cron` job calls the program regularly to move the queue forward.

> SandPandaScheduler is part of a suite of five programs (see [The SandPanda ecosystem](#the-sandpanda-ecosystem)).
> Technical details are in the appendix [docs/TECHNICAL.md](docs/TECHNICAL.md).

## Features

- **Priority queue**: simulations are started in the order in which they were added.
- **Resource management**: adjustable maximum number of threads; each simulation declares its number
  of threads, passed to SandPanda through `OMP_NUM_THREADS`.
- **Tracking** of running simulations by their PID, with automatic detection of their end.
- **Queue management**: empty the queue, stop running simulations, clean the history, reset the
  priority.
- **Status**: threads in use, running, pending and failed simulations.
- **Log** of additions, starts, ends and errors in the system log (syslog).
- **Persistent state** between two calls, in a JSON file.

## Building

Requirements: Linux, a C++20 compiler, CMake ≥ 3.5, OpenMP, [nlohmann/json](https://github.com/nlohmann/json).

```bash
sudo apt install nlohmann-json3-dev
git clone https://github.com/francoisludewig/SandPandaScheduler.git
cd SandPandaScheduler
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j
make install        # installs SandPandaSchedule in ~/.local/bin
```

The executable is called `SandPandaSchedule`. SandPanda must be installed in `~/.local/bin`
(see the [appendix](docs/TECHNICAL.md#starting-simulations)).

## Usage

```bash
# Maximum number of threads available on the machine
SandPandaSchedule -numberThreads 24

# Add simulations: "SandPanda arguments"  identifier  number of threads
SandPandaSchedule -add "-d /data/AR6/G4F25/ -mc 1 100 4 25" AR6_G4F25 4
SandPandaSchedule -add "-d /data/AR6/G6F25/ -mc 1 100 6 25" AR6_G6F25 4

# Move the queue forward: detect finished runs, start pending ones
SandPandaSchedule -schedule

# Queue status
SandPandaSchedule -status
```

Adding a simulation starts it immediately if threads are free. For the queue to move forward on its
own, call `-schedule` regularly with `cron` (`crontab -e`):

```
*/10 * * * * $HOME/.local/bin/SandPandaSchedule -schedule
```

| Command | Effect |
|---|---|
| `-add "args" id n` | adds a simulation (SandPanda arguments, identifier, number of threads) |
| `-schedule` | detects finished simulations and starts pending ones |
| `-status` | prints threads, running, pending and failed simulations, and the priority counter |
| `-numberThreads n` | sets the maximum number of threads |
| `-flushPending` | empties the queue |
| `-stopRunning` | stops running simulations (SIGTERM, then SIGKILL after 10 s) |
| `-clean` | removes finished and failed simulations from the history |
| `-resetPriority` | resets the priority counter to 1 (or just after the last pending simulation) |
| `-reset` | `-stopRunning`, `-clean` and `-resetPriority` (the queue is kept) |
| `-h`, `-help` | help |

## The SandPanda ecosystem

```mermaid
flowchart LR
    D["SandPandaDesign<br/>setup design"] -->|"Export/"| S["SandPanda<br/>DEM simulation"]
    Q["SandPandaScheduler<br/>job queue"] -->|starts| S
    S -->|"Out/"| V["SandPandaViewer<br/>visualisation"]
    S -->|"Out/"| A["SandPandaAnalytics<br/>post-processing"]
    S -->|"Start_stop/"| D
```

| Program | Role |
|---|---|
| [SandPandaDesign](https://github.com/francoisludewig/SandPandaDesign) | Graphical interface: builds the container and the grains, sets the parameters |
| [SandPanda](https://github.com/francoisludewig/SandPanda) | DEM simulation engine |
| **SandPandaScheduler** | Job queue for simulations on a compute server |
| [SandPandaViewer](https://github.com/francoisludewig/SandPandaViewer) | 3D visualisation, image and video export |
| [SandPandaAnalytics](https://github.com/francoisludewig/SandPandaAnalytics) | Post-processing: packing fraction, energy, convection |

## Author

François Ludewig.

## Licence

No licence has been chosen for this repository yet. Without a licence, the code can be read, but all
rights remain reserved by the author.
