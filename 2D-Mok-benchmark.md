
This is a 2D FSI simulation of the Mok benchmark test. It consists in a 2D convergent fluid channel that contains a flexible wall structure attached to its bottom wall. The main challenge of the test is that the densities of the fluid and the structure have similar order of magnitude, leading to a strongly coupled problem in where large interaction between the two fields appears. The reference solutions have been taken from  Mok (2001) and Valdés (2007). The following applications of Kratos are used:
* ALEApplication
* FSIApplication 
* FluidDynamicsApplication
* StructuralMechanicsApplication

## Case Specification
The problem geometry as well as the boundary conditions are sketched below. 

![Mok benchmark geometry.](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/2D_mok_benchmark/Mok_benchmark_geometry.png)

Regarding the inlet velocity, the next parabolic profile is imposed

![](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/2D_mok_benchmark/Mok_inlet_formula_1.png)

in where the time dependent reference velocity is defined as

![](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/2D_mok_benchmark/Mok_inlet_formula_2.png)

A Newtonian constitutive law is considered in the fluid domain. The fluid parameters are:
* Density (&rho;):  _Kg/m<sup>3</sup>_
* Kinematic viscosity (&nu;):  _m<sup>2</sup>/s_

On the other hand, a 


The boundary conditions are:
* Bottom, left and right boundaries: No-slip
* Top boundary: _v = [1.0,0.0] m/s_
* Top left corner: _v = [0.0,0.0] m/s_
* Top right corner: _v = [1.0,0.0] m/s_
* Bottom left corner: _p = 0.0 Pa_

The time step has been set to 0.1 seconds. Regarding the total time, 10 seconds has been proved to be enough to reach a stationary solution.

## Results
The problem stated above has been solved with a structured mesh with 200x200 divisions composed by linear triangular elements. The obtained velocity field as well as a centred vertical cross section, comparing the reference solution (solved with a 1024x1024 grid) against the obtained one, are shown below. 

![Obtained velocity field.](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/2D_cavity_flow_problem/velocity_field.png)
![Cross section at _x = 0.5_ solution.](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/2D_cavity_flow_problem/vx_vertical_cut_ref2.png)

## References
D.P. Mok. Partitionierte Lösungsansätze in der Strukturdynamik und der Fluid−Struktur−Interaktion. PhD thesis: Institut für Baustatik, Universität Stuttgart, 2001. [https://www.ibb.uni-stuttgart.de/publikationen/fulltext_new/2001/mok_1-2001.pdf](https://www.ibb.uni-stuttgart.de/publikationen/fulltext_new/2001/mok_1-2001.pdf)

G. Valdés. Nonlinear Analysis of Orthotropic Membrane and Shell Structures Including Fluid-Structure Interaction. PhD thesis: Universidad Politécnica de Cataluña, 2007. [http://www.tdx.cat/handle/10803/6866;jsessionid=C57E626E3B31269C5A968917A04B8723](http://www.tdx.cat/handle/10803/6866;jsessionid=C57E626E3B31269C5A968917A04B8723)