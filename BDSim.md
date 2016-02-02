# BDSim

## Overview

BDSim is the brownian dynamics simulator for twodimensional systems. It simulates passive brownian particles on a twodimensional domain and identifies topological defects. 

### System of measurement
The simulator uses the following units of measurement:

| Physical Quantity | Unit |
|-------------------|------|
|Distance           |σ|
|Energy             |ε|
|Time               |σ² / D|
|Temperature        |ε / k|
|Pressure           |ε / σ²|

where k stands for the Boltzmann constant, D for the diffusion coefficient, ε and σ are the parameters in the potential used to calculate the forces.

### Forcefield
Currently, there is only the repulsive part of the Weeks-Chandler-Anderson potential implemented which reads in the given unit system

![Repulsive part of WCA potential](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/WCARepulsive.svg)

### Integrator

The equation of motion for the simulation is the overdamped Langevin equation which can be integrated using the Euler-Maruyama method:

![Numerical integrator](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/EulerMaruyama.svg)

## Building

Besides the default dependencies **BDSim** needs a modified version of [C. Rycroft's Voro++](http://math.lbl.gov/voro++/), provided in this repository, and [Numscale's Boost.SIMD](https://github.com/NumScale/boost.simd) library.

For help on how to build each of them
- [Building Voro++ 2D]()
- [Installing Boost.SIMD]()

For help on customizing the CMakeLists.txt check [here]()

## Usage

**BDSim** is directly executed from the terminal. It expects the following arguments:

|Option|Value for option|
|------|----------------|
|-i    |Path to the file which is a valid runfile|
|-o    |Path to an output folder which will hold the results. Will be created if not existent|

The following flags are optional

|Swtich|Effect|
|------|----------------|
|-h    |Show a short usage help|

Moreover, a subfolder named *conf* is demanded by the program, which holds three configuration files for the simulator to run correctly:

- [logging.ini](ConfigurationFiles-BDSim-Logging)
- [settings.ini](ConfigurationFiles-BDSim-Settings)
- [sensors.ini](ConfigurationFiles-BDSim-Sensors)


**Output**

The output folder will contain a file named *params* which contains essentail information about the simulated system. Along with that sidecar file, the output data of the selected sensors can be found. It is recommended to move that folder always as a whole. The names of the files are not supposed to be renamed.
For file format specifiaction for the files can be found in the following list:

- [params]()
- [ENERGY]()
- [PRESSURE]()
- [CONFS]()
- [VIZ]()
- [DEFECTS-CONFIGURATIONS]()
- [DEFECT-DENSITIES]()
- [PSI6]()
- [PSI6-GLOBAL]()
- [VORO-CELLS]()

## Logging

After the program has started, it outputs the log messages as configured in *logging.ini*.
An example how to interpret the default logging output is shown [here]()

### Initial logging

Providing some information about the system on which the program is run

```
[info]	BDSim started at 2016-01-01 00:00:00
[info]	Running on the following environment:
[info]		Number of cores found: 8
[info]		Operating system: Linux
[info]		Boost library version: 105500
[info]		Float bit size: 32
[info]		Using double precision.
[info]			Bit size: 64
[info]			Precision: 2.22044604925031e-16
[info]			Minimum value: 2.2250738585072e-308
[info]			Maximum value: 1.79769313486232e+308
```
### Start parameters
Shows the parameters which after they have been parsed from the runfile.
```
[info]  Timestep set to: 0.0001
[info]  Relaxation time set to: 1
[info]  Simulation time set to: 1
[info]  Temperature set to 1
[info]  Output path not set via runfile.
[info]  Initstate:
[info]          Tesselation set to: HEXA
[info]          Initial holes: 0
[info]          Rows: 16
[info]          Particles per row: 16
[info]          Density: 1
[info]  Output path reset to: output
[info]  Parameters set.
```

### Simulator configuration
Prints the current state of initialization of the simulator and which settings are used. Finally, the *sensors.ini* file is parsed and the resulting setup is shown.

```
[info]  *** Starting Simulator-Component ***
[info]  No cache optimization.
[info]  Banchmark steps: 100
[info]  Initializing setup-grid.
[info]          Hexagon edge length: 1.07456993182354
[info]          Using 16x16 tesselation points.
[info]  Setup-grid initialized.
[info]  Initializing Cell-List.
[info]          Creating linked list for particles.
[info]                  Setting up Linked-list.
[info]                          Allocated 10240 bytes for the linked-list.
[info]                          Transfer of setup-grid data to linked list.
[info]          Creating linked list swap buffer.
[info]                  Setting up Linked-list.
[info]                          Allocated 10240 bytes for the linked-list.
[info]                          Transfer of setup-grid data to linked list.
[info]          Creating cell list.
[info]          Setting up cells.
[info]                  Allocated 7800 bytes for the cell-list.
[info]  Cell-List initialized.
[info]  Creating output folder.
[info]  Initializing forcefield.
[info]  Forcefield initialized.
[info]  Initializing integrator.
[info]          Initializing MT19937 Engine
[info]                  Getting seed sequence.
[info]                  Seeded 32 bytes from /dev/urandom.
[info]          MT19937 Engine initialization successful.
[info]  Integrator initialized.
[info]  Initializing samplers.
[info]          Initializing VORO-CELLS-Sampler
[info]                  Reading sensors.ini
[info]                  Samplingrate: 0.01
[info]                  Buffersize: 16
[info]          VORO-CELLS-Sampler initialized.
[info]          Initializing DEFECTS-Sampler
[info]                  Reading sensors.ini
[info]                  Samplingrate: 0.01
[info]                  Buffersize: 16
[info]          DEFECTS-Sampler initialized.
[info]  Samplers initialized.
```

### Benchmark
Finally, a benchmark will be performed to estimate the total runtime and to analyze the costs of the simulation steps.

```
[info]  *** Starting benchmark ***
[info]  Measuring timings of simulator.
[info]  Benchmark results are:
[info]          Average time needed for force calculation: 25 µs
[info]          Average time needed for integration: 50 µs
[info]          Average time needed for updating cell list: 4 µs
[info]          Average time needed for sampling on VORO-CELLS: 5 µs
[info]          Average time needed for sampling on DEFECTS: 0.01 µs
[info]          Estimated total runtime: 0.0280033 minutes
[info]  Restoring to initial particle configuration
[info]  Resetting sensors
[info]  Initialization complete.
```

### Simulation phase
Providing information about simulation status.

```
[info]  *** Starting simulation ***

[info]  The simulation will take approximately 20000 steps.
[info]  Starting relaxation:    10000 steps.
[info]  Relaxation finished. Floating point discrepancy: 0.999999999062862 steps.
[info]  Starting simulation:    10000 steps.
[info]  Simulation finished. Floating point discrepancy: 0.999999999062862 steps.
[info]  Simulation finished
```

### Tear down
Logs the process of tearing down the simulator, which includes flushing the remaining sampling data from the buffers.

```
[info]        Checking for lost particles.
[info]        No particles lost.
[info]        *** Tearing down Simulation ***
[info]                Deallocating integrator.
[info]                Deallocating forcefield.
[info]        Removing sensors.
[info]                Closing output stream of DEFECTS-Sampler.
[info]                        Flushing remaining data of DEFECTS-Sampler.
[info]        Deallocating Cell-List.
[info]        Deallocating Linked-List.
[info]        Application terminated.

```