### Dimensionality of input and output coordinates

quadpy is fully vectorized and it gives the user the opportunity to evaluate the function at many points at once. This dramatically increases the speed at which integrals are computed.

The input `x` of a user function like
```python
def f(x):
    return numpy.sin(x[0]) * numpy.sin(x[1])
```
is typically of the shape `(d, n, p)` where the leading dimension `d` is the dimensionality of the domain (e.g. `2` for 2D triangles), `n` is the number of triangles you want to integrate, and `p` is the number of integration points of the scheme. The output of `f` must by of the shape `(..., n, p)`, e.g., `(n, p)` for scalar-valued functions. You can realize that by simply looping, e.g.,
```python
def f(x):
    out = numpy.empty(x.shape[1:])
    for i in range(x.shape[1]):
        for j in range(x.shape[2]):
            out[i, j] = numpy.sin(x[0, i, j]) * numpy.sin(x[1, i, j])
    return out
```
but the vectorized version (as seen above) is mostly not only shorter and easier to read, but also much faster. 
If you return an output of shape `(a, n, p)` ("vector"), `(a, b, n, p)` ("matrix") or any length before `(n, p)`, meshio returns an output of shape `(a,)`, `(a, b)`, etc. as one would expect.