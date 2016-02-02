# Sensors
The simulation component **BDSim** employs several different sensors for measuring quantities and configurations of certain aspects of the system.

The sensors can be divided into two types:

1. Quantity sensors
2. Configuration sensors

## Quantity sensors
This type of sensor can measure a scalar quantity at a given samplingrate r<sub>smp</sub> ∈ [0, 1].
Its inverse is the number of simulation steps after which a sample will be taken. Therefore, the total number of samples N<sub>smp</sub> reads

![Number of samples](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/SampleCount.svg)

where t<sub>tot</sub> is the total time for the simulation run and Δt the timestep value.
Furthermore the number of datapoints N<sub>DP</sub> has to specified. Every datapoint is corresponds to the arithmetic average over N<sub>smp</sub>/N<sub>DP</sub> samples:

![Samples per datapoint](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/SamplesPerDatapoint.svg)

In order to average over the whole run, only one datapoint is needed. If you want to observe the time evolution of the measured quantity, just specify more datapoints. Every datapoint is the an average over exactly the same number of samples.

There are four quantity sensors.

### ENERGY

Measures to total energy of the system by summing up the potential energy of each particle:

![Total energy](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/TotalEnergy.svg)

### PRESSURE

Measure the system's pressure using the virial theorem

![Total energy](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/Pressure.svg)

Therefore a datapoint should consist of an sufficient amount of samples in order to produce reasonable values.

### DEFECT-DENSITIES

The number of defects per total amount of particles is given by the defect density.

![Defect density](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/DefectDensity.svg)

where N<sub>D</sub> represents the number of defects and N is the total amount of particles.


### GLOBAL-PSI6

The global bond orientational order parameter is defined as

![Global Psi6](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/GlobalPsi6.svg)

where N is the number of particles and ![Local Psi6](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/Psi6i.svg) is the local bond orientational order parameter of the i-th particle.
