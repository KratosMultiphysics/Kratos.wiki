## Project information
* [Home][home]
* [Overview](wiki/Overview)
* [Copyright and license][licence]
* [Application Cases](wiki/Application-Cases)
* [Management Structure](wiki/Management-Structure)


## Getting Started
* Building Kratos
    * [Linux Build](wiki/Linux-Build)
    * [Windows Build][windowsinstall]
    * [MacOS Build][macosinstall]
* [Getting Kratos binaries (via GiD)](wiki/Getting-Kratos-binaries-(via-GiD))
* [Kratos For Dummies][kratosdummies]

## Applications Tutorial
* [How to create applications](wiki/Creating-a-base-application)

## Developers
* [Style Guide](Style-Guide)
* [Configure .gitignore][gitignore]
* [How to configure clang-format][clangformat]
* [How to use smart pointer in Kratos][smart_ptr]
* [How to define adjoint elements and response functions][adjoint_api]

**Kratos structure**
* [General Structure][generalstructure]
* [Kratos kernel and application approach][kernelappapr]

**Conventions**
* [Local Axes Orientation](Local-axes-orientation)

**Solvers**
* [FEAST Solver][feast]
* [PaStiX Solver][pastix]

**Debugging, profiling and testing**
* [Compiling Kratos in debug mode][debug]
* [Cross-debugging Kratos under Windows][crossdebug]
* [Checking memory usage with Valgind][valgrind]
* [Profiling Kratos with MAQAO][maqao]
* [Creating unitary tests][unittest]
* [Using ThreadSanitizer to detect OMP data race bugs][data_race]

**HOW TOs**
* [How to Create a New Application using cmake][newapp]
* [How to write a JSON configuration file][json]
* [How to Access DataBase][database]
* [How to use quaternions in Kratos][quaternion]
* [How to do Mapping between nonmatching meshes][mapping]
* [How to use Clang-Tidy to automatically correct code][tidyclang]
* [How to use the Constitutive Law class][constitutive_law]
* [How to use Serialization][serialization]
* [How to use processes for BCs](How-to-use-Processes-In-the-application-of-BCs)
* [How to use Parallel Utilities in futureproofing the code](wiki/Parallel-Utilities)

**Utilities**
* [MMG remeshing process][mmgprocess]
 
[wiki]: https://github.com/KratosMultiphysics/Kratos/wiki
[home]: wiki/Home
[valgrind]: wiki/Checking-memory-usage-with-Valgrind
[userinstall]: wiki/Download-Kratos-for-user-purpose
[linuxinstall]: wiki/Linux-Install
[windowsinstall]: wiki/Windows-Install
[macosinstall]: wiki/MacOS-Install
[kernelappapr]: wiki/Editing-Kratos-kernel-and-application-approach
[licence]: wiki/Licence
[generalstructure]: wiki/General-structure
[mmgprocess]: wiki/MMG-Process
[kratosdummies]: https://github.com/KratosMultiphysics/Kratos/wiki/Kratos-For-Dummies
[newapp]: wiki/How-to-Create-a-New-Application-using-cmake
[gitignore]: wiki/How-to-make-Git-ignore-the-files-resulting-from-a-compilation-without-conflicts-in-.gitignore
[unittest]: wiki/How-to-create-unitary-tests
[json]: wiki/How-to-write-a-JSON-configuration-file
[debug]: wiki/How-to-Compile-Kratos-in-Debug-mode
[crossdebug]: wiki/How-to-cross-debug-Kratos-under-Windows
[smart_ptr]: wiki/How-to-use-%22Smart-Pointers%22-within-Kratos
[database]: wiki/How-to-Access-DataBase
[clangformat]: wiki/How-to-configure-clang%E2%80%90format
[maqao]: wiki/How-to-profile-Kratos-using-MAQAO
[feast]: wiki/How-to-use-the-FEAST-Solver-in-Kratos%3F
[quaternion]: wiki/How-to-use-quaternions-in-Kratos
[data_race]: wiki/How-to-use-ThreadSanitizer-to-detect-OMP-data-race-bugs
[pastix]:wiki/How-to-use-the-PaStiX-solver-in-Kratos
[mapping]:wiki/How-to-do-Mapping-between-nonmatching-meshes
[tidyclang]:wiki/How-to-use-Clang-Tidy-to-automatically-correct-code
[constitutive_law]: wiki/How-to-use-the-Constitutive-Law-class
[adjoint_api]: wiki/Adjoint-API
[serialization]: wiki/How-to-use-Serialization