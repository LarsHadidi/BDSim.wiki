# DTracker

## Overview

DTracker associates the sequence of defect configurations into trajectories.
In order to perform this task, the data association is done via a minium weighted bipartite matching of maximum cardinality.

## Building

Besides the default dependencies **DTracker** needs the [iGraph C library](http://igraph.org/c/) and
the [GNU Scientific Library (GSL)](http://www.gnu.org/software/gsl/).

For help on building each of them

- [Installing iGraph C library]()
- [Installing GSL]()

## Usage

**DTracker** is directly executed from the terminal. It expects the following arguments:

|Option|Value for option|
|------|----------------|
|-i    |Path to the folder containing the simulation output, specifically the the params file and the DEFECTS-CONFIGURATIONS data|
|-o    |Path to an output folder which will hold the results. Will be created if not existent|

The following flags are optional

|Swtich|Effect|
|------|----------------|
|-h    |Show a short usage help|

Moreover, a subfolder named *conf* is demanded by the program, which holds two configuration files for the simulator to run correctly:

- [logging.ini](ConfigurationFiles-Logging)
- [settings.ini](ConfigurationFiles-DTracker-Settings)

## Output

The output folder will contain intermediate files for debugging purposes and the results. The intermediate file names consist of the prefix *DC_*, followed by the topological charge of the defects. They represent the defects configurations time evolution of one specific topological charge. Therefore, the set of those intermediate files represent the deinterlaced input data with respect to the topological charge. It is a out of memory preprocessing for large files.
The trajectory files names start with *TR_*, followed by the topological charge of the defects.

Every trajectory file contains the tracks of defects of only one spefific topological charge given in the file name.

The file format specifications are given in the following list:

- [DC (Deinterlaced by charge)](DTracker-FileFormatSpecification-Binary-DEINTERLACED)
- [TR (Trajectories)](DTracker-FileFormatSpecification-Binary-TRAJECTORIES)
