  
**KratosMultiphysics.FastTransferBetweenModelPartsProcess** = class FastTransferBetweenModelPartsProcess([Process](KratosMultiphysics.Process))

` `

Method resolution order:

    [FastTransferBetweenModelPartsProcess](KratosMultiphysics.FastTransferBetweenModelPartsProcess)
    [Process](KratosMultiphysics.Process)
    pybind11_builtins.pybind11_object
    [builtins.object](builtins.html#object)

* * *

Methods defined here:  

**__init__**(...)
    `__init__(*args, **kwargs)  
Overloaded function.  
  
1\. __init__(self: Kratos.FastTransferBetweenModelPartsProcess, arg0:
Kratos.ModelPart, arg1: Kratos.ModelPart) -> None  
  
2\. __init__(self: Kratos.FastTransferBetweenModelPartsProcess, arg0:
Kratos.ModelPart, arg1: Kratos.ModelPart, arg2:
Kratos::FastTransferBetweenModelPartsProcess::EntityTransfered) -> None  
  
3\. __init__(self: Kratos.FastTransferBetweenModelPartsProcess, arg0:
Kratos.ModelPart, arg1: Kratos.ModelPart, arg2:
Kratos::FastTransferBetweenModelPartsProcess::EntityTransfered, arg3:
Kratos.Flags) -> None  
  
4\. __init__(self: Kratos.FastTransferBetweenModelPartsProcess, arg0:
Kratos.ModelPart, arg1: Kratos.ModelPart, arg2:
Kratos::FastTransferBetweenModelPartsProcess::EntityTransfered, arg3:
Kratos.Flags, arg4: bool) -> None`

* * *

Data and other attributes defined here:  

**EntityTransfered** = <class 'Kratos.FastTransferBetweenModelPartsProcess.EntityTransfered'>    `Members:  
  
NODES  
  
ELEMENTS  
  
NODESANDELEMENTS  
  
CONDITIONS  
  
NODESANDCONDITIONS  
  
ALL`

* * *

Methods inherited from [Process](KratosMultiphysics.Process):  

**Execute**(...)
    `Execute(self: Kratos.Process) -> None`

**ExecuteAfterOutputStep**(...)
    `ExecuteAfterOutputStep(self: Kratos.Process) -> None`

**ExecuteBeforeOutputStep**(...)
    `ExecuteBeforeOutputStep(self: Kratos.Process) -> None`

**ExecuteBeforeSolutionLoop**(...)
    `ExecuteBeforeSolutionLoop(self: Kratos.Process) -> None`

**ExecuteFinalize**(...)
    `ExecuteFinalize(self: Kratos.Process) -> None`

**ExecuteFinalizeSolutionStep**(...)
    `ExecuteFinalizeSolutionStep(self: Kratos.Process) -> None`

**ExecuteInitialize**(...)
    `ExecuteInitialize(self: Kratos.Process) -> None`

**ExecuteInitializeSolutionStep**(...)
    `ExecuteInitializeSolutionStep(self: Kratos.Process) -> None`

**__repr__**(...)
    `__repr__(self: Kratos.Process) -> str`

* * *

Methods inherited from pybind11_builtins.pybind11_object:  

**__new__**(*args, **kwargs) from pybind11_builtins.pybind11_type
    `Create and return a new object. See help(type) for accurate signature.`

