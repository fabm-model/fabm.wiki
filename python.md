FABM comes with a "pyfabm" package for [the Python programming language](http://www.python.org). This package enables you to access FABM's biogeochemical models directly from Python. For instance, you can enumerate a model's parameters and variables, or obtain temporal derivatives and diagnostics for any given environment and model state. In combination with a Python-based time integration scheme (e.g., [scipy.integrate.solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html)), this also allows you to perform model simulations.

You can try pyfabm online without installing anything:

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/fabm-model/fabm.git/HEAD?urlpath=lab%2Ftree%2Ftestcases%2Fpython%2Fsimulation.ipynb)

# Build and install

First, obtain the FABM code from GitHub. You can either [download the latest official release of the source code as a zip or tar.gz file](../releases), or [check out the current developer's version of the code from its git repository](..) (recommended!)

You will need:
* [CMake](http://www.cmake.org), version 3.12 or later
* Python 3.7 or later

To install, open a command line terminal and execute:

```
python -m pip install <FABMDIR>
```

where `<FABMDIR>` is the path to the FABM source code.

If needed, you can customize the installation by creating a `setup.cfg` file in the FABM source directory.
This file could contain, for instance,

```
[build_ext]
cmake_opts=-DFABM_EXTRA_INSTITUTES=foo -DFABM_MOPS_BASE="<FOODIR>"
force=1
debug=1
```

In this example, `cmake_opts` contains any additional options that will be passed to cmake.
`force=1` specifies that the build directory needs to be be emptied before each build.
`debug=1` specifies that FABM should be built in debug mode instead of release mode.

After the pyfabm package has been built and installed, you can access it from python by typing `import pyfabm`.
Please try this before continuing.

# Examples

In addition to examples below, pyfabm comes with several Jupyter Notebooks.
These can be found at [`<FABMDIR>/testcases/python`](../tree/master/testcases/python). You can also try them online: [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/fabm-model/fabm.git/HEAD?urlpath=lab%2Ftree%2Ftestcases%2Fpython%2Fsimulation.ipynb)

## Enumerating variables

```python
import pyfabm
model = pyfabm.Model("fabm.yaml")
for variable in model.state_variables:
   print(f"  {variable.name} = {variable.long_name} ({variable.units})")
```
## Run a simulation

```python
import scipy.integrate
from matplotlib import pyplot
import pyfabm

# Create model (loads fabm.yaml)
model = pyfabm.Model()

# Configure the environment
# Note: the set of environmental dependencies depends on the loaded biogeochemical model.
model.cell_thickness = 10.0
model.dependencies["surface_downwelling_photosynthetic_radiative_flux"].value = 50.0
model.dependencies["downwelling_photosynthetic_radiative_flux"].value = 25.0

# Verify the model is ready to be used
assert model.start(), "One or more model dependencies have not been fulfilled."

# Time derivative
def dy(t, y):
    model.state[:] = y
    return model.getRates()

# Time-integrate over one year (note: FABM's internal time unit is seconds!)
result = scipy.integrate.solve_ivp(dy, [0.0, 365.0 * 86400], model.state)

# Plot results
fig, ax = pyplot.subplots()
ax.plot(result.t / 86400, result.y.T)
ax.legend([variable.path for variable in model.state_variables])
pyplot.show()
```

# Included utilities

pyfabm comes with a number of utilities:

* **fabm_complete_yaml.py** takes a FABM configuration (fabm.yaml) and adds descriptions of all parameters and variables (e.g., long names, units) in comments at the end of each line.
* **fabm_describe_model.py** takes a FABM configuration (fabm.yaml) and writes out a list of all variables contained in the resulting model.
* **fabm_evaluate.py** evaluates a FABM configuration (fabm.yaml) for a particular set of inputs (state variables, environmental dependencies). The values of these inputs can be provided in a YAML file with key: value pairs, in a NetCDF file or on the command line with `-v`/`--values`. This script can be used to diagnose model behaviour under circumstances that are known to cause problems, e.g., they crash 3D simulations.
* **fabm_stress_test.py** takes a FABM configuration (fabm.yaml) and verifies that the resulting biogeochemical model returns valid derivatives under a wide variety of inputs (state variables, environmental dependencies). Different tests can be run, using either random values or extremes for inputs, and running randomized or exhaustive tests.

`make install` puts all above utilities in [your script directory](https://www.python.org/dev/peps/pep-0370/). This directory may be already in your PATH: try running `fabm_complete_yaml.py -h` (Linux, Mac) or `fabm_complete_yaml -h` (Windows) on the command line. If this fails, you will need to add the script directory to your path. Typically, it is `~/.local/bin` on Linux and Mac, and `%APPDATA%\Python\<PYTHON_VERSION>\Scripts` on Windows.

Each of the utilities can be run on the command line with `-h` as argument; this will list information about the script and its command line arguments.

Should you wan to use these scripts as example of how to use pyfabm: they can be found at [`<FABMDIR>/src/drivers/python/pyfabm/utils`](../tree/master/src/drivers/python/pyfabm/utils). 

