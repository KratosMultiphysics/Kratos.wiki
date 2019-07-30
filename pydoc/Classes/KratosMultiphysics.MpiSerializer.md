  
**KratosMultiphysics.MpiSerializer** = class
MpiSerializer([StreamSerializer](KratosMultiphysics.StreamSerializer))  
---  
`    `|   |

Method resolution order:

    [MpiSerializer](KratosMultiphysics.MpiSerializer)
    [StreamSerializer](KratosMultiphysics.StreamSerializer)
    [Serializer](KratosMultiphysics.Serializer)
    pybind11_builtins.pybind11_object
    [builtins.object](builtins.html#object)

* * *

Methods defined here:  

**__init__**(...)

    `__init__(*args, **kwargs)  
Overloaded  function.  
  
1. __init__(self: Kratos.MpiSerializer) -> None  
  
2. __init__(self: Kratos.MpiSerializer, arg0: str) -> None  
  
3. __init__(self: Kratos.MpiSerializer, arg0: Kratos::Serializer::TraceType) -> None  
  
4. __init__(self: Kratos.MpiSerializer, arg0: str, arg1: Kratos::Serializer::TraceType) -> None`

* * *

Methods inherited from [StreamSerializer](KratosMultiphysics.StreamSerializer):  

**__getstate__**(...)

    `__getstate__(self: Kratos.StreamSerializer) -> tuple`

**__setstate__**(...)

    `__setstate__(self: Kratos.StreamSerializer, arg0: tuple) -> None`

* * *

Methods inherited from [Serializer](KratosMultiphysics.Serializer):  

**Load**(...)

    `Load(*args, **kwargs)  
Overloaded  function.  
  
1. Load(self: Kratos.Serializer, arg0: str, arg1: Kratos.ModelPart) -> None  
  
2. Load(self: Kratos.Serializer, arg0: str, arg1: Kratos::Parameters) -> None  
  
3. Load(self: Kratos.Serializer, arg0: str, arg1: Kratos.Model) -> None`

**Print**(...)

    `Print(self: Kratos.Serializer) -> None`

**Save**(...)

    `Save(*args, **kwargs)  
Overloaded  function.  
  
1. Save(self: Kratos.Serializer, arg0: str, arg1: Kratos.ModelPart) -> None  
  
2. Save(self: Kratos.Serializer, arg0: str, arg1: Kratos::Parameters) -> None  
  
3. Save(self: Kratos.Serializer, arg0: str, arg1: Kratos.Model) -> None`

* * *

Static methods inherited from pybind11_builtins.pybind11_object:  

**__new__**(*args, **kwargs) from pybind11_builtins.pybind11_type

    ` Create and return a new object.  See help(type) for accurate signature.`

