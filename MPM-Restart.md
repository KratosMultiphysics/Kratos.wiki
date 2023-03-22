# How to restart a simulation in MPM

## Introduction

This tutorial is intended on showing how to restart a MPM simulation. The Example is based on the [Granular Flow Validation test](https://github.com/KratosMultiphysics/Examples/tree/master/particle_mechanics/validation/granular_flow_2D). A picture of this test can be seen below.

<p align="center">
<img src="https://user-images.githubusercontent.com/73847250/226873509-0d3320b3-a148-4d05-bb2f-619e83e90eba.png" alt="Granular Flow Example" title="Granular Flow Example" width="500"/>
</p>

## Model Setup for Restart Capability

Before even launching the simulation it is important to activate the restart capability so that Kratos is saving the restart files in the desired intervals. To do this open the "Results"-tab where the "Restart-Output"-option is found. Here the restart output can be enabled (it is enabled by default) and the output frequency can be defined. The output frequency can be set based on the number of time steps or the time between outputs.

<p align="center">
<img src="https://user-images.githubusercontent.com/73847250/226877047-838d9888-850e-4754-ab9b-fe3479b94c07.jpg" alt="GiD-Interface" title="GiD-Interface" width="300"/>
</p>

After generating the calculation files the following entries can be found in the "ProjectParameters.json"-file containing the information about the restart process. 

<p align="center">
<img src="https://user-images.githubusercontent.com/73847250/226880575-23828e0e-f850-414f-a68d-71b5428dd6a6.png" alt="json_entry" title="Restart .json entry" width="400"/>
</p>

At this point, the simulation can be launched normally and Kratos will write the restart files into a folder called "MPM__Material|__restart_files". The restart files will be named "MPM_Material_{time step/time}.rest". These files can then be used to restart the simulation if necessary.

## Restarting a simulation

Once a simulation has been launched and the restart files have been written, the simulation can be restarted from any of the existing restart files. To do this open the "ProjectParameters.json" and modify the "model_import_settings". The only value that needs to be modified is the "restart_load_file_label" entry. This entry should contain the label of the restart file to be used, i.e. the time step or the time that is given in the "MPM_Material_{time step/time}.rest" name to be used. **It is important to write this number as a string!**

<p align="center">
<img src="https://user-images.githubusercontent.com/73847250/226882578-686ea902-4511-4cc8-8c93-19bcba68b0a3.png" alt="restart_entry" title="Restart label" width="400"/>
</p>

When launching the simulation again, the simulation will start from the restart file, instead of starting from the beginning. It is important to note, that the previous result outputs (including the restart files) after the point of the restart will be overwritten! So if any specific outputs after the restart time should be saved, they need to be moved to a different folder or renamed.

