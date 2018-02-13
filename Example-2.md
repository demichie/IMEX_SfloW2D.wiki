This example is a 1D test for a Riemann problem with a discontinuous topography, as presented in Example 4 - composite wave and discontinuous bottom - from Kurganov and Petrova 2007<sup>[1](#myfootnote1)</sup>.

The bottom topography <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/61e84f854bc6258d4108d08d4c4a0852.svg?invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/> is the step function:

<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/513ef34dae7d9e656efd166e5e491f93.svg?invert_in_darkmode" align=middle width=176.47575pt height=39.30498pt/></p> the gravitational constant is <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/a50578a53a0212da3666e5b5f3218e98.svg?invert_in_darkmode" align=middle width=38.88951pt height=20.41941pt/> and the Riemann initial
data are: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/004f15c368aad5c5c6d88429699d2b88.svg?invert_in_darkmode" align=middle width=424.94265pt height=39.30498pt/></p>

No friction is considered here. The exact solution contains a composite triple wave, which consists of a sonic rarefaction, attached to a contact, followed by a zero speed shock and another contact.

A Python script is provided to create the input file for this example. 
Please provide three arguments:

1) Number of cells

2) Variables to reconstruct: "phys" or "cons"

3) Steps of the RK scheme

Usage example of the script:

> ./create_example2.py 400 phys 3

Once the input file (IMEX_SfloW2D.inp) is created create a simbolic link of the executable 
in this folder:

> ln -s ../../bin/IMEX_SfloW2D .

Finally, launch the solver:

> ./IMEX_SfloW2D

A Python script to plot the results is provided. With this script you can choose the output and the variable to plot (h,hB,B,u,v)
Usage example:

> ./plot_phys.py example2_0030.p_2d B hB

![Solution for 1D problem](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example2_1.svg)

A Python script to create an animation (mp4,gif) of the simulation is also provided. This script plots the topography and animate the flow over it. The duration of the animation in seconds has to be given as input.
Usage example:

> ./plot_animated.py example2 5

![Output sample](https://github.com/demichie/IMEX_SfloW2D/blob/master/imgs/example2.gif)

REFERENCES

<a name="myfootnote1"><sup>1</sup></a>: Kurganov, A. & Petrova, G. _A second-order well-balanced positivity preserving central-upwind scheme for the Saint-Venant system_, Communications in Mathematical Sciences, International Press of Boston, 2007, 5, 133-160
