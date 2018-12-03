# CONFS File

The binary file format consists of a frame sequence.
Every frame corresponds to one simulation timestep.

The specification of an individual frame is as follows:

![CONFS Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/CONFS.png)

where N denotes the total number of particles, x and y the position of a particle, F<sub>x</sub> and F<sub>y</sub> the force acting on it in the correspondent dimension.
