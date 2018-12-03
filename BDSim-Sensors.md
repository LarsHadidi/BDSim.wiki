# Sensors
The simulation component **BDSim** employs several different sensors for measuring quantities and configurations of certain aspects of the system.

The sensors can be divided into two types:

1. Quantity sensors
2. Configuration sensors

## Quantity sensors

This type of sensor can measure a scalar quantity at a given samplingrate r<sub>smp</sub> ∈ [0, 1].
Its inverse is the number of simulation steps after which a sample will be taken. Therefore, the total number of samples N<sub>smp</sub> reads

![Number of samples](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/SampleCount.png)

where t<sub>tot</sub> is the total time for the simulation run and Δt the timestep value.
Furthermore the number of datapoints N<sub>DP</sub> has to specified. Every datapoint is corresponds to the arithmetic average over N<sub>smp</sub>/N<sub>DP</sub> samples:

![Samples per datapoint](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/SamplesPerDatapoint.png)

In order to average over the whole run, only one datapoint is needed. If you want to observe the time evolution of the measured quantity, just specify more datapoints. Every datapoint is the an average over exactly the same number of samples.

There are four quantity sensors.

### ENERGY

Measures to total energy of the system by summing up the potential energy of each particle:

![Total energy](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/TotalEnergy.png)

### PRESSURE

Measure the system's pressure using the virial theorem

![Total energy](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/Pressure.png)

Therefore a datapoint should consist of an sufficient amount of samples in order to produce reasonable values.

### DEFECT-DENSITIES

The number of defects per total amount of particles is given by the defect density.

![Defect density](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/DefectDensity.png)

where N<sub>D</sub> represents the number of defects and N is the total amount of particles.


### GLOBAL-PSI6

The global bond orientational order parameter is defined as

![Global Psi6](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/GlobalPsi6.png)

where N is the number of particles and ![Local Psi6](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/Psi6i.png) is the local bond orientational order parameter of the i-th particle.

## Configuration sensors

This type of sensor measures the configuration of a certain aspect of the system at a given samplingrate r<sub>smp</sub> ∈ [0, 1].
Its inverse is the number of simulation steps after which a sample will be taken.
Every sample contains a configuration at a certain timepoint, which is called a *frame*. Frames will be placed into a buffer in primary memory until the buffer is full and flushed to disk. The amount of frames which can be put into the buffer is given by the *buffersize* parameter. The size of each frame depends on the type of sensor used. Some sensors can also have frames of variable size.

There are five configuration sensors.

### CONFS

This sensor records the positions of all particles in the system.
The size of each frame is N·2·sizeof(double) bytes.

### DEFECTS

This sensor records the positions of all topological defects in the system.
The size of each frame is N·(2·sizeof(double)+ 8) bytes.

### PSI6

This sensor records the positions and the local bond orientational order parameter of all particles in the system.
The size of each frame is N·4·sizeof(double) bytes.

### VORO-CELLS

This sensor records the voronoi decomposition of the system along with the topological charge and the local bond orientational order parameter for each cell.
The size of each frame is N·2·sizeof(double)·MAX_POLYGON_VERTICES bytes. The value of MAX_POLYGON_VERTICES is defined in VoroCellsSampler.h.

### VIZ

This sensor is for debugging purposes and does not have a *samplingrate* parameter. It is used to visualize the positions, forces and cell list links of the simulated particles.
