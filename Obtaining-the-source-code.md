# Obtaining FABM

FABM code and test cases are available from the Git repository at [GitHub](https://github.com/fabm-model/code). We recommend you get the code from there with a [Git](http://git-scm.com) client; that will enable you to stay up to date with the code in the future. Alternatively, you can download the last release of the code as a compressed file from the [releases section](https://github.com/fabm-model/code/releases).

## Linux, Mac OS X

On most Linux-like systems (UNIX/Linux/Mac OS X), a Git client is already installed. You can then obtain the FABM source code systems by executing: 

```bash
git clone git://git.code.sf.net/p/fabm/code fabm-git
```

This will create a new `fabm-git` directory in the current working directory, containing among others the following subdirectories: 

|Directory  |Contents                                       |
|-----------|-----------------------------------------------|
|`src`      |Fortran source code                            |
|`include`  |include files used by the Fortran preprocessor |
|`testcases`|test cases                                     |

If you have successfully downloaded the FABM source code, you will at any later time be able to update to its latest version by executing `git pull` from the directory with the FABM source code. 

## Windows

On Windows, a graphical client such as [TortoiseGit](http://code.google.com/p/tortoisegit/) can be used to obtain the source code from the Git repository. Note that TortoiseGit also requires [Git for Windows](https://git-for-windows.github.io) to be installed.

After Git for Windows and TortoiseGit are installed, you obtain the FABM source code by right-clicking in Windows Explorer within the directory where you want to place the source code directory, and choosing "Git Clone...". In the window that appears, set "URL" to `git://git.code.sf.net/p/fabm/code`, set "Directory" to the path where you want the source code (recommended: `<CURRENT_DIRECTORY>\fabm-git`) and click OK. This should download the latest code.

If you have successfully downloaded the FABM source code, you will at any later time be able to update to its latest version by right-clicking the directory with the source code, choosing "Git Sync...", and clicking the "Pull" button.

# Very important - prerequisites for continuing

In order to be able to compile FABM in any version the following three conditions must be met:

1. CMake - version equal or above 2.8 - must be installed.
2. A supported [Fortran 2003](https://sourceforge.net/p/fabm/wiki/cmake/#supported-compilers) compliant compiler must be installed, working and in the users $PATH. FABM will very likely compile with other F2003 compliant compilers but we do not have not been able to test/verify it.
3. Any use of [NetCDF](http://www.unidata.ucar.edu/software/netcdf) - on the host side - requires that the NetCDF-library is compiled with the same Fortran compiler as used for compiling FABM. For the VisualStudio solution under Windows pre-compiled NetCDF libraries are provided.

Only if these conditions are met - [proceed](https://sourceforge.net/p/fabm/wiki/cmake/). Any questions relating to getting the prerequisites into place does NOT belong on the [FABM-uses](https://groups.google.com/forum/#!forum/fabm-users) or [FABM-devel](https://groups.google.com/forum/#!forum/fabm-devel) mailing lists.