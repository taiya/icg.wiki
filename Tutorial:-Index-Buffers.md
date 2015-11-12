When using DrawElements you have to specify (1) a buffer of positions and (2) a buffer of indices.
```
std::vector<vec3> vpoints;
std::vector<unsigned int> indices;
```

Assume you have a 4x4 grid, as follows:
```
     0     1     2     3
     4     5     6     7
     8     9    10    11
    12    13    14    15
```

In vpoints you insert the vertex positions of your grid:
```
vpoints[ 0] = vec3(-1,                -1);
vpoints[ 1] = vec3(-1 + 1*block_size, -1);  
vpoints[ 2] = vec3(-1 + 2*block_size, -1);  
...
vpoints[16] = vec3(+1,               +1);
```

Indices for the first row (and a bit of the second) will look as follows:
```
indices = [0, 1, 4, 5, 2, 6, 3, 7, RESTART_ID, 8, 9, 12, 13, ...]
```