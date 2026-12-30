# SandPandaScheduler — technical appendix

*[Version française](TECHNIQUE.md)*

This document describes how SandPandaScheduler works internally (`main` branch, version 1.2).
For a general presentation, see the [README](../README.md).

## Principle

SandPandaScheduler is not a service that runs permanently. Each call:
1. reads the saved state;
2. executes the requested commands;
3. saves the state.

The queue therefore moves forward automatically only through regular calls to `-schedule`, for example
with `cron`.

Order in which the commands of a single call are executed:
`-flushPending`, `-stopRunning`, `-add`, `-schedule`, `-clean`, `-resetPriority`, `-numberThreads`,
then `-status` last. The queue is emptied before the simulations are stopped, so that a `-schedule`
does not immediately start the pending simulations again.

## Persistent state

File `~/.config/SandPandaScheduler/config.json`:

```json
{
    "pending":  [ { "priority": 3, "id": "AR6_G4F25", "sandPandaArgs": "-d ...", "threads_number": 4 } ],
    "running":  [ { "id": "AR6_G2F25", "pid": 12345, "sandPandaArgs": "-d ...", "threads_number": 4 } ],
    "error":    [ { "id": "...", "pid": -1, "sandPandaArgs": "...", "threads_number": 4 } ],
    "next_priotiry": 4,
    "max_number_threads": 24
}
```

- The priority counter key is spelled `next_priotiry` (typo kept for compatibility with existing
  files).
- `max_number_threads` defaults to 12.
- Finished simulations are not stored in the file.

## Life cycle of a simulation

```mermaid
stateDiagram-v2
    [*] --> Pending: -add
    Pending --> Running: threads free and PID found
    Pending --> Error: PID not found after start
    Running --> Finished: process gone (-schedule) or -stopRunning
    Finished --> [*]: -clean
    Error --> [*]: -clean
```

### Queue

- **Priority**: each addition receives the current priority number, then the counter increases.
  Simulations are started in increasing priority number, that is, in the order in which they were
  added.
- **Resources**: the first simulation in the queue is started if the number of free threads (maximum
  minus the threads of running simulations) is enough. This is repeated as long as possible.
- **No overtaking**: if the first simulation needs more threads than are left, no smaller simulation
  behind it is started before it.

### Starting simulations

Each simulation is started in the background by:

```
export OMP_NUM_THREADS=<n> ; /home/ludfr/.local/bin/SandPanda <arguments> &
```

The PID of the new process is found by comparing the list of `SandPanda` processes
(`pgrep -x SandPanda`) before and after the start, for at most 2 s. Processes already tracked are
excluded. If no new PID appears, the simulation goes to the error list.

### End detection

A running simulation is considered finished when its process no longer exists. A zombie process
(finished but not yet reaped by its parent) is detected by reading its state in `/proc/<pid>/stat`.
An entry without a known PID is moved to the error list, so that it does not block its threads
forever.

### Stopping

`-stopRunning` sends SIGTERM to each running simulation, waits up to 10 s, then sends SIGKILL if the
process is still there.

## Log

Events (addition, start with PID, end, PID not found) are written to the system log with the
identifier `SandPandaScheduler`:

```bash
journalctl -t SandPandaScheduler          # systems with systemd
grep SandPandaScheduler /var/log/syslog   # otherwise
```

## Architecture

```
Sources/, Includes/
├── main.cpp                           command parsing and execution order
├── Configuration/Option.*             command-line parsing
├── Model/Simulation.h                 a simulation: arguments, identifier, threads, PID
├── Model/SimulationScheduler.*        starting, tracking, stopping, status, log
└── Repository/SimulationRepository.*  queues (pending, running, finished, errors) and JSON file
```

## Known limitations

- The path to SandPanda is hard-coded (`/home/ludfr/.local/bin/SandPanda`). On another account, it
  must be changed in `SimulationScheduler.cpp` before building.
- Linux only (`/proc`, `pgrep`, syslog).
- PIDs are found by the process name `SandPanda`: a SandPanda started by hand at the same moment can be
  mistaken for the simulation started by the scheduler.
- No lock prevents two simultaneous calls (for example a `-add` while `cron` runs) from modifying the
  state file at the same time.
