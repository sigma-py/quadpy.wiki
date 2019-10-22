The more modern tanh-sinh quadrature is different from all other methods in quadpy in
that it doesn't exactly integrate any function exactly, not even polynomials of low
degree. Its tremendous usefulness rather comes from the fact that a wide variety of
function, even seemingly difficult ones with (integrable) singularities at the end
points, can be integrated with _arbitrary_ precision.
```python
import quadpy
import numpy

val, error_estimate = quadpy.tanh_sinh(
    lambda x: numpy.exp(x) * numpy.cos(x),
    0,
    numpy.pi / 2,
    1.0e-14,
    # Optional: Specify first and second derivative for better error estimation
    # f_derivatives={
    #     1: lambda x: numpy.exp(x) * (numpy.cos(x) - numpy.sin(x)),
    #     2: lambda x: -2 * numpy.exp(x) * numpy.sin(x),
    # },
)
```
If you want more digits, use [mpmath](http://mpmath.org/) for arbitrary precision
arithmetic:
```python
import quadpy
from mpmath import mp
import sympy

mp.dps = 50

val, error_estimate = quadpy.tanh_sinh(
        lambda x: mp.exp(x) * sympy.cos(x),
        0, mp.pi/2,
        1.0e-50,  # !
        mode="mpmath"
        )
```

If the function has a singularity at a boundary, it needs to be shifted such that the
singularity is at 0. (This is to avoid round-off errors for points that are very close
to the singularity.)
If there are singularities at both ends, the function can be shifted both ways and be
handed off to `tanh_sinh_lr`; For example, for the function `1 / sqrt(1 - x**2)`, this
gives
```python
import numpy
import quadpy

# def f(x):
#    return 1 / numpy.sqrt(1 - x ** 2)

val, error_estimate = quadpy.tanh_sinh_lr(
      [lambda x: 1 / numpy.sqrt(-x**2 + 2*x)],  # = 1 / sqrt(1 - (x-1)**2)
      [lambda x: 1 / numpy.sqrt(-x**2 + 2*x)],  # = 1 / sqrt(1 - (-(x-1))**2)
      2,  # length of the interval
      1.0e-10
      )
print(numpy.pi)
print(val)
```
```
3.141592653589793
3.1415926533203944
```
