### Classical schemes

With quadpy, it's easy to regenerate classical Gauss quadrature schemes are listed in,
e.g., [Stroud &
Secrest](https://books.google.de/books/about/Gaussian_quadrature_formulas.html?id=X7M-AAAAIAAJ).

Some examples:
```python
scheme = quadpy.line_segment.gauss_legendre(96, mode='mpmath', decimal_places=30)
scheme = quadpy.e1r2.gauss_hermite(14, mode='mpmath', decimal_places=20)
scheme = quadpy.e1r.gauss_laguerre(13, mode='mpmath', decimal_places=50)
```

### Relevant publications

 * [A.H. Stroud and D. Secrest, Gaussian Quadrature Formulas, 1966, Prentice Hall, Series in Automatic Computation](https://books.google.de/books/about/Gaussian_quadrature_formulas.html?id=X7M-AAAAIAAJ)
