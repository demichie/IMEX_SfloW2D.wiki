The initial conditions and the topography of this tutorial are the same as in Example 4.1 from _Wang et al. 2004, ZAMM · Z. Angew. Math. Mech. 84, No. 8, 507 – 527 (2004) / DOI 10.1002/zamm.200310123_

Simulation example of an avalanche of finite granular mass sliding down an inclined plane and merging continuously into a horizontal plane is presented. A hemi-spherical shell holding the material together is suddenly released so that the bulk material commences to slide on an inclined flat plane at 35° into a horizontal run-out plane connected by a smooth transition.

Please note that we do not use the same rheological model as in the original paper of the example.

This example can be found in the folder _examples/Wang2004_ with different number of cells

In _examples/Wang2004/150x70/_ a grid of 150x70 cells with a cell size of 0.2 is used. 

To run the examples, if you have already compiled the code, copy or link the executable from the folder bin to the folder where you have the files, for example:

> cp bin/IMEX_SfloW2d examples/Wang2004/150x70

Then move to the folder

> cd examples/Wang2004/150x70

And finally launch the executable

> ./IMEX_SfloW2d
