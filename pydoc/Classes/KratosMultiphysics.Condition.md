**KratosMultiphysics.Condition** = class Condition([GeometricalObject](KratosMultiphysics.GeometricalObject), [Flags](KratosMultiphysics.Flags))

Method resolution order:

    [Condition](KratosMultiphysics.Condition)
    [GeometricalObject](KratosMultiphysics.GeometricalObject)
    [IndexedObject](KratosMultiphysics.IndexedObject)
    [Flags](KratosMultiphysics.Flags)
    pybind11_builtins.pybind11_object
    [builtins.object](builtins.html#object)

* * *

Methods defined here:

**CalculateLocalSystem**(...)
    CalculateLocalSystem(self: Kratos.Condition, arg0: Kratos.Matrix, arg1: Kratos.Vector, arg2: Kratos::ProcessInfo) -> None

**GetArea**(...)
    GetArea(self: Kratos.Condition) -> float

**GetNode**(...)
    GetNode(self: Kratos.Condition, arg0: int) -> Kratos.Node

**GetNodes**(...)
    GetNodes(self: Kratos.Condition) -> list

**GetNormal**(...)
    GetNormal(*args, **kwargs)  
Overloaded function.

1. GetNormal(self: Kratos.Condition, arg0: Kratos.Array3) -> Kratos.Array3

2. GetNormal(self: Kratos.Condition) -> Kratos.Array3

**GetValue**(...)
    GetValue(*args, **kwargs)  
Overloaded function.

1. GetValue(self: Kratos.Condition, arg0: Kratos.Array1DVariable3) ->
Kratos.Array3

2. GetValue(self: Kratos.Condition, arg0: Kratos.VectorVariable) ->
Kratos.Vector

3. GetValue(self: Kratos.Condition, arg0: Kratos.IntegerVectorVariable) ->
boost::numeric::ublas::vector<int, boost::numeric::ublas::unbounded_array<int,
std::allocator<int> > >

4. GetValue(self: Kratos.Condition, arg0: Kratos.MatrixVariable) ->
Kratos.Matrix

5. GetValue(self: Kratos.Condition, arg0: Kratos.IntegerVariable) -> int

6. GetValue(self: Kratos.Condition, arg0: Kratos.DoubleVariable) -> float

7. GetValue(self: Kratos.Condition, arg0: Kratos.BoolVariable) -> bool

**GetValuesOnIntegrationPoints**(...)
    GetValuesOnIntegrationPoints(*args, **kwargs)  
Overloaded function.

1. GetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.DoubleVariable, arg1: Kratos::ProcessInfo) -> list

2. GetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.Array1DVariable3, arg1: Kratos::ProcessInfo) -> list

3. GetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.VectorVariable, arg1: Kratos::ProcessInfo) -> list

4. GetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.MatrixVariable, arg1: Kratos::ProcessInfo) -> list

**Has**(...)
    Has(*args, **kwargs)  
Overloaded function.

1. Has(self: Kratos.Condition, arg0: Kratos.Array1DVariable3) -> bool

2. Has(self: Kratos.Condition, arg0: Kratos.VectorVariable) -> bool

3. Has(self: Kratos.Condition, arg0: Kratos.IntegerVectorVariable) -> bool

4. Has(self: Kratos.Condition, arg0: Kratos.MatrixVariable) -> bool

5. Has(self: Kratos.Condition, arg0: Kratos.IntegerVariable) -> bool

6. Has(self: Kratos.Condition, arg0: Kratos.DoubleVariable) -> bool

7. Has(self: Kratos.Condition, arg0: Kratos.BoolVariable) -> bool

**Info**(...)
    Info(self: Kratos.Condition) -> str

**Initialize**(...)
    Initialize(self: Kratos.Condition) -> None

**SetValue**(...)
    SetValue(*args, **kwargs)  
Overloaded function.

1. SetValue(self: Kratos.Condition, arg0: Kratos.Array1DVariable3, arg1:
Kratos.Array3) -> None

2. SetValue(self: Kratos.Condition, arg0: Kratos.Array1DVariable3, arg1:
Kratos.Vector) -> None

3. SetValue(self: Kratos.Condition, arg0: Kratos.VectorVariable, arg1:
Kratos.Vector) -> None

4. SetValue(self: Kratos.Condition, arg0: Kratos.IntegerVectorVariable, arg1:
boost::numeric::ublas::vector<int, boost::numeric::ublas::unbounded_array<int,
std::allocator<int> > >) -> None

5. SetValue(self: Kratos.Condition, arg0: Kratos.MatrixVariable, arg1:
Kratos.Matrix) -> None

6. SetValue(self: Kratos.Condition, arg0: Kratos.IntegerVariable, arg1: int)
-> None

7. SetValue(self: Kratos.Condition, arg0: Kratos.DoubleVariable, arg1: float)
-> None

8. SetValue(self: Kratos.Condition, arg0: Kratos.BoolVariable, arg1: bool) ->
None

**SetValuesOnIntegrationPoints**(...)
    SetValuesOnIntegrationPoints(*args, **kwargs)  
Overloaded function.

1. SetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.VectorVariable, arg1: list, arg2: int, arg3: Kratos::ProcessInfo) ->
None

2. SetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.DoubleVariable, arg1: List[float], arg2: Kratos::ProcessInfo) -> None

3. SetValuesOnIntegrationPoints(self: Kratos.Condition, arg0:
Kratos.Array1DVariable3, arg1: list, arg2: Kratos::ProcessInfo) -> None

**__getitem__**(...)
    __getitem__(*args, **kwargs)  
Overloaded function.

1. __getitem__(self: Kratos.Condition, arg0: Kratos.Array1DVariable3) ->
Kratos.Array3

2. __getitem__(self: Kratos.Condition, arg0: Kratos.VectorVariable) ->
Kratos.Vector

3. __getitem__(self: Kratos.Condition, arg0: Kratos.IntegerVectorVariable) ->
boost::numeric::ublas::vector<int, boost::numeric::ublas::unbounded_array<int,
std::allocator<int> > >

4. __getitem__(self: Kratos.Condition, arg0: Kratos.MatrixVariable) ->
Kratos.Matrix

5. __getitem__(self: Kratos.Condition, arg0: Kratos.IntegerVariable) -> int

6. __getitem__(self: Kratos.Condition, arg0: Kratos.DoubleVariable) -> float

7. __getitem__(self: Kratos.Condition, arg0: Kratos.BoolVariable) -> bool

**__init__**(...)
    __init__(self: Kratos.Condition, arg0: int) -> None

**__repr__**(...)
    __repr__(self: Kratos.Condition) -> str

**__setitem__**(...)
    __setitem__(*args, **kwargs)  
Overloaded function.

1. __setitem__(self: Kratos.Condition, arg0: Kratos.Array1DVariable3, arg1:
Kratos.Array3) -> None

2. __setitem__(self: Kratos.Condition, arg0: Kratos.VectorVariable, arg1:
Kratos.Vector) -> None

3. __setitem__(self: Kratos.Condition, arg0: Kratos.IntegerVectorVariable,
arg1: boost::numeric::ublas::vector<int,
boost::numeric::ublas::unbounded_array<int, std::allocator<int> > >) -> None

4. __setitem__(self: Kratos.Condition, arg0: Kratos.MatrixVariable, arg1:
Kratos.Matrix) -> None

5. __setitem__(self: Kratos.Condition, arg0: Kratos.IntegerVariable, arg1:
int) -> None

6. __setitem__(self: Kratos.Condition, arg0: Kratos.DoubleVariable, arg1:
float) -> None

7. __setitem__(self: Kratos.Condition, arg0: Kratos.BoolVariable, arg1: bool)
-> None

* * *

Data descriptors defined here:

**Properties**

* * *

Data descriptors inherited from [IndexedObject](KratosMultiphysics.IndexedObject):

**Id**

* * *

Methods inherited from [Flags](KratosMultiphysics.Flags):

**Clear**(...)
    Clear(self: Kratos.Flags) -> None

**Flip**(...)
    Flip(self: Kratos.Flags, arg0: Kratos.Flags) -> None

**Is**(...)
    Is(self: Kratos.Flags, arg0: Kratos.Flags) -> bool

**IsDefined**(...)
    IsDefined(self: Kratos.Flags, arg0: Kratos.Flags) -> bool

**IsNot**(...)
    IsNot(self: Kratos.Flags, arg0: Kratos.Flags) -> bool

**IsNotDefined**(...)
    IsNotDefined(self: Kratos.Flags, arg0: Kratos.Flags) -> bool

**Reset**(...)
    Reset(self: Kratos.Flags, arg0: Kratos.Flags) -> None

**Set**(...)
    Set(*args, **kwargs)  
Overloaded function.

1. Set(self: Kratos.Flags, arg0: Kratos.Flags) -> None

2. Set(self: Kratos.Flags, arg0: Kratos.Flags, arg1: bool) -> None

**__and__**(...)
    __and__(self: Kratos.Flags, arg0: Kratos.Flags) -> Kratos.Flags

**__or__**(...)
    __or__(self: Kratos.Flags, arg0: Kratos.Flags) -> Kratos.Flags

* * *

Methods inherited from pybind11_builtins.pybind11_object:

**__new__**(*args, **kwargs) from pybind11_builtins.pybind11_type
    Create and return a new object. See help(type) for accurate signature.

