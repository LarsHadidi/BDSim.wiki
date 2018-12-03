# TR File

The binary file format consists of a frame sequence.
Every frame corresponds to one simulation timestep.

The specification of an individual frame is as follows:

![TR Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/TRAJECTORIES.png)

where k denotes the number of defects in a frame, id<sub>track</sub> the track a defect belongs to and x and y the position of that defect .
