# PSI6 File

The binary file format consists of a frame sequence.
Every frame corresponds to one simulation timestep.

Within each frame the is a list of N items.
Every item in that list holds the topological charge as well as the local bond orientational order parameter of a particle
and another list of k coordinates in counter clockwise order of a polygon which is the voronoi cell that corresponds to that particle.

The specification of an individual frame is as follows:

![VORO-CELLS Frame Specification](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/BinaryFileFormats/VORO-CELLS.svg)

where N denotes the total number of particles, k the number of vertices of a voronoi cell, x and y the coordinates of that vertices, ψ<sub>6</sub> the local bond orientational order parameter and q the topological charge.
