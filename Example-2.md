In this example we reproduce the two-dimensional presented in Section 4.2 of Kurganov and Petrova, 2007<sup>[1](#myfootnote1)</sup>. In this case it is simulated a river on a realistic discontinuous bottom, defined by the function <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/61e84f854bc6258d4108d08d4c4a0852.svg? invert_in_darkmode" align=middle width=13.6158pt height=21.69783pt/>:
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/9c468023ca4c271abe439f6b847377cd.svg?invert_in_darkmode" align=middle width=504.34395pt height=32.9901pt/></p>
where <p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/fc455f93a47fcc0f8595c98af8608c39.svg?invert_in_darkmode" align=middle width=374.9955pt height=69.041775pt/></p> The initial conditions are given instead in (4.11):
<p align="center"><img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/f666d446e256315b27f8e3cfbb1a1f58.svg?invert_in_darkmode" align=middle width=196.2147pt height=113.37414pt/></p>

In order to compare our result to that of the paper, for this example we use a simpler version of the model, with the friction term linearly proportional to the flow velocity and to a function of flow thickness. If the user wants to perform this test, he must set in the input file `rheology_flag` to F (false), `fischer_flag` to F and the parameter `grav` to <img src="https://cdn.rawgit.com/wiki/demichie/IMEX_SfloW2D/svgs/17260e4f2c808d3d1037e4c64628568c.svg?invert_in_darkmode" align=middle width=21.32691pt height=20.41941pt/>.

We do not give here all the details about this example; however the reader can look at the paper for a description more accurate. We show just the output for the water thickness (see Figure \[fig:test2\]) and
we invite the reader to compare our plots with those of Kurganov and Petrova. The correspondence is very good and it is an important first step for the validation of the software. In fact in this test the software has to deal with a discontinuous topography and also with dry regions of the domain (white in the pictures).

<a name="myfootnote1"><sup>1</sup></a>: Kurganov, A. & Petrova, G. _A second-order well-balanced positivity preserving central-upwind scheme for the Saint-Venant system_, Communications in Mathematical Sciences, International Press of Boston, 2007, 5, 133-160

