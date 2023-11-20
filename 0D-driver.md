# FABM's 0D driver

The 0d driver allows you to run FABM models in a "fully-mixed box", under arbitrary (time-varying) environmental forcing.

It builds on functionality of the General Ocean Turbulence Model (GOTM) for input-output, time integration algorithms and calculation of density and solar radiation. Therefore, the [the source code of the latest stable release of GOTM](https://github.com/gotm-model/code/releases) is needed when you build the 0D driver. If you build with NetCDF output support (the default; see also the `FABM_USE_NetCDF` option below), you will additionally need the NetCDF library with its Fortran library interfaces (for Windows, this is included with GOTM).


| CMake setting | value |
|---|---|
|Source directory|`<FABMDIR>/src/drivers/0d`|
|Additional required arguments|`GOTM_BASE=<GOTMDIR>`|
|Optional arguments|`FABM_USE_NetCDF=OFF` to disable NetCDF support (`ON` by default)|

In a terminal window, the following usualy suffices to build:

```bash
mkdir build
cd build
cmake <FABMDIR>/src/drivers/0d -DGOTM_BASE=<GOTMDIR>
cmake --build . --target install
```

This creates a executable at `~/local/fabm/0d/bin/fabm0d` on Linux and Mac, and at `%LOCALAPPDATA%\fabm\0d\bin\fabm0d.exe` on Windows.
