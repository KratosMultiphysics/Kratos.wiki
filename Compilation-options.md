# Contents
* [General](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#general)
* [Compilation Performance](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#compilation-performance)
* [Parallelism](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#parallelism)
* [External Libraries](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#external-libraries)
  * [Feast](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#feast)
  * [Metis](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#metis)
  * [Trilinos](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#trilinos)
* [Application Specifics](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#application-specifics)
  * [Meshing Application](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#meshing-application)
  * [Eigen Application](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#eigen-application)
  * [Iga Application](https://github.com/KratosMultiphysics/Kratos/wiki/Compilation-options#iga-application)

## General

`-DCMAKE_C_COMPILER=String`

Path to the C compiler. Overrides `CC` environment variable

`-DCMAKE_CXX_COMPILER=String`

Path to the C++ compiler. Overrides `CXX` environment variable

`-DCMAKE_INSTALL_PREFIX=String`

Install path for Kratos. If not set the installation will be done in `bin/[os]/[build_type]`

`-DCMAKE_C_FLAGS=String`

User defined flags for the C compiler.

`-DCMAKE_CXX_FLAGS=String`

User defined flags for the C++ compiler. 

`-DBOOST_ROOT=String`

Root directory for boost.

`-DPYTHON_EXECUTABLE=String`

Python executable to be used. It is recommended to set this option if more than one version of python is present in the system (For example while using ubuntu)

`-DINSTALL_PYTHON_USING_LINKS=ON/OFF`

Enables or Disables(default) the creation of links to the source python files instead of copying them during the installation. Useful while developing code. Does not work on windows.

`-DINSTALL_RUNKRATOS=ON/OFF`

Enables(Default) or Disables the compilation of the embedded python interpreter (aka Runkratos).

## Compilation Performance
`-DUSE_COTIRE=ON/OFF`

Enables or Disables(default) the use of [cotire](https://github.com/sakra/cotire) to speedup compilation by using unitary builds.
Please notice that enabling this options can greatly increase the amount of memory needed to compile some targets, specially if combined with -jx.

In order to install and compile with this switch please use:
```shell
cmake --build "${KRATOS_BUILD}/${KRATOS_BUILD_TYPE}" --target all_unity -- -j1
cmake --build "${KRATOS_BUILD}/${KRATOS_BUILD_TYPE}" --target install/fast -- -j1 
```

Instead of the regular install target.

## Parallelism
`-DUSE_MPI=ON/OFF`

Enables or Disables(default) the modules and code for mpi. This option is needed if you want to compile Trilinos, Metis, etc...

## External libraries
### Feast
`-DINCLUDE_FEAST`

Enables or Disables(default) the use of FEAST

### Metis

`DUSE_METIS_5=ON/OFF`

Specifies if the metis version is 5 or greater (OFF by default).

`-DMETIS_ROOT_DIR=String`

Root directory for Metis library

### Trilinos

`-DTRILINOS_ROOT=String`

Root directory for Trilinos library.

`-DTRILINOS_INCLUDE_DIR=String`

Alternative to `TRILINOS_ROOT`. Path to trilinos include dir.

`-DTRILINOS_LIBRARY_DIR=String`

Alternative to `TRILINOS_ROOT`. Path to trilinos library dir.

#### TRILINOS_PREFIX

`-DTRILINOS_PREFIX=String`
Indicates the prefix of the trilinos libraries in case they have:
```
libepetra.so          -> No prefix
libtrilinos_epetra.so -> -DTRILINOS_PREFIX="trilinos_"
```

## Application specifics
### Meshing Application
`-DINCLUDE_MMG=ON/OFF`

Enables or Disables(default) support for [MMG](https://github.com/MmgTools/mmg)

`-DMMG_INCLUDE_DIR=String`

Path to the MMG library include dir

`-DMMG2D_INCLUDE_DIR=String`

Path to the MMG2D sublibrary include dir (usually `MMG_INCLUDE_DIR/include/mmg/mmg2d`)

`-DMMG3D_INCLUDE_DIR=String`

Path to the MMG3D sublibrary include dir (usually `MMG_INCLUDE_DIR/include/mmg/mmg3d`)

`-DMMGS_INCLUDE_DIR=String`

Path to the MMGS sublibrary include dir (usually `MMG_INCLUDE_DIR/include/mmg/mmgs`)

`-DMMG_LIBRARY=String`

Path to the MMG library `libmmg`

`-DMMG2D_LIBRARY=String`

Path to the MMG3D library `libmmg2d`

`-DMMG3D_LIBRARY=String`

Path to the MMG3D library `libmmg3d`

`-DMMGS_LIBRARY=String`

Path to the MMGS library `libmmgs`

### Eigen application
`-DUSE_EIGEN_MKL=ON/OFF`

Switch to include support for MKL

`-DEIGEN_ROOT=="Path"`

Root directory for [Eigen](https://bitbucket.org/eigen/eigen/src/default/) library

### Iga Application
`-DANURBS_ROOT="Path"`

Root directory for [Anurbs](https://github.com/oberbichler/ANurbs) library