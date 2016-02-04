# VIZ

The dumped data has the following format:

The first line reads

```
[cellSizeX,cellSizeY,cellCountX,cellCountY]
```

Then, for a system of N particles, there will be N lines
```
x,y,xNext,yNext,fX,fY,cellID
...
x,y,xNext,yNext,fX,fY,cellID
```
for each frame. The file directly continues on the next frame.
Every line corresponds to one particle. N lines form one frame.


x and y denote the particle's position, fX and fY the force acting on it.
xNext and yNext yield the position of the particle's successor in the linked list datastructure, and cellId the id of the cell the particle belongs to.
