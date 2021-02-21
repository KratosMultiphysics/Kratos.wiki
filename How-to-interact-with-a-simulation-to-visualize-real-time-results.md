# Overview
This tutorial introduces one alternative for effectively interact with a Kratos simulation to modify some of its parameters and observe the effect on the results of such a modification in real-time. Admittedly, this can be achived for any of the simulations available in Kratos, however, it is particularly suitable for fast simulations, like the ones achived by using Reduced Order Models ROM. Therefore, this tutorial focuses on an example using the RomApplication. The Python module vedo is used for the visualization.

# Content
* [What is vedo?][what]

[what]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-interact-with-a-simulation-to-visualize-real-time-results#what-is-vedo

# What is vedo?
COMP Superscalar [(COMPSs)](https://www.bsc.es/research-and-development/software-and-apps/software-list/comp-superscalar) is a framework developed at Barcelona Supercomputing Center ([BSC](https://www.bsc.es/)) whose aim is to ease the running of applications in distributed environments.
Exploiting this structure, the developer can program following the sequential programming paradigm and avoid considering parallelization, distribution, data distribution, etc.
PyCOMPSs is the python library required in order to use COMPSs in a python environment.