Mathematical model
==================

In this section we describe the equations governing the flow motion. We
omit their derivation, that come from the manipulation of the mass
conservation law and the Newton’s second dynamical equation.

Shallow-water equations
-----------------------

The system of equations adopted to describe the granular flow of
interest is obtained from a modification of the shallow-water equations.
Such partial differential equations assume that the flow move just in 2D
directions and that for each point of the plane we have a value (and
only one) for its thickness. The equations are derived from
depth-integrating the Navier–Stokes equations, in the case where the
horizontal length scale is much greater than the vertical length scale.
Under this condition, conservation of mass implies that the vertical
velocity of the fluid is small. It can be shown from the momentum
equation that vertical pressure gradients are nearly hydrostatic, and
that horizontal pressure gradients are due to the displacement of the
pressure surface, implying that the horizontal velocity field is
constant throughout the depth of the fluid. Vertically integrating
allows the vertical velocity to be removed from the equations. The
shallow water equations are thus derived.

The variables describing the state of the system are $(h,u,v)$, which
are the height, the depth-averaged velocity along the $x$ axis and the
depth-averaged velocity along the $y$ axis. In order to take into
account the presence of a topography we introduce the conservative
variable $w=h+B$ and we denote $(w,u,v)$ as first set of physical
variables. If we want that the numerical scheme verifies the
conservation laws, we have to express the equations in the conservative
variables set $\mathbf U=(w,hu,hv)$.

With these choice for the variables the shallow-water conservation
equations (without friction) write as: $$\label{sw}
\mathbf U_t+\mathbf F(\mathbf U)_x+\mathbf G(\mathbf U)_y=\mathbf S(\mathbf U)$$
where the subscript denotes the partial derivative with respect to the
corresponding variable, and the terms $\mathbf{F}$, $\mathbf{G}$ and
$\mathbf{S}$ are defined by $$\label{sw_fis}
\begin{array}{l}
\mathbf F(\mathbf U)=(hu,hu^2+\frac{1}{2}g_zh^2,huv)^T,  \\
\mathbf G(\mathbf U)=(hv,huv,hv^2+\frac{1}{2}g_zh^2)^T, \\
\mathbf S(\mathbf U)=(0,g_xh,g_yh)^T. \notag 
\end{array}$$ The terms on the left-hand side of the shallow-water
equation represent an hyperbolic system of equations and are solved with
a finite volume central scheme, while the term $\mathbf S$ is treated in
the solution scheme as a source term. It is important to note that in
the numerical integration the first part will be solved explicitly,
while it is possible to integrate the source term both implicitly or
explicitly.

In literature it is possible to find different versions of the terms
apearing in Eq.  ; here we consider a version of the equations as
presented in @fis. In @kep there is a small simplification for the
components of $\mathbf g$; the reader can compare the equations in the
two papers.

Voellmy-Salm rheology
---------------------

If we want to model a realistic granular flow, we have to modify the
classic shallow-water equations, in order to include the effect of
friction forces. In IMEX\_SfloW2D the Voellmy-Salm rheology is
implemented, but it is possible to add in a simple way different
theologies. The Voellmy-Salm model is commonly used for avalanches and
debris flows, but it can be used also for volcanic gravitational flows.
The total basal friction is split into a velocity independent dry
Coulomb term, which is proportional to the normal stress at the flow
bottom, and a velocity dependent “viscous” or “turbulent” friction term.

The terms we consider comprehend different effects (also those due to
the terrain curvature) and they appear only in the momentum equations
(see for example @fis and Titan2d user guide @tit) $$\begin{gathered}
\label{rheo_vs}
S^{(2)}_{VS}(\mathbf U)=\frac{u}{\sqrt{u^2+v^2}}\Bigl( h\mu(g_z+k_x(u^2+v^2)) +\frac{g}{\xi}(u^2+v^2) \Bigr) \notag\\
S^{(3)}_{VS}(\mathbf U)=\frac{v}{\sqrt{u^2+v^2}}\Bigl( h\mu(g_z+k_y(u^2+v^2)) +\frac{g}{\xi}(u^2+v^2) \Bigr)\end{gathered}$$
The parameters $\mu$ and $\xi$ depend on the fluid and the terrain, then
their values are different from one scenario to another. Generally they
are empirical parameters that must be calibrated from the observations
(for example the runout of the avalanche). The parameter $\mu$ describes
the dry Coulomb friction, while $\xi$ is the viscous resistance
turbulent friction parameter. They can be assigned in the input file.

The quantities $k_x$ and $k_y$ are the curvatures in the axis direction,
and they are calculated from the terrain, as shown in the previous
section.

