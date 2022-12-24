# BDSim

## Overview

BDSim is the Brownian dynamics simulator for twodimensional systems. It simulates passive Brownian particles on a twodimensional domain and identifies topological defects.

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

$$
U(r)= \begin{cases}4 \cdot\left[\left(\frac{1}{r}\right)^{12}-\left(\frac{1}{r}\right)^6\right]+1 & r<\sqrt[6]{2} \\
0 & r \geq \sqrt[6]{2}\end{cases}
$$


### Integrator

The equation of motion for the simulation is the overdamped Langevin equation which can be integrated using the Euler-Maruyama method:

$$
\vec{x}_i\left(t_n+\Delta t\right)=\vec{x}_i+\mu \sum_{\substack{j=1 \\ j \neq i}}^N \vec{F}_i\left(\vec{r}_j\right) \Delta t+\sqrt{2 D \Delta t} \cdot \vec{f}
$$

## Building

Besides the default dependencies **BDSim** needs a modified version of [C. Rycroft's Voro++](http://math.lbl.gov/voro++/), provided in this repository, and [Numscale's Boost.SIMD](https://github.com/NumScale/boost.simd) library.

For help on building each of them

- [Building Voro++ 2D]()
- [Installing Boost.SIMD]()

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

- [logging.ini](ConfigurationFiles-Logging)
- [settings.ini](ConfigurationFiles-BDSim-Settings)
- [sensors.ini](ConfigurationFiles-BDSim-Sensors)


## Output

The output folder will contain a file named *params* which contains essentail information about the simulated system. Along with that sidecar file, the output data of the selected sensors can be found. It is recommended to move that folder always as a whole. The names of the files are not supposed to be renamed.
The file format specifiactions can be found in the following list:

- [params](BDSim-FileFormatSpecification-Text-params)
- [ENERGY](BDSim-FileFormatSpecification-Text-ENERGY)
- [PRESSURE](BDSim-FileFormatSpecification-Text-PRESSURE)
- [CONFS](BDSim-FileFormatSpecification-Binary-CONFS)
- [VIZ](BDSim-FileFormatSpecification-Binary-VIZ)
- [DEFECTS-CONFIGURATIONS](BDSim-FileFormatSpecification-Binary-DEFECTS_CONFIGURATIONS)
- [DEFECT-DENSITIES](BDSim-FileFormatSpecification-Text-DEFECT_DENSITIES)
- [PSI6](BDSim-FileFormatSpecification-Binary-PSI6)
- [PSI6-GLOBAL](BDSim-FileFormatSpecification-Text-PSI6_GLOBAL)
- [VORO-CELLS](BDSim-FileFormatSpecification-Binary-VORO_CELLS)

## Logging

After the program has started, it outputs the log messages as configured in *logging.ini*.
An example how to interpret the default logging output is shown [here](BDSim-Logging-Example)
