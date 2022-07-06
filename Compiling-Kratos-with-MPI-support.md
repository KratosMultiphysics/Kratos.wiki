Running Kratos with MPI support requires the compiling and enabling:
* [METIS Application](https://github.com/KratosMultiphysics/Kratos/tree/master/applications/MetisApplication#readme)
* [Trilinos Application](https://github.com/KratosMultiphysics/Kratos/tree/master/applications/TrilinosApplication#readme)

# Compiling dependencies
This is a set of scrips for compiling [`GKlib`](https://github.com/KarypisLab/GKlib), [`METIS`](https://github.com/KarypisLab/METIS) and [`Trilinos`](https://github.com/trilinos/Trilinos), which are required to compile and run Kratos with MPI support.
These scripts are just a guideline, most likely to need to be adapted.
The three packages are cloned from their respective repositories in GitHub (with date and commit hash annotated.)

We are assuming that they all are cloned and built in a `WORK` directory, here defined as 
```bash 
export WORK=${HOME}/Projects
```
Tested with `cmake v3.24`, `gcc v10.2`

## Step 1. Getting and building GKlib
`GKlib` is a dependency of `METIS`, so it has to be built first.
The key step for building is to add the flag below to avoid compilation errors.

```bash
# GKlib
# - Last tested on July 5th, 2022. Commit a7f8172

# Clone
cd ${WORK}
git clone git@github.com:KarypisLab/GKlib.git

# Build
cd GKlib
cmake . \
-DBUILD_SHARED_LIBS=ON \
-DCMAKE_INSTALL_PREFIX=${WORK}/GKlib/build \
-DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} -D_POSIX_C_SOURCE=199309L"
make install
```

## Step 2. Getting and building METIS
Building `METIS` requires patching `CMakeLists.txt` file.

```bash
# METIS
# - Last tested on July 5th, 2022. Commit 94c03a6

# Download
cd ${WORK}
git clone git@github.com:KarypisLab/METIS.git 

# Compile
cd METIS/libmetis
echo "include_directories(.)" > CMakeLists.txt
echo "" >> CMakeLists.txt
echo "file(GLOB metis_sources *.c)" >> CMakeLists.txt
echo "" >> CMakeLists.txt
echo "add_library(metis \${METIS_LIBRARY_TYPE} \${metis_sources})" >> CMakeLists.txt
echo "target_link_libraries(metis PUBLIC GKlib)" >> CMakeLists.txt
echo "" >> CMakeLists.txt
echo "if(METIS_INSTALL)" >> CMakeLists.txt
echo "  install(TARGETS metis" >> CMakeLists.txt
echo "    LIBRARY DESTINATION lib" >> CMakeLists.txt
echo "    RUNTIME DESTINATION lib" >> CMakeLists.txt
echo "    ARCHIVE DESTINATION lib)" >> CMakeLists.txt
echo "endif()" >> CMakeLists.txt
cd ..
make config shared=1 prefix=${WORK}/METIS/build gklib_path=${WORK}/GKlib/build
make install
```

## Step 3. Getting and building Trilinos
The following script builds Trilinos with only the packages required by the TrilinosApplication.
Building requires LAPACK and an installation of MPI (OpenMPI in this case.)
Intel's MKL is only used to provide BLAS and LAPACK.

```bash
# Trilinos
# - Last tested on July 4th, 2022
# - Commit 9c03d9b

# Clone
git clone git@github.com:trilinos/Trilinos.git

# Build
module load intel/oneapi2021/mkl/2021.1.1  # provides LAPACK
module load openmpi  # provides MPI

cd Trilinos
mkdir -p build
cd build
rm -rf CMakeCache.txt CMakeFiles/ cmake_install.cmake

export MAKEFLAGS=
cmake \
-D CMAKE_INSTALL_PREFIX=$WORK/Trilinos/build \
-D CMAKE_BUILD_TYPE="RELWITHDEBINFO" \
-D TPL_ENABLE_MPI=ON \
-D BUILD_SHARED_LIBS=ON \
-D Trilinos_ENABLE_Epetra=ON \
-D Trilinos_ENABLE_EpetraExt=ON \
-D Trilinos_ENABLE_Triutils=ON \
-D Trilinos_ENABLE_AztecOO=ON \
-D Trilinos_ENABLE_Ifpack=ON \
-D Trilinos_ENABLE_ML=ON \
-D Trilinos_ENABLE_Amesos=ON \
-D Trilinos_ENABLE_ALL_OPTIONAL_PACKAGES=OFF \
-D TPL_ENABLE_MKL=OFF \
-D BLAS_LIBRARY_DIRS="${MKLROOT}/lib/intel64" \
-D BLAS_LIBRARY_NAMES="mkl_rt" \
-D LAPACK_LIBRARY_DIRS="${MKLROOT}/lib/intel64" \
-D LAPACK_LIBRARY_NAMES="mkl_rt" \
$WORK/Trilinos
make -j 6 install
```

## Step 4. Update library path environment variables
Make sure the built libraries are in the `LD_LIBRARY_PATH` environment variable:
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WORK/Trilinos/build-intel/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WORK/GKlib/build/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WORK/METIS/build/lib
```

## Step 5. Kratos building script

The script for building Kratos must contain:

- Make Lapack and MPI libraries available:
```bash
...
module load intel/oneapi2021/mkl/2021.1.1
module load openmpi
...
```

- Add TrilinosApplication and MetisApplication to the list of applications to compile:
```bash
export KRATOS_APPLICATIONS=
...
add_app ${KRATOS_APP_DIR}/TrilinosApplication
add_app ${KRATOS_APP_DIR}/MetisApplication
```

- Enable MPI and OpenMP parallelization, and hint cmake the location of Trilinos and Metis libraries:
```bash
cmake -H"${KRATOS_SOURCE}" -B"${KRATOS_BUILD}" \
...
-DUSE_MPI=ON \
-DKRATOS_SHARED_MEMORY_PARALLELIZATION="OpenMP" \
-DTRILINOS_ROOT="${HOME}/Projects/Trilinos/build" \
-DMETIS_ROOT_DIR="${HOME}/Projects/METIS/build" \
```

### Complete example
```bash
#!/bin/bash

# Function to add apps
add_app () {
        export KRATOS_APPLICATIONS="${KRATOS_APPLICATIONS}$1;"
}

# Load modules required for compilation
module purge
module load boost
module load python
module load git
module load intel/oneapi2021/mkl/2021.1.1
module load openmpi
module switch gcc gcc/10.2.0

# Set branch
export KRATOS_BRANCH="mpi-gcc"

# Set variables
export KRATOS_SOURCE="${KRATOS_SOURCE:-"$( cd "$(dirname "$0")" ; pwd -P )"/..}"
export KRATOS_BIN="${KRATOS_SOURCE}/bin/${KRATOS_BRANCH}"
export KRATOS_BUILD="${KRATOS_SOURCE}/build/${KRATOS_BRANCH}"
export KRATOS_APP_DIR="${KRATOS_SOURCE}/applications"
export KRATOS_INSTALL_PYTHON_USING_LINKS=ON

# Set basic configuration
export KRATOS_BUILD_TYPE=${KRATOS_BUILD_TYPE:-"RelWithDebInfo"}

# Set applications to compile
export KRATOS_APPLICATIONS=
add_app ${KRATOS_APP_DIR}/FluidDynamicApplication
add_app ${KRATOS_APP_DIR}/TrilinosApplication
add_app ${KRATOS_APP_DIR}/MetisApplication

# Clean cmake cache
rm -rf "${KRATOS_BUILD}/cmake_install.cmake"
rm -rf "${KRATOS_BUILD}/CMakeCache.txt"
rm -rf "${KRATOS_BUILD}/CMakeFiles"

# Configure
cmake -H"${KRATOS_SOURCE}" -B"${KRATOS_BUILD}" -GNinja \
-DUSE_MPI=ON \
-DKRATOS_SHARED_MEMORY_PARALLELIZATION="OpenMP" \
-DKRATOS_BUILD_TESTING=OFF \
-DINSTALL_RUNKRATOS=OFF \
-DCMAKE_INSTALL_PREFIX="${KRATOS_BIN}" \
-DTRILINOS_ROOT="${HOME}/Projects/Trilinos/build-intel" \
-DMETIS_ROOT_DIR="${HOME}/Projects/METIS/build" \

# Buid
cmake --build "${KRATOS_BUILD}" --target install -- -j 20

# Set current install
ln -sfn ${KRATOS_BRANCH} ${KRATOS_SOURCE}/bin/current
```