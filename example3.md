---
...

This example is a 1D test for a system with friction, as presented in
Example 4 - Saint-Venant system with friction and discontinuous bottom -
from Kurganov and Petrova 2007 \[1\].

The bottom topography $B$ is the step function: $$B(x)=
\left\{
\begin{array}{ll}
1,&x\leq0,\\
\cos^2(\pi x),&0\leq x<0.4,\\
\cos^2(\pi x)+0.25(\cos(10\pi(x-0.5))+1),&0.4\leq x< 0.5\\
0.5\cos^4(\pi x)+0.25(\cos(10\pi(x-0.5))+1),&0.5\leq x< 0.6\\
0.5\cos^4(\pi x),&0.6\leq x< 1\\
0.25\sin(2\pi(x-1)),&1\leq x < 1.5,\\
0,&x\geq 1.5.
\end{array}
\right.$$ and the Riemann initial data are: $$w(x,0)=
\left\{
\begin{array}{ll}
1.4,&x\leq0,\\
0,&x>0,
\end{array}
\right.\qquad
u(x,0)=
\left\{
\begin{array}{ll}
B(x),&x\leq0,\\
0,&x>0,
\end{array}
\right.$$ The gravitational constant has value $g=1$ and the friction
coefficient is $\kappa=0.001(1+10h)^{-1}$.
