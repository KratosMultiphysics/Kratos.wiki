# Overview

If Applications are being coupled it is useful to use them as "black box". For this, an application has to define the **Main Analysis Script**. This script takes the `ProjectParameters` for the specific simulation and runs the case.

The naming convention of this script is the following: `application_name_lower_case_analysis.py`

e.g. `structural_mechanics_analysis.py` (for the `StructuralMechanicsApplication`) or `fluid_dynamics_analysis.py` (for the `FluidDynamicsApplication`)

In a coupled analysis the main script can import the respective main analysis scripts and use them through a [set of predefined functions][public_interface] (following the design of the `CoSimulationApplication`, currently under development)

[public_interface]: https://github.com/KratosMultiphysics/Kratos/wiki/Coupling-between-Applications#public-interface-of-the-main-analysis-script
##

## Public Interface of the Main Analysis Script:
- **Run** executes the entire analysis
- **RunMainTemporalLoop** Executes the entire time loop
##
- **Initialize** Initializes the analysis
- **Finalize** Finalizes the analysis
- **InitializeTimeStep** Initializes the Timestep
- **SolveTimeStep** Solves the time step
- **FinalizeTimeStep**


## Running the script as standalone
These scripts can also be called as standard simulations for the corresponding simulation.
For this one can provide a ProjectParameters file

The following example shows how it can be used (from: `StructuralMechanicsApplication`)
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
