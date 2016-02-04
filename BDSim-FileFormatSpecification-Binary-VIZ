# VIZ File

The binary file format consists of a global header and a frame sequence.
Every frame corresponds to one simulation timestep.

The specification of the global header reads:

![VIZ Header Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/VIZ-HEADER.svg)

where M<sub>x</sub> and M<sub>y</sub> is the number of cells in each dimension used for the internal cell list datastructure.
C<sub>x</sub> and C<sub>y</sub> is the size of the cells in each dimension.

The specification of an individual frame is as follows:

![PSI6 Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/VIZ.svg)

where N denotes the total number of particles, x and y the position of a particle, F<sub>x</sub> and F<sub>y</sub> the force acting on it in the correspondent dimension.
x<sub>next</sub> and y<sub>next</sub> is the position of the successor particle in the singly linked list datastructure and id<sub>cell</sub> is the id of the cell to which a particle belongs.
