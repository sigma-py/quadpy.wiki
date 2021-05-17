quadpy can do adaptive quadrature for certain domains.  Again, everything is fully
vectorized, so you can provide multiple intervals and vector-valued functions.

#### Line segments
```python
import quadpy
from numpy import pi, sin

val, error_estimate = quadpy.c1.integrate_adaptive(
    lambda x: x * sin(5 * x), [0.0, pi], 1.0e-10
)
```


#### Triangles
```python
import quadpy
from numpy import sin

val, error_estimate = quadpy.t2.integrate_adaptive(
    lambda x: x[0] * sin(5 * x[1]), [[0.0, 0.0], [1.0, 0.0], [0.0, 1.0]], 1.0e-10
)
```
_ProTip:_ You can provide many triangles that together form a domain to get an
approximation of the integral over the domain.
