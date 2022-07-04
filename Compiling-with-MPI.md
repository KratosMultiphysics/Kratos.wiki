# Compiling dependencies



## Getting and building GKlib
```bash
export WORK=${HOME}/Projects
#
# GKlib (dependency of METIS)
# - Last tested on July 1st 2022. Commit a7f8172
#

# Download
cd ${WORK}
curl -LJO https://github.com/KarypisLab/GKlib/archive/refs/heads/master.zip
unzip GKlib-master.zip
mv GKlib-master GKlib

# Compile
cd GKlib
cmake . \
-DBUILD_SHARED_LIBS=ON \
-DCMAKE_INSTALL_PREFIX=${WORK}/GKlib/build \
-DCMAKE_C_FLAGS="${CMAKE_C_FLAGS} -D_POSIX_C_SOURCE=199309L"
make install
```



## Getting and building METIS
```bash
export WORK=${HOME}/Projects
#
# METIS
# - Last tested on July 1st 2022. Commit 94c03a6
#

# Download
cd ${WORK}
curl -LJO https://github.com/KarypisLab/METIS/archive/refs/heads/master.zip
unzip METIS-master.zip
mv METIS-master METIS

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