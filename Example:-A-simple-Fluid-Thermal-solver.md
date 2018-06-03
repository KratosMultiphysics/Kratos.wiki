Let's consider we wish to solve a simple fluid-thermal problem in which the velocity field obtained by a CFD analysis is to be employed as a basis in the related thermal convection-diffusion problem.

Conceptually, the problem is a very simple one-way coupled problem, in which the temperature convection-diffusion problem is governed by the fluid flow. Provided that the same mesh is employed in the same domain, we would expect the solution to be equivalent to doing:

     fluid_solver.Solve() #here we compute VELOCITY
     thermal_solver.Solve() #here we use VELOCITY to convect the temperature.

Current tutorial is about implementing such behaviour within the Kratos framework.

# Implementation
In the previous part of the tutorial we discussed the existance of two objecs: a __Stage__ and a __Solver__ .
The implementation of the proposed coupled problem involves dealing with the physics of the problem. The time stepping involved as well as the application of the Boundary Conditions is equivalent to that of a "normal" CFD problem, we will thus use the standard "Stage" employed in the CFD solution and implement a new "CoupledThermalSolver"

An example of implementation of such a solver can be found here:
https://github.com/KratosMultiphysics/Kratos/blob/Release-6.0/applications/FluidDynamicsApplication/python_scripts/coupled_fluid_thermal_solver.py

however let's go step by step and consider the design of such a solver. 

The first step is to load in the memory the libraries needed. This is achieved by doing

     # Importing the Kratos Library
     import KratosMultiphysics
     
     # Check that applications were imported in the main script
     KratosMultiphysics.CheckRegisteredApplications("FluidDynamicsApplication")
     KratosMultiphysics.CheckRegisteredApplications("ConvectionDiffusionApplication")
     
     # Import applications
     import KratosMultiphysics.FluidDynamicsApplication as KratosCFD
     import KratosMultiphysics.ConvectionDiffusionApplication as ConvDiff

note that the libraries should be imported first in the main script, we verify this by calling the "CheckRegisteredApplications" to verify that the library is already loaded before entering in the current script.

## Solver Construction
The next step is to define a class implementing the behaviour we need. We do so by defining the class we want, as well as a CreateSolver auxiliary function to be used in the object construction

    def CreateSolver(main_model_part, custom_settings):
        return CoupledFluidThermalSolver(main_model_part, custom_settings)

    class CoupledFluidThermalSolver(object):


We now need to decide which solving technology shall be employed in solving the CFD and Thermal problems. 
Many possibilities exist to this end, since in principle any combination of transient solvers is viable. 

The best way to go is thus to postpone the decision on the choice of the solvers to runtime, so that the user is allowed to pick the choice out of the existing possibilities.
The concept here is simple: from the point of view of the coupling the two solvers are a black-box. We shall configure them as we would if we were to solve an uncoupled problem, by simply nesting the corresponding configuration file in the config being passed to the coupled solver. This is done in the class constructor by doing

        def __init__(self, main_model_part, custom_settings):
            
            self.main_model_part = main_model_part
                    
            default_settings = KratosMultiphysics.Parameters("""
                {
                    "solver_type" : "ThermallyCoupled",
                    "fluid_solver_settings": {
                            "solver_type": "navier_stokes_solver_vmsmonolithic",
                            "model_import_settings": {
                                    "input_type": "mdpa",
                                    "input_filename": "unknown_name"
                            }
                    },
                    "thermal_solver_settings": {
                            "solver_type": "Transient",
                            "analysis_type": "linear",
                            "model_import_settings": {
                                    "input_type": "use_input_model_part",
                                    "input_filename": "unknown_name"
                            },
                            "computing_model_part_name": "Thermal",
                            "material_import_settings": {
                                    "materials_filename": "ThermicMaterials.json"
                            },
                            "convection_diffusion_variables": {
                                    "density_variable": "DENSITY",
                                    "diffusion_variable": "CONDUCTIVITY",
                                    "unknown_variable": "TEMPERATURE",
                                    "volume_source_variable": "HEAT_FLUX",
                                    "surface_source_variable": "FACE_HEAT_FLUX",
                                    "projection_variable": "PROJECTED_SCALAR1",
                                    "convection_variable": "CONVECTION_VELOCITY",
                                    "mesh_velocity_variable": "MESH_VELOCITY",
                                    "transfer_coefficient_variable": "",
                                    "velocity_variable": "VELOCITY",
                                    "specific_heat_variable": "SPECIFIC_HEAT",
                                    "reaction_variable": "REACTION_FLUX"
                            }
                    }
                }
                """)

            ## Overwrite the default settings with user-provided parameters
            self.settings = custom_settings
            self.settings.ValidateAndAssignDefaults(default_settings)

            import python_solvers_wrapper_fluid
            self.fluid_solver = python_solvers_wrapper_fluid.CreateSolverByParameters(self.main_model_part, self.settings["fluid_solver_settings"],"OpenMP")
            
            
            self.thermal_model_part =  KratosMultiphysics.ModelPart("thermal_model_part")
            modeler = KratosMultiphysics.ConnectivityPreserveModeler()
            modeler.GenerateModelPart(self.main_model_part, self.thermal_model_part, "Element2D3N", "Condition2D2N")
            
            import python_solvers_wrapper_convection_diffusion
            self.thermal_solver = python_solvers_wrapper_convection_diffusion.CreateSolverByParameters(self.thermal_model_part,self.settings["thermal_solver_settings"],"OpenMP")

If we take a detailed look, we observe that we added a variable "default_settings", which tells which will be the default configuration involved in the solution phase. In this specific case, the default settings has a structure of the type

    default_settings = {
       "solver_type" : ...here the name of the current solver ...,
       "fluid_solver_settings": { ... here all the parameters needed to configure the CFD solver ... },
       "thermal_solver_settings": {... here all the parameters needed to configure the thermal solver ... }
    }

such default settings are overridden by the user-provided options, passed in the constructor as "settings".
The user-provided settings may however contain wrong or unexpected input, or simply miss some information (for example not making a choice for the thermal solver).
We thus want to "validate" them against the defaults, which is achieved by the call  

    self.settings.ValidateAndAssignDefaults(default_settings)

In this specific case this function verifies that the inputs are "solver_type","fluid_solver_settings","thermal_solver_settings" and that they are respectively a string and two "nested parameters objects". The user-provided settings cannot provide any other entry. This allows to throw an error if a misspelled entry is provided as input.
In the case the input does not contain one of the given entries (for example the thermal_solver_settings) such entry is taken from the defaults.
An important feature of the  ValidateAndAssignDefaults is that it acts only on the outmost level. It does NOT do any validation on the subparameters.

The idea is that we can now construct the fluid_solver and the thermal solver by passing the parameters. 
This is done by the lines

    import python_solvers_wrapper_fluid
    self.fluid_solver = python_solvers_wrapper_fluid.CreateSolverByParameters(self.main_model_part, self.settings["fluid_solver_settings"],"OpenMP")

    import python_solvers_wrapper_convection_diffusion
    self.thermal_solver = python_solvers_wrapper_convection_diffusion.CreateSolverByParameters(self.thermal_model_part,self.settings["thermal_solver_settings"],"OpenMP")

note that here we pass to the factory functions the subparameters as taken from the self.settings .
Validation of the relevant settings is thus demanded to each of the solvers



      



 