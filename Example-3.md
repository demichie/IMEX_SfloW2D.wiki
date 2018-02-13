This example is a 1D test for a system with friction, as presented in Example 4 - _Saint-Venant system with friction and discontinuous bottom_ - from Kurganov and Petrova 2007<sup>[1](#myfootnote1)</sup>.

The bottom topography <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/61e84f854bc6258d4108d08d4c4a0852.svg?invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/> is the step function: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/29fb57edec0eed4f38f5a134b89e316b.svg?invert_in_darkmode" align=middle width=496.15005pt height=138.028275pt/></p> 
and the Riemann initial data are: 

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/9b1e8b445c3d2af97cb6656a0a5fafee.svg?invert_in_darkmode" align=middle width=413.8893pt height=39.30498pt/></p> The gravitational constant has value <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/188fdf6c12e3fe5e9e4904c24af8957f.svg?invert_in_darkmode" align=middle width=38.45952pt height=21.10812pt/> and the friction
coefficient is <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/d54f2f4a6cfa471ec531a9dbbd967c93.svg?invert_in_darkmode" align=middle width=152.154915pt height=26.70657pt/>.

Presence of friction guarantees uniqueness of the steady-state solution.

A Python script (create_Example3.py) is provided to create the input file for this example. 
Please provide the script with the following three arguments:

1) Number of cells

2) Variables to reconstruct: "phys" or "cons"

3) Steps of the RK scheme

Usage example of the script:

> ./create_example3.py 400 phys 3

![1D Riemann from K&P, 2007](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example3_0.svg)


Once the input file (IMEX_SfloW2D.inp) is created create a simbolic link of the executable 
in this folder:

> ln -s ../../bin/IMEX_SfloW2D .

Finally, launch the solver:

> ./IMEX_SfloW2D

A Python script to plot the results is provided. With this script you can choose the output and the variable to plot (h,hB,B,u,v)
Usage example:

> ./plot_phys.py example3_0002.p_2d B hB

![1D Riemann from K&P, 2007](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example3_1.svg)

A Python script to create an animation (mp4,gif) of the simulation is also provided. This script plots the topography and animate the flow over it. The duration of the animation in seconds has to be given as input.
Usage example:

> ./plot_animated.py example3 100

![Output sample](https://github.com/demichie/IMEX_SfloW2D/blob/master/imgs/example3.gif)

REFERENCES

<a name="myfootnote1"><sup>1</sup></a>: Kurganov, A. & Petrova, G. _A second-order well-balanced positivity preserving central-upwind scheme for the Saint-Venant system_, Communications in Mathematical Sciences, International Press of Boston, 2007, 5, 133-160