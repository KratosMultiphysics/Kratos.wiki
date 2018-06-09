**KratosMultiphysics.PointLocation** = class PointLocation(pybind11_builtins.pybind11_object)

Method resolution order:

    [PointLocation](KratosMultiphysics.PointLocation)
    pybind11_builtins.pybind11_object
    [builtins.object](builtins.html#object)

* * *

Methods defined here:

**Find**(...)
    Find(self: Kratos.PointLocation, arg0: Kratos.Vector, arg1: Kratos.Vector) -> int

**Find2D**(...)
    Find2D(self: Kratos.PointLocation, arg0: float, arg1: float, arg2: Kratos.Vector) -> int

**Find3D**(...)
    Find3D(self: Kratos.PointLocation, arg0: float, arg1: float, arg2: float, arg3: Kratos.Vector) -> int

**ReturnCustomPointData_scalar**(...)
    ReturnCustomPointData_scalar(self: Kratos.PointLocation, arg0: int, arg1: Kratos.Vector, arg2: Kratos.DoubleVariable) -> float

**ReturnCustomPointData_vector**(...)
    ReturnCustomPointData_vector(self: Kratos.PointLocation, arg0: int, arg1: Kratos.Vector, arg2: Kratos.Array1DVariable3) -> Kratos.Array3

**ReturnDefaultPointData_scalar**(...)
    ReturnDefaultPointData_scalar(self: Kratos.PointLocation, arg0: Kratos.DoubleVariable) -> float

**ReturnDefaultPointData_vector**(...)
    ReturnDefaultPointData_vector(self: Kratos.PointLocation, arg0: Kratos.Array1DVariable3) -> Kratos.Array3

**__init__**(...)
    __init__(self: Kratos.PointLocation, arg0: Kratos.ModelPart) -> None

**found**(...)
    found(self: Kratos.PointLocation) -> bool

* * *

Methods inherited from pybind11_builtins.pybind11_object:

**__new__**(*args, **kwargs) from pybind11_builtins.pybind11_type
    Create and return a new object. See help(type) for accurate signature.

