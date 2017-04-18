# Contents
1. [How to use the PaStiX solver in Kratos:][pastix1]
    1. [Compile the Scotch library (shared memory parallelism)][pastix1a]
    2. [Compile the PaStiX library (shared memory parallelism)][pastix1b]
    3. [Compile the Kratos with PaStiX (shared memory parallelism)][pastix1c]

[pastix1]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-use-the-PaStiX-solver-in-Kratos#how-to-use-the-pastix-solver-in-kratos
[pastix1a]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-use-the-PaStiX-solver-in-Kratos#compile-the-scotch-library-shared-memory-parallelism
[pastix1b]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-use-the-PaStiX-solver-in-Kratos#compile-the-pastix-library-shared-memory-parallelism
[pastix1c]: https://github.com/KratosMultiphysics/Kratos/wiki/How-to-use-the-PaStiX-solver-in-Kratos#compile-the-kratos-with-pastix-shared-memory-parallelism

# How to use the PaStiX solver in Kratos 

The **PaStiX (Parallel Sparse matriX package)** is a open-source scientific library that provides a high performance parallel solver for very large sparse linear systems based on direct methods. Numerical algorithms are implemented in single or double precision (real or complex) using *LLt*, *LDLt* and *LU* with static pivoting (for non symmetric matrices having a symmetric pattern). This solver provides also an adaptive blockwise *iLU(k)* factorization that can be used as a parallel preconditioner using approximated supernodes to build a coarser block structure of the incomplete factors ([link](http://pastix.gforge.inria.fr/files/README-txt.html)).

It can be linked to the Kratos by the **ExternalSolversApplication**. The following steps have to be made in order to use be able to use it in *Ubuntu* version 14.04 LTS 64 bit or 16.04 LTS 64 bit. 

## Compile the Scotch library (shared memory parallelism)

*PaStiX* needs the *Scotch* library as a prerequisite to work.

You can download version 6.0.4 here: [http://gforge.inria.fr/projects/scotch/](http://gforge.inria.fr/projects/scotch/) 

Copy it to a folder of your choice. In the following we are using `~/compiled_libraries` as a reference.

Extract the files by the command: 

~~~sh
 tar -xf scotch_6.0.4.tar.gz
~~~

Navigate into the source directory by: 

~~~sh
cd scotch_6.0.4/src
~~~

Copy the correct **MakeFile.inc** for the version of your system to the source directory. Ín the case of the *Ubuntu* versions mentioned above it is the **Makefile.inc.x86-64_pc_linux2**:  (**NOTE**: if you want to use shared libraries **.so** you will copy the **Makefile.inc.x86-64_pc_linux2.shlib**)

~~~sh
cp ./Make.inc/Makefile.inc.x86-64_pc_linux2 Makefile.inc
~~~

Additional libraries are necessary, which can be installed by: 

~~~sh
sudo apt-get install flex bison zlib1g-dev
~~~

In order to install *Scotch* locally the install path has to be set. Since the `prefix` command is not working this has to be done manually in the **Makefile**, which is also located in the `/src` folder. You can see an example for the part of the file to be modified below: 

~~~sh
...some code...
include Makefile.inc
prefix		?= ~/software/scotch_6.0.4-install
bindir		?= $(prefix)/bin
includedir	?= $(prefix)/include
libdir		?= $(prefix)/lib
datarootdir	?= $(prefix)/share
mandir		?= $(datarootdir)/man
...some code...
~~~

Now *Scotch* can be compiled by (we are still in the `/src` directory): 

~~~sh
make scotch
~~~

And can be installed to the directory specified in the **MakeFile** by: 

~~~sh
make install
~~~

## Compile the PaStiX library (shared memory parallelism)

Download the *PaStiX* version 5.2.3 from:  [https://gforge.inria.fr/frs/?group_id=186](https://gforge.inria.fr/frs/?group_id=186) 

Copy it to a folder of your choice. In the following we are using `~/compiled_libraries` as a reference.

Extract the files by the command: 

~~~sh 
tar -xf pastix_5.2.3.tar.bz2
~~~

Navigate into the source directory by: 

~~~sh
cd pastix_5.2.3/src
~~~

The different config files can be found in the config folder. You have to copy the one fitting to your system to the `/src` folder. In the case of the systems mentioned above it ist the **LINUX-GNU.in** file. Copy it to the source directory as **config.in** by: 

~~~sh
cp ./config/LINUX-GNU.in config.in
~~~

You have to edit the following blocks of the **config.in** file: 

~~~sh
###################################################################
#                  SETTING INSTALL DIRECTORIES                    #
###################################################################
ROOT          = /your/pastix/installation/path
INCLUDEDIR    = ${ROOT}/include
LIBDIR        = ${ROOT}/lib
BINDIR        = ${ROOT}/bin
PYTHON_PREFIX = ${ROOT}
~~~

~~~sh
###################################################################
#                          INTEGER TYPE                           #
###################################################################
# Uncomment the following lines for integer type support (Only 1)
#VERSIONINT  = _long
#CCTYPES     = -DFORCE_LONG -DINTSIZELONG
#---------------------------
VERSIONINT  = _int32
CCTYPES     = -DINTSIZE32
#---------------------------
#VERSIONINT  = _int64
#CCTYPES     = -DINTSSIZE64
~~~

~~~sh
###################################################################
#                          MPI/THREADS                            #
###################################################################
# Uncomment the following lines for sequential (NOMPI) version
VERSIONMPI  = _nompi
CCTYPES    := $(CCTYPES) -DFORCE_NOMPI
MPCCPROG    = $(CCPROG)
MCFPROG     = $(CFPROG)
MPCXXPROG   = $(CXXPROG)
...some code...
#CCPASTIX   := $(CCPASTIX) -DCUDA_SM_VERSION=20
#NVCCOPT    := $(NVCCOPT) -arch sm_20
~~~

~~~sh
###################################################################
#                      GRAPH PARTITIONING                         #
###################################################################
# Uncomment the following lines for using metis ordering
#VERSIONORD  = _metis
#METIS_HOME  = ${HOME}/metis-4.0
#CCPASTIX   := $(CCPASTIX) -DMETIS -I$(METIS_HOME)/Lib
#EXTRALIB   := $(EXTRALIB) -L$(METIS_HOME) -lmetis
# Scotch always needed to compile
SCOTCH_HOME = ${HOME}/compiled_libraries/scotch_6.0.4
SCOTCH_INC = $(SCOTCH_HOME)/include
SCOTCH_LIB = $(SCOTCH_HOME)/lib
# Uncomment on of this blocks
#scotch
CCPASTIX   := $(CCPASTIX) -I$(SCOTCH_INC) -DWITH_SCOTCH
EXTRALIB   := $(EXTRALIB) -L$(SCOTCH_LIB) -lscotch -lscotcherrexit
#ptscotch
#CCPASTIX   := $(CCPASTIX) -I$(SCOTCH_INC) -DDISTRIBUTED -DWITH_SCOTCH
#if scotch >= 6.0
EXTRALIB   := $(EXTRALIB) -L$(SCOTCH_LIB) -lptscotch -lscotch -lptscotcherrexit
#else
#EXTRALIB   := $(EXTRALIB) -L$(SCOTCH_LIB) -lptscotch -lptscotcherrexit
~~~

~~~sh
###################################################################
#                Portable Hardware Locality                       #
###################################################################
# By default PaStiX uses hwloc to bind threads,
# comment this lines if you don't want it (not recommended)
#HWLOC_HOME = ~/compiled_libraries/hwloc-1.11.5 #/opt/hwloc/
#HWLOC_INC  = $(HWLOC_HOME)/include
#HWLOC_LIB  = $(HWLOC_HOME)/lib
#CCPASTIX   := $(CCPASTIX) -I$(HWLOC_INC) -DWITH_HWLOC
#EXTRALIB   := $(EXTRALIB) -L$(HWLOC_LIB) -lhwloc
~~~

**NOTE**: Inorder to compilte the shared libraries **.so** instead of the static ones, you will need to modify:

~~~sh
###################################################################
#                  SHARED LIBRARY GENERATION                      #
###################################################################
SHARED=1
SOEXT=.so
SHARED_FLAGS =  -shared -Wl,-soname,__SO_NAME__
CCFDEB       := ${CCFDEB} -fPIC
CCFOPT       := ${CCFOPT} -fPIC
CFPROG       := ${CFPROG} -fPIC
~~~

Now you can compile the *PaStiX* library (we are still in the /src directory): 

~~~sh
make
~~~

You can install it to the directory defined in the **config.in** file by: 

~~~sh
make install
~~~

In order to be able to compile the *Kratos* with *PaStiX* now, you have to fix a little bug in one of the header files in the installation directory. In the header file `pastix_int32_double_real.h` you have to add: 

~~~c
#include <stdint.h>
~~~

## Compile the Kratos with PaStiX (shared memory parallelism)

Finally we can compile the Kratos with the *PaStiX* library. In order to do this, you have to add the following lines to you ' configure.sh` file: 

~~~sh
-DINCLUDE_PASTIX=ON                                       \
-DPASTIX_INSTALL_DIR= "/path/to/your/pastix/installation" \ (e.g. "~/software/pastix_5.2.3-install/install") 
-DSCOTCH_INSTALL_DIR= "/path/to/your/scotch/installation" \ (e.g. "~/software/scotch_6.0.4-install/lib")
~~~

**NOTE**: Be careful, if you already installed the **Scotch** libraries using the packages avalaible in *Ubuntu* maybe you can have some problems to compile *Kratos*, in that case we recommend to install **Scotch** directly in the system, changing the **Makefile**, and running `sudo make install` instead of `make install`:

~~~sh
...some code...
include Makefile.inc
prefix      ?= /usr/local
bindir      ?= $(prefix)/bin
includedir  ?= $(prefix)/include
libdir      ?= $(prefix)/lib
datarootdir ?= $(prefix)/share
mandir      ?= $(datarootdir)/man
...some code...
~~~ 

You can now use the direct and iterative *PaStiX* solver by adding the following block to your **ProjectParameters.json** file: 

~~~json
"solver_type": "PastixSolver",
"solution_method": "Direct",
"tolerance": 0.000001,
"max_iteration": 100,
"gmres_krylov_space_dimension": 100,
"ilu_level_of_fill": 1,
"is_symmetric": false,
"verbosity": 0,
"scaling": false,
"block_size": 1,
"use_block_matrices_if_possible": true
~~~
