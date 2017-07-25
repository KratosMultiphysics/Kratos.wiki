## Problem definition
To demonstrate the ability of the co-rotational beam element to handle very large deformation a cantilever with L = 2.00 and a linearly increased transverse load is investigated:

<img src="https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Non_linear_cantilever_beam/beamnonlinearcantileverSys.jpg" width="400">

_Statical System [1]_

With E = 210E09, ν = 0.30, A = 0.01 and Iz=Iy=IT = 0.00001.

## Results

By discretizing the total cantilever with 20 elements the following results, with respect to the three degrees of freedom:

![Open cylinder pullout animation](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Shallow_angle_beam/shallowAngleBeam.gif)

The results of the simulation are given in the following graph, where both the axes are scaled:

<img src="https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Non_linear_cantilever_beam/CantV.PNG" width="500">

<img src="https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Non_linear_cantilever_beam/CantU.PNG" width="500">

<img src="https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Non_linear_cantilever_beam/Cantphi.PNG" width="500">


_Roll-up beam struture: Z-Moment_

## References
1. Steen Krenk. Non-linear modeling and analysis of solids and structures. Cambridge
Univ. Press, 2009., pp. 116-117.