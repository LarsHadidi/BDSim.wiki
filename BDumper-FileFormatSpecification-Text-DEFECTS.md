# DEFECTS

The dumped data has the following format:

For each frame there is a line
```
x,y,q    x,y,q    x,y,q    ...

```
which contains tab-separated triplets. The values in every triplet are separated by a comma.
The number of triplets per frame is variable, corresponding to the number of defects in that very frame.

x and y denote the defects' position, q its topological charge.
