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

The variables describing the state of the system are <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/8200aef2a405817b16b0b606eda48c51.svg?invert_in_darkmode" align=middle width=55.158675pt height=23.88969pt/>, which
are the height, the depth-averaged velocity along the <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.717345pt height=13.38744pt/> axis and the
depth-averaged velocity along the <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.971545pt height=13.38744pt/> axis. In order to take into
account the presence of a topography we introduce the conservative
variable <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/c41c9e0ca0986afe6f61da7f8bfd4e53.svg?invert_in_darkmode" align=middle width=77.30646pt height=22.06347pt/> and we denote <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/0d54e3c166c40caf4ab1ab495d5933e2.svg?invert_in_darkmode" align=middle width=57.8985pt height=23.88969pt/> as first set of physical
variables. If we want that the numerical scheme verifies the
conservation laws, we have to express the equations in the conservative
variables set <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/938b42773a9f2ec8a9f7b9195e75da6a.svg?invert_in_darkmode" align=middle width=113.301705pt height=23.88969pt/>.

With these choice for the variables the shallow-water conservation
equations (without friction) write as: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/7e7e648700bd881c87e875c3eb0454fa.svg?invert_in_darkmode" align=middle width=217.85445pt height=17.03196pt/></p>
where the subscript denotes the partial derivative with respect to the
corresponding variable, and the terms <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/1cb505b2731cf6950498bd5faee25f4f.svg?invert_in_darkmode" align=middle width=12.21726pt height=21.78924pt/>, <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/ae44fa1818647ed39ba79b316ce5dd87.svg?invert_in_darkmode" align=middle width=15.18528pt height=21.78924pt/> and
<img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/4870d18d47ab6d0e32510c4b1ccf4927.svg?invert_in_darkmode" align=middle width=10.824495pt height=21.78924pt/> are defined by <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/7bbc091cb859baf7cc403274b3f3c0b7.svg?invert_in_darkmode" align=middle width=240.14925pt height=58.142865pt/></p> The terms on the left-hand side of the shallow-water
equation represent an hyperbolic system of equations and are solved with
a finite volume central scheme, while the term <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/6069d57ef7ef1715ba2471b7c637cb2d.svg?invert_in_darkmode" align=middle width=10.824495pt height=21.78924pt/> is treated in
the solution scheme as a source term. It is important to note that in
the numerical integration the first part will be solved explicitly,
while it is possible to integrate the source term both implicitly or
explicitly.

In literature it is possible to find different versions of the terms
apearing in Eq.  ; here we consider a version of the equations as
presented in @fis. In @kep there is a small simplification for the
components of <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/4f66b30a1121cb7479eee39a8ff47a1a.svg?invert_in_darkmode" align=middle width=10.03695pt height=13.84416pt/>; the reader can compare the equations in the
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
(see for example @fis and Titan2d user guide @tit) <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/bed584e1c1eb190e0deb4e939d99239d.svg?invert_in_darkmode" align=middle width=417.68595pt height=74.95884pt/></p>
The parameters <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/07617f9d8fe48b4a7b3f523d6730eef0.svg?invert_in_darkmode" align=middle width=10.227195pt height=13.38744pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/85e60dfc14844168fd12baa5bfd2517d.svg?invert_in_darkmode" align=middle width=8.2704105pt height=22.06347pt/> depend on the fluid and the terrain, then
their values are different from one scenario to another. Generally they
are empirical parameters that must be calibrated from the observations
(for example the runout of the avalanche). The parameter <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/07617f9d8fe48b4a7b3f523d6730eef0.svg?invert_in_darkmode" align=middle width=10.227195pt height=13.38744pt/> describes
the dry Coulomb friction, while <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/85e60dfc14844168fd12baa5bfd2517d.svg?invert_in_darkmode" align=middle width=8.2704105pt height=22.06347pt/> is the viscous resistance
turbulent friction parameter. They can be assigned in the input file.

The quantities <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/bb27d4a8b3fae04868a4f2e195a596ad.svg?invert_in_darkmode" align=middle width=16.334505pt height=22.06347pt/> and <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/ad77f8201829bd1541aa322900782978.svg?invert_in_darkmode" align=middle width=15.95979pt height=22.06347pt/> are the curvatures in the axis direction,
and they are calculated from the terrain, as shown in the previous
section.
