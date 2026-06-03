# SmartCross - Requirements

## System Requirements

SmartCross uses POSIX APIs and must run on Linux or WSL.

Recommended environment:

```text
Ubuntu 24.04 under WSL 2 or native Linux
GCC
GNU Make
Python 3
Tkinter for the graphical game interface
```

## Ubuntu / WSL Installation

```bash
sudo apt-get update
sudo apt-get install -y gcc make libc6-dev python3 python3-tk
```

Optional for benchmark charts:

```bash
sudo apt-get install -y python3-matplotlib
```

If `matplotlib` is not installed, the benchmark script still generates a text summary.

## Build

```bash
make
```

## Launch

Graphical game launcher:

```bash
./smartcross
```

Windows launcher:

```bat
launch_smartcross.bat
```

C engine only, without GUI:

```bash
./smartcross -mode priority -cars 120 -p 5 -t 3 -speed 1 -no-gui
```

Benchmark:

```bash
./smartcross -mode benchmark -cars 200 -p 5 -t 4 -no-plot
```

## Runtime Files

These files are generated at runtime and ignored by Git:

```text
smartcross
smartcross_live.txt
smartcross_live.tmp
smartcross_events.txt
results.csv
benchmark.png
benchmark.txt
src/*.o
```

## Main Project Criteria Covered

```text
Multiprocessus configurable: -p
Multithreads configurable: -t
Pipes: controller -> route green-light commands
Shared memory: mmap() global traffic state
Message queue: System V traffic events
Semaphores: POSIX conflict-zone synchronization
Classic problem: dining philosophers adapted to intersection zones
exec(): Python GUI and benchmark plotting script
Benchmarking: strategy comparison with CSV output
```
