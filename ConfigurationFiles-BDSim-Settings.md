# Settings.ini

In order to set up the general settings for **BDSim**, the program reads the file *settings.ini* located in the subfolder *conf*.
The file contains two sections with one parameter for each section. The two sections are

- Optimization
- Benchmark

The *Optimization* section contains a parameter named *cacheLineOptRate*. Its value defines the rate how often the array holding all particles should be sorted such that particles close to each other are close in memory space, too.
The rate is a double precision floating point number between zero and one, and every (one over rate) steps the optimization is carried out.

The *Benchmark* section cotains a parameter named *steps* which is an unsigned integer number telling how many simulation steps the initial benchmark should cover.

This is an example of how the file may look like:

```
[Optimization]
cacheLineOptRate=0

[Benchmark]
steps=100
```