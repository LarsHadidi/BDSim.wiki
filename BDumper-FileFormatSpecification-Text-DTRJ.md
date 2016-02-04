# DTRJ

There is on file for each topological charge.
The dumped data has the following format:

For each frame there is a line
```
trackID,x,y    trackID,x,y    trackID,x,y    ...

```
which contains tab-separated triplets. The values in every triplet are separated by a comma.
The number of triplets per frame is variable, corresponding to the number of defects in that very frame.

x and y denote the defects' position, trackID the id of the trajectory the defect belongs to.
