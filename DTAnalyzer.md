# DTAnalyzer

## Overview

DTAnalyzer reads in trajectory files and outputs statistics on those.
These are the distribution of the life time of the defects and their root mean squared displacement. The program is designed to handle large datasets and operates in parallel.   The following figure illustrates how the program works:

![DTAnalyzer program structure](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/img/DTAnalyzer.svg)

## Building

Besides the default dependencies **DTAnalyzer** needs the [STXXL](http://stxxl.sourceforge.net/) library and [OpenMP](http://openmp.org/wp/openmp-compilers/)

For help on building

- [Installing STXXL]()
- [Using OpenMP]()

## Usage

**DTAnalyzer** is directly executed from the terminal. It expects the following arguments:

|Option|Value for option|
|------|----------------|
|-i    |Path to the folder which contains the trajectory files along with the params file of the underlying system|
|-o    |Path to an output folder which will hold the results. Will be created if not existent|

The following flags are optional

|Swtich|Effect|
|------|----------------|
|-h    |Show a short usage help|

Moreover, a subfolder named *conf* is demanded by the program, which holds two configuration files for the analyzer to run correctly:

- [logging.ini](ConfigurationFiles-Logging)
- [settings.ini](ConfigurationFiles-DTAnalyzer-Settings)

## Output

The output folder will contain two files which contain the distribution of the defects' life time and the root of the mean squared displacement, respectively.

Both are text based files, the file format specifications are given in the following list:

- [LTH](DTAnalyzer-FileFormatSpecification-Text-LTH)
- [RMSD](DTAnalyzer-FileFormatSpecification-Text-RMSD)
