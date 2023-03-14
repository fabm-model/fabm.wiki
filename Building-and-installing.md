# Quick start

## Prerequisites

You will need:

1. The [FABM source code](Obtaining-the-source-code)
2. [CMake](https://cmake.org) 3.0 or later
3. A [supported Fortran compiler](#supported-compilers)

If you are embedding FABM in a hydrodynamic model, that may have additional requirements of its own. Discussing these is beyond the scope of this guide. However, it is worth noting that all Fortran codes that are used in your application - the hydrodynamic model, FABM itself, and any dependencies with a Fortran component - typically need to be built with the same compiler. This is a particular concern for prebuilt dependencies that are distributed as binary. This often includes the [NetCDF](http://www.unidata.ucar.edu/software/netcdf) library used by numerous hydrodynamic models. It can be particularly difficult to source suitable NetCDF libraries on Windows. For Intel Visual Fortran on Windows, we therefore provide [pre-compiled NetCDF 3 libraries](/BoldingBruggeman/netcdf3/releases).

## Building and installing

*Before you begin:* if your target host is listed in the right-hand panel under "User guide", "Specific hosts", then start there as custom installation instructions are usually available. The following instructions show how to build FABM as a library, which can then be linked against when building the host itself.

FABM uses a build system based on [CMake](http://www.cmake.org). CMake in turn generates platform-specific build systems, for instance makefiles on Linux, and Visual Studio solutions on Windows.

### Linux

```bash
mkdir -p ~/build/fabm
cd ~/build/fabm
cmake <FABMDIR> -DFABM_HOST=<HOSTNAME>
make install
```

This will create the FABM library and necessary include files at `~/local/fabm/<HOSTNAME>`.

In the above, `<FABMDIR>` is the path to the directory with FABM source code. `<HOSTNAME>` is the name of the host that FABM is built for; it must match the name of one of the subdirectories under `<FABMDIR>/src/drivers`. Cmake will try to auto-detect your Fortran compiler and tell you which one it has selected. If this is not the right one, override it by adding `-DCMAKE_Fortran_COMPILER=<COMPILER_EXECUTABLE>` in the call to cmake. Step-by-step instructions can be found [below](#step-by-step-linux-and-mac-os).

### Windows

* open "CMake (cmake-gui)"
* set "Where is the source code" to `<FABMDIR>` and pick an empty directory for "Where to build the binaries"
* Click "Configure" and select a Fortran compiler
* Set `FABM_HOST` to the name of the host (hydrodynamic model) you want to build FABM for
* Click "Generate"
* Go to your build directory and either open your solution file (if you picked Visual Studio as compiler) or run `make`

Step-by-step instructions can be found [below](#step-by-step-windows).

# Supported compilers

FABM needs a compiler that supports at least the Fortran 2003 standard. The following have been found to work: 

|Compiler|Notes|
|---|---|
|[gfortran](http://gcc.gnu.org/wiki/GFortran) (part of GCC)|4.7 and up. For versions below 5.0, you need to run cmake with `-DFABM_USE_IEEE_ARITHMETIC=OFF`. For 8.x you need to run cmake with `-DFABM_USE_CONTIGUOUS=OFF`.|
|[Intel Fortran](https://software.intel.com/en-us/fortran-compilers)|12.1 and up|
|Cray Fortran|8.3.4 and up; earlier versions might work but have not been tested|
|[PGI Fortran](https://www.pgroup.com/products/community.htm)|18.10 and up; earlier versions might work but have not been tested. For some versions (at least 18.10) you may need to set `-DFABM_USE_DO_CONCURRENT=OFF`|
|[NAG Fortran](https://www.nag.co.uk/content/nag-fortran-compiler)|7.0 (build 7019) and up|
|[AMD Optimizing Compiler Collection](https://developer.amd.com/amd-aocc/) (flang)|2.2 and up; earlier versions might work but have not been tested.|

If you do not have a Fortran compiler yet: gfortran is freely available for most platforms. On Windows, it can be installed as part of [MinGW-w64](http://mingw-w64.org). On Linux, it can typically be installed from the package manager, often as part of GCC.  On Mac OS, it may be easiest to install it through a separate package management system such as [MacPorts](https://www.macports.org). You could also consider installing the free [Intel Fortran compiler](https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html#fortran) instead of gfortran.

If you experience problems with any of the above compilers, or have found that FABM also compiles successfully with another compiler, please report this in [the Discussions section](../discussions).

# Compilation settings

FABM's default compilation settings are fine for most applications. The following settings can be useful under specific circumstances. They are typically used to accommodate specific Fortran compilers or host models. You use these settings by providing them to cmake, either on the command line with, for instance, `-DFABM_REAL_KIND="selected_real_kind(6)"` or `-DFABM_USE_DO_CONCURRENT=OFF`, or by configuring them in cmake-gui or ccmake.

|Setting|Usage|
|---|---|
|`FABM_REAL_KIND`|Set the kind (precision) of real variables. This is `selected_real_kind(13)` by default, which equates to 64-bit real variables (double precision). By setting it to `selected_real_kind(6)` you can switch to 32-bit real variables (single precision). This setting affects the host API, i.e., the kind of real arguments accepted by the FABM procedures called by hydrodynamic models. It **must** therefore match the real kind used by the host. By default it also sets the precision of all biogeochemical variables and calculations (the `rk` parameter), but that can separately be controlled by `FABM_REAL_KIND_INTERNAL` (see below).|
|`FABM_REAL_KIND_INTERNAL`|Set the kind (precision) of real variables in biogeochemical models (the `rk` parameter). By default this is equal to the value of `FABM_REAL_KIND` (see above). This setting can be used to reduce precision for biogeochemistry (by assigning it `selected_real_kind(6)`), which can lead to modest performance improvements.|
|`FABM_USE_IEEE_ARITHMETIC`|Use the Fortran 2003 `ieee_arithmetic` module, which enables additional checks (NaN detection) in debug builds. This is `ON` by default; set it to `OFF` for compilers that do not support this module (e.g., gfortran 4.x)|
|`FABM_USE_DO_CONCURRENT`|Use the Fortran 2008 `do concurrent` construct, which benefits performance. This is `ON` by default; set it to `OFF` for compilers that do not support it (e.g., older versions of the PGI Fortran compiler)|
|`FABM_USE_CONTIGUOUS`|Use the Fortran 2008 `contiguous` attribute if the host model supports it. This benefits performance. This is `ON` by default; set it to `OFF` for compilers that do not support it (e.g., gfortran 8.x)|

# Step by step: Windows

We regularly test two methods of compiling FABM on Windows. One is based on the GNU Fortran compiler through the freely available [MinGW-w64](http://mingw-w64.sourceforge.net) compiler suite. The other uses Intel Visual Fortran in combination with Visual Studio (both commercial software).

## MinGW-w64: GNU Fortran on Windows

A step by step procedure for downloading, installing and configuring MinGW-w64 to compile FABM on Windows:

1. To install MinGW-w64, [download](http://sourceforge.net/projects/mingw-w64/) and run the installer.
    * Note: in some cases, you may already have [MinGW](http://www.mingw.org) or [MinGW-w64](http://mingw-w64.sourceforge.net) on your system. For instance, the Enthought Python Distribution and Enthought Canopy already come with MinGW (in their "Scripts" directory). These can be used as is. They may also be in your path (test by executing "mingw32-make"). If so, the next step may be skipped.
2. Add the MinGW install directory to the PATH.
    * To do so on Windows Vista/7: click Start, left-click your user picture in the top right-hand corner of the start menu, click "Change my environment variables". Then, if PATH is not listed among user variables, click the "New..." button, enter "PATH" for "Variable name", and "%PATH%;&lt;mingw_install_dir&gt;\bin" for the variable value. If the PATH variable exists already, select it, click the "Edit..." button, and add ";&lt;mingw_install_dir&gt;\bin" to the end of the variable value. Replace &lt;mingw_install_dir&gt; with the directory where you installed MinGW-w64.
3. Start "CMake (cmake-gui)" (make sure you have [CMake](http://www.cmake.org) 3.0 or later installed first).
4. Browse the 'Where is the source code' to the desired source directory (see e.g. the above quick start instructions)
5. Browse the 'Where to build the binaries' - e.g. C:\Users\<user name>\build\fabm-0d (replace "fabm-0d" with a name that is appropriate for the driver you want to build FABM for). WARNING: some versions of CMake (e.g., 3.0.2) generate invalid makefiles for MinGW if the build directory is on a remote server (i.e., a path starting with \\\\); to avoid problems, place it on a local or mounted network drive instead.
6. Click the "Configure" button. This first time you do this, CMake asks you to select a build system generator; choose "MinGW Makefiles" and press the "Finish" button.
7. Now all configuration variables for the build system are listed. You can change these according to your preferences. After changing any variable, press the "Configure" button again - additional settings may appear.
8. If all configuration variables are set correctly, and you have clicked the "Configure" button until no new (red-coloured) configuration variables appear, press the 'Generate' button. This creates the MinGW make files.
9. Open a command prompt (run "cmd") and cd to the build directory (not the src directory!) defined above.
10. Type and run "mingw32-make install". Notes:
    * This install files in the directory indicated by the CMake variable `CMAKE_INSTALL_PREFIX`, shown in CMake-Gui.
    * To speed up the build process, you can do a parallel build by providing the argument -j N to mingw32-make, with N being the number of parallel jobs. This number is typically set equal to the number of cores of the machine you build on.
    * The installed files are specific to the currently selected source directory and CMake settings. If you want to build and install again with other settings, you have to go through steps 5-10 again. Typically, you would want to do so in a new, separate build directory.

Whenever you update the FABM source code by pulling in the latest version from the git repository, you have to rerun "mingw32-make install" in all build directories. It is not needed to rerun CMake itself.

## Intel Visual Fortran and Visual Studio

If you have [Intel Visual Fortran](https://software.intel.com/en-us/fortran-compilers) with Visual Studio integration, you can use this to build FABM. Step by step:

1. Start "CMake (cmake-gui)" (make sure you have [CMake](http://www.cmake.org) 3.0 or later installed first).
2. Browse the 'Where is the source code' to the desired source directory. This is the root of the FABM repository when building FABM as library.
3. Browse the 'Where to build the binaries' - e.g. C:\Users\<user name>\build\fabm-0d (replace "fabm-0d" with a name that is appropriate for the driver you want to build FABM for).
4. Click the "Configure" button. This first time you do this, CMake asks you to select a build system generator; select your version of Visual Studio and press OK. Note that Visual Studio build system are generated either for 32-bit builds or for 64-bit architectures (the latter have Win64 appended to the generator name). You can choose either, with the following constraints:
    * If you want to build FABM's python driver, it must be built for the same architecture used by your Python installation. If your python is 32-bit, select generator "Visual Studio &lt;some number and year&gt;". If your python is 64-bit, select "Visual Studio &lt;some number and year&gt; Win64". 
    * If you want to build GOTM or FABM's 0d driver with NetCDF support, it is easiest to use the NetCDF libraries that come with GOTM (that's the default). These are 32-bit, so you then need to select a 32-bit generator.
5. Now all configuration variables for the build system are listed and you can change them according to your preferences. After changing any variable, press the "Configure" button again - additional settings may appear.
6. If all configuration variables are set correctly, and you have clicked the "Configure" button until no new (red-coloured) configuration variables appear, press the 'Generate' button. This creates the Visual Studio solution and projects.
7. Open Visual Studio, and open the solution (<PROJECTNAME>.sln) that CMake has created in the build directory chosen in CMake.
8. To build and install the FABM libraries, right-click the "INSTALL" project in the solution explorer, and choose "Build" (if you only want to build, choose "Build", "Build Solution" in the top menu).

Whenever you update the FABM source code by pulling in the latest version from the git repository, we advise that you re-open CMake, select the original build directory, and click Configure, followed by Generate. After that, you can choose "Build" in Visual Studio, which should then recompile any updated files.

# Step by step: Linux and Mac OS

To check whether you have [CMake](http://www.cmake.org) installed, try executing `cmake --version`. If cmake is available, this command will also show its version number. Check this; you need 3.0 or higher. If `cmake` returns "command not found", cmake will need to be [installed first](https://cmake.org/install/) - this is generally easy, as CMake has no external dependencies.

When using cmake, building happens in three phases: First you create a build configuration, then you build the source code, and finally you install it.

## Creating a build configuration

A build configuration is placed in a separate directory. The location of this directory is not relevant to either FABM or any host models that depend on FABM - it is your choice only. Whatever directory you choose, make sure that it is empty!

CMake advocates 'out of source' builds. Here we create a FABM specific build directory in `$HOME`:

```bash
cd
mkdir -p build/fabm
cd build/fabm
```
 
When you are in the directory where you want FABM to build, you run `cmake` with two arguments:

* The path to the FABM source code. This is the root of the FABM repository.
* The host to compile FABM for. This is specified by adding argument `-DFABM_HOST=<HOSTNAME>`, where `<HOSTNAME>` must match the name of one of the directories in src/drivers, e.g., mom5, fvcom, roms.

Thus, if you have created the build directory as above, you can do:

```bash
# In the build directory:
cmake <FABMDIR> -DFABM_HOST=mom5
```

This creates a set of make files that can be used to build FABM. 

The build configuration can be customized by providing additional arguments to cmake:

* CMake will do its best to detect a suitable Fortran compiler. If this fails, or if you want to manually specify another compiler, you can do so by adding `-DCMAKE_Fortran_COMPILER=<COMPILER>` in the call to cmake. Here, `<COMPILER>` is the Fortran compiler executable. We have found this to be necessary on Cray systems that use the `ftn` compiler wrapper scripts; specifying `-DCMAKE_Fortran_COMPILER=ftn` then assures the compiler is found.
* By default, FABM is compiled as "release" version. That is, compiled code will be optimized to maximize performance and it will not contain debug information. If you instead want to compile a "debug" version, add argument `-DCMAKE_BUILD_TYPE=Debug`.
* The build configuration defines where the compiled FABM files will be installed. By default, this is `~/local/fabm/<HOSTNAME>`, under which `lib` and `include` subdirectories will be created. If you want to change the installation directory, you can do so by adding `-DCMAKE_INSTALL_PREFIX=<PATH>` in the call to cmake. Here, `<PATH>` is the directory where the FABM files (include files, libraries) for the currently selected host should be installed.

## Building

After cmake has created your build configuration, building the code is usually easy:

```bash
make
```

This builds the FABM libraries (and for some hosts, executables). These are placed in the build configuration directory.

## Installing

Installation copies all files associated with FABM (libraries, Fortran module files) to their appropriate locations. This is done by executing:

```bash
make install
```

# Building FABM with multiple compilers

The default installation directory of FABM (e.g., `~/local/fabm/<HOSTNAME>`) does not reference the name of the Fortran compiler used. Therefore, builds with different compilers will install in the same directory. If you consecutively build and install FABM with different Fortran compilers, only the final build/install will be left in the installation directory.

If you want to provide simultaneous access to FABM versions built with different compilers (e.g., an ifort version and  gfortran version), this can be achieved by explicitly specifying the installation path with `-DCMAKE_INSTALL_PREFIX=<PATH>` in the call to cmake. Here, `<PATH>` is the directory where FABM should be installed. For instance, you could create separate build directories for ifort and gfortran builds, and run cmake with `-DCMAKE_INSTALL_PREFIX=~/local/fabm-gfortran/<HOSTNAME>` in the former, and cmake with `-DCMAKE_INSTALL_PREFIX=~/local/fabm-ifort/<HOSTNAME>` in the latter.

A similar strategy can be used to provide simultaneous access to FABM versions with different build types, e.g., Release, Debug. In that case you would specify `-DCMAKE_INSTALL_PREFIX` and `-DCMAKE_BUILD_TYPE`.

### Tips
Below are two scripts that will configure and keep hosts 0d, gotm and python up to date for ifort and gfortran compilers. The script can very easy be modified according to other needs. Providing the command line argument 'clean' will not build but clean all targets.
Putting the script in e.g. ~/build/fabm a simple '. ./build_all' will keep FABM updated.
Note that NetCDF specific settings are obtained through nf-config - which most be in the path and properly invoked according to the chosen Fortran compiler. These scripts are only provided as inspiration.

configure_all

```bash
#!/bin/sh

# This script relies on environment variables:
# * FABMDIR must be set to the path to the FABM source code
# * GOTMDIR must be set to the path to the [GOTM](https://github.com/gotm-model/code) source code
# Alternatively, you can set both these variables here.

compilers="gfortran ifort"

# 0d
host=0d
cd $host
for compiler in $compilers; do
   cd $compiler
   cmake $FABMDIR -DCMAKE_Fortran_COMPILER=$compiler -DFABM_HOST=$host -DGOTM_BASE=$GOTMDIR
   cd ..
done
cd ..

# gotm
host=gotm
cd $host
for compiler in $compilers; do 
   cd $compiler
   cmake $FABMDIR -DCMAKE_Fortran_COMPILER=$compiler -DFABM_HOST=$host
   cd .. 
done
cd .. 

# python
host=python
cd $host
cmake $FABMDIR -DCMAKE_Fortran_COMPILER=$compiler -DFABM_HOST=$host
cd ..
```

build_all

```bash
#!/bin/sh

old=`pwd`
cd ~/FABM/fabm-git
git pull
cd $old

if [ "$1" != "" ]; then
   action=$1
   echo "doing a "$action 
else
   action=install
fi

np=-j8

compilers="gfortran ifort"
hosts="0d gotm"

for host in $hosts; do
  cd $host
   for compiler in $compilers; do
      cd $compiler
      make $np $action
      cd ..
   done
   cd ..
done

cd python
make $np $action
cd ..
```
