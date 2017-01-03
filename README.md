Mattia de’ Michieli Vitturi <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/cdcac8939f3840cd8cddf40059a4cf58.svg?invert_in_darkmode" align=middle width=7.057512pt height=21.87075pt/>, Giacomo Lari <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/IMEX_SfloW2D.wiki/master/svgs/bda93e7eec1ea3bd03d7177c5b991481.svg?invert_in_darkmode" align=middle width=7.057512pt height=21.87075pt/>

\

Introduction
============

*IMEX\_SfloW2D* is a FORTRAN90 code designed to model shallow water
granular flows over digital elevation models (DEMs) of natural terrain,
with the friction forces described by the Voellmy-Salm rheology. The
system is described by an hyperbolic system of partial differential
equations with relaxation and source terms. It is possible to select a
simpler rheology in order to mimic the system of equations described in
Kurganov and Petrova, 2007.

One of the reasons we wrote such a software is the possibility to have
an open source code that can be freely downloaded by the users, which
can simply use it without any intervention on the code or they can
modify and widen their own version. *IMEX\_SfloW2D* is written in
<img src="https://raw.githubusercontent.com/wiki/demichie/IMEX_SfloW2D/svgs/cdcac8939f3840cd8cddf40059a4cf58.svg?invert_in_darkmode" align=middle width=77.820765pt height=21.69783pt/>, which has the advantage to have a simple syntax and to be
well known into the scientific community.

The model is discretized in time with an explicit-implicit Runge-Kutta
method where the hyperbolic part is solved explicitly and the other
terms (friction) are treated implicitly to allow for larger time steps
and to enforce the stopping condition. The finite volume solver for the
hyperbolic part of the system is based on the Kurganov and Petrova 2007
semi-discrete central scheme and it is not tied on the specific
eigen-structure of the model. The implicit part is solved with a
Newton-Raphson method where the elements of the Jacobian of the
nonlinear system are evaluated numerically with a complex step
derivative technique. This automatic procedure allows for easy changes
of the friction term.

The code can deal with different scenarios, but its first aim is to
treat gravitational flows over topographies described as digital
elevation models (DEMs) in the ESRI ascii format. The output files can
be handled very well with *gnuplot*, in particular with the package it
is provided a small script that create a video from the output data
saved at different times. Moreover it is possible to save the solution
as as ESRI ascii files, suitable for *GIS* softwares.

In this document we will give a short description of the mathematical
model we assumed and the numerical approach we adopted. This work is
mainly inspired by the paper of Kurganov and Petrova of the 2007
(reference @kep in bibliography). In the last part we will show some
examples we tested with the software and that can be replied by the
users.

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

The variables describing the state of the system are <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/8200aef2a405817b16b0b606eda48c51.svg?invert_in_darkmode" align=middle width=55.158675pt height=23.88969pt/>, which
are the height, the depth-averaged velocity along the <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.717345pt height=13.38744pt/> axis and the
depth-averaged velocity along the <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.971545pt height=13.38744pt/> axis. In order to take into
account the presence of a topography we introduce the conservative
variable <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/c41c9e0ca0986afe6f61da7f8bfd4e53.svg?invert_in_darkmode" align=middle width=77.30646pt height=22.06347pt/> and we denote <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0d54e3c166c40caf4ab1ab495d5933e2.svg?invert_in_darkmode" align=middle width=57.8985pt height=23.88969pt/> as first set of physical
variables. If we want that the numerical scheme verifies the
conservation laws, we have to express the equations in the conservative
variables set <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/938b42773a9f2ec8a9f7b9195e75da6a.svg?invert_in_darkmode" align=middle width=113.301705pt height=23.88969pt/>.

With these choice for the variables the shallow-water conservation
equations (without friction) write as: <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/7e7e648700bd881c87e875c3eb0454fa.svg?invert_in_darkmode" align=middle width=217.85445pt height=17.03196pt/></p>
where the subscript denotes the partial derivative with respect to the
corresponding variable, and the terms <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/1cb505b2731cf6950498bd5faee25f4f.svg?invert_in_darkmode" align=middle width=12.21726pt height=21.78924pt/>, <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/ae44fa1818647ed39ba79b316ce5dd87.svg?invert_in_darkmode" align=middle width=15.18528pt height=21.78924pt/> and
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/4870d18d47ab6d0e32510c4b1ccf4927.svg?invert_in_darkmode" align=middle width=10.824495pt height=21.78924pt/> are defined by <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/7bbc091cb859baf7cc403274b3f3c0b7.svg?invert_in_darkmode" align=middle width=240.14925pt height=58.142865pt/></p> The terms on the left-hand side of the shallow-water
equation represent an hyperbolic system of equations and are solved with
a finite volume central scheme, while the term <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/6069d57ef7ef1715ba2471b7c637cb2d.svg?invert_in_darkmode" align=middle width=10.824495pt height=21.78924pt/> is treated in
the solution scheme as a source term. It is important to note that in
the numerical integration the first part will be solved explicitly,
while it is possible to integrate the source term both implicitly or
explicitly.

In literature it is possible to find different versions of the terms
apearing in Eq.  ; here we consider a version of the equations as
presented in @fis. In @kep there is a small simplification for the
components of <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/4f66b30a1121cb7479eee39a8ff47a1a.svg?invert_in_darkmode" align=middle width=10.03695pt height=13.84416pt/>; the reader can compare the equations in the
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
(see for example @fis and Titan2d user guide @tit) <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/bed584e1c1eb190e0deb4e939d99239d.svg?invert_in_darkmode" align=middle width=417.68595pt height=74.95884pt/></p>
The parameters <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/07617f9d8fe48b4a7b3f523d6730eef0.svg?invert_in_darkmode" align=middle width=10.227195pt height=13.38744pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/85e60dfc14844168fd12baa5bfd2517d.svg?invert_in_darkmode" align=middle width=8.2704105pt height=22.06347pt/> depend on the fluid and the terrain, then
their values are different from one scenario to another. Generally they
are empirical parameters that must be calibrated from the observations
(for example the runout of the avalanche). The parameter <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/07617f9d8fe48b4a7b3f523d6730eef0.svg?invert_in_darkmode" align=middle width=10.227195pt height=13.38744pt/> describes
the dry Coulomb friction, while <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/85e60dfc14844168fd12baa5bfd2517d.svg?invert_in_darkmode" align=middle width=8.2704105pt height=22.06347pt/> is the viscous resistance
turbulent friction parameter. They can be assigned in the input file.

The quantities <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/bb27d4a8b3fae04868a4f2e195a596ad.svg?invert_in_darkmode" align=middle width=16.334505pt height=22.06347pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/ad77f8201829bd1541aa322900782978.svg?invert_in_darkmode" align=middle width=15.95979pt height=22.06347pt/> are the curvatures in the axis direction,
and they are calculated from the terrain, as shown in the previous
section.

Numerical model
===============

The solution of the system of partial differential equations modeling
the granular flow of interest cannot be calculated analytically, thus a
numerical approach is required. The temporal discretion of the model is
based on an Implicit-Explicit (IMEX) Runge-Kutta scheme. If we rewrite
the governing equations in the form:
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/d4c7f9f40cd37aa4d4a0df8b1f8a08ab.svg?invert_in_darkmode" align=middle width=142.362495pt height=16.438356pt/></p> where the term
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/da035dc18265bb02e49b77b3ff4c6a4c.svg?invert_in_darkmode" align=middle width=38.15328pt height=23.88969pt/> represent stiff terms while the term <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/701722b453d4974571f3b519a4a11853.svg?invert_in_darkmode" align=middle width=42.514065pt height=23.88969pt/>
consists of the divergence terms and other non-stiff terms, then an IMEX
Runge-Kutta scheme consists of applying an implicit discretization to
the stiff terms and an explicit one to the non stiff terms. Applying the
scheme to the previous system of equations we obtain
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/eaf8b7117d472ec877e096c2c5d76c4e.svg?invert_in_darkmode" align=middle width=488.8554pt height=48.710145pt/></p>
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/9b8dad1ff25bc00f99fa3720d9e16701.svg?invert_in_darkmode" align=middle width=379.0479pt height=45.274185pt/></p> IMEX
Runge-Kutta schemes can be represented by a *double tableau* in the
usual Butcher notation, <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/9ed7f12598e863ad900dfd7e266894ec.svg?invert_in_darkmode" align=middle width=138.01722pt height=37.025505pt/></p> where $\tilde{A} = (\tilde{a}_{jk})$ and
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/44f5f5d368d85ed4ec31b853ffea3e8b.svg?invert_in_darkmode" align=middle width=70.235715pt height=23.88969pt/> for <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/f1466026084db1494695f702993ed354.svg?invert_in_darkmode" align=middle width=99.33363pt height=22.06347pt/>, i.e. the matrices of the explicit
and implicit coefficients, respectively.

The IMEX scheme used in this work satisfy a particular condition, i.e.
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/f86db5bf2fd2af8baa3fa7746f4d8670.svg?invert_in_darkmode" align=middle width=53.340705pt height=20.41941pt/> for <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/008db3b274725b827347ee839008e418.svg?invert_in_darkmode" align=middle width=39.0258pt height=22.06347pt/>. This family of IMEX schemes are called Direct
Implicit Runge-Kutta (DIRK) schemes. For example, the coefficients used
for the <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/fc48bcf588cc46bc21283e0099f9ef2f.svg?invert_in_darkmode" align=middle width=21.84204pt height=27.14481pt/> order schemes are the following: <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/bc4ce82f9ffc9665b214d5144eccb538.svg?invert_in_darkmode" align=middle width=312.3285pt height=76.27389pt/></p>

To apply the IMEX Runge-Kutta schemes to the system of partial
differential equation describing the shallow-water granular flow, we
need a suitable spatial discretization of the divergence terms (explicit
terms) and a stable numerical scheme to solve the non-linear implicit
system obtained from the discretization of the stiff terms.

Central-Upwind scheme
---------------------

In IMEX\_SfloW2D, since the governing equations are expressed in
conservative form, the discretization scheme of the hyperbolic part is
based on conservative methods, and in particular the schemes we present
are based on the finite volume central methods. The advantages of using
central schemes are the high resolution, the simplicity of
implementation and the fact that we need only the spectral radius of the
Jacobian matrix of the fluxes (or the maximum and minimum eigenvalue as
we have for the scheme proposed by Kurganov et al. (2001)). In
particular, the numerical approach adopted is taken from @kep. Here we
report briefly the main points of the scheme. For details we invite the
user to look at the original paper where it has been presented.

The method used in @kep is a semi-discrete central-upwind scheme. We
give a short explanation of all these characteristics: semi-discrete
because it considers the mean value of the variables in each cell;
central because the value in one cell depends on the value of the
adjacent cells (in 2D we have 4 adjacent cells); upwind because the
scheme follows the flux, calculating the local speeds of propagation in
the interfaces. The details of this scheme can be found in @cus.

In the article it is shown that this method brings to an ordinary
differential equations system for the average of the variables
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/90a14c6a437545ff721ce5b510907ebe.svg?invert_in_darkmode" align=middle width=31.4325pt height=27.04944pt/> in each cell:
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/d8d60ef83c7f8b63f58cf0021290a5dd.svg?invert_in_darkmode" align=middle width=520.60965pt height=44.379885pt/></p>
where <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/873436bc4dab6bb9f1d5a478091b799e.svg?invert_in_darkmode" align=middle width=22.571175pt height=21.78924pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/c830be8ff32bc6a787295a2318ce1e4d.svg?invert_in_darkmode" align=middle width=22.196295pt height=21.78924pt/> are the numerical fluxes,
calculated from the value of the variables in the interfaces of the
cells.

From the average value of the variables we can operate a linear
reconstruction in order to obtain the variables in each point of the
cell. In particular in the centres of the interfaces (in the program
they are indicated with `q_interfaceE` and so on, where E means East, W
means West, N means North and S means South) <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/4a8a55b91550c09eb6fa1ba2cb62135e.svg?invert_in_darkmode" align=middle width=416.56065pt height=73.8342pt/></p>
where <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/8aaf63e6bd58e65d423f88384ab4e7f3.svg?invert_in_darkmode" align=middle width=22.320045pt height=21.78924pt/> is the derivative of the variables with respect to
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.717345pt height=13.38744pt/>, and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/21eaa380ed0fc3171adb585caa99f40a.svg?invert_in_darkmode" align=middle width=21.945165pt height=21.78924pt/> with respect to <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.971545pt height=13.38744pt/>. These derivatives are
calculated using an opportune limiter. In the input file it is possible
to choose it: 0 means we use 0 as value of the derivative, 1 stands for
the *MinMod* limiter, 2 for *Superbee* and 3 for *Van Leer*.

![*Example of a ghost cell under the first row.*<span
data-label="fig:ghost"></span>](figures/ghost_cells-crop.jpg)

In order to calculate the numerical fluxes (`H_interfaceR` and so on in
the code), we need to know the values of the variables at the two sides
of the interfaces. For example for a right vertical side
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/c3158574ebd29a55136c5d85536fb19e.svg?invert_in_darkmode" align=middle width=412.99665pt height=114.973485pt/></p>
we need the value of the variables and the local speeds at the right and
at the left of the interface. This calculation is performed in the
subroutine `eval_flux_KT` in *solver\_2d.f90*.

The local speeds of flux propagation <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/b02828fffb5e5b59ae7720ea57c1378a.svg?invert_in_darkmode" align=middle width=45.916365pt height=27.54279pt/> and
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0b508de20e8e06dfbaa76d17aa13fdc8.svg?invert_in_darkmode" align=middle width=45.916365pt height=27.54279pt/> are <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/61b19224456baf48e65aab84a744c84d.svg?invert_in_darkmode" align=middle width=394.60905pt height=67.605615pt/></p>

In the case of boundary cells we consider special cells, that we name
ghost cells (see Figure \[fig:ghost\]). They are adjacent to the
boundary in order to provide values at the empty side of the interfaces.
These values can be given by boundary conditions or by adjacent cells.

Moreover in the code it is performed a correction for low waters (see
formula (3.24) of @kep) and for preserving the positivity of <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/>. This
is done by formulas (3.20)-(3.23) taken from the same article and it can
be found in the `reconstruction` subroutine in *solver\_2d.f90*. It is
important to note that in order to verify the theorem of positivity (see
formula (3.32)) the coefficient of the CFL condition must be below
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/512128b1ead18bed472a510dafa27a24.svg?invert_in_darkmode" align=middle width=29.54622pt height=20.41941pt/>.

Implicit solver
---------------

It is worthy to note that in the program all the variables are defined
as complex numbers (with a real and imaginary part). The reason of this
choice is the stability of the numerical derivative calculation when the
increment is very small. This is a very important point when we want to
deal with implicit terms in the differential equations and we have to
calculate numerically the Jacobian in order to perform a Newton-Raphson
method. For more details the reader can look at paper @mar.

In order to solve numerically the differential equations we use a
Runge-Kutta method. It is the same of *IMEX\_SfloW* and the reader can
find details in @rk.

Briefly this integrator solve part of the equations implicitly and the
other part explicitly (*IMEX*). In particular the hyperbolic part is
solved explicitly, while the relaxation and source term implicitly. The
user can choose the order of the method in the input file (option
`n_RK`), paying attention that the implicit solver occurs when the
parameter is greater than 1 (this is important when we consider the
rheology ).

Domain and Topography
=====================

In order to perform both ideal and realistic simulations, we need to
include a terrain where the fluid can move on. For simulating a wide
number of tests it is useful to obtain the topography from different
sources. In particular the software allows to upload topography, that we
indicate with <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/61e84f854bc6258d4108d08d4c4a0852.svg?invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/>, directly from a DEM or defined by few points at the
end of the input file. Moreover with small modification of the code it
is possible to define the topography also through a function.

Creation of a 3D terrain
------------------------

As we will see, the program creates a rectangular and uniform grid in
the domain. It is defined by the initial coordinates in <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.717345pt height=13.38744pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.971545pt height=13.38744pt/> and
by the number and the size of cells in which we want to split the domain
(respectively `comp_cells_x`, `comp_cells_y` and `cell_size`). In the
formulas we indicate the last one with <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/3919bbc84b8079e27194efe99a1f6a80.svg?invert_in_darkmode" align=middle width=23.415975pt height=21.69783pt/>; note that from the
Courant-Friedrichs-Lewy (CFL) condition the integration time step
depends on the space resolution.

In the case of a terrain defined by a function it is simple to know the
value of the topography in each point of the grid. In the case of a DEM
we need to handle input topographies defined with a resolution finer or
wider than that we chose. This is done in file *geometry\_2d.f90*, where
a linear interpolation of the height values is performed.

Because we need to calculate fluxes, we have to know the height of the
terrain not only in the centre of the cells, but also in the centre of
the interfaces (see Figure \[fig:grid\]). They are the side of the cells
and their number is `comp_interfaces_x`<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/bdbf342b57819773421273d508dba586.svg?invert_in_darkmode" align=middle width=13.107765pt height=18.41037pt/>`comp_cells_y` (vertical
sides) plus `comp_cells_x`<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/bdbf342b57819773421273d508dba586.svg?invert_in_darkmode" align=middle width=13.107765pt height=18.41037pt/>`comp_interfaces_y` (horizontal
sides).

![*Example of a 2D grid and a view of a single cell.*<span
data-label="fig:grid"></span>](figures/grid-crop.jpg "fig:")![*Example
of a 2D grid and a view of a single cell.*<span
data-label="fig:grid"></span>](figures/batimetry_model-crop.jpg "fig:")

Following @kep, we define a piecewise linear approximation of the
terrain. We assign the uploaded/calculated values of the height in the
matrix `B_ver` (<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/daabe166c36861a9ce560f90a154e914.svg?invert_in_darkmode" align=middle width=29.35779pt height=21.69783pt/> in the formulas, whose indexes <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/577f0aa5510fdc977cdcb0695dc5dd03.svg?invert_in_darkmode" align=middle width=36.28614pt height=23.88969pt/>
correspond to the vertexes of the cells). Departing from them, we build
linearly the values in the interfaces centres (`B_stag_x(j+1,k)` and
`B_stag_y(j,k+1)`) and in the centre of the cells (`B_cent(j,k)`, that
is also the mean value on the cell), which are respectively
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/c90a00f20e7d609948ce3e665f55f198.svg?invert_in_darkmode" align=middle width=431.7753pt height=72.555615pt/></p>
Because we need also informations about the slope and the curvature of
the terrain, we have to calculate the derivatives of the topography both
in <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/332cc365a4987aacce0ead01b8bdcc0b.svg?invert_in_darkmode" align=middle width=9.717345pt height=13.38744pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/deceeaf6940a8c7a5a02373728002b0f.svg?invert_in_darkmode" align=middle width=8.971545pt height=13.38744pt/> directions (for details see @fis). For the slope we
define `B_prime_x` and `B_prime_y` <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/6533e7904759885e863d079c25a744c6.svg?invert_in_darkmode" align=middle width=396.10395pt height=36.93261pt/></p>
In a similar way we define the second derivatives <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0d5215a7837cefbc033f05889428175b.svg?invert_in_darkmode" align=middle width=29.35779pt height=21.69783pt/> and
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/296259d57525c4f7653185cfbe22c629.svg?invert_in_darkmode" align=middle width=29.35779pt height=24.93975pt/>, from which we can calculate the curvature `curv_x` and
`curv_y`
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/6a8bf8b9c148628e60d1b25e2ebbe7ad.svg?invert_in_darkmode" align=middle width=353.08185pt height=54.899295pt/></p> Moreover for each
cell we can define the tangential (<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0bbdc4697970608c894d024f4119ac1d.svg?invert_in_darkmode" align=middle width=21.329055pt height=21.78924pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0f48d1668c7bc59dee40f923426bc7a6.svg?invert_in_darkmode" align=middle width=21.53349pt height=21.78924pt/>)
and normal (<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/843c5eaa79df081b21ca756a0eaa8d13.svg?invert_in_darkmode" align=middle width=15.116805pt height=21.78924pt/>) unitary vectors to the surface that defines the
terrain (see Figure \[fig:sur\]). In the dynamical equations we will
consider the quantities <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/08926724d3ef194857807025173aaf91.svg?invert_in_darkmode" align=middle width=15.61725pt height=13.38744pt/>, <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/6b6744ce28bcf96f11b21c52f6c47c2f.svg?invert_in_darkmode" align=middle width=15.242535pt height=13.38744pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/e6c7d6720ba15dfb8cba1cdc896fde9c.svg?invert_in_darkmode" align=middle width=14.915175pt height=13.38744pt/>, that are the components
of the gravity vector <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/777eaa10e26c68def96d3c8af32c8485.svg?invert_in_darkmode" align=middle width=97.005975pt height=23.88969pt/> with respect to the new
base. Because only the last component of <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/4f66b30a1121cb7479eee39a8ff47a1a.svg?invert_in_darkmode" align=middle width=10.03695pt height=13.84416pt/> is different from 0
and we have to perform a scalar product with the new vectors, we need
just to calculate the last component of the vectors <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0bbdc4697970608c894d024f4119ac1d.svg?invert_in_darkmode" align=middle width=21.329055pt height=21.78924pt/>,
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/0f48d1668c7bc59dee40f923426bc7a6.svg?invert_in_darkmode" align=middle width=21.53349pt height=21.78924pt/> and <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/843c5eaa79df081b21ca756a0eaa8d13.svg?invert_in_darkmode" align=middle width=15.116805pt height=21.78924pt/>. In the software they are stored in the
variable `grav_surf`. The components of <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/4f66b30a1121cb7479eee39a8ff47a1a.svg?invert_in_darkmode" align=middle width=10.03695pt height=13.84416pt/> are
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/e50f0e3249e4ea8c7b3b2208fbc9ef02.svg?invert_in_darkmode" align=middle width=608.5233pt height=54.899295pt/></p>

![*Tangential and normal vectors to the surface.*<span
data-label="fig:sur"></span>](figures/terna-crop.jpg)

Examples
========

In the input file *shallow\_water\_2d.inp* there are different options
to be set in order to perform tests. An example is reported in Appendix
B.

First of all we have to set the domain and the values of the variables
on the boundary: `x_0`, `x_N`, `comp_cells_x`, `comp_cells_y` and
`cell_size` define the rectangle and its resolution, while `h_bcL`,
`u_bcL` and `v_bcL` (and similar) fix the boundary conditions.

If we want just to test the program with the classic Riemann problem we
can assign the value T (TRUE) to `riemann_flag`. In this way the program
reads the values of the variables at the right and left sides of the
Riemann interface and it defines the initial conditions.

If we want to perform a more generic example, then we have to set the
same option F (FALSE); in this way the program will read the initial
conditions of the problem from the input file (options of `release`) or
from appropriate files (`restart` option must be TRUE). In the input
file we can set `topography_demfile`: if we assign F then the program
will read the topography’s height from the input file. In the other case
the program will upload the terrain directly from a DEM file. For the
output the user can set a value `dt_output` after which all the time the
software creates a file: the kind of this one depends on the preferences
of the user. If the user selects the flags `output_phys_flag` or
`output_cons_flag` (supported by *gnuplot*), the program will create a
file with different columns: the first two are the coordinates of the
centres of the cell, while the others are the values of the chosen
variables and topography in that point.

If `output_esri_flag` (supported by *GIS*) is selected, the program will
provide a DEM file with the thickness of the fluid in the domain.

Here we show three examples: in the first two, a simple Riemann problem
and an exercise taken from @kep, we switch off the rheology from the
code. In the third and last test we perform a simulation of a
gravitational flow on a realistic topography.

![*Test 1: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left),
after 0.1 second (top right), after 0.2 seconds (bottom left) and after
0.4 seconds (bottom right).*<span
data-label="fig:test1"></span>](figures/riemann0.jpg "fig:") ![*Test 1:
thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left), after 0.1
second (top right), after 0.2 seconds (bottom left) and after 0.4
seconds (bottom right).*<span
data-label="fig:test1"></span>](figures/riemann1.jpg "fig:")\
![*Test 1: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left),
after 0.1 second (top right), after 0.2 seconds (bottom left) and after
0.4 seconds (bottom right).*<span
data-label="fig:test1"></span>](figures/riemann2.jpg "fig:") ![*Test 1:
thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left), after 0.1
second (top right), after 0.2 seconds (bottom left) and after 0.4
seconds (bottom right).*<span
data-label="fig:test1"></span>](figures/riemann4.jpg "fig:")

Test 1: Riemann problem
-----------------------

In the Riemann problem we have a discontinuity of the water thickness
between left and right side of the domain. In our example the terrain is
flat, then it is easier to define it directly at the end of the input
file, simply adding\
\
’BATIMETRY\_PROFILE’\
2\
2\
0.d0 0.d0 0.d0\
0.d0 1.d0 0.d0\
1.d0 0.d0 0.d0\
1.d0 1.d0 0.d0\
\
We set initial velocities to 0 and at the left of a certain coordinate
`riemann_interface` of the domain we fix an height `hB_L` of 1.0 meters,
and at the right `hB_R` of 0.5 meters.

In this case the flow will move in the West-East direction; the variable
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/6c4adbc36120d62b98deef2a20d5d303.svg?invert_in_darkmode" align=middle width=8.880135pt height=13.38744pt/> does not have any influence to the result. The same test can be
performed in the direction South-North and the result has the same
qualitative behaviour. In this second case the variable <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/6dbb78540bd76da3f1625782d42d6d16.svg?invert_in_darkmode" align=middle width=9.732525pt height=13.38744pt/> is 0
everywhere (apart from numerical fluctuations).

The equations we used in this case differ from  just for a small
simplification. The reader can look at @kep or directly at the code. If
the user wants to perform this test, he must set `rheology_flag` F,
`fischer_flag` F and the parameter `grav` to 1.0.

In the output we can see the classic solution, where a wave front (at
the right) and a rarefaction wave (at the left) come out from leaving
the water fall (see Figure \[fig:test1\]).

![*Test 2: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left),
after 1 second (top right), after 2 seconds (bottom left) and after 4
seconds (bottom right).*<span
data-label="fig:test2"></span>](figures/kurganov0.jpg "fig:") ![*Test 2:
thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left), after 1
second (top right), after 2 seconds (bottom left) and after 4 seconds
(bottom right).*<span
data-label="fig:test2"></span>](figures/kurganov1.jpg "fig:")\
![*Test 2: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left),
after 1 second (top right), after 2 seconds (bottom left) and after 4
seconds (bottom right).*<span
data-label="fig:test2"></span>](figures/kurganov2.jpg "fig:") ![*Test 2:
thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left), after 1
second (top right), after 2 seconds (bottom left) and after 4 seconds
(bottom right).*<span
data-label="fig:test2"></span>](figures/kurganov4.jpg "fig:")

Test 2: Riverbed
----------------

We try to test the code with the last example of @kep. In this case it
is simulated a river on a realistic discontinuous bottom, defined by the
function <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/61e84f854bc6258d4108d08d4c4a0852.svg?invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/> (formula (4.10) of the article):
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/9c468023ca4c271abe439f6b847377cd.svg?invert_in_darkmode" align=middle width=504.34395pt height=32.9901pt/></p>
where <p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/fc455f93a47fcc0f8595c98af8608c39.svg?invert_in_darkmode" align=middle width=374.9955pt height=69.041775pt/></p> The initial conditions are given instead in (4.11):
<p align="center"><img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/f666d446e256315b27f8e3cfbb1a1f58.svg?invert_in_darkmode" align=middle width=196.2147pt height=113.37414pt/></p>

As in the previous test we use the simpler version of the equations , in
order to compare our result to that of the paper. If the user wants to
perform this test, he must set `rheology_flag` F, `fischer_flag` F and
the parameter `grav` to <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/17260e4f2c808d3d1037e4c64628568c.svg?invert_in_darkmode" align=middle width=21.32691pt height=20.41941pt/>.

We do not give here all the details about this example; however the
reader can look at the paper for a description more accurate. We show
just the output for the water thickness (see Figure \[fig:test2\]) and
we invite the reader to compare our plots with those of Kurganov and
Petrova. The correspondence is very good and it is an important first
step for the validation of the software. In fact in this test the
software has to deal with a discontinuous topography and also with dry
regions of the domain (white in the pictures).

![*Test 3: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left),
after 60 second (top right), after 120 seconds (bottom left) and after
180 seconds (bottom right). The white lines are the level curves of the
topography.*<span
data-label="fig:test3"></span>](figures/dem0.jpg "fig:") ![*Test 3:
thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left), after 60
second (top right), after 120 seconds (bottom left) and after 180
seconds (bottom right). The white lines are the level curves of the
topography.*<span
data-label="fig:test3"></span>](figures/dem6.jpg "fig:")\
![*Test 3: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left),
after 60 second (top right), after 120 seconds (bottom left) and after
180 seconds (bottom right). The white lines are the level curves of the
topography.*<span
data-label="fig:test3"></span>](figures/dem12.jpg "fig:") ![*Test 3:
thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water at the initial time (top left), after 60
second (top right), after 120 seconds (bottom left) and after 180
seconds (bottom right). The white lines are the level curves of the
topography.*<span
data-label="fig:test3"></span>](figures/dem18.jpg "fig:")

Test 3: Volcanic avalanche
--------------------------

The third test has been performed taking a real topography and releasing
a column of fluid with zero initial velocity (Figure \[fig:test3\] top
left). With this example we want to test the software in a realistic
applicative scenario, where we are interested in simulating a volcanic
fluid that moves down from the crater where it comes out.

Because we want to treat implicitly the rheology terms , we need to set
`n_RK` equal to 2.

We took a DEM of the Etna Mountain and we placed a fluid column of
volume <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/f33c567d076d102f5e75cf6ded04ee08.svg?invert_in_darkmode" align=middle width=51.623715pt height=25.9941pt/> <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/d7690fcd6ed35f2b6db0419dcd2bed0c.svg?invert_in_darkmode" align=middle width=21.307935pt height=25.9941pt/> (parameter `released_volume`) with centre in
<img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/4c59d46ab5574f81d599fc49d1a31eac.svg?invert_in_darkmode" align=middle width=127.263345pt height=23.88969pt/> (parameters `x_release` and `y_release`). By default
we consider that the pile has height equal to the radius. Note that the
domain we define must be internal to the downloaded DEM; in this case we
chose <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/8c94654411d34d7ea4c2d7fecd48b00e.svg?invert_in_darkmode" align=middle width=279.774pt height=23.88969pt/>.

If the user wants to perform this test, he must set `rheology_flag` T
and `fischer_flag` T. We chose the parameters `grav`, `mu` and `xi`
respectively 9.81, 0.3 and 500. In the appendix we reported the input
file for this example. Moreover it is necessary to download a DEM of
Etna volcano.

The output of the simulation show the evolution of the water thickness.
Because of the high friction and because of the greater slope in the
South-East direction, the fluid moves in that direction, while it stops
quite early in the North-East direction. From the plots we reported we
can see the areas where the avalanche cumulates (red and yellow in
Figure \[fig:test3\]).

The test can be considered very satisfying: the software manages to
treat quick gravitational flows, dry areas, low waters and a real
topography. It is worthy to note that actually the avalanche does not
stop finally, but it continues to move downward very slowly. This is a
problem reported for the most part of this kind of software, however the
effect is very small as we can note comparing the bottom pictures of the
same Figure.

In Figure \[fig:gis\] it is presented a view of the solution with *GIS*
software.

The advantage of *gnuplot* is the possibility to plot easily
mathematical informations about the terrain: in this case from
Figure \[fig:test3\] we can see how the fluid stops where the distance
of two level curves increases, in fact they are the areas where the
slope decreases.

In the case of *GIS*, instead, the details of the terrain are very
enhanced, showing the fluid between a realistic 3D representation of
mountains and valleys.

**Acknowledgements:** This project has been performed within the scope
of the contract about Development and application of Shallow Water
numerical model for the propagation of gravitational flows on 3D
topographies stipulated on 12/09/2016 in the context of INGV-DPC B2,
Objective 4, Subtask D1.

![*Test 3: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water after 180 seconds from the volume
release.*<span
data-label="fig:gis"></span>](figures/qgis_dem18bis.jpg "fig:") ![*Test
3: thickness <img src="https://rawgit.com/demichie/IMEX_SfloW2D.wiki/master/svgs/2ad9d098b937e46f9f58968551adac57.svg?invert_in_darkmode" align=middle width=9.79341pt height=22.06347pt/> of the water after 180 seconds from the volume
release.*<span data-label="fig:gis"></span>](figures/legenda.jpg "fig:")

Download and compilation instructions
=====================================

In this first appendix we describe step by step the procedure to
download and compile *IMEX\_SfloW2D*. The commands below are tested with
Ubuntu OS.

The software can be found at the url
*https://github.com/demichie/IMEX\_SfloW2D* and it can be downloaded in
.zip format and then extracted in the user’s computer. Instead of this
two actions it is possible to use the *git* command in the terminal:

In this way a folder named *IMEX\_SfloW2D* and containing the program is
created in the user’s *home*. Now it is very easy to compile the code:
from the terminal enter in the new folder and then give these three
commands:

This will create the executable in the bin folder. The user can test the
executable copying it in the *examples* folder and running it. As
described in the document, the output can be easily plotted with
*gnuplot* or *GIS* software. Pay attention that for the more interesting
tests it is necessary to download DEM files in the *examples* folder.

Input file
==========

    &RUN_PARAMETERS
     RUN_NAME="test_etna",
     RESTART=F,
     TOPOGRAPHY_DEMFILE=T,
     T_START=  0.0000000000000000     ,
     T_END=  200.0000000000000001E-000,
     DT_OUTPUT=  10.0000000000000000E-000,
     OUTPUT_ESRI_FLAG = .FALSE. ,
     OUTPUT_CONS_FLAG = .FALSE. ,
     OUTPUT_PHYS_FLAG = .TRUE. ,
     VERBOSE_LEVEL=          0,
     /
    &NEWRUN_PARAMETERS
     X0=  500000.0000000000000000     ,
     Y0=  4176000.0000000000000000     ,
     COMP_CELLS_X=        400,
     COMP_CELLS_Y=        300,
     CELL_SIZE = 10.0    ,
     FISCHER_FLAG = T ,
     RHEOLOGY_FLAG = T ,
     RIEMANN_FLAG=F,
     /
    &INITIAL_CONDITIONS
     RELEASED_VOLUME = 5.0D+5 ,
     X_RELEASE = 500800.0 ,
     Y_RELEASE = 4177850.0 ,
     VELOCITY_MOD_RELEASE = 0.0 ,
     VELOCITY_ANG_RELEASE = 0.0 ,
     /
    &LEFT_BOUNDARY_CONDITIONS
     HB_BCL%FLAG=          1,
     HB_BCL%VALUE=  0.0000000000000000     ,
     U_BCL%FLAG=          1,
     U_BCL%VALUE=  0.0000000000000000     ,
     V_BCL%FLAG=          1,
     V_BCL%VALUE=  0.0000000000000000     ,
     /
    &RIGHT_BOUNDARY_CONDITIONS
     HB_BCR%FLAG=          1,
     HB_BCR%VALUE=  0.0000000000000000     ,
     U_BCR%FLAG=          1,
     U_BCR%VALUE=  0.0000000000000000     ,
     V_BCR%FLAG=          1,
     V_BCR%VALUE=  0.0000000000000000     ,
     /
    &BOTTOM_BOUNDARY_CONDITIONS
     HB_BCD%FLAG=          1,
     HB_BCD%VALUE=  0.0000000000000000     ,
     U_BCD%FLAG=          1,
     U_BCD%VALUE=  0.0000000000000000     ,
     V_BCD%FLAG=          1,
     V_BCD%VALUE=  0.0000000000000000     ,
     /
    &TOP_BOUNDARY_CONDITIONS
     HB_BCU%FLAG=          1,
     HB_BCU%VALUE=  0.0000000000000000     ,
     U_BCU%FLAG=          1,
     U_BCU%VALUE=  0.0000000000000000     ,
     V_BCU%FLAG=          1,
     V_BCU%VALUE=  0.0000000000000000     ,
     /
    &NUMERIC_PARAMETERS
     MAX_DT=  1.0000000000000000E-000,
     SOLVER_SCHEME="KT",
     CFL= 0.240000000000000000     ,
     LIMITER= 3*1          ,
     THETA=  1.300000000000000     ,
     RECONSTR_COEFF=  1.0000000000000000     ,
     N_RK=          2,
     /
    &SOURCE_PARAMETERS
     GRAV= 9.81     ,
     MU= 0.3    ,
     XI= 500.0     ,
     /

<span>10</span> Fischer J.T., Kowalski J., Pudasaini S.P. (2012)
*Topographic curvature effects in applied avalanche modeling*. Cold
Regions Science and Technology 74-75, 21-30 Geophysical Mass Flow Group
(2016) *Titan2D - Geophysical Mass-Flow Simulation Software. User Guide,
version 4.0.0*. http://www.gmfg.buffalo.edu/software.php Kurganov A.,
Noelle S., Petrova G. (2001) *Semidiscrete central-upwind schemes for
hyperbolic conservation laws and Hamilton-Jacobi equations*. SIAM J.
Sci. Comput., Vol. 23, No. 3, 707–740 Kurganov A., Petrova G. (2007) *A
second-order well-balanced positivity preserving central-upwind scheme
for the Saint-Venant System*. Commun. Math. Sci. vol. 5, no,1, 133-160
Martins J.R.R.A., Sturdza P., Alonso J.J. (2003) *The complex-step
derivative approximation*. ACM Transactions on Mathematical Softwar,
Vol. 29, Issue 3, 245-262 Pareschi L., Russo G. (2005)
*Implicit–Explicit Runge–Kutta Schemes and Applications to Hyperbolic
Systems with Relaxation*. Journal of Scientific Computing, Vol. 25, Nos.
1/2, 129-155
