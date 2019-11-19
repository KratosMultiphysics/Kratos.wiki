# Contents
* Regular compile options
  * CMAKE_C_COMPILER
  * CMAKE_CXX_COMPILER
  * CMAKE_INSTALL_PREFIX
  * CMAKE_C_FLAGS
  * CMAKE_CXX_FLAGS
  * BOOST_ROOT
  * PYTHON_EXECUTABLE
  * INSTALL_PYTHON_USING_LINKS
  * INSTALL_RUNKRATOS
* Compilation Performance
  * USE_COTIRE
* Parallelism
  * USE_MPI
* External libraries
  * USE_METIS_5
  * TRILINOS_ROOT
  * DTRILINOS_PREFIX
* Application specifics
  * Meshing Application
  * Eigen Application
  * Iga Application

## Regular compile options
#### CMAKE_C_COMPILER

Sets the C compiler. Overrides `CC` environment variable

#### CMAKE_CXX_COMPILER

Sets the C++ compiler. Overrides `CXX` environment variable

#### CMAKE_INSTALL_PREFIX

Specifies the install directory for Kratos. If not set the installation will be done in `bin/[os]/[build_type]`

#### CMAKE_C_FLAGS

Adds user defined flags for the C compiler.

#### CMAKE_CXX_FLAGS

Adds user defined flags for the C++ compiler.

#### BOOST_ROOT     

Manually specifies the root directory for boost.
               
#### PYTHON_EXECUTABLE

Manually specifies the python executable to be used. It is recommended to set this option if more than one version of python is present in the system (For example while using ubuntu)

#### INSTALL_PYTHON_USING_LINKS

Creates links to the source python files instead of copying them during the installation. Useful while developing code. Does not work on windows.

#### INSTALL_RUNKRATOS

Enables or disables the compilation of the embedded python interpreter.

## Compilation Performance
#### USE_COTIRE

Enables the use of [cotire](https://github.com/sakra/cotire) to speedup compilation by using unitary builds.
Please notice that enabling this options can greatly increase the amount of memory needed to compile some targets, specially if combined with -jx.

In order to install and compile with this switch please use:
```shell
cmake --build "${KRATOS_BUILD}/${KRATOS_BUILD_TYPE}" --target all_unity -- -j1
cmake --build "${KRATOS_BUILD}/${KRATOS_BUILD_TYPE}" --target install/fast -- -j1 
```

Instead of the regular install target.

## Parallelism
#### USE_MPI

Enables or disables (default) the modules and code for mpi. This option is needed if you want to compile Trilinos, Metis, etc...

## External libraries
#### INCLUDE_FEAST

#### DUSE_METIS_5

#### TRILINOS_ROOT

Indicates the path where trilinos root is located. The path must contain the at least the `lib` and include `folders`.

#### DTRILINOS_PREFIX

Indicates the prefix of the trilinos libraries in case they have:
```
libepetra.so          -> No prefix
libtrilinos_epetra.so -> -DTRILINOS_PREFIX="trilinos_"
```

## Application specifics
### Meshing Application
#### INCLUDE_MMG

Switch to include support for [MMG](https://github.com/MmgTools/mmg)

#### MMG_INCLUDE_DIR

Path to the MMG library include dir

#### MMG2D_INCLUDE_DIR

Path to the MMG2D sublibrary include dir (usually `MMG_INCLUDE_DIR/include/mmg/mmg2d`)

#### MMG3D_INCLUDE_DIR

Path to the MMG3D sublibrary include dir (usually `MMG_INCLUDE_DIR/include/mmg/mmg3d`)

#### MMGS_INCLUDE_DIR

Path to the MMGS sublibrary include dir (usually `MMG_INCLUDE_DIR/include/mmg/mmgs`)

#### MMG_LIBRARY

Path to the MMG library `libmmg`

#### MMG2D_LIBRARY

Path to the MMG library `libmmg`

#### MMG3D_LIBRARY

Path to the MMG library `libmmg`

#### MMGS_LIBRARY

Path to the MMG library `libmmg`
### Eigen application
#### USE_EIGEN_MKL
#### EIGEN_ROOT
### IGA_APPLICATION
#### ANURBS_ROOT