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
	    "solver_type": "FEAST",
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

In the StructuralMechanicsApplication there are two possibilities of postprocessing.

**EigenvectorToSolutionStepVariableTransferUtility**

This utility is written in C++ but can be called through the main script of python using the following command lines: 

~~~c
eigen_utility = KratosStructural.EigenvectorToSolutionStepVariableTransferUtility()
~~~

An example in python could be;
~~~c
eigen_values = [ev for ev in main_model_part.ProcessInfo[KratosStructural.EIGENVALUE_VECTOR]]
print ("The Eigen Values are:")
print (eigen_values)
eigen_utility = KratosStructural.EigenvectorToSolutionStepVariableTransferUtility()
for step in range(len(eigen_values)):
    main_model_part.ProcessInfo[KratosMultiphysics.TIME] = float(step+1)
    eigen_utility.Transfer(main_model_part,step,0)
    gid_output.PrintOutput()
~~~
Using this utility it is possible to obtain a vibrational mode in each step.

Also there is a process for animating the vibration modes that can be found in the following file inside of the `StructuralMechanicsApplication`

**PostProcessEigenvaluesProcess**

For using this process previously it is necessary to declare the following line in the main script for adding processes to the list of processes;

~~~c
list_of_processes += process_factory.KratosProcessFactory(SolidModel).ConstructListOfProcesses( ProjectParameters["post_eigen_values"] )
~~~

and the corresponding output_configuration in the `.json` parameters;

~~~c
    "post_eigen_values" : [{
        "python_module"   : "postprocess_eigenvalues_process",
        "kratos_module" : "KratosMultiphysics.StructuralMechanicsApplication",
        "help"                  : "This process postprocces the eigen values in GiD",
        "process_name"          : "PostProcessEigenvaluesProcess",
        "Parameters"            : {
                "model_part_name"   : "Structure",
                "dof_variable_name" : "DISPLACEMENT",
                "animation_steps"   :  10
        }
    }]
~~~

Using this process  a `.post.bin` for each vibrational mode is obtained.

A documentation about how _FEAST solver _works internally is available, this file can be found in the following directory or [link](https://arxiv.org/abs/1203.4031):

_Kratos/applications/ExternalSolversApplication/custom_external_libraries/FEAST/3.0/doc_