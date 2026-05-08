<p align="center" width="100%">
  <img src="wiki/images/FABM_1.jpg"/>
</p>

The Framework for Aquatic Biogeochemical Models (FABM) is a Fortran 2003 programming framework for biogeochemical models of marine and freshwater systems. It acts as match maker between a wide range of hydrodynamic and biogeochemical models, developed by research groups all over the world.

 FABM makes it possible to develop biogeochemical models as a set of stand-alone, process-specific modules. These can be combined at runtime to create custom models tailored to a specific subject or region. This modular approach has been adopted to implement several large ecosystem models in FABM, including [ERSEM](https://pml.ac.uk/projects/ersem-european-regional-seas-ecosystem-model/), [BFM](http://www.bfm-community.eu), [PISCES](https://www.pisces-community.org) (marine),
 and [WET/PCLake](https://projects.au.dk/wet/for-developers/) (freshwater). FABM has also been used to model suspended sediment, redox chemistry, microplastics, seagrass, [spectrally resolved irradiance](https://doi.org/10.5281/zenodo.4594276) and structured populations of [fish](https://doi.org/10.1016/j.pocean.2026.103701) and [bivalves](https://www.amemr.com/uploads/7/6/4/3/76438943/amemr17_poster.pdf).

<p align="center" width="100%">
  <img src="wiki/images/hosts_and_bgc_small_v2.png"/>
</p>

 FABM has been coupled to many hydrodynamic models including GOTM, ROMS, NEMO, MOM, HYCOM, FVCOM and SCHISM. It works from 1D to 3D, on any scale from lakes and estuaries to global, it handles structured and unstructured grids and any type of vertical coordinate including isopycnal. FABM can be [directly accessed from Python](https://fabm.net/python) and also comes with a stand-alone box model driver.

 FABM is used across the world by a large number of research groups:

<p align="center" width="100%">
  <img src="wiki/images/fabm_map.png"/>
</p>

 FABM is suitable for operational use: it is a core component of the [Copernicus Marine Service](https://marine.copernicus.eu) (European North-West Shelf, Arctic and Baltic).

 FABM is mature software that has been continuously developed since 2009. It is based on modern standards: it is coded in object-oriented Fortran 2003, has a build system based on [CMake](https://cmake.org), and uses [YAML](https://en.wikipedia.org/wiki/YAML) files for configuration. Every commit to the code is automatically tested with a range of compilers:

[![Build and test](https://github.com/fabm-model/fabm/actions/workflows/fabm.yml/badge.svg?branch=master)](https://github.com/fabm-model/fabm/actions/workflows/fabm.yml)

 The latest FABM code is available [on GitHub](https://fabm.net/code). Stable releases are published on Zenodo and have their own DOI:

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.3774497.svg)](https://doi.org/10.5281/zenodo.3774497)
