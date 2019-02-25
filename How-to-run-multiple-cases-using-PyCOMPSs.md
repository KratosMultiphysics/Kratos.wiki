# Content
* What is PyCOMPSs?
* How to install PyCOMPSs?
* How can I use this library?

# What is PyCOMPSs?
COMP Superscalar [(COMPSs)](https://www.bsc.es/research-and-development/software-and-apps/software-list/comp-superscalar) is a framework framework developed at Barcelona Supercomputing Center ([BSC](https://www.bsc.es/)) whose aim is to ease the running of applications in distributed environments.
Exploiting this framework, the developer can program following the sequential programming paradigm, without considering parallelization, distribution, data distribution, etc.

# How to install PyCOMPSs?
This part is temporarily left blank.

# How can I use this library?
Suppose that you have to run many times the same simulation changing only few parameters/values between these simulations. Let's take the diffusion equation for the temperature with a varying source term in a square two-dimensional domain, implemented with Dirichlet boundary conditions. Thus the problem reads as:

![diffusion-eq]

![boundary-cond] .

where ![domain], ![forcing] and ![rand-variable-distribution], i.e. ![rand-variable] follows a beta distribution. The Quantity of Interest we are interested about is the integral over the whole domain of the temperature, meaning:

![qoi] .

Notice that the goal of this tutorial is to describe how to implement COMPSs inside Kratos, for this reason we have chosen the simplest possible equation to solve.

[diffusion-eq]: http://chart.apis.google.com/chart?cht=tx&chl=\nabla\cdot(K\nabla~u)=\varepsilon~f\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad~u\in\Omega
[boundary-cond]: http://chart.apis.google.com/chart?cht=tx&chl=u=0\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad\qquad~u\in\partial(\Omega)
[domain]: http://chart.apis.google.com/chart?cht=tx&chl=\Omega=[0,1]^{2}
[rand-variable-distribution]:  http://chart.apis.google.com/chart?cht=tx&chl=\varepsilon\sim~Beta(2,6)
[qoi]:  http://chart.apis.google.com/chart?cht=tx&chl=QoI=\int_{\Omega}u(x,y)dx~dy
[forcing]:  http://chart.apis.google.com/chart?cht=tx&chl=f=-432(x^2+y^2-x-y)
[rand-variable]:  http://chart.apis.google.com/chart?cht=tx&chl=\varepsilon