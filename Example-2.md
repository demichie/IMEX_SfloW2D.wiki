In this example we reproduce the two-dimensional problem presented in Section 4.2 of Kurganov and Petrova, 2007<sup>[1](#myfootnote1)</sup>. In this case it is simulated a river on a realistic discontinuous bottom, defined by the function <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/61e84f854bc6258d4108d08d4c4a0852.svg? invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/>:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/9c468023ca4c271abe439f6b847377cd.svg?invert_in_darkmode" align=middle width=504.34395pt height=32.9901pt/></p>
where <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/fc455f93a47fcc0f8595c98af8608c39.svg?invert_in_darkmode" align=middle width=374.9955pt height=69.041775pt/></p> The initial conditions are given instead in (4.11):
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/f666d446e256315b27f8e3cfbb1a1f58.svg?invert_in_darkmode" align=middle width=196.2147pt height=113.37414pt/></p>

In order to compare our result to that of the paper, for this example we use a simpler version of the model, with the friction term linearly proportional to the flow velocity and to a function of flow thickness. If the user wants to perform this test, he must set in the input file `rheology_flag` to F (false), `fischer_flag` to F and the parameter `grav` to <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/17260e4f2c808d3d1037e4c64628568c.svg?invert_in_darkmode" align=middle width=21.32691pt height=20.41941pt/>.


This example can be found in the folder _examples/Kurganov2007_ in two versions with different number of cells. In _examples/Kurganov2007/100x100/_ a grid of 100x100 cells with a cell size of 0.02 is used (as in the original paper of Kurganov & Petrova, 2007). In _examples/Kurganov2007/200x200/_ a refined grid of 200x200 cells with a cell size of 0.01 is used.

To run the examples, if you have already compiled the code, copy or link the executable from the folder bin to the folder where you have the files, for example:

> cp bin/IMEX_SfloW2d examples/Kurganov2007/100x100

Then change your working directory to the example folder

> cd examples/Kurganov2007/100x100

And finally launch the executable

> ./IMEX_SfloW2d

The output of the simulation is plotted in the next figure. The height of the flow h is shown at the initial time (top left), after 1 second (top right), after 2 seconds (bottom left) and after 4 seconds (bottom right).

![2D Example form K&P, 2007](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/kurganov.png)


<a name="myfootnote1"><sup>1</sup></a>: Kurganov, A. & Petrova, G. _A second-order well-balanced positivity preserving central-upwind scheme for the Saint-Venant system_, Communications in Mathematical Sciences, International Press of Boston, 2007, 5, 133-160

