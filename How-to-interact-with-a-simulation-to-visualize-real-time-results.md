# Overview
This tutorial introduces one alternative for effectively interacting with a Kratos simulation to modify some of its parameters and observe the effect of such a modification on the results in real-time. Admittedly, this can be achived for any of the simulations available in Kratos, however, it is particularly suitable for fast simulations, like the ones achived by using Reduced Order Models ROM. Therefore, this tutorial focuses on an example using the RomApplication. The Python module vedo is used for the interactive visualization.

# Content
* [What is vedo?][what]
* [Installation?][how-to-install]

[what]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-interact-with-a-simulation-to-visualize-real-time-results#what-is-vedo
[how-to-install]://github.com/KratosMultiphysics/Kratos/wiki/How-to-interact-with-a-simulation-to-visualize-real-time-results#installation

# Installation
The following section guides the user toward the installation of vedo.
This examples uses an earlier version of the vedo module. Therefore, please install using the commands provided below, and not the ones for the latest version of vedo in vedo's repository. 
Check the presence of `apt-get` and all the usual Ubuntu installers. In general these commands should not be needed.
~~~sh
# installing earlier version of vedo (previously known as vtkplotter)
pip3 install vtkplotter==2020.0.1
~~~

