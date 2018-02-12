This example is 1D test for a Riemann problem with a discontinuous
topography, as presented in Andrianov, 2004<sup>[1](#myfootnote1)</sup> and Kurganov and Petrova
2007<sup>[2](#myfootnote2)</sup>. No friction terms are considered in this example.

The domain is the interval <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/21ad730ee7df0b97abd700cb0f8426e6.svg?invert_in_darkmode" align=middle width=33.19899pt height=23.88969pt/> and bottom topography <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/61e84f854bc6258d4108d08d4c4a0852.svg?invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/> is the step
function <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/d775b1291eb3d3eb474b46266e964855.svg?invert_in_darkmode" align=middle width=172.2666pt height=39.45249pt/></p>

The gravitational constant is <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/a50578a53a0212da3666e5b5f3218e98.svg?invert_in_darkmode" align=middle width=38.88951pt height=20.41941pt/> and the initial data are:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/0a525a5cfa32c26911b4f7553fd05226.svg?invert_in_darkmode" align=middle width=356.86035pt height=39.45249pt/></p>

The exact solution consists of a left-going rarefaction wave and a
right-going shock-wave.

To run the example, if you have already compiled the code, copy or link the executable from the folder bin to the folder where you have the files, for example:

> cp bin/IMEX_SfloW2d examples/Riemann1D/400x1

Then change your working directory to the example folder

> cd examples/Riemann1D/400x1

And finally launch the executable

> ./IMEX_SfloW2D

The output of the simulation is plotted in the next figure. The topography and the height of the flow are shown on the left and the velocity on the right. The solution is plotted at t=0s (top), t=0.1s (middle) and at t=0.2s (bottom).

![1D Riemann from K&P, 2007](https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/imgs/riemann.png)


<a name="myfootnote1"><sup>1</sup></a>: Andiranov, N. _testing numerical schemes for the shallow water equations_, preprint available at http://www.ian.math.uni-magdeburg.de/home/andrianov/CONSTRUCT/testing.ps.gz, 2004

<a name="myfootnote2"><sup>2</sup></a>: Kurganov, A. & Petrova, G. _A second-order well-balanced positivity preserving central-upwind scheme for the Saint-Venant system_, Communications in Mathematical Sciences, International Press of Boston, 2007, 5, 133-160