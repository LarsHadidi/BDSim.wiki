# Walkthrough

This tutorial will show how to simulate a system, extract the topological defects and genereate trajectories. We will also measure the system's energy, and visualie the local bond orientational order parameter field.

Let's get started by writing a runfile named *simple.json*


```
{
        "timestep": 0.0001,
        "relaxation": 1,
        "simtime": 1,
        "temperature": 2,

        "sensors": ["ENERGY", "DEFECTS", "VORO-CELLS"],

        "initstate": {"tesselation":"HEXA", "tesselation-parameters": {"holes": 0, "rows": 32, "row-sites": 32, "density": 0.938} }
}
```

This will set up a system at a temperature of 2 ε / k, and a temporal resolution of 0.0001 σ² / D for each timestep. There will be a relaxation for 10,000 timesteps and the simulation will be performed for another 10,000 timesteps. The initial state is a hexagonal grid consisting of 1024 particles at a density of 0.938 particles / σ².

In the BDSim folder, the runfile is placed in a subfolder named *runfiles*.

The sensors.ini looks like

```
[ENERGY]
samplingrate=1
datapoints=100

[DEFECTS]
samplingrate=1
buffersize=1000

[VORO-CELLS]
samplingrate=0.1
buffersize=100
```

Invoke the simulator by using the following command:

```
./BDSim -i runfiles/simple.json -o output
```

This will create a folder named *output* which will hold the the following files:

```
DEFECTS-CONFIGURATIONS  43MB
ENERGY                  1.7kB
params                  127B
VORO-CELLS              122MB
```

Now, head to the *DTracker* folder and invoke the following command:

```
./DTracker -i ../BDSim/output -o output
```

This will create a folder named *output* which will hold the the following files:
```
DC_1    14MB
DC_-1   15MB
DC_2    315KB
DC_-2   93KB
DC_3    41KB
TR_1    21MB
TR_-1   22MB
TR_2    452KB
TR_-2   120KB
TR_3    42KB
```

Get rid of the intermediate files: `rm output/DC*`
(If the params file is not placed here, just copy it: `cp ../BDSim/output/params output/`)

Now we are ready to analyze that data.
Run the DTAnalyzer by navigating to its folder and issuing the following command:

```
./DTAnalyzer -i ../DTracker/output -o output
```

This will create a folder named *output* which will hold the the following files:

```
LTH   5,7K
RMSD  57K
```

Now the results can be examined.

**Life time distribution of the defets on a semi-logarithmic plot**

![LTH Plot](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/img/Walkthrough-LTH.svg)

**Root mean square displacement of the defects**

![RMSD](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/img/Walkthrough-RMSD.svg)

**Energy of the system**

![ENERGY Plot](https://cdn.rawgit.com/wiki/LarsHadidi/BDSim/res/img/Walkthrough-ENERGY.svg)
