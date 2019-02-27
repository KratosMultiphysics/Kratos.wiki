# Overview
This tutorial gives a brief but exhaustive overview about the integration of PyCOMPSs inside the Kratos environment in order to launch multiple cases of a problem at once.

# Content
* [What is PyCOMPSs?][what]
* [How to install PyCOMPSs?][how-to-install]
* [How can I use this library?][how-to-use]
	* [Problem definition][problem-def]
	* [Integration of PyCOMPSs][integration-pycompss]
		* [Task definition][task]
		* [Use and abuse of compss_wait_on][compss_wait_on]
		* [Running with PyCOMPSs][runcompss]
* [Important observations][observations]

[what]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#what-is-pycompss
[how-to-install]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#how-to-install-pycompss
[how-to-use]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#how-can-i-use-this-library
[problem-def]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#problem-definition
[integration-pycompss]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#integration-of-pycompss
[task]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#task-definition
[compss_wait_on]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#use-and-abuse-of-compss_wait_on
[runcompss]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#running-with-pycompss
[observations]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-run-multiple-cases-using-PyCOMPSs#important-observations

# What is PyCOMPSs?
COMP Superscalar [(COMPSs)](https://www.bsc.es/research-and-development/software-and-apps/software-list/comp-superscalar) is a framework developed at Barcelona Supercomputing Center ([BSC](https://www.bsc.es/)) whose aim is to ease the running of applications in distributed environments.
Exploiting this structure, the developer can program following the sequential programming paradigm and avoid considering parallelization, distribution, data distribution, etc.
PyCOMPSs is the python library required in order to use COMPSs in a python environment.

# How to install PyCOMPSs?
This part is temporarily left blank.

# How can I use this library?
The PyCOMPSs library can be used inside the python environment to run a distributed simulation, thus it allows to launch multiple simulations, as we will see.
Since the goal of this section is to describe how to implement COMPSs inside Kratos, we choose to solve a very simple [problem](https://github.com/KratosMultiphysics/Documentation/tree/a20cde4d4a7361675cef60fc5c36806181170a28/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs), like a two-dimensional Poisson equation.

Suppose you have to run many times the same simulation changing only few parameters between different scenarios. To avoid launching many times the same simulation, that can be highly time-consuming, we can launch all the simulations required together exploiting PyCOMPSs.

## Problem definition
Let's consider the stationary heat equation with a varying heat flux, a square two-dimensional domain and Dirichlet boundary conditions. Thus the problem reads as:

![diffusion-eq]

![boundary-cond] ,

where ![domain], ![forcing] and ![rand-variable-distribution], i.e. ![rand-variable-symbol] follows a beta distribution. The thermal diffusivity is ![thermal-diffusivity-value] for simplicity. The Quantity of Interest (QoI) we are interested about is the integral over the whole domain of the temperature, meaning:

![qoi] .

In this problem we have a heat flux that varies following a beta distribution, but it is also possible to define a list of values for the heat flux and at each iteration to consider that value.

We report [here](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/launch-multiple-simulations-pycompss.py) the python file containing the `SimulationScenario` (the `AnalysisStage` of the problem), the main and the functions needed to solve the problem.

We want to highlight that in the `SimulationScenario` class we added the `EvaluateQuantityOfInterest(self)` function with respect to the `AnalysisStage` base class. This function computes the QoI, given the results of the analysis. In addition, `ModifyInitialProperties(self)` introduces the modified property (`KratosMultiphysics.HEAT_FLUX`) into the problem.

## Integration of PyCOMPSs
We start now analyzing how PyCOMPSs is defined inside our code. First of all we observe the import statements:

~~~sh
from pycompss.api.task import task
from pycompss.api.api import compss_wait_on
from pycompss.api.parameter import *
~~~

We import:
* `task`: the attribute we give to each function we want to launch in distributed environment,
* `compss_wait_on`: the command that brings the return of a task back to our local machine (explained deeper later),
* `parameter`: all the parameter attributes, required for example to read the [project_parameters.json](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/problem_settings/project_parameters.json) file inside a task.

### Task definition
Each function that we want to run in distributed environment should be defined as a task. In our example we have two tasks:
~~~sh
@task(parameter_file_name=FILE_IN,returns=2)
def SerializeModelParameters_Task(parameter_file_name):
~~~
and
~~~sh
@task(returns=1)
def ExecuteInstance_Task(pickled_model,pickled_parameters,heat_flux_list,instance):
~~~

Many different attributes can be given to customize each task, in this tutorial we only describe the ones used in our problem. In a task definition we always have to define the number of returns of the task, e.g.
~~~sh
returns=2
~~~
denotes that the number of returns of the task will be two. And these two will be `pycompss.runtime.binding.Future` objects, always!
On the other hand,
~~~sh
parameter_file_name=FILE_IN
~~~
denotes that the string `parameter_file_name` is read-only.
For more parameter options we refer to the [COMPSs user manual](http://compss.bsc.es/releases/compss/latest/docs/COMPSs_User_Manual_App_Development.pdf), chapter 3 "Python Binding".

### Use and abuse of compss_wait_on
This command brings the `pycompss.runtime.binding.Future` back to its "real" nature, i.e. if in the task we compute `qoi` that is a float, and then we return this variable, `qoi` is a `pycompss.runtime.binding.Future`. Only the execution of the `compss_wait_on` command convert it from `pycompss.runtime.binding.Future` to `float`.
To clarify what we have just said, we report the following example, taken from our [problem](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/launch-multiple-simulations-pycompss.py).
From each task we return a single float number, whose type is, as we have seen above, `pycompss.runtime.binding.Future`. We append each of this values in the `qoi` list, and we print the type and the value of the first member of `qoi` before and after the call of `compss_wait_on`.

~~~sh
print(type(qoi[0]),qoi[0])
qoi = compss_wait_on(qoi)
print(type(qoi[0]),qoi[0])
~~~
gives
~~~sh
<class 'pycompss.runtime.binding.Future'> <pycompss.runtime.binding.Future object at 0x7f7f1ff766a0>
<class 'float'> 1.14
~~~
where `1.14` is just the value of the variable for the first instance.
Therefore it is clear the importance of this command for the visualization of the results.

On the other hand, we should not abuse of the `compss_wait_on` command. In fact, what this command does is synchronizing `qoi` with our local machine, thus it is a synchronization point and we should minimize its usage and locate it as in the and as possible in our code to fully exploit the distribution potential!

### Running with PyCOMPSs
The [reference problem](https://github.com/KratosMultiphysics/Documentation/tree/a20cde4d4a7361675cef60fc5c36806181170a28/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs) of this tutorial can be directly run without difficulties using python3:
~~~sh
python3 launch-multiple-simulations-pycompss.py
~~~

On the  other hand, to run with PyCOMPs the command is the following:
~~~sh
runcompss \
    --lang=python \
    --python-interpreter=python3 \
    --pythonpath=$TEST_DIR \
    $TEST_DIR/launch-multiple-simulations-pycompss.py
~~~

# Important observations
To launch simulation using PyCOMPSs we must always use the ABSOLUTE path referring to our [project_parameters.json](https://github.com/KratosMultiphysics/Documentation/blob/a20cde4d4a7361675cef60fc5c36806181170a28/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/launch-multiple-simulations-pycompss.py#L133) and [model_part.mdpa](https://github.com/KratosMultiphysics/Documentation/blob/c991e4411f7e238763fb498cdd55a791551ed3fa/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/problem_settings/project_parameters.json#L18) files.
Thus we should have in [here](https://github.com/KratosMultiphysics/Documentation/blob/a20cde4d4a7361675cef60fc5c36806181170a28/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/launch-multiple-simulations-pycompss.py#L133)
~~~sh
parameter_file_name = "/ABSOLUTE/PATH/TO/project_parameters.json"
~~~
and in [here](https://github.com/KratosMultiphysics/Documentation/blob/c991e4411f7e238763fb498cdd55a791551ed3fa/Wiki_files/How-to-run-multiple-cases-using-PyCOMPSs/problem_settings/project_parameters.json#L18)
~~~sh
"input_filename": "/ABSOLUTE/PATH/TO/model_part"
~~~

Another important observation is that not all Kratos objects can be used as PyCOMPSs inputs, e.g., `KratosMultiphysics.Model` and `KratosMultiphysics.Parameters` classes cannot. To overcome this issue, we exploit the `KratosMultiphysics.StreamSerializer` class, which can serialize all the Kratos classes, and this class can be used as input in a task. In our problem, the function taking care of the serialization is `SerializeModelParameters_Task(parameter_file_name)`.


[diffusion-eq]: https://latex.codecogs.com/svg.latex?\nabla\cdot(K\nabla~u)=\varepsilon~f\qquad~u\in\Omega
[boundary-cond]: https://latex.codecogs.com/svg.latex?u=0\qquad~u\in\partial(\Omega)
[domain]: https://latex.codecogs.com/svg.latex?\Omega=[0,1]^{2}
[rand-variable-distribution]:  https://latex.codecogs.com/svg.latex?\varepsilon\sim~Beta(2,6)
[qoi]:  https://latex.codecogs.com/svg.latex?QoI=\int_{\Omega}u(x,y)dx~dy
[forcing]:  https://latex.codecogs.com/svg.latex?f=-432(x^2+y^2-x-y)
[rand-variable-symbol]:  https://latex.codecogs.com/svg.latex?\varepsilon
[thermal-diffusivity-value]:  https://latex.codecogs.com/svg.latex?K=1
[temperature-symbol]: https://latex.codecogs.com/svg.latex?u