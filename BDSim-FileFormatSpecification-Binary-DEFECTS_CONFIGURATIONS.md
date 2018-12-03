# DEFECTS-CONFIGURATIONS File

The binary file format consists of a frame sequence.
Every frame corresponds to one simulation timestep.

The specification of an individual frame is as follows:

![DEFECTS-CONFIGURATIONS Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/DEFECTS-CONFIGURATIONS.png)

where k denotes the number of defects in a frame, x and y the position of a defect and q its topological charge.
