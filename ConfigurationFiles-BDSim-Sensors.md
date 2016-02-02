# Sensors.ini

The simulator is equipped with numerous sensors, which sample different observables and system states.
Each sensor has to be configured using the *sensors.ini* file.

## Sensors
The available sensors are

- ENERGY
- PRESSURE
- CONFS
- DEFECTS
- DEFECT-DENSITIES
- PSI6
- GLOBAL-PSI6
- VORO-CELLS

and for debugging purposes:  VIZ

The sensors can be divided into two groups:

|Configuration sensor|Quantity sensor|
|--------------------|---------------|
| CONFS, DEFECTS, PSI6, VORO-CELLS|ENERGY, PRESSURE, DEFECT-DENSITIES, GLOBAL-PSI6|

The behaviour of those two types of sensors are descriped [here]().
Each type has two parameters:

### **Configuration sensor**

|Parameter|Value|
|---------|-----|
|samplingrate| double precision floating point number in the interval [0,1]. The inverse of the samplingrate yields the number of steps after which a sample will be taken.|
|buffersize|Number of frames stored in primary memory until flushed to disk.|

### **Quantity sensor**

|Parameter|Value|
|---------|-----|
|samplingrate| double precision floating point number in the interval [0,1]. The inverse of the samplingrate yields the number of steps after which a sample will be taken.|
|datapoints|The total number of samples will be divided by the number of datapoints. The result is the number of samples to average over in order to create a datapoint in the output.|

The VIZ sensor owns only one parameter, namely its buffersize.

### Example

This is an example of a configuration file for the sensors:

 ```
 [PRESSURE]
 samplingrate=1
 datapoints=100

 [ENERGY]
 samplingrate=1
 datapoints=100

 [CONFS]
 samplingrate=1
 buffersize=1025

 [VIZ]
 buffersize=1025

 [DEFECTS]
 samplingrate=1
 buffersize=1025

 [DEFECT-DENSITIES]
 samplingrate=0.1
 datapoints=100

 [PSI6]
 samplingrate=0.1
 buffersize=1025

 [GLOBAL-PSI6]
 samplingrate=0.1
 datapoints=100

 [VORO-CELLS]
 samplingrate=0.1
 buffersize=1025
 ```