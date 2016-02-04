# params

This file contains basic information about the simulation setup.
It is a text file which starts with *[Parameters]* at the first line.
Seven lines follow, containing the following parameters:

- **particles** number of particles in the system
- **dimx** size of the system in x-dimension
- **dimy** size of the system in y-dimension
- **timestep** timestep of the simulation
- **simtime** total simulation time
- **relaxation** relaxation time
- **temperature** temperature of the simulation

Every parameter is assigned a double precision floating point value except the *particles* parameter which holds an unsigned integer value.
The assignment symbol is *=*

This is an example of how the file may look like:
```
[Parameters]
particles=256
dimx=20.0
dimy=20.0
timestep=0.0001
simtime=1.0
relaxation=0.5
temperature=2.0
```
