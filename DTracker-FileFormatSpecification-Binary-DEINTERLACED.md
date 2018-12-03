# DC File

The binary file format consists of a frame sequence.
Every frame corresponds to one simulation timestep.

The specification of an individual frame is as follows:

![DC Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/DEINTERLACED.png)

where k denotes the number of defects in a frame, while x and y yield the position of a defect .
