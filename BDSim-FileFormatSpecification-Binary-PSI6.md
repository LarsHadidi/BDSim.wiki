# PSI6 File

The binary file format consists of a frame sequence.
Every frame corresponds to one simulation timestep.

The specification of an individual frame is as follows:

![PSI6 Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/PSI6.svg)

where N denotes the total number of particles, x and y the position of a particle and ψ<sub>6</sub> its local bond orientational order parameter.
