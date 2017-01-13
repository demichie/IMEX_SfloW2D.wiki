The initial conditions and the topography of this tutorial are the same as in Example 4.1 from  Wang et al., 2004<sup>[1](#myfootnote1)</sup>.

Simulation example of an avalanche of finite granular mass sliding down an inclined plane and merging continuously into a horizontal plane is presented. A hemispherical shell holding the material together is suddenly released so that the bulk material commences to slide on an inclined flat plane at 35° into a horizontal run-out plane connected by a smooth transition.

Please note that we do not use the same rheological model as in the original paper of the example.

This example can be found in the folder _examples/Wang2004_ with different number of cells. In _examples/Wang2004/150x70/_ a grid of 150x70 cells with a cell size of 0.2 is used. 

To run the examples, if you have already compiled the code, copy or link the executable from the folder bin to the folder where you have the files, for example:

> cp bin/IMEX_SfloW2d examples/Wang2004/150x70

Then change your working directory to the example folder

> cd examples/Wang2004/150x70

And finally launch the executable

> ./IMEX_SfloW2D


The output of the simulation is plotted in the next figure. The evolution of the flow over the synthetic topography (left) and the contour lines of the thickness (right) are shown at the initial time, after 5 seconds, after 10 seconds and after 30 seconds.

![2D Example from Wang et al., 2004](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/wang2004.png)

<a name="myfootnote1"><sup>1</sup></a>: Wang, Y., K. Hutter and S. P. Pudasaini, _The Savage-Hutter theory: A system of partial differential equations for avalanche flows of snow, debris, and mud_, ZAMM · Z. Angew. Math. Mech. 84, No. 8, 507 – 527 / DOI 10.1002/zamm.200310123, 2004. 