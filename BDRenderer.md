# BDRenderer

## Overview

BDRenderer is a program to visualize the simulated system's time evoultion as a video.
Not only the particles' movement can be visualized, also other aspects like the local ψ<sub>6</sub> value of every particle, defects only, trajectories or the voronoi tesselation, colored by different parameters.

To perform this task in an efficient way, the rendering is done in parallel. Every thread operates on primary memory and loads a chunk of the input data completely into memory. Therefore, large files may not fit into memory. Therefore, a serial processing is needed, which can be set by using a certain flag.

The sizes of the particles and defects are determined by the effective diameter of correspondent hard disks derived from a pertubation theory. The output image is scaled in an isotropic fashion to preserve the ratio of the simulated system's dimensions.

## Building

Besides the default dependencies **BDRenderer** needs [OpenCV for C++](http://opencv.org/) and the [GNU Scientific Library (GSL)](http://www.gnu.org/software/gsl/)

For help on building each of them

- [Installing OpenCV for C++]()
- [Installing GSL]()

## Usage

**BDRenderer** is directly executed from the terminal. It expects the following arguments:

|Option|Value for option|
|------|----------------|
|-i    |Path to the folder folder containing the binary data to visualize.|
|-o    |Name of the output file prefix.|
|-t|Specifies the type of data from the input folder to render a video from.  The supported values are:<br/><br/><ul><li>**CONFS** for rendering the particles</li><li>**VIZ** for rendering the VIZ data</li><li>**DEFECTS** for rendering the topological defects colored by their topological charge</li><li>**PSI6-RE** for rendering the particles colored by the real part of their local ψ<sub>6</sub> value</li><li>**PSI6-IM** for rendering the particles colored by the imaginary part of their local ψ<sub>6</sub> value</li><li>**DTRJ** for rendering the trajectories of the defects, every trajectory is assigned another color</li><li>**VCELLS-TOPO** for rendering the voronoi tesselation of the system where every cell's color corresponds to the topological charge of the particle inside the cell. </li><li>**VCELLS-PSI6-RE** for rendering the voronoi tesselation of the system where every cell's color corresponds to the real part of the local ψ<sub>6</sub> value of the particle inside the cell.</li><li>**VCELLS-PSI6-IM** for rendering the voronoi tesselation of the system where every cell's color corresponds to the imaginary part of the local ψ<sub>6</sub> value of the particle inside the cell.</li></ul>|
|-W|The width of the output video in pixels.|
|-H|The height of the output video in pixels.|

The following flags are optional

|Swtich|Effect|
|------|----------------|
|-N| The number of threads which render the video in parallel.|
|-s| Process the input serially. No parallel threads.|
|-h    |Show a short usage help|

## Output

Every thread of the renderer produces one [AVI Container](https://msdn.microsoft.com/en-us/library/ms779636.aspx) which holds a [XVID MPEG-4](https://www.xvid.com/) encoded video stream at *60 frames per second*.
Let N<sub>td</sub> be the number of parallel threads which encode the video. The output will be  N<sub>td</sub> files, starting with the given output file prefix, followed by a dash and a number starting at one. This number indicates the order of the video files to be played back. If you want to merge those files into one video, use a tool like ffmpeg to concatenate those files. There is a script for this task in the supplementary materials' folder.
