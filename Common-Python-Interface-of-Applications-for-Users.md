## Common Interface
This page briefly describes a common interface that can be implemented by applications in order to make its usage easier.
The idea is that an application implements a **Main Analysis Script** (formerly in the `MainKratos.py`). This script can then be used either for coupling applications or running standard simulation of an application. 

After importing the script, the Analysis object can be constructed with `ProjectParameters` (a `Kratos::Parameters` object).

It then can be used trough a **set of interface functions**:

__Functions for running a standard simulation__:
- **Run** executes the entire analysis
- **RunMainTemporalLoop** Executes the entire time loop

__Functions for coupling applications__ (based on the interface of the `CoSimulationApplication`, which is currently under development):
- **Initialize** Initializes the analysis (called once at the beginning of the simulation)
- **Finalize** Finalizes the analysis (called once at the end of the simulation)
- **InitializeTimeStep** Initializes the Timestep (called once at the beginning of a timestep)
- **SolveTimeStep** Solves the time step (can be called several times within a timestep (e.g. strong coupling in FSI) )
- **FinalizeTimeStep** Finalizes the Timestep (called once at the end of a timestep)

##
The naming convention of this **Main Analysis Script** is the following: `application_name_lower_case_analysis.py`

e.g. `structural_mechanics_analysis.py` (for the `StructuralMechanicsApplication`) or `fluid_dynamics_analysis.py` (for the `FluidDynamicsApplication`)

The name of the main class is `ApplicationNameAnalysis`, e.g. `StructuralMechanicsAnalysis`, which can be constructed with a `Kratos::Parameters` object

## Running the script as standalone
The script can be also made callable, then a standard analysis can be executed with calling `python` on the **Main Analysis Script**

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

## Note for developers
It is recommended to embed this script in the application tests in order to ensure that is is working properly