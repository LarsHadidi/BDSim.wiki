# VCELLS

The dumped data has the following format:

For a system of N particles, there will be N lines
```
q,psi6re,psi6im    x,y,x,y,x,y,....,
...
q,psi6re,psi6im    x,y,x,y,x,y,....,
```
for each frame. The file directly continues on the next frame.
Every line corresponds to one particle. N lines form one frame.

Every line consists of two tab-separated parts. The first part contains (q,psi6re,psi6im), where q yields the topological charge of the voronoi-cell, psi6re and psi6im its local bond orientational order parameter. The second part is a comma-separated list of (x,y) pairs which correspond to the vertices of the voronoi cell. The number of the entries in the second part is variable but always even. Note the trailing comma.
