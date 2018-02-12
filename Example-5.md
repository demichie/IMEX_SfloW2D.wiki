This example is 1D test for the Voellmy-Salm rheology. A pile of
material is released on a constant slope topography.

The domain is the interval <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/4b81b0a52f7a908197b2afccb59ff48c.svg?invert_in_darkmode" align=middle width=49.14129pt height=24.56553pt/> and the topography <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/61e84f854bc6258d4108d08d4c4a0852.svg?invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/> and the
center of the pile coincides with the center of the domain.

The gravitational constant is <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/85ae89941892c9f7f2645c9e8551caf7.svg?invert_in_darkmode" align=middle width=59.385645pt height=21.10812pt/> and the parameter of the
Voellmy-Salm rheology are <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/ae8f5860f5bb64e6e44a98518bd733d8.svg?invert_in_darkmode" align=middle width=151.73532pt height=14.55729pt/></p>

A Python script is provided to create the input file for this example.

Please provide five arguments:

1\) Number of cells

2\) Topography Slope (in degrees)

3\) Pile Slope (in degrees, relative to the topography)

4\) Variables to reconstruct: phys or cons

5\) Order of the RK scheme

Usage example of the script:

> ./create\_example5.py 400 13 20 phys 4

![Initial solution for 1D Voellmy-Salm problem](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example5_0.svg)


Once the input file (IMEX\_SfloW2D.inp) is created create a simbolic
link of the executable in this folder:

> ln -s ../../../bin/IMEX\_SfloW2D .

Finally, launch the solver:

> ./IMEX\_SfloW2D

A Python script to plot the results is provided. With this script you
can choose the output and the variable to plot <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/3308a51353ffe7f2e990c7338c5d1eb0.svg?invert_in_darkmode" align=middle width=105.161265pt height=24.56553pt/> Usage
example:

> ./plot\_phys.py example5\_0040.p\_2d B hB

![Final solution for 1D Voellmy-Salm problem](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example5_1.svg)

It is possible to plot the velocity u to check if the flow stops

> ./plot\_phys.py example5\_0040.p\_2d u

![Final velocity for 1D Voellmy-Salm problem](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example5_2.svg)

A Python script to create an animation (mp4) of the simulation is also
provided. This script plot the topography and animate the flow over it.
The interval between frames in milliseconds has to be given as input.
Usage example:

> ./plot\_animated.py example5 10

<video src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/videos/example5.mp4" width="320" height="200" controls preload></video>