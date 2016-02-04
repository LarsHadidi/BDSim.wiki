# Settings.ini

In order to set up the general settings for **DTracker**, the program reads the file *settings.ini* located in the subfolder *conf*.
The file contains one section named *Buffer* with one parameter named *cacheSize*.

This parameter tells the program how many bytes it should use for its internal caching.
As the track association is performed in parallel by starting one matcher for each topological charge in the defects sequence.
Therefore, every matcher allocates a cache in primary memory. This parameter needs to be adjusted in order for the program to run on your hardware.
The product of the number of matchers and the cacheSize given in bytes must fit into your primary memory.

This is an example of how the file may look like:

```
[Buffer]
cacheSize=1000000000
```

This allocates 1GB for each matcher.
