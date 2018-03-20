## Common Interface
This page describes a common set of functions to be implemented by the `Analysis` class of each application to make it possible to use the application as an object. This facilitates to combine applications in a single analysis, in a modular way, to do multi-physics and/or co-simulation.  

Each application implements a **Main Analysis Script** (formerly the `MainKratos.py`). This script can then be used either for coupling applications or running regular simulation of an individual application. 

The Analysis object of each application can be constructed (after importing the script) with `ProjectParameters` (a `Kratos::Parameters` object) or by passing the ProjectParameters `JSON file`. 

Once the object of the Analysis for an application is constructed, the simulation can be run using a **set of interface functions**. These functions are aimed to provide different levels of control over a simulation.

## Interface Functions for running a simulation using Analysis object of an application:

The following set of functions are aimed to provide a fine control over the simulation.

- **Initialize** Initializes the analysis (called once at the beginning of the simulation)
- **InitializeTimeStep** Initializes the Timestep (called once at the beginning of a timestep)
- **SolveTimeStep** Solves the time step (can be called several times within a timestep (e.g. strong coupling in FSI) )
- **FinalizeTimeStep** Finalizes the Timestep (called once at the end of a timestep)
- **Finalize** Finalizes the analysis (called once at the end of the simulation)

In addition to the above mentioned functions, two more functions which allow to execute the whole simulation with less control over the simulation. 

- **Run** executes the entire analysis
- **RunMainTemporalLoop** Executes the entire time loop

##
The naming convention of this **Main Analysis Script** is the following: `application_name_in_lower_case_analysis.py`

e.g. `structural_mechanics_analysis.py` (for the `StructuralMechanicsApplication`) or `fluid_dynamics_analysis.py` (for the `FluidDynamicsApplication`)

The name of the main class is specified as `ApplicationNameAnalysis`, e.g. `StructuralMechanicsAnalysis`, which can be constructed with a `Kratos::Parameters` object or a project parameters JSON file.

## Running an individual full simulation using the **Main Analysis Script** 
The **Main Analysis Script** script can be also made callable, to perform an individual analysis can be performed by calling `python` on it.

The following example shows how it can be done (from: `StructuralMechanicsApplication`)
~~~py
if __name__ == "__main__":
    from sys import argv

    if len(argv) > 2:
        err_msg =  'Too many input arguments!\n'
        err_msg += 'Use this script in the following way:\n'
        err_msg += '- With default ProjectParameters (read from "ProjectParameters.json"):\n'
        err_msg += '    "python3 class_structural_mechanics.py"\n'
        err_msg += '- With custom ProjectParameters:\n'
        err_msg += '    "python3 class_structural_mechanics.py CustomProjectParameters.json"\n'
        raise Exception(err_msg)

    if len(argv) == 2: # ProjectParameters is being passed from outside
        project_parameters_file_name = argv[1]
    else: # using default name
        project_parameters_file_name = "ProjectParameters.json"

    with open(project_parameters_file_name,'r') as parameter_file:
        ProjectParameters = KratosMultiphysics.Parameters(parameter_file.read())

    StructuralMechanicsAnalysis(ProjectParameters).Run()
~~~

## Using **Main Analysis Script**  in Co-Simulation or Multi-Physics simulation
One of the advantages of having the **Main Analysis Script** with the Analysis class with the interface functions defined above is that, it makes the usage of two or more Analyses together in a co-simulation. The following code snippet illustrates the same using `StructuralMechanics` and `FluidDynamics` analysis objects. 
~~~py
from KratosMultiphysics *
from structural_mechanics_analysis import *
from fluid_dynamics_analysis import *

structural_analysis = StructuralMechanicsAnalysis(StructureProjectParameters.json)
fluid_analysis = FluidDynamicsAnalysis(FluidProjectParameters.json)

structural_analysis.Initialize()
fluid_analysis.Initialize()

while (time<time_end):
  structural_analysis.InitializeTimeStep()
  fluid_analysis.InitializeTimeStep()
  
  # Transfer data from structural_analysis to fluid_analysis

  fluid_analysis.SolveTimeStep()

  # Transfer data from fluid_analysis to structural_analysis

  structural_analysis.SolveTimeStep()

  structural_analysis.FinalizeTimeStep()
  fluid_analysis.FinalizeTimeStep()  



structural_analysis.Finalize()
fluid_analysis.Finalize() 

~~~

## Note for developers
It is recommended to embed this script in the application tests in order to ensure that is is working properly