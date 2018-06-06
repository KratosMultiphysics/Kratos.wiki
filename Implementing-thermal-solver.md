The following tutorial will explain how to **implement a `Solver` from scratch**, in this case applied to the particular case of the *thermal problem*, following the lines of the already presented on the other tutorials. We will skip the most advanced points of the construction of the `Solver` and we will create a **basic working solver** for the sake of academic purposes, so the resulting file will not coincide with the real solver on the [repository](https://github.com/KratosMultiphysics/Kratos/blob/Release-6.0/applications/convection_diffusion_application/python_scripts/convection_diffusion_base_solver.py). 

# Imports 

The solver as any element of *Kratos* requires to import the corresponding libraries and applications. Like out objective on mind is to create a thermal problem, we will import the base `KratosMultiphysics` library as well as the `ConvectionDiffusionApplication`. For importing files from the filesystem we will import `os` python library, which will be helpful.

~~~py
from __future__ import print_function, absolute_import, division  # makes KratosMultiphysics backward compatible with python 2.6 and 2.7

# Importing the Kratos Library
import KratosMultiphysics

# Check that applications were imported in the main script
KratosMultiphysics.CheckRegisteredApplications("ConvectionDiffusionApplication")

# Import applications
import KratosMultiphysics.ConvectionDiffusionApplication as ConvectionDiffusionApplication

# Other imports
import os
~~~ 

# Constructing the solver

We will create a `Solver`, following was is done in other applications `Solver`, for the sake of consistency, so in first place we define the function `CreateSolver`, which is common among all the solvers and therefore it is nececessary to be called that way. This function will use as input a `ModelPart` and confuguration `Parameters`:

~~~py
def CreateSolver(main_model_part, custom_settings):
    return ConvectionDiffusionSolver(main_model_part, custom_settings)
~~~

As we see this function call a class called `ConvectionDiffusionSolver`, so we need to define our solver in first place, for that we define the constructor or `__init__` function:

~~~py
class ConvectionDiffusionSolver(object):
    """The base class for convection-diffusion solvers.
    This class provides functions for importing and exporting models,
    adding nodal variables and dofs and solving each solution step.
    """
    def __init__(self, main_model_part, custom_settings):
        default_settings = KratosMultiphysics.Parameters("""
        {
            "solver_type" : "SolverName - please provide a proper one",
            "echo_level": 0,
            "buffer_size": 2,
            "model_import_settings": {
                "input_type": "mdpa",
                "input_filename": "unknown_name"
            },
            "computing_model_part_name" : "Thermal",
            "material_import_settings" :{
                "materials_filename": ""
            },
            "convergence_criterion": "residual_criterion",
            "solution_relative_tolerance": 1.0e-4,
            "solution_absolute_tolerance": 1.0e-9,
            "residual_relative_tolerance": 1.0e-4,
            "residual_absolute_tolerance": 1.0e-9,
            "max_iteration": 10,
            "linear_solver_settings":{
                "solver_type": "BICGSTABSolver",
                "preconditioner_type": "DiagonalPreconditioner",
                "max_iteration": 5000,
                "tolerance": 1e-9,
                "scaling": false
            },
            "element_replace_settings" : {
                "element_name" : "EulerianConvDiff",
                "condition_name" : "Condition"
            },
            "problem_domain_sub_model_part_list": ["conv_diff_body"],
            "processes_sub_model_part_list": [""]
        }
        """)
    
        # Overwrite the default settings with user-provided parameters.
        self.settings = custom_settings
        self.settings.ValidateAndAssignDefaults(default_settings)

        self.main_model_part = main_model_part
        self.print_on_rank_zero("::[ConvectionDiffusionSolver]:: ", "Construction finished")
~~~

Let's analyze what means each of the settings. First we define the default `Parameters`, which will overwrite the not define configurations of our `custom_settings`, this is done with the `ValidateAndAssignDefaults` method. We define the `main_model_part` as a part of the solver, using the `self` to define it as an instance attribute.
