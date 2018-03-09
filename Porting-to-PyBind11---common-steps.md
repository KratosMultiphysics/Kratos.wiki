# modifications in the CMakeLists.txt
Pybind11 comes with a module to help compilation. Such module should be included at the beginning of the CMakeLists.txt by adding:

    include(pybind11Tools)

other than that one needs to change

    add_library(KratosFluidDynamicsApplication SHARED  ......)

to

    pybind11_add_module(KratosFluidDynamicsApplication MODULE ............. )

# moving to module interface in pybind11
    The definition of new python modules is slightly different in pybind than in Boost.Python
the first change is that the python interfaces should be modified as in

https://github.com/KratosMultiphysics/Kratos/blob/eb4f48418e9b28e4a920fd1c524842ac42a84b44/applications/FluidDynamicsApplication/custom_python/add_custom_constitutive_laws_to_python.h

and 

https://github.com/KratosMultiphysics/Kratos/blob/eb4f48418e9b28e4a920fd1c524842ac42a84b44/applications/FluidDynamicsApplication/custom_python/add_custom_constitutive_laws_to_python.cpp

the changes include:
* removing includes of boost python
* using namespace boost::python ----> using namespace pybind11;
* adding the argument pybind11::module& m

aside of this the class interface is slightly changed:
* a new argument "m" (the module) has to be passed as first argument.
* "bases" is not any longer required. Only its template argument must remain, in the same position of what was there before.
* the noncopyable template argument should not be provided (everything is noncopyable unless specified) - if something is to me made copyable, a copy constructor should be provided to python
* init has to be made as a .def (even the firsto one)
* a Pointer definition should be explicitly provided **if the base class provides it**

for example:

    class_< Euler2DLaw, bases< ConstitutiveLaw >, boost::noncopyable >( "Euler2DLaw",  init<>() );

becomes

    class_< Euler2DLaw, Euler2DLaw::Pointer, ConstitutiveLaw >(m,"Euler2DLaw")
        .def(  init<>() );



## internal references in python
When references are to be used

     return_internal_reference<>() ---> return_value_policy::reference_internal

## using python lists
pybind list interface is similar to the one of boost::python, however the extraction of data from a list is slightly different

for example

     boost::python::extract<ShellCrossSection::Pointer>(seclist[i])

becomes

     pybind11::cast<ShellCrossSection::Pointer >( seclist[i] );



## staticmethod

definition of static methods is changed

     .def("AddToProperties", &TClassName::AddToProperties< Variable< TClassName >>).staticmethod("AddToProperties")

becomes

     .def_static("AddToProperties", &TClassName::AddToProperties< Variable< TClassName > >)
