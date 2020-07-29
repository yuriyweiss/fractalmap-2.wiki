# Project goal
Main goal of project - build navigable map of Mandelbrot set.
First build Mandelbrot set, then place some textual objects according to set coordinates.
Text to be placed - power of polynomial Q(n+1)=Q(n)^2+c for solutions of equation Q(n+1)=0. Text must be placed at coordinates of such solution.
 
# First version
First version was implemented in pure Java + Servlets. 
Server part fully implemented and working.
Web interface was not stable. Text objects not implemented.

# Second version
Project was ported to Maven.
Web interface ported to Spring Boot Web. Web interface is absolutely primitive.
Text objects implemented.
Root finding mode added, because mathematical apps cannot solve polynomials with power > 10. New mode can quickly find one root in selected area for powers < 100.

# Third version
Canvas drag and drop in normal mode must be implemented.


