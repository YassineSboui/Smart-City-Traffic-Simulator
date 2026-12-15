# SmartCross - Smart City Traffic Simulator

SmartCross is a C/Linux simulator of a smart intersection, built to demonstrate operating-system concepts: processes, threads, IPC, shared memory, message queues, pipes, semaphores, scheduling and benchmarking.

## Idea

The intersection has up to 4 roads: North, South, East and West. A controller process plays the part of the central scheduler. Each road is run by its own process, and each road process starts several threads that generate cars and drive them across.

The program draws the following analogy:

| Operating system | SmartCross |
| --- | --- |
| CPU | Centre of the intersection |
| Scheduler | Traffic-light controller |
| Processes | Roads |
| Threads | Cars handled in parallel |
| Ready queue | Waiting cars |
| Semaphore | Critical zone of the intersection |
| Deadlock | Possible gridlock between vehicles |
| Priority | Ambulance |

## Features

| Criterion | Implementation |
| --- | --- |
| Configurable multiprocessing | `-p` creates 2 to 5 processes, controller included |
| Configurable multithreading | `-t` sets the threads per road |
| Pipes | The controller sends green lights to the roads |
| Shared memory | Global intersection state and statistics |
| System V message queue | Car-arrived, car-passed and ambulance events |
| POSIX semaphores | Protect the critical zones of the intersection |
| Classic problem | Dining philosophers, adapted to the intersection's zones |
| Scheduling | FCFS, Round Robin, Priority, adapted SJF, Dynamic |
| Benchmarking | CSV, throughput, average wait, speedup |
| `exec()` | Runs `scripts/plot_results.py` after the benchmark |

## Code layout

```text
src/smartcross.h   Shared types and public prototypes
src/main.c         CLI parsing and entry point
src/common.c       Shared utility functions
src/route.c        Road processes, threads, car queues, semaphores
src/simulation.c   Central controller, scheduler, IPC, dashboard
src/benchmark.c    Benchmark, CSV and running the script with exec()
scripts/plot_results.py  Builds the chart or a text summary
```

## Building

The project uses POSIX APIs and must be built on Linux or WSL.

Detailed prerequisites are in [`REQUIREMENTS.md`](REQUIREMENTS.md).

On Windows, you can start the application directly with:

```bat
launch_smartcross.bat
```

This script opens WSL in the project folder, builds with `make`, then runs `./smartcross`.

Ubuntu/WSL prerequisites:

```bash
sudo apt-get update
sudo apt-get install -y gcc make libc6-dev python3 python3-tk
```

```bash
make
```

Clean up:

```bash
make clean
```

## Game-style graphical interface

By default, `./smartcross` opens a game-style graphical window. The simulation does not start right away: you first choose your settings, then click `START SIMULATION`.

The window shows:

1. a setup screen with mode, strategy, cars, processes, threads, quantum and speed;
2. a `START SIMULATION` button;
3. a stylised intersection with roads, lanes, pedestrian crossings and traffic lights;
4. smoothly animated cars;
5. an ambulance in purple in priority mode;
6. a control room with progress, throughput, average wait, collisions avoided and live events;
7. a live explanation of the controller's decision;
8. a teaching panel that links the simulation to OS concepts: processes, threads, IPC, shared memory and semaphores;
9. a `BACK TO SETUP` button at the end to return to the setup screen.

The window stays open until you close it. The `-quiet` mode turns the graphical window off, which is useful for benchmarks or quick tests. The `-no-gui` mode runs only the C engine and is used by the graphical launcher.

## Examples

Normal simulation with Round Robin:

```bash
./smartcross
```

In the interface, choose `Normal`, `Round Robin`, then click `START SIMULATION`.

Simulation with a priority ambulance:

```bash
./smartcross -mode priority -cars 120 -p 5 -t 3
```

This command also opens the graphical interface. To run the C engine directly, without the interface:

```bash
./smartcross -mode priority -cars 120 -p 5 -t 3 -speed 1 -no-gui
```

Slow, easy-to-follow graphical demo for a presentation:

```bash
./smartcross -mode priority -cars 120 -p 5 -t 3 -speed 1
```

Faster demo:

```bash
./smartcross -mode normal -strategy dynamic -cars 180 -p 5 -t 4 -speed 3
```

Comparing the strategies:

```bash
./smartcross -mode benchmark -cars 200 -p 5 -t 4
```

Benchmark mode without the chart:

```bash
./smartcross -mode benchmark -cars 200 -p 5 -t 4 -no-plot
```

## Options

```text
-mode normal|priority|benchmark
-strategy fcfs|rr|priority|sjf|dynamic
-cars N          total number of cars
-p N             total number of processes, 2..5, controller included
-t N             threads per road process, 1..16
-quantum N       number of cars allowed through per green light
-speed N         demo speed: 1 very slow, 5 medium, 10 fast
-seed N          pseudo-random seed
-quiet           compact output
-no-gui          does not open the graphical window
-no-plot         does not run the Python script in benchmark mode
```

## Benchmark output

`./smartcross -mode benchmark` produces:

```text
results.csv
benchmark.png or benchmark.txt
```

`benchmark.png` is created if `matplotlib` is available. Otherwise, the script writes a text summary, `benchmark.txt`.

## Key technical points

1. The controller acts as a scheduler: it picks the next road by FCFS, Round Robin, priority, SJF or a dynamic strategy.
2. The roads are child processes created with `fork()`.
3. The cars are handled by POSIX threads created with `pthread_create()`.
4. Green lights are sent through a pipe from the controller to the roads.
5. Simulation events travel through a System V message queue.
6. Global statistics live in shared memory created with `mmap()`.
7. The intersection's zones are protected by POSIX semaphores to prevent collisions.
8. The intersection's resources are always locked in ascending order, which illustrates deadlock prevention.
9. Benchmark mode measures total time, average wait, throughput, approximate CPU usage and speedup.
10. The program uses `exec()` to run an external chart-generation tool.
