## Problem definition
As the effect of bending on the shorting of the beam is not included in the underlying beam theory, the following example shows, how this effect can be modeled with the help of multiple beam elements. For that purpose the following shallow angled beam is investigated:

<img src="https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Shallow_angle_beam/shallowbeamSystem.JPG" width="500">

_Statical System [1]_

With 

## Results

The beam will form one total circal as soon as the curvature is κ = 1/R = 2π/L = 6.283 and therefore the z-moment equals M_z = κ*EI_z = 1.32E7.

![Open cylinder pullout animation](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Application_cases/Roll_up_beam_cantilever/rollup.gif)

_Roll-up beam struture: Z-Moment_

## References
1. Steen Krenk. Non-linear modeling and analysis of solids and structures. Cambridge
Univ. Press, 2009., pp. 116-117.