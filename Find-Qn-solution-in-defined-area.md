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

Center of hyperbolic component is attractor point for Q(n). At the same time it is solution for one of Q(n) equations.

If we take some point in hyperbolic component, then iterate it for 1000 iterations z(n+1) = z(n)^2 + c, we can get attractor coordinates.

Then we must check, that found point is a solution of Q(n) equation.

# Usage for text objects
When investigating some region, we can find several points, needed to prove some guess.

All points, found during set navigation can be saved into the database, then used in further investigations.