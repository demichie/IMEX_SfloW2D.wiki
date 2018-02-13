Simulation of pyroclastic avalanche performed over the 2014 Digital
Elevation Model of Mount Etna (De Beni et al., 2015<sup>[1](#myfootnote1)</sup>). The original
topography has been modified by excavating a detaching volume with an
ellipsoidal shape oriented towards the local maximum slope and with a
prescribed total volume. The initial avalanche volume is defined by the
difference between the original and the modified topography.

![Etna initial condition](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example6_0.png)


The avalanche rheological parameters (Voellmy-Salm model) for this
example have been selected in ranges consistent with previous studies of
geophysical granular avalanches (e.g., Bartelt et al., 1999<sup>[2](#myfootnote2)</sup>). In
particular: <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/1fa940d09fa1fc987b7a281376afc8d8.svg?invert_in_darkmode" align=middle width=151.73532pt height=14.55729pt/></p>

These values can be easily modified in the input file
(IMEX\_SloW2D.inp).

To run the simulation, first create a symbolic link of the executable in
this folder:

> ln -s ../../bin/IMEX\_SfloW2D .

Finally, launch the solver:

> ./IMEX\_SfloW2D

A Python script to plot the results is provided. With this script, you
can choose the output to plot. Usage example:

> ./plot\_p\_2d.py example6\_0022.p\_2d

![Etna simluation example](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example6_1.png)

An additional Python script to plot the runout vs time is provided. The runout output file is written when the input flag _OUTPUT_RUNOUT_FLAG_ is set to _.TRUE._ 
Usage example:

> ./plot_runout.py example6_runout.txt

![Etna runout example](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/example6_2.svg)


A Python script to create an animation of the simulation is also
provided. This script plots the topography and animates the flow over it.
An animated gif is saved by the script. The script requires two
argument: run name (as given in IMEX\_SfloW2D.inp) and duration of the
animated gif in seconds

Usage example:

> ./animate\_asc.py example6 10

![Output sample](https://github.com/demichie/IMEX_SfloW2D/blob/master/imgs/example6.gif)

REFERENCES

<a name="myfootnote1"><sup>1</sup></a>: De Beni, E., Behncke, B., Branca, S., Nicolosi, I., Carluccio, R.,
D’Ajello Caracciolo, F., and Chiappini, M.: The continuing story of
Etna’s New Southeast Crater (2012–2014): Evolution and volume
calculations based on field surveys and aerophotogrammetry, 303 (2015),
175–186, 2015.

<a name="myfootnote2"><sup>2</sup></a>: Bartelt, P., Salm, L. B., and Gruberl, U.: Calculating dense-snow
avalanche runout using a Voellmyfluid model with active/passive
longitudinal straining, Journal of Glaciology, 45, 242–254,
https://doi.org/10.3189/002214399793377301, 1999.
