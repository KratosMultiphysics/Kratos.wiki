**KratosMultiphysics.VariableUtils** = class VariableUtils(pybind11_builtins.pybind11_object)

Method resolution order:

    [VariableUtils](KratosMultiphysics.VariableUtils)
    pybind11_builtins.pybind11_object
    [builtins.object](builtins.html#object)

* * *

Methods defined here:

**AddDof**(...)
    AddDof(*args, **kwargs)  
Overloaded function.

1. AddDof(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1:
Kratos.ModelPart) -> None

2. AddDof(self: Kratos.VariableUtils, arg0: Kratos.Array1DComponentVariable,
arg1: Kratos.ModelPart) -> None

3. AddDof(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1:
Kratos.DoubleVariable, arg2: Kratos.ModelPart) -> None

4. AddDof(self: Kratos.VariableUtils, arg0: Kratos.Array1DComponentVariable,
arg1: Kratos.Array1DComponentVariable, arg2: Kratos.ModelPart) -> None

**ApplyFixity**(...)
    ApplyFixity(*args, **kwargs)  
Overloaded function.

1. ApplyFixity(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1:
bool, arg2: Kratos.NodesArray) -> None

2. ApplyFixity(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: bool, arg2: Kratos.NodesArray) -> None

**ApplyVector**(...)
    ApplyVector(*args, **kwargs)  
Overloaded function.

1. ApplyVector(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1:
Kratos.Vector, arg2: Kratos.NodesArray) -> None

2. ApplyVector(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: Kratos.Vector, arg2: Kratos.NodesArray)
-> None

**CheckDofs**(...)
    CheckDofs(self: Kratos.VariableUtils, arg0: Kratos.ModelPart) -> bool

**CheckVariableKeys**(...)
    CheckVariableKeys(self: Kratos.VariableUtils) -> bool

**CopyModelPartElementalVar**(...)
    CopyModelPartElementalVar(*args, **kwargs)  
Overloaded function.

1. CopyModelPartElementalVar(self: Kratos.VariableUtils, arg0:
Kratos.BoolVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart) -> None

2. CopyModelPartElementalVar(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart) -> None

3. CopyModelPartElementalVar(self: Kratos.VariableUtils, arg0:
Kratos.Array1DVariable3, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart) ->
None

4. CopyModelPartElementalVar(self: Kratos.VariableUtils, arg0:
Kratos.VectorVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart) -> None

5. CopyModelPartElementalVar(self: Kratos.VariableUtils, arg0:
Kratos.MatrixVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart) -> None

**CopyModelPartNodalVar**(...)
    CopyModelPartNodalVar(*args, **kwargs)  
Overloaded function.

1. CopyModelPartNodalVar(self: Kratos.VariableUtils, arg0:
Kratos.BoolVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart, arg3:
int) -> None

2. CopyModelPartNodalVar(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart, arg3:
int) -> None

3. CopyModelPartNodalVar(self: Kratos.VariableUtils, arg0:
Kratos.Array1DVariable3, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart, arg3:
int) -> None

4. CopyModelPartNodalVar(self: Kratos.VariableUtils, arg0:
Kratos.VectorVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart, arg3:
int) -> None

5. CopyModelPartNodalVar(self: Kratos.VariableUtils, arg0:
Kratos.MatrixVariable, arg1: Kratos.ModelPart, arg2: Kratos.ModelPart, arg3:
int) -> None

**CopyScalarVar**(...)
    CopyScalarVar(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1: Kratos.DoubleVariable, arg2: Kratos.NodesArray) -> None

**CopyVectorVar**(...)
    CopyVectorVar(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.Array1DVariable3, arg2: Kratos.NodesArray) -> None

**SaveScalarNonHistoricalVar**(...)
    SaveScalarNonHistoricalVar(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1: Kratos.DoubleVariable, arg2: Kratos.NodesArray) -> None

**SaveScalarVar**(...)
    SaveScalarVar(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1: Kratos.DoubleVariable, arg2: Kratos.NodesArray) -> None

**SaveVectorNonHistoricalVar**(...)
    SaveVectorNonHistoricalVar(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.Array1DVariable3, arg2: Kratos.NodesArray) -> None

**SaveVectorVar**(...)
    SaveVectorVar(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.Array1DVariable3, arg2: Kratos.NodesArray) -> None

**SelectNodeList**(...)
    SelectNodeList(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1: float, arg2: Kratos.NodesArray) -> Kratos.NodesArray

**SetFlag**(...)
    SetFlag(*args, **kwargs)  
Overloaded function.

1. SetFlag(self: Kratos.VariableUtils, arg0: Kratos.Flags, arg1: bool, arg2:
Kratos.NodesArray) -> None

2. SetFlag(self: Kratos.VariableUtils, arg0: Kratos.Flags, arg1: bool, arg2:
Kratos.ConditionsArray) -> None

3. SetFlag(self: Kratos.VariableUtils, arg0: Kratos.Flags, arg1: bool, arg2:
Kratos.ElementsArray) -> None

**SetNonHistoricalScalarVar**(...)
    SetNonHistoricalScalarVar(*args, **kwargs)  
Overloaded function.

1. SetNonHistoricalScalarVar(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: float, arg2: Kratos.NodesArray) -> None

2. SetNonHistoricalScalarVar(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: float, arg2: Kratos.NodesArray) -> None

**SetNonHistoricalVariable**(...)
    SetNonHistoricalVariable(*args, **kwargs)  
Overloaded function.

1. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.BoolVariable, arg1: bool, arg2: Kratos.NodesArray) -> None

2. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: float, arg2: Kratos.NodesArray) -> None

3. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DVariable3, arg1: Kratos.Array3, arg2: Kratos.NodesArray) -> None

4. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.VectorVariable, arg1: Kratos.Vector, arg2: Kratos.NodesArray) -> None

5. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.MatrixVariable, arg1: Kratos.Matrix, arg2: Kratos.NodesArray) -> None

6. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.BoolVariable, arg1: bool, arg2: Kratos.ConditionsArray) -> None

7. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: float, arg2: Kratos.ConditionsArray) -> None

8. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DVariable3, arg1: Kratos.Array3, arg2: Kratos.ConditionsArray) ->
None

9. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.VectorVariable, arg1: Kratos.Vector, arg2: Kratos.ConditionsArray) ->
None

10. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.MatrixVariable, arg1: Kratos.Matrix, arg2: Kratos.ConditionsArray) ->
None

11. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.BoolVariable, arg1: bool, arg2: Kratos.ElementsArray) -> None

12. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: float, arg2: Kratos.ElementsArray) -> None

13. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DVariable3, arg1: Kratos.Array3, arg2: Kratos.ElementsArray) ->
None

14. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.VectorVariable, arg1: Kratos.Vector, arg2: Kratos.ElementsArray) ->
None

15. SetNonHistoricalVariable(self: Kratos.VariableUtils, arg0:
Kratos.MatrixVariable, arg1: Kratos.Matrix, arg2: Kratos.ElementsArray) ->
None

**SetNonHistoricalVectorVar**(...)
    SetNonHistoricalVectorVar(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.Array3, arg2: Kratos.NodesArray) -> None

**SetScalarVar**(...)
    SetScalarVar(*args, **kwargs)  
Overloaded function.

1. SetScalarVar(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1:
float, arg2: Kratos.NodesArray) -> None

2. SetScalarVar(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: float, arg2: Kratos.NodesArray) -> None

**SetToZero_ScalarVar**(...)
    SetToZero_ScalarVar(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1: Kratos.NodesArray) -> None

**SetToZero_VectorVar**(...)
    SetToZero_VectorVar(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.NodesArray) -> None

**SetVariable**(...)
    SetVariable(*args, **kwargs)  
Overloaded function.

1. SetVariable(self: Kratos.VariableUtils, arg0: Kratos.BoolVariable, arg1:
bool, arg2: Kratos.NodesArray) -> None

2. SetVariable(self: Kratos.VariableUtils, arg0: Kratos.DoubleVariable, arg1:
float, arg2: Kratos.NodesArray) -> None

3. SetVariable(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3,
arg1: Kratos.Array3, arg2: Kratos.NodesArray) -> None

4. SetVariable(self: Kratos.VariableUtils, arg0: Kratos.VectorVariable, arg1:
Kratos.Vector, arg2: Kratos.NodesArray) -> None

5. SetVariable(self: Kratos.VariableUtils, arg0: Kratos.MatrixVariable, arg1:
Kratos.Matrix, arg2: Kratos.NodesArray) -> None

**SetVectorVar**(...)
    SetVectorVar(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.Array3, arg2: Kratos.NodesArray) -> None

**SumConditionScalarVariable**(...)
    SumConditionScalarVariable(*args, **kwargs)  
Overloaded function.

1. SumConditionScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: Kratos.ModelPart) -> float

2. SumConditionScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: Kratos.ModelPart) -> float

**SumConditionVectorVariable**(...)
    SumConditionVectorVariable(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.ModelPart) -> Kratos.Array3

**SumElementScalarVariable**(...)
    SumElementScalarVariable(*args, **kwargs)  
Overloaded function.

1. SumElementScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: Kratos.ModelPart) -> float

2. SumElementScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: Kratos.ModelPart) -> float

**SumElementVectorVariable**(...)
    SumElementVectorVariable(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.ModelPart) -> Kratos.Array3

**SumHistoricalNodeScalarVariable**(...)
    SumHistoricalNodeScalarVariable(*args, **kwargs)  
Overloaded function.

1. SumHistoricalNodeScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: Kratos.ModelPart, arg2: int) -> float

2. SumHistoricalNodeScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: Kratos.ModelPart, arg2: int) -> float

**SumHistoricalNodeVectorVariable**(...)
    SumHistoricalNodeVectorVariable(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.ModelPart, arg2: int) -> Kratos.Array3

**SumNonHistoricalNodeScalarVariable**(...)
    SumNonHistoricalNodeScalarVariable(*args, **kwargs)  
Overloaded function.

1. SumNonHistoricalNodeScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.DoubleVariable, arg1: Kratos.ModelPart) -> float

2. SumNonHistoricalNodeScalarVariable(self: Kratos.VariableUtils, arg0:
Kratos.Array1DComponentVariable, arg1: Kratos.ModelPart) -> float

**SumNonHistoricalNodeVectorVariable**(...)
    SumNonHistoricalNodeVectorVariable(self: Kratos.VariableUtils, arg0: Kratos.Array1DVariable3, arg1: Kratos.ModelPart) -> Kratos.Array3

**__init__**(...)
    __init__(self: Kratos.VariableUtils) -> None

* * *

Methods inherited from pybind11_builtins.pybind11_object:

**__new__**(*args, **kwargs) from pybind11_builtins.pybind11_type
    Create and return a new object. See help(type) for accurate signature.

