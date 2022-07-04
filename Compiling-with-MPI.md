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

