---
layout: post
title: A curious way to solve Laplace's equation
date: 2026-12-05
category: numerics
tags:
math: "true"
---
There are probably hundreds of ways to solve Laplace's equation, but I recently came across a less well known and particularly interesting one. In "Fourier Analysis" by Körner, one of the chapters describes the solution of the Laplace problem by a stochastic method. 
In essence, we are moving particles around randomly until they arrive at the domain boundary. The average over the collected boundary values (by multiple particles originating from the same point) gives an approximation of the solution at the starting position.
This stochastic approach has some intriguing features which I will talk about. But before that I will start with a more detailed explanation of the method as an algorithm ready for a quick implementation.
# The method
We are solving Laplace's equation with Dirichlet boundary conditions
$$\begin{align} \nabla^2 \phi &= 0 \\ \phi &= G \text{ on } \partial \Omega\end{align}$$
on a grid with nodes $x_i = h i$, $y_j = h j$ (in 2 dimensions).

This process does not include source terms (for solving the Poisson equation) and only Dirichlet boundary conditions. However, there are ways to generalize it[^4].

To find the solution at node $(I, J)$:
- create a particle at $(x_I, y_J)$
- move it randomly into one of the four neighboring nodes $(I+1, J)$, $(I-1, J)$, $(I, J+1)$, or $(I, J-1)$ 
- repeat this until we arrive at a node $(\tilde{I}, \tilde{J})$ on the boundary
- if the particle has reached the boundary, store the value of the boundary condition $G(\tilde{I}, \tilde{J})$ at this location
- the value $\phi(x_I, y_J)$ we search is the average of the boundary condition values encountered during many of these random walks
In practice, for the last two steps we are just updating a running average $E_{I, J}^{(n+1)} = E_{I, J}^{(n)} + \frac{G(\tilde{I}, \tilde{J}) -E_{I, J}^{(n)} } {n+1}$.
# Implementation
If you want to try this out, I have written both a Python and a C++ code (because the Python code is awfully slow) that implements this algorithm. It's available on my [GitHub](https://github.com/lKellr/LaplaceMC)
# How does it work?
I am not going to give a rigorous explanation why this method works, just a motivation. For this, we can look at a finite-difference discretization of the Laplace equation:
$$\begin{equation}
u_{i,j}  =\frac{1}{4}(u_{i+1,j} + u_{i-1,j} + u_{i,j+1} + u_{i,j-1})\end{equation}$$
Now notice that the expectation value at a point is

$$\begin{align}
\mathbb{E}(u_{I, J}) &= \sum_{\text{possible } (I, J) \to (I', J')} p\left(\text{jump from }(I, J) \text{ to } (I', J')\right)\mathbb{E}(u_{I', J'}) \\
&= \frac{1}{4} \left(\mathbb{E}(u_{I+1, J}) + \mathbb{E}(u_{I-1, J}) + \mathbb{E}(u_{I, J+1}) + \mathbb{E}(u_{I, J-1}) \right)
\end{align}$$

Therefore, the expectation value satisfies a discrete form of Laplace's equation. Additionally, $\mathbb{E}(u_{I, J}) = G$ if $x_{I, J} \in \partial \Omega$. The boundary conditions are also satisfied.
# Why is this interesting?
However, this process is not really competitive. For problems of increasing size (number of nodes), not only does the number of points we have to calculate increase, it also takes longer and longer to arrive at a boundary[^3]. So then why is it interesting?

Notice that the process above computes the full solution at a single point, without iterating over the grid. The method is _local_.

When I learned about this for the first time, I was amazed that it was possible to compute a numerical solution for a PDE at just a single point. Normally we have to discretize the domain and compute the solution at all points simultaneously. 
It even seems crazy that we can get the solution to a _differential equation_ at a single point. How can we numerically compute the solution without values on neighboring points for forming a differential?[^6]

The approximation is also not differentiable in the limit of increasing the number of nodes, this is very much unlike other methods. We only get a differentiable solution in the limit of infinite resolution _and_ infinite samples.  This appears very strange, since Laplace's equation is in some way an equation for a maximally smooth solution given the boundary conditions.

Another interesting property is that the remaining errors are very high frequency (grid Nyquist frequency). The common linear solvers are very good at reducing these type of errors. A single sweep of one of these or of a smoothing filter should improve the solution by a lot.[^5]

Furthermore, the method is also easily generalizable to any number of dimensions. Since it is similar to Monte Carlo integration, I suspect that for a high dimensionality, it will work better there than traditional methods. 
It is also easily parallelizable with optimal efficiency. Since its local, you can just assign each processor its own node on the grid.
# Level set
Another advantage to the method is that complicated domain boundaries can easily be accommodated.  For this purpose, the nodes just have to be marked whether they are inside or outside the computational region. In my implementation, I use a level-set field[^1] for that, but a boolean grid is possible just as well.
# Some results and pretty pictures
To show that this method works, I will show some results computed with my code. The following images come from the problem defined on a domain made up of two diagonally-opposed quarter circles. The inner domain boundaries are defined via the level-set. 
The boundary conditions are $\max(\sqrt{\frac{1}{2}- x^2 -y^2}, \sqrt{\frac{1}{2}- (x-1)^2 -(y-1)^2})$ (i.e. more quarter circles in the "result quantity" dimension) and I used 500 nodes per dimension, giving us 250000 pixels.

![](/assets/Numerics/LaplaceMC/lvs500_10.svg)
_solution on a domain made up of two kissing quarter circles._

To lower variance and therefore noise, we can instantiate more particles on each node. 
![](/assets/Numerics/LaplaceMC/lvs500_50.svg)
_same problem with 50 instead of 10 samples per node._
This does indeed improve the solution quality considerably, but it also increases the solution time almost five-fold. Zoomed in, there is still lots of noise remaining.

Another idea mentioned earlier to improve the result is to use a filter to smooth out the noise. With only a handful of iterations, this costs almost no CPU time.
![](/assets/Numerics/LaplaceMC/lvs500_10_Gauss10.svg)
_solution computed with 10 samples per node followed by 10 iterations of Gauss smoothing._
The solution is better, but there is still a lot of low frequency noise remaining. 

It is also interesting to compare our solution to one computed by a finite difference method[^2].
![](/assets/Numerics/LaplaceMC/lvs500_FD25e4.svg)
_solution computed by a finite difference method._
Here, the solution is fully converged, and the solution quality is the best yet.

To judge the efficiency of the method, note that on the order of $500^2$ iterations are required to give the result above. This took 375 s on my machine. At the same time, the Monte Carlo simulations with 10 and 50 samples per node took 160 s and 775 s respectively.

Note furthermore that the iterations of Gauss smoothing work very similar to the finite-difference method. Indeed, the finite difference method is another option for a smoother. Conversely, repeated application of Gauss-smoothing also works as a way to produce a solution.

---

[^1]: A field $\psi(x)$ that contains the _signed_ distance to the nearest domain boundary. The boundary is identified by a value of $\psi(x) = 0$, inside nodes have $\psi(x) < 0$.

[^2]: The FTCS (forward time central space) method. It combines the discretized Laplace equation used above th a forward Euler pseudo-timestepping.

[^3]: It is not even guaranteed that a particle eventually hits a boundary. So there should probably be a maximum walk-length, long enough that it would skew the statistics only slightly.

[^4]: Dirichlet Neumann conditions must reflect particles, source terms are integrated over the particle's path

[^5]: As you can see in the plots below, the remaining error is actually broadband. Some filtering still helps to get rid of a large part of the error.

[^6]: With a bit more time thinking about this, a similar local solution approach exists for the advection equation and other hyperbolic equations, where we can trace back characteristics until we arrive at an initial or boundary condition. But there, the dependence of solution points is more in the time direction than spatially and this approach can also more clearly be motivated by the physics of the problem. 