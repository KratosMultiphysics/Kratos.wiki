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