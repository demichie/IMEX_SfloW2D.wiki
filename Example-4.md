Simulation example of an avalanche of finite granular mass sliding down
an inclined plane and merging continuously into a horizontal plane is
presented. The initial conditions and the topography of this tutorial
are the same as in Example 4.1 from Wang et al., 2004 \[1\]. A
hemispherical shell holding the material together is suddenly released
so that the bulk material commences to slide on an inclined flat plane
at 35° into a horizontal run-out plane connected by a smooth transition.

Please note that we do not use the same rheological model as in the
original paper of the example, but a Voellmy-Salm rhology with <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/ae8f5860f5bb64e6e44a98518bd733d8.svg?invert_in_darkmode" align=middle width=151.73532pt height=14.55729pt/></p>

A Python script is provided to create the input file for this example.
Please provide three arguments:

1\) Number of cells in the x-direction

2\) Variables to reconstruct: phys or cons

3\) Steps of the IMEX-RK scheme

Usage example of the script:

> ./create\_example4.py 150 phys 2

![2D Example from Wang et al., 2004](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example4_0.svg)


Once the input file (IMEX\_SfloW2D.inp) is created create a simbolic
link of the executable in this folder:

> ln -s ../../bin/IMEX\_SfloW2D .

Finally, launch the solver:

> ./IMEX\_SfloW2D

A Python script to plot the results is provided. With this script you
can choose the output to plot. Usage example:

> ./plot\_asc.py example4\_0075.asc

![2D Example from Wang et al., 2004](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example4_1.svg)

A Python script to create an animation of the simulation is also
provided. This script plot the topography and animate the flow over it.
An animated gif is saved by the script. The script requires two
argument: run name (as given in IMEX\_SfloW2D.inp) and duration of the
animated gif in seconds

Usage example:

> ./animate\_asc.py example4 10

