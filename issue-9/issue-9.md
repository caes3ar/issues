# Example Issue: Mesh generation for gravimetric inversion
### Your environment

```code
--------------------------------------------------------------------------------
  Date: Fri May 29 08:49:38 2026 UTC

                OS : Windows (11 10.0.26200 SP0 Multiprocessor Free)
            CPU(s) : 14
           Machine : AMD64
      Architecture : 64bit
       Environment : Python

  Python 3.12.13 | packaged by Anaconda, Inc. | (main, Oct 21 2025, 19:09:58)
  [MSC v.1929 64 bit (AMD64)]

           pygimli : 1.6.0
            pgcore : 1.6.0
--------------------------------------------------------------------------------
```

### Operating System

Windows

### Which Python version are you using?

3.12

### Way of installation

conda install pygimli

### Which version of PyGIMLI are you using?

1.6.0

### Additional information on the environment

*No response*

### Problem description

Hi!

I am trying to use pygimly to perform a gravimetric inversion. The
gravimetric profile i want to invert has a length of about 35
kilometers, but I only need the mesh to be a few hundred meters deep,
and this has brought me issues generating an adequate mesh. Here you can
see my code, I also attach file with the boundaries of the mesh, and an
image showing the mesh I have been able to generate so far. I would
really appreciate if someone has any recomendation on how I can improve
this.

### Steps to reproduce the issue

*No response*

### Code to reproduce the issue

```code
import numpy as np
import pygimli as pg
import pygimli.meshtools as mt

mesh_bounds = np.loadtxt(r'mesh_bounds.txt', delimiter=',')
mesh_bounds = mesh_bounds.tolist()

topo = mt.createPolygon(mesh_bounds, isClosed=True, marker=1, area=1)
mesh = mt.createMesh(topo, quality=32)
ax, _ = pg.show(mesh)
ax.set_aspect(30)
```

### Additional data to reproduce the issue

[mesh_bounds.txt](mesh_bounds.txt)

### Expected behavior

*No response*

### Actual behavior

```code
<img width="646" height="252" alt="Image" src="b7c23470-2761-4b5d-8979-2d91f0489577.png" />
```
### Output of your script

```code
```