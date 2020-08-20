# Problem description
To prove my guess I need solutions from 1 to 50 power of Q(n) polynomial.

Q(0) = c

Q(1) = c^2 + c           -> Q(1) = Q(0)^2 + c

Q(2) = (c^2 + c)^2 + c   -> Q(2) = Q(1)^2 + c

...

Q(n+1) = Q(n)^2 + c

Calculation time for solution of Q(10) is 1800 seconds on my device.
Each polynomial has 2^n degree and 2^n solutions.

I would like to check only one solution at a time.

# Mandelbrot special
Mandelbrot set has hyperbolic components.

Indefinite processing of c^2 + c equation for every point in hyperbolic component will tend to several points on complex square. Such points will be attractors for Julia set of corresponding Mandelbrot set point.

One of such attractor points will be near 0 point. Center of hyperbolic component will have 0 point as one of attractors.

For hyperbolic components < 50 degree we can iterate points for 5000 iterations z(n+1) = z(n)^2 + c and get all attractor coordinates.

We can get rectangular area around hyperbolic component center. Build net of points on such area. Find point with attractor nearest to 0. Narrow search area, repeat net building with smaller scale, search nearest to 0 attractor once more.

Ideal variant - implement some variant of gradient descent method.

# Usage of text objects
When investigating some region, we can find several points, needed to prove some guess.

All points, found during set navigation can be saved into the database, then used in further investigations.