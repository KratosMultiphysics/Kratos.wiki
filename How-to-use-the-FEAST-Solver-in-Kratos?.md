The [FEAST Solver](http://www.ecs.umass.edu/~polizzi/feast/) is used for solving an eigenvalue problem. It is based on a new algorithm which deviates fundamentally from the _Krylov_ subspace based techniques (_Arnoldi_ and _Lanczos _algorithms), Davidson- Jacobi techniques or other traditional subspace iteration techniques

   > E. Polizzi, Density-Matrix-Based Algorithms for Solving Eigenvalue Problems, Phys. Rev. B. Vol. 79, 115112 (2009)

### Compilation of the FEAST Library

In order to compile the FEAST Library, following lines must be added in the configure.sh file;

~~~c
-DEXTERNAL_SOLVERS_APPLICATION=ON                                 \
-DINCLUDE_FEAST=ON                                                \
~~~

Once these lines are included, it is just needed the execution of the `configure.sh` file. Regarding the warnings during the compilation, do not worry about it because it is normal, this is due to the lack of the 'OMPT Library', but it does not affect the proper working of the _FEAST Solver_.

### How can be used the _FEAST Solver_?

In the `StructuralMechanicsApplication` there is an example about how to use the _FEAST Solver_ as linear solver, as well as a specific scheme and strategy for solving this problem. In the following lines it is possible to see the declaration of them;

~~~c
 def Initialize(self):
        self.compute_model_part = self.GetComputeModelPart()

        self.eigensolver_settings = self.settings["eigensolver_settings"] 
        if self.eigensolver_settings["solver_type"].GetString() == "FEAST":
            self.linear_solver = ExternalSolversApplication.FEASTSolver(self.eigensolver_settings)
        else:
            raise Exception("solver_type is not yet implemented.")

        if self.settings["solution_type"].GetString() == "Dynamic":
            self.scheme = StructuralMechanicsApplication.EigensolverDynamicScheme()
        else:
            raise Exception("solution_type is not yet implemented.")

        self.builder_and_solver = KratosMultiphysics.ResidualBasedBlockBuilderAndSolver(self.linear_solver)

        self.solver = StructuralMechanicsApplication.EigensolverStrategy(
            self.compute_model_part,
            self.scheme,
            self.builder_and_solver)
~~~

### Solver Input Parameters

The typical input parameters are the following ones;

~~~c
"eigensolver_settings":{
	    "solver_type": "feast",
	    "print_feast_output": true,
	    "perform_stochastic_estimate": false,
	    "solve_eigenvalue_problem": true,
	    "lambda_min": 0.0,
	    "lambda_max": 2.5e3,
	    "search_dimension": 6
	},
~~~

`Lambda` states the range of frequencies in which the search is performed and search_dimension states the maximum number of required modal vibrations.  A bad combination of lambda ranges and required number of modal vibrations can lead to non convergence results.

### Printing Results

In the StructuralMechanicsApplication there is a process for of postprocessing eigenvalues. It animates the results and writtes all EigenValues into one file for easier postprocessing.

**PostprocessEigenvaluesProcess**

This process is written in C++ but can be called by adding the corresponding python process to the `list_other_processes` in the `ProjectParameters.json`

~~~c
    "list_other_processes" : [{
        "python_module"   : "postprocess_eigenvalues_process",
        "kratos_module"   : "KratosMultiphysics.StructuralMechanicsApplication",
        "help"                  : "This process postprocces the eigen values for GiD",
        "process_name"          : "PostProcessEigenvaluesProcess",
        "Parameters"            : { 
            "result_file_name" : "Structure",
            "result_file_format_use_ascii" : false,
            "computing_model_part_name"   : "computing_domain",
            "animation_steps"   :  20,
            "list_of_result_variables" : ["DISPLACEMENT"],
            "label_type" : "frequency"
        }
    }]
~~~
Certain Parameters can be chosen (but don't have to, the settings above are the defaults. If the defaults are to be used, simply omit the corresponding parameter):
- `result_file_name` : Name of the result file, will be followed by "_EigenResults"
- `result_file_format_use_ascii` : Usually the results are printed in binary format, this setting is only used for testing and debugging
- `computing_model_part_name`   : Name of the Computing Model Part that is used as input for the solver
- `animation_steps`   :  Number of steps used to animate the eigenvectors
- `list_of_result_variables` : Variables that are used for the computation of the eigen-solution. These are used for the animation. In Structural Analysis this is the `DISPLACEMENT`
- `label_type` : Output the results in either `angular_frequency` [rad/s] or `frequency` [Hz]

A documentation about how _FEAST solver _works internally is available, this file can be found in the following directory or [link](https://arxiv.org/abs/1203.4031):

_Kratos/applications/ExternalSolversApplication/custom_external_libraries/FEAST/3.0/doc_