FABM comes with a number of examples and third-party biogeochemical models. In addition, several people, research organizations and companies develop and maintain their own suites of FABM-based biogeochemical models. In many cases, those are publicly available can can be included while compiling FABM. This page provides a non-exhaustive overview of biogeochemical available in/for FABM.

Configuration files for the built-in biogeochemical models are provided in the testcases directory; to use them, pick one of these and copy it to your model setup directory as `fabm.yaml`. The source code for the built-in models is located in the src/models directory.

Biogeochemical models that are externally maintained can often be found on GitHub. In general, they can be built as part of a normal FABM compilation _without making any changes to the FABM source code_. Instead, you provide arguments to `cmake` to specify the name and source code location of externally maintained models. This is done with the arguments `-DFABM_INSTITUTES=<INSTITUTE-NAMES>` and `-DFABM_<INSTITUTE>_BASE=<DIR>`. The `FABM_INSTITUTES` argument is a semicolon-separated list of institute names. Each of those names can either be the name of a subdirectory under `src/models`, or a name of an external biogeochemical model codebase. For each external codebase, you additionally need to point FABM to the directory with the source code by specifying `-DFABM_<INSTITUTE>_BASE=<DIR>`. For instance, to build FABM with the PISCES model, use `-DFABM_INSTITUTES=pisces -DFABM_PISCES_BASE=<PISCES_DIR>`.



