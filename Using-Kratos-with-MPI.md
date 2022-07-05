# Compiling dependencies
This is a set of scrips for compiling [`GKlib`](https://github.com/KarypisLab/GKlib), [`METIS`](https://github.com/KarypisLab/METIS) and [`Trilinos`](https://github.com/trilinos/Trilinos), which are required to compile and run Kratos with MPI support.
These scripts are just a guideline, most likely to need to be adapted.
The three packages are cloned from their respective repositories in GitHub (with date and commit hash annotated.)

We are assuming that they all are cloned and built in a `WORK` directory, here defined as 
```bash 
export WORK=${HOME}/Projects
```

## Step 1. Getting and building GKlib
`GKlib` is a dependency of `METIS`, so it has to be built first.
The key step for building is to add the flag below to avoid compilation errors.

Tested with `gcc` v8.3 and up.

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



## Getting and building Trilinos
```bash

#
# Trilinos
# - Last tested on July 4st 2022
# - Commit 9c03d9b97b8508687a5d71516c5774852551517e
#

# Download a tagged version (not compiling at the moment)
#TAG=trilinos-release-13-0-1
#TAG=trilinos-release-13-2-0
#TAG=trilinos-release-13-4-0
#curl -LO https://github.com/trilinos/Trilinos/archive/refs/tags/${TAG}.zip
#unzip ${TAG}.zip
#rm -rf Trilinos
#mv Trilinos-${TAG} Trilinos

# Download current master (working so far)
git clone git@github.com:trilinos/Trilinos.git

# Compile (Intel)
module load intel/oneapi2021/mkl/2021.1.1
module load intel/oneapi2021/mpi/2021.1.1
cd Trilinos
rm -rf CMakeCache.txt CMakeFiles/
mkdir build
cd build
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
-D BLAS_LIBRARY_DIRS="${MKLROOT}/lib/intel64" \
-D BLAS_LIBRARY_NAMES="mkl_rt" \
-D LAPACK_LIBRARY_DIRS="${MKLROOT}/lib/intel64" \
-D LAPACK_LIBRARY_NAMES="mkl_rt" \
-D TPL_ENABLE_MKL=ON \
-D MKL_LIBRARY_DIRS="${MKLROOT}/lib/intel64" \
-D MKL_LIBRARY_NAMES="mkl_rt" \
-D MKL_INCLUDE_DIRS="${MKLROOT}/include" \
$WORK/Trilinos
make install
```


## Update environment variables
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WORK/Trilinos/build-intel/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WORK/GKlib/build/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$WORK/METIS/build/lib
```

## Kratos building script
```bash

# Load modules required for compilation
module purge
module load boost
module switch gcc gcc/10.2.0
module load python
module load git
module load intel/oneapi2021/mkl/2021.1.1
module load intel/oneapi2021/mpi/2021.1.1

# Set applications to compile
export KRATOS_APPLICATIONS=
add_app ${KRATOS_APP_DIR}/FluidDynamicsApplication
add_app ${KRATOS_APP_DIR}/TrilinosApplication
add_app ${KRATOS_APP_DIR}/MetisApplication

# Configure
cmake -H"${KRATOS_SOURCE}" -B"${KRATOS_BUILD}" -GNinja \
-DCMAKE_CXX_FLAGS="${CMAKE_CXX_FLAGS} -std=c++14" \
-DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} " \
-DUSE_MPI=ON \
-DKRATOS_SHARED_MEMORY_PARALLELIZATION="OpenMP" \
-DTRILINOS_ROOT="${HOME}/Projects/Trilinos/build-intel" \
-DMETIS_ROOT_DIR="${HOME}/Projects/METIS/build" \

export MAKEFLAGS=
```

### Example
```bash
#!/bin/bash

# Function to add apps
add_app () {
        export KRATOS_APPLICATIONS="${KRATOS_APPLICATIONS}$1;"
}

# Load modules required for compilation
module purge
module load boost
module switch gcc gcc/10.2.0
module load python
module load git
module load intel/oneapi2021/mkl/2021.1.1
module load intel/oneapi2021/mpi/2021.1.1

# Set compiler
#export CC=/usr/bin/clang-9
#export CXX=/usr/bin/clang++-9

# Set variables
KRATOS_BRANCH="mpi-intel"
export KRATOS_SOURCE="${KRATOS_SOURCE:-"$( cd "$(dirname "$0")" ; pwd -P )"/..}"
KRATOS_BIN="${KRATOS_SOURCE}/bin/${KRATOS_BRANCH}"
export KRATOS_BUILD="${KRATOS_SOURCE}/build/${KRATOS_BRANCH}"
export KRATOS_APP_DIR="${KRATOS_SOURCE}/applications"
export KRATOS_INSTALL_PYTHON_USING_LINKS=ON

# Set basic configuration
export KRATOS_BUILD_TYPE=${KRATOS_BUILD_TYPE:-"RelWithDebInfo"}

# Set applications to compile
export KRATOS_APPLICATIONS=
#add_app ${KRATOS_APP_DIR}/LinearSolversApplication
#add_app ${KRATOS_APP_DIR}/ConstitutiveLawsApplication
#add_app ${KRATOS_APP_DIR}/StructuralMechanicsApplication
#add_app ${KRATOS_APP_DIR}/MultiscaleROMApplication
add_app ${KRATOS_APP_DIR}/TrilinosApplication
add_app ${KRATOS_APP_DIR}/MetisApplication

# Clean
rm -rf "${KRATOS_BUILD}/cmake_install.cmake"
rm -rf "${KRATOS_BUILD}/CMakeCache.txt"
rm -rf "${KRATOS_BUILD}/CMakeFiles"

# Configure
cmake -H"${KRATOS_SOURCE}" -B"${KRATOS_BUILD}" -GNinja \
-DCMAKE_CXX_FLAGS="${CMAKE_CXX_FLAGS} -std=c++14" \
-DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} " \
-DUSE_MPI=ON \
-DKRATOS_SHARED_MEMORY_PARALLELIZATION="OpenMP" \
-DKRATOS_BUILD_TESTING=OFF \
-DINSTALL_RUNKRATOS=OFF \
-DCMAKE_INSTALL_PREFIX="${KRATOS_BIN}" \
-DTRILINOS_ROOT="${HOME}/Projects/Trilinos/build-intel" \
-DMETIS_ROOT_DIR="${HOME}/Projects/METIS/build" \


export MAKEFLAGS=

# Buid
cmake --build "${KRATOS_BUILD}" --target install -- -j 20

# Set current install
ln -sfn ${KRATOS_BRANCH} ${KRATOS_SOURCE}/bin/current
```