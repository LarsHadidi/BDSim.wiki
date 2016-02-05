# Settings.ini

In order to set up the general settings for **DTAnalyzer**, the program reads the file *settings.ini* located in the subfolder *conf*.
The file contains one section named *Buffer* with two parametes: *cacheSize* and *threadCount*

The value of *cacheSize* tells the program how many bytes it should use for every buffer's internal cache.
The value of *threadCount* defines the number of parallel kernels which operate on each file.
Therefore, the total number of parallel threads which the program creates is given by the product of the amount of trajectory files and the value of *threadCount*, plus one master thread.

This is an example of how the file may look like:

```
[Buffer]
cacheSize=1024
threadCount=2
```

This assigns 1 kB cache to every buffer and lets the program use two parallel kernels per file.
