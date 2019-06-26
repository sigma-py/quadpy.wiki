#### Creating your own Gauss quadrature in three simple steps

You have a measure (or, more colloquially speaking, a domain and a nonnegative weight
function) and would like to generate the matching Gauss quadrature?  Great, here's how
to do it.

As an example, let's try and generate the Gauss quadrature with 10 points for the weight
function `x^2` on the interval `[-1, +1]`.

TLDR:
```python
moments = quadpy.tools.integrate(
    lambda x: [x**(2+k) for k in range(20)],
    -1, +1
    )
alpha, beta = quadpy.tools.chebyshev(moments)
points, weights = quadpy.tools.scheme_from_rc(alpha, beta, decimal_places=20)
```

Some explanations:

  1. You need to compute the first `2*n` _moments_ of your measure
     ```
     integral(w(x) p_k(x) dx)
     ```
     with a particular set of polynomials `p_k`. A common choice are the monomials
     `x^k`. You can do that by hand or use
     ```python
     moments = quadpy.tools.integrate(lambda x: [x**(2+k) for k in range(20)], -1, +1)
     ```
     ```
     [2/3, 0, 2/5, 0, 2/7, 0, 2/9, 0, 2/11, 0, 2/13, 0, 2/15, 0, 2/17, 0, 2/19, 0, 2/21, 0]
     ```
     Note that the moments have all been computed symbolically here.

     If you have the moments in floating point (for example because you need to compute
     the scheme fast), it makes sense to think about the numerical implications here.
     That's because the map to the recurrence coefficients (step 2) can be _very_
     ill-conditioned, meaning that small round-off errors can lead to an unusable
     scheme.  For further computation, it's numerically beneficial if the moments are
     either 0 or in the same order of magnitude. The above numbers are alright, but if
     you want to max it out, you could try Legendre polynomials from
     [orthopy](https://github.com/nschloe/orthopy) for `p_k`:
     ```python
     import orthopy

     def leg_polys(x):
         return orthopy.line_segment.tree_legendre(x, 20, "monic", symbolic=True)

     moments = quadpy.tools.integrate(
         lambda x: [x**2 * leg_poly for leg_poly in leg_polys(x)],
         -1, +1
     )
     ```
     ```
     [2/3, 0, 8/45, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
     ```
     Better!

  2. From the moments, we generate the recurrence coefficients of our custom
     orthogonal polynomials. There are a few choices to accomplish this:

       * `golub_welsch`: uses Cholesky at its core; can be numerically unstable
       * `stieltjes`: moments not even needed here, but can also be numerically unstable
       * `chebyshev`: can be used if you chose monomials in the first step; again,
         potentially numerically unstable
       * `chebyshev_modified`: to be used if you chose something other than monomials in
         the first step; stable if the `polynomial_class` was chosen wisely

       Since we have computed modified moments in step one, let's use the latter method:
       ```python
       _, _, a, b = \
          orthopy.line_segment.recurrence_coefficients.legendre(20, "monic", symbolic=True)
       alpha, beta = quadpy.tools.chebyshev_modified(moments, a, b)
       ```
       ```
       [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
       [2/3, 3/5, 4/35, 25/63, 16/99, 49/143, 12/65, 27/85, 64/323, 121/399]
       ```
       (Note that, since everything is done symbolically in this example, we could have
       used Stieltjes's or Chebyshev's unmodified method; the results are the same.)

  3. Lastly, we generate the Gauss points and weights from `alpha` and `beta`.  Since
     symbolic computation can take _very_ long even for small sizes, we convert `alpha`
     and `beta` to numpy arrays first. (If you need more digits, look at
     [mpmath](http://mpmath.org/) arrays.)
     ```python
     points, weights = quadpy.tools.scheme_from_rc(
         numpy.array([sympy.N(a) for a in alpha], dtype=float),
         numpy.array([sympy.N(b) for b in beta], dtype=float),
         mode='numpy'
     )
     ```
     ```
     [-0.97822866 -0.8870626  -0.73015201 -0.51909613 -0.26954316  0.26954316
      0.51909613  0.73015201  0.8870626   0.97822866]
     ```
     ```
     [0.05327099 0.09881669 0.0993154  0.06283658 0.01909367 0.01909367
      0.06283658 0.0993154  0.09881669 0.05327099]
     ```
     Congratulations! Your Gaussian quadrature rule.


### Related tools

 * Transforming Gaussian points and weights back to recurrence coefficients:
   ```python
   alpha, beta = quadpy.tools.coefficients_from_gauss(points, weights)
   ```

 * The Gautschi test: [As recommended by Gautschi](https://doi.org/10.1007/BF02218441),
   you can test your moment-based scheme with
   ```python
   err = quadpy.tools.check_coefficients(moments, alpha, beta)
   ```

### Relevant publications

 * [Gene H. Golub and John H. Welsch, Calculation of Gauss Quadrature Rules, Mathematics of Computation, Vol. 23, No. 106 (Apr., 1969), pp. 221-230+s1-s10](https://dx.doi.org/10.2307/2004418)
 * [W. Gautschi, On Generating Orthogonal Polynomials, SIAM J. Sci. and Stat. Comput., 3(3), 289–317](https://doi.org/10.1137/0903018)
 * [W. Gautschi, How and how not to check Gaussian quadrature formulae, BIT Numerical Mathematics, June 1983, Volume 23, Issue 2, pp 209–216](https://doi.org/10.1007/BF02218441)
 * [D. Boley and G.H. Golub, A survey of matrix inverse eigenvalue problems, Inverse Problems, 1987, Volume 3, Number 4](https://doi.org/10.1088/0266-5611/3/4/010)
 * [W. Gautschi, Algorithm 726: ORTHPOL–a package of routines for generating orthogonal polynomials and Gauss-type quadrature rules, ACM Transactions on Mathematical Software (TOMS), Volume 20, Issue 1, March 1994, Pages 21-62](https://doi.org/10.1145/174603.174605)
