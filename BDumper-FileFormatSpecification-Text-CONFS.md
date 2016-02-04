# CONFS

The dumped data has the following format:

For a system of N particles, there will be N lines
```
x,y,fX,fY
...
x,y,fX,fY
```
for each frame. The file directly continues on the next frame.
Every line corresponds to one particle. N lines form one frame.


x and y denote the particle's position, fX and fY the force acting on it.
