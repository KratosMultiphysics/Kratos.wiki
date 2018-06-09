**KratosMultiphysics.Kernel** = class Kernel(pybind11_builtins.pybind11_object)

Method resolution order:

    [Kernel](KratosMultiphysics.Kernel)
    pybind11_builtins.pybind11_object
    [builtins.object](builtins.html#object)

* * *

Methods defined here:

**GetAllVariableNames**(...)
    GetAllVariableNames(self: Kratos.Kernel) -> str

**GetArrayVariable**(...)
    GetArrayVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<Kratos::array_1d<double, 3ul> >

**GetArrayVariableNames**(...)
    GetArrayVariableNames(self: Kratos.Kernel) -> str

**GetBoolVariable**(...)
    GetBoolVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<bool>

**GetBoolVariableNames**(...)
    GetBoolVariableNames(self: Kratos.Kernel) -> str

**GetConstitutiveLaw**(...)
    GetConstitutiveLaw(self: Kratos.Kernel, arg0: str) -> Kratos::ConstitutiveLaw

**GetDoubleVariable**(...)
    GetDoubleVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<double>

**GetDoubleVariableNames**(...)
    GetDoubleVariableNames(self: Kratos.Kernel) -> str

**GetFlag**(...)
    GetFlag(self: Kratos.Kernel, arg0: str) -> Kratos::Flags

**GetFlagsVariable**(...)
    GetFlagsVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<Kratos::Flags>

**GetFlagsVariableNames**(...)
    GetFlagsVariableNames(self: Kratos.Kernel) -> str

**GetIntVariable**(...)
    GetIntVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<int>

**GetIntVariableNames**(...)
    GetIntVariableNames(self: Kratos.Kernel) -> str

**GetMatrixVariable**(...)
    GetMatrixVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<boost::numeric::ublas::matrix<double, boost::numeric::ublas::basic_row_major<unsigned long, long>, boost::numeric::ublas::unbounded_array<double, std::allocator<double> > > >

**GetMatrixVariableNames**(...)
    GetMatrixVariableNames(self: Kratos.Kernel) -> str

**GetStringVariable**(...)
    GetStringVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<std::__cxx11::basic_string<char, std::char_traits<char>, std::allocator<char> > >

**GetStringVariableNames**(...)
    GetStringVariableNames(self: Kratos.Kernel) -> str

**GetUnsignedIntVariable**(...)
    GetUnsignedIntVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<unsigned int>

**GetUnsignedIntVariableNames**(...)
    GetUnsignedIntVariableNames(self: Kratos.Kernel) -> str

**GetVariableComponent**(...)
    GetVariableComponent(self: Kratos.Kernel, arg0: str) -> Kratos::VariableComponent<Kratos::VectorComponentAdaptor<Kratos::array_1d<double, 3ul> > >

**GetVariableComponentVariableNames**(...)
    GetVariableComponentVariableNames(self: Kratos.Kernel) -> str

**GetVectorVariable**(...)
    GetVectorVariable(self: Kratos.Kernel, arg0: str) -> Kratos::Variable<boost::numeric::ublas::vector<double, boost::numeric::ublas::unbounded_array<double, std::allocator<double> > > >

**GetVectorVariableNames**(...)
    GetVectorVariableNames(self: Kratos.Kernel) -> str

**HasArrayVariable**(...)
    HasArrayVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasBoolVariable**(...)
    HasBoolVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasConstitutiveLaw**(...)
    HasConstitutiveLaw(self: Kratos.Kernel, arg0: str) -> bool

**HasDoubleVariable**(...)
    HasDoubleVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasFlag**(...)
    HasFlag(self: Kratos.Kernel, arg0: str) -> bool

**HasFlagsVariable**(...)
    HasFlagsVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasIntVariable**(...)
    HasIntVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasMatrixVariable**(...)
    HasMatrixVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasStringVariable**(...)
    HasStringVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasUnsignedIntVariable**(...)
    HasUnsignedIntVariable(self: Kratos.Kernel, arg0: str) -> bool

**HasVariableComponent**(...)
    HasVariableComponent(self: Kratos.Kernel, arg0: str) -> bool

**HasVariableData**(...)
    HasVariableData(self: Kratos.Kernel, arg0: str) -> bool

**HasVectorVariable**(...)
    HasVectorVariable(self: Kratos.Kernel, arg0: str) -> bool

**ImportApplication**(...)
    ImportApplication(self: Kratos.Kernel, arg0: Kratos::KratosApplication) -> None

**Initialize**(...)
    Initialize(self: Kratos.Kernel) -> None

**InitializeApplication**(...)
    InitializeApplication(self: Kratos.Kernel, arg0: Kratos::KratosApplication) -> None

**IsImported**(...)
    IsImported(self: Kratos.Kernel, arg0: str) -> bool

**PrintAllVariables**(...)
    PrintAllVariables(self: Kratos.Kernel) -> None

**PrintArrayVariables**(...)
    PrintArrayVariables(self: Kratos.Kernel) -> None

**PrintBoolVariables**(...)
    PrintBoolVariables(self: Kratos.Kernel) -> None

**PrintDoubleVariables**(...)
    PrintDoubleVariables(self: Kratos.Kernel) -> None

**PrintFlagsVariables**(...)
    PrintFlagsVariables(self: Kratos.Kernel) -> None

**PrintIntVariables**(...)
    PrintIntVariables(self: Kratos.Kernel) -> None

**PrintMatrixVariables**(...)
    PrintMatrixVariables(self: Kratos.Kernel) -> None

**PrintStringVariables**(...)
    PrintStringVariables(self: Kratos.Kernel) -> None

**PrintUnsignedIntVariables**(...)
    PrintUnsignedIntVariables(self: Kratos.Kernel) -> None

**PrintVariableComponentVariables**(...)
    PrintVariableComponentVariables(self: Kratos.Kernel) -> None

**PrintVectorVariables**(...)
    PrintVectorVariables(self: Kratos.Kernel) -> None

**__init__**(...)
    __init__(self: Kratos.Kernel) -> None

**__repr__**(...)
    __repr__(self: Kratos.Kernel) -> str

* * *

Methods inherited from pybind11_builtins.pybind11_object:

**__new__**(*args, **kwargs) from pybind11_builtins.pybind11_type
    Create and return a new object. See help(type) for accurate signature.

