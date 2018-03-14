# Modifications in the CMakeLists.txt
*Pybind11* comes with a module to help compilation. Such module should be included at the beginning of the CMakeLists.txt by adding:

    include(pybind11Tools)

other than that one needs to change

    add_library(KratosFluidDynamicsApplication SHARED  ......)

to

    pybind11_add_module(KratosFluidDynamicsApplication MODULE ............. )

# Moving to module interface in pybind11
The definition of new python modules is slightly different in *Pybind* than in *Boost*. Python
the first change is that the python interfaces should be modified as in

![Change 1](https://raw.githubusercontent.com/KratosMultiphysics/Documentation/master/Wiki_files/Porting-to-PyBind11---common-steps/change1.png)

[Link](https://github.com/KratosMultiphysics/Kratos/blob/eb4f48418e9b28e4a920fd1c524842ac42a84b44/applications/FluidDynamicsApplication/custom_python/add_custom_constitutive_laws_to_python.h)

and 

![Change 2](https://raw.githubusercontent.com/KratosMultiphysics/Documentation/master/Wiki_files/Porting-to-PyBind11---common-steps/change2.png)

[Link](https://github.com/KratosMultiphysics/Kratos/blob/eb4f48418e9b28e4a920fd1c524842ac42a84b44/applications/FluidDynamicsApplication/custom_python/add_custom_constitutive_laws_to_python.cpp)

The changes include:
* Removing includes of *Boost* python
* `using namespace boost::python` ----> `using namespace pybind11`;
* Adding the argument `pybind11::module& m`

Aside of this the class interface is slightly changed:
* A new argument `m` (the module) has to be passed as first argument.
* `bases` is not any longer required. Only its template argument must remain, in the same position of what was there before.
* The `noncopyable` template argument should not be provided (everything is `noncopyable` unless specified) - if something is to me made copyable, a copy constructor should be provided to python
* `init` has to be made as a .def (even the `firsto` one)
* a Pointer definition should be explicitly provided **if the base class provides it**

for example:

    class_< Euler2DLaw, bases< ConstitutiveLaw >, boost::noncopyable >( "Euler2DLaw",  init<>() );

becomes

    class_< Euler2DLaw, Euler2DLaw::Pointer, ConstitutiveLaw >(m,"Euler2DLaw")
        .def(  init<>() );

One last important remark is to update the CMakeLists.txt

![Change 3](https://github.com/KratosMultiphysics/Documentation/blob/master/Wiki_files/Porting-to-PyBind11---common-steps/change_3.png?raw=true)

## Internal references in python
When references are to be used

     return_internal_reference<>() ---> return_value_policy::reference_internal

## Using python lists
*Pybind* list interface is similar to the one of `boost::python`, however the extraction of data from a list is slightly different

For example:

     boost::python::extract<ShellCrossSection::Pointer>(seclist[i])

Becomes:

     pybind11::cast<ShellCrossSection::Pointer >( seclist[i] );

## `staticmethod`

Definition of static methods is changed

     .def("AddToProperties", &TClassName::AddToProperties< Variable< TClassName >>).staticmethod("AddToProperties")

Becomes

     .def_static("AddToProperties", &TClassName::AddToProperties< Variable< TClassName > >)

## self_ns::str

This construct no longer exists in pybind11. Its previous use was to print a stringified version of your class. In pybind you must provide it yourself by defining the __str__ function 

```C++
.def(self_ns::str(self))
```

beecomes 

```C++
.def("__str__", &Class::ToStrFunction)
```