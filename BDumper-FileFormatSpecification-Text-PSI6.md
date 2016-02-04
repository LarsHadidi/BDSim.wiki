# PSI6

The dumped data has the following format:

For a system of N particles, there will be N lines
```
x,y,psi6re,psi6im
...
x,y,psi6re,psi6im
```
for each frame. The file directly continues on the next frame.
Every line corresponds to one particle. N lines form one frame.


x and y denote the particle's position, psi6re and psi6im its local bond orientational order parameter.
