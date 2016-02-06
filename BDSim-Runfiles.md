# Runfiles

The simulation program **BDSim** reads a runfile in order to set up the system with the desired parameters. The parameters of the runfiles can be structured hierarchically. Therefore, the file format used for the runfiles is the language independent [JSON File Format](http://json.org/). It is a humand readable and clutter free text based file format which structures data as attribute-value pairs into objects. An object is defined as a curly braces enclosed list of attribute-value paris, delimited by a comma. Whitespaces, tabs and newlines are ignored. The attribute key and its value are delimited by a colon. An object can be a value as well, enabling the JSON file to represent hierarchically structured data.

The file contains a main object with different attributes.

## Main object

**Mandantory attributes**

|Attribute|Value|
|---------|-----|
|timestep|A double precision floating point number declaring the value of the time step Δt for the simulator, in units of the given system of measurement.|
|relaxation|The amount of time for the system's relaxation before the sampling starts. A double precision floating point number in units of the given system of measurement.|
|simtime|The simulation time after relaxation. A double precision floating point number in units of the given system of measurement.|
|temperature|The temperature of the system. A double precision floating point number in units of the given system of measurement.|
|initstate|An object which describes the initial geometric setup of the system.|

**Optional attributes**

|Attribute|Value|
|---------|-----|
|outputpath|A string containing the path a a folder in which the sampling output data will be placed. If not speficied here, it must be set as a command line option.|
|sensors|An array of strings. Every entry in this array names a sensor to be used in the simulation. The allowed names are: <br/></br><ul><li>ENERGY</li><li>PRESSURE</li><li>CONFS</li><li>VIZ</li><li>DEFECTS</li><li>DEFECT-DENSITIES</li><li>PSI6</li><li> GLOBAL-PSI6</li><li> VORO-CELLS</li></ul>The string values are not case sensitive.|

## Initstate object

The value of the main object's *initstate* attribute is an object which defines the inital geometric setup of the system. It contains two attributes:

|Attribute|Value|
|---------|-----|
|tesselation|A string which names one of the available particle grid layouts: <br/><br/><ul><li>**QUAD** Creates a quadrilateral grid to place the particles on.</li><li>**HEXA** Creates a hexagonal grid to place the particles on.</li></ul>The string is not case sensitive.|
|tesselation-parameters|An object which specifies the parameters for the selected *tesselation*. For each type of tesselation a certain object is needed.|

## Tesstlation-Parameters object

There is an individual *tesselation-parameters* object for every tesselation type.

**QUAD**

|Attribute|Value|
|---------|-----|
|particle-distribution|A string which names one of the distribution  strategies:<br/><br/><ul><li>**UNIFORM** Removes surplus particles as one connected block from the grid.</li><li>**SCATTERED** Removes surplus particles at random positions on the grid.</li></ul>The string is not case sensitive.|
|particles|Unsigned integer number defining the amount of particles.|
|dimx|Size of the system in x-dimension given as a double precision floating point number in units of the given system of measurement.|
|dimy|Size of the system in y-dimension given as a double precision floating point number in units of the given system of measurement.|

**HEXA**

|Attribute|Value|
|---------|-----|
|rows|Unsigned integer number. Holds the number of horizontal slices of the hexagonal grid.|
|row-sites|Unsigned integer number. Holds the number of particles per row.|
|holes|Unsigned integer number. Defines the initial number of empty sites on the grid.|
|density|Floating point number which corresponds to the density to be set up for the system. The system's dimensions are calculated in order to provide this density. The number is given in units of the given system of measurement.|

# Example

This is an example of a runfile which defines a system at an inital hexagonal configuration.

```
{
    "timestep" : 0.0001,
    "relaxation" : 1,
    "simtime" : 100,
    "temperature" : 3,

    "outputpath" : "output_H",
    "sensors": ["VORO-CELLS","PRESSURE","DEFECTS"],

    "initstate" : {
        "tesselation" : "HEXA",
        "tesselation-parameters" : {
            "holes" : 0,
            "rows" : 100,
            "row-sites" : 100,
            "density" : 1.0
        }
    }
}
```

This is an example of a runfile which defines a system at an inital quadrilateral configuration.

```
{

    "timestep" : 0.0001,
    "relaxation" : 1,
    "simtime" : 100,
    "temperature" : 2,

    "outputpath" : "output_Q",
    "sensors" : ["DEFECTS","PSI6"],

    "initstate" : {
        "tesselation" : "QUAD",
        "tesselation-parameters" : {
            "particle-distribution" : "scattered",
            "particles" : 10000,
            "dimx" : 100,
            "dimy" : 100,
        }
    }
}
```
