# BDumper


## Overview

BDumper is a tool to convert the binary data formats into text based files. Every file type except the intermediate *DC* format can be converted into a text based file using this tool.

## Building

**DTracker** relies only on the default dependencies.

## Usage

**DTracker** is directly executed from the terminal. It expects the following arguments:

|Option|Value for option|
|------|----------------|
|-i    |Path to the folder containing the binary files to be dumped into text format|
|-o    |Path to an output folder which will hold the results. Will be created if not existent|
|-t    |Specifies the type of data from the input folder which will be dumped. The supported values are:<ul><li>**CONFS** for dumping the CONFS data</li></ul> <ul><li>**VIZ** for dumping the VIZ data</li></ul> <ul><li>**DEFECTS** for dumping the defects configurations data</li></ul> <ul><li>**PSI6** for dumping the local ψ<sub>6</sub> data</li></ul> <ul><li>**DTRJ** for dumping the trajectories</li></ul> <ul><li>**VCELLS** for dumpung the VORO-CELLS data</li></ul>|

The following flags are optional

|Swtich|Effect|
|------|----------------|
|-n    |Defines the frame range which should be dumped. Expects a value of the following format:<br><br>F<sub>start</sub>:F<sub>end</sub><br><br>where F<sub>start</sub> is the frame number to start at and F<sub>end</sub> the frame number to stop at. Both colon-separated values must be unsigned integers.<br>If not set, all frames will be dumped.|
|-h    |Show a short usage help|


## Output

The output folder will contain the converted data as text based files.

The **text based file format specifications** are given in the following list:

- [CONFS](BDumper-FileFormatSpecification-Text-CONFS)
- [VIZ](BDumper-FileFormatSpecification-Text-VIZ)
- [DEFECTS](BDumper-FileFormatSpecification-Text-DEFECTS)
- [PSI6](BDumper-FileFormatSpecification-Text-PSI6)
- [DTRJ](BDumper-FileFormatSpecification-Text-DTRJ)
- [VCELLS](BDumper-FileFormatSpecification-Text-CVELLS)
