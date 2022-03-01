FABM comes with a number of examples and third-party biogeochemical models. In addition, several people, research organizations and companies develop and maintain their own suites of FABM-based biogeochemical models. In many cases, those are publicly available can can be included while compiling FABM. This page provides a non-exhaustive overview of biogeochemical available in/for FABM.

[Configuration files](Setting-up-a-simulation) for the built-in biogeochemical models are provided in [the `testcases` directory](../tree/master/testcases); to use them, pick one of these and copy it to your model setup directory as [`fabm.yaml`](Setting-up-a-simulation). The source code for the built-in models is located in [the `src/models` directory](../tree/master/src/models).

Biogeochemical models that are externally maintained can often be found on GitHub. In general, they can be built as part of a normal FABM compilation _without making any changes to the FABM source code_. Instead, you provide arguments to `cmake` to specify the name and source code location of externally maintained models. This is done with the arguments `-DFABM_INSTITUTES=<INSTITUTE-NAMES>` and `-DFABM_<INSTITUTE>_BASE=<DIR>`. The `FABM_INSTITUTES` argument is a semicolon-separated list of institute names. Each of those names can either be the name of a subdirectory under [`src/models`](../tree/master/src/models), or a name of an external biogeochemical model codebase. For each external codebase, you additionally need to point FABM to the directory with the source code by specifying `-DFABM_<INSTITUTE>_BASE=<DIR>`. For instance, to build FABM with [the PISCES model](../../../BoldingBruggeman/fabm-pisces), use `-DFABM_INSTITUTES=pisces -DFABM_PISCES_BASE=<PISCES_DIR>`.

## Available models

Note: this is by definition a non-exhaustive list, as people developing FABM models are not in any way required to advertise them. If you have developed FBAM-based biogeochemical models that you would like to see listed here, please let us know at jorn@bolding-bruggeman.com. Note that "applications" column below refers to applications of the mentioned biogeochemical model, not necessarily of the FABM-based codebase.

| Name | Features | Directory, repository or contact | Reference | Applications |
| --- | --- | --- | --- | --- |
| ERSEM | ecosystem model for global to coastal applications, variable stoichiometry, detailed benthic system | https://github.com/pmlmodelling/ersem |  http://ersem.com | [Copernicus Marine Service](https://marine.copernicus.eu) - North West European Shelf |
| PISCES | | https://github.com/BoldingBruggeman/fabm-pisces | [10.5194/gmd-8-2465-2015](https://doi.org/10.5194/gmd-8-2465-2015) | |
| MEDUSA| intermediate complexity biogeochemical model of the marine carbon cycle for climate change and ocean acidification studies | https://github.com/FABM-MEDUSA/fabm-medusa | [10.5194/gmd-6-1767-2013](https://doi.org/10.5194/gmd-6-1767-2013) |  [UK Earth System Model](https://ukesm.ac.uk) |
| MIZER | | https://github.com/pmlmodelling/fabm-mizer | [10.5281/zenodo.4593394](https://doi.org/10.5281/zenodo.4593394) | |
| Spectral | spectrally resolved direct and diffuse irradiance in atmosphere and oceans | https://github.com/pmlmodelling/fabm-spectral | [10.5281/zenodo.4594276](https://doi.org/10.5281/zenodo.4594276) | |
