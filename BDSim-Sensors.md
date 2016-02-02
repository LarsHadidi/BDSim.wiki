# Sensors
The simulation component **BDSim** employs several different sensors for measuring quantities and configurations of certain aspects of the system.

Therefore, the sensors can be divided into two types:

1. Quantity sensors
2. Configuration sensors

## Quantity sensors
This type of sensor can measure a scalar quantity at a given samplingrate r<sub>smp</sub> ∈ [0, 1].
Its inverse is the number of simulation steps after which a sample will be taken. Therefore, the total number of samples N<sub>smp</sub> reads

![]((https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/TeX/SampleCount.svg)

where t<sub>tot</sub> is the total time for the simulation run and Δt the timestep value.
