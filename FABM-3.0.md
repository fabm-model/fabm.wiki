**The changes described below are staged for release as FABM 3.0 in October 2025.**

FABM 3.0 is in most respects a minor release and it is _fully backwards compatible_ with all biogeochemical models and couplers that worked with FABM 2.0. It receives a new major version number only because it adds new features to the Application Programming Interfaces for coupling to physical models (the "host API").

As part of this release, the preprocessor variable `_FABM_API_VERSION_` in `fabm_version.h` increases from 2 to 3. This allows a coupler to distinguish whether it is being built against FABM ≤ 2 or FABM 3. It can then wrap code that uses version-3-specific features (see below) with `#if _FABM_API_VERSION_ > 2` ... `#endif`. The resulting code will be compatible with FABM 3 as well as earlier versions.

## Host API extensions

FABM 3.0 adds a new `part_of_state` member (a logical) to diagnostic variables. Variable for which this flag is `.true.` should be included in any snapshot of the model state, for instance, in restart files.

The `part_of_state` flag will be `.true.` for two categories of variables:
* Diagnostic variables for which the old value is used to compute values for the new time step. These are diagnostics for which the "owning" biogeochemical model instance requests read access (see the end of section https://github.com/fabm-model/fabm/wiki/Developing-a-new-biogeochemical-model#diagnostic-variables), or diagnostics that another model instance requests with `<TARGET_NAME>@old` in its coupling section.
* Variables used by FABM to calculate time-filtered inputs, for instance, a moving average or a moving maximum of another variable.

As FABM's time filters use scalar (zero-dimensional) variables to track the model time, among others, FABM 3.0 also adds a new "scalar" category of diagnostic variables, just so they can be flagged with `part_of_state` an included in restarts. The list of scalar diagnostic variables is available as `<MODEL>%scalar_diagnostic_variables`, which is newly added next to the existing `<MODEL>%interior_diagnostic_variables` and `<MODEL>%horizontal_diagnostic_variables`.

Both new elements are also exposed in pyfabm, as the new `part_of_state` attribute of diagnostic variables and as the list `<MODEL>.scalar_diagnostic_variables`.