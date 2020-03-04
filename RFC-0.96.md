[this RFC is under development and subject to change; please do not comment on it until announced on fabm-devel]

# Request For Comments: FABM API 1.0

This is the first update in preparation for the 1.0 release of FABM. It includes changes to FABM's host API, that is, the set of interfaces that link FABM and its host (typically a hydrodynamic model). These changes are designed to simplify the API, eliminate inconsistencies, and at the same time make the API more powerful. **The FABM couplers developed for most hydrodynamic models will require small changes to become compatible with FABM 0.96.** As the 0.96 update does not change FABM's biogeochemical API, biogeochemical models included in/linked to FABM do not require any change at this time.

## Backward compatibility

The biogeochemical APIs (the set of routines linking FABM and biogeochemistry) are not affected. Thus, existing biogeochemical code will function as before. ****However, changes to the host API (the set of routines for communication between FABM and a hydrodynamic model) are not backward compatible, as described below.****

To facilitate migration to the new FABM version, a new `fabm_v0_compatibility` module has been created that makes many APIs available under their original names. By adding `use fabm_v0_compatibility` you can minimize the changes needed to get your host working with FABM 1.0. However, this is not a long term solution. This compatibility module will ultimately disappear and we therefore recommend you move to the new conventions outlined below.

You can detect which FABM version is used at compile time: preprocessor symbol `_FABM_API_VERSION_` will be 1 for FABM 1.0, and 0 for earlier versions. Thus, after migrating your coupler to FABM 1.0, you can add something like

```
#include fabm_version.h
#if _FABM_API_VERSION_ < 1
#  error You need FABM 1.0 or later
#endif
```

By placing that early in your source code, the user will eb informed about the need for a recent FABM, instead of getting a large number of errors about undefined symbols.

## Renamed public methods and types

To ensure that `use fabm` does not import names that might already exist in the host namespace, all public FABM types are prefixed with `type_fabm_`, just like public methods are prefixed with `fabm_`. Additional name changes are implemented for consistency (`type_bulk_variable_id`) and simplicity (`type_external_variable`, `type_horizontal_state_variable_info`).

| Old name                            | New name                            |
| ----------------------------------- | ----------------------------------- |
| type_model                          | type_fabm_model                     |
| type_external_variable              | type_fabm_variable                  |
| type_horizontal_state_variable_info | type_fabm_horizontal_state_variable |
| type_bulk_variable_id               | type_fabm_interior_variable_id      |
| type_horizontal_variable_id         | type_fabm_horizontal_variable_id    |
| type_scalar_variable_id             | type_fabm_scalar_variable_id        |

## Model creation

To improve the performance of object-oriented access to a FABM model, it needs to be declared as class pointer, for instance:

`class (type_fabm_model), pointer :: model`

At the same time, the name and syntax of the model creation function is changed from

`call fabm_create_model_from_yaml_file(model, ...)`

to

`model => fabm_create_model(...)`

## Access API methods through the model object

As soon as the model object is created (by calling `fabm_create_model`), access to FABM APIs should happen by calling methods associated with the model object. Typically, this means that calls such as `call fabm_set_domain(model, ...)` need to be replaced by `call model%set_domain(model, ...)`.

| Old syntax                                | New syntax                           |
| ----------------------------------------- | ------------------------------------ |
| fabm_initialize(model, ...)               | model%initialize(...)                |
| fabm_finalize(model, ...)                 | model%finalize(...)                  |
| fabm_set_domain(model, ...)               | model%set_domain(...)                |
| fabm_set_mask(model, ...)                 | model%set_mask(...)                  |
| fabm_check_ready(model, ...)              | **model%start(...)**                 |
| fabm_initialize_state(model, ...)         | model%initialize_interior_state(...) |
| fabm_initialize_surface_state(model, ...) | model%initialize_surface_state(...)  |
| fabm_initialize_bottom_state(model, ...)  | model%initialize_bottom_state(...)   |
| fabm_do(model, ...)                       | model%get_interior_sources(...)      |
| fabm_do_surface(model, ...)               | model%get_surface_sources(...)       |
| fabm_do_bottom(model, ...)                | model%get_bottom_sources(...)        |
| fabm_get_vertical_movement(model, ...)    | model%get_vertical_movement(...)     |
| fabm_check_state(model, ...)              | model%check_interior_state(...)      |
| fabm_check_surface_state(model, ...)      | model%check_surface_state(...)       |
| fabm_check_bottom_state(model, ...)       | model%check_bottom_state(...)        |
| fabm_get_conserved_quantities(model, ...) | model%get_interior_conserved_quantities(...) |
| fabm_get_horizontal_conserved_quantities(model, ...) | model%get_horizontal_conserved_quantities(...) |
| fabm_link_interior_data(model, ...)       | model%link_interior_data(...)        |
| fabm_link_horizontal_data(model, ...)     | model%link_horizontal_data(...)      |
| fabm_link_scalar(model, ...)              | model%link_scalar(...)               |
| fabm_link_interior_state_data(model, ...) | model%link_interior_state_data(...)  |
| fabm_link_bottom_state_data(model, ...)   | model%link_bottom_state_data(...)    |
| fabm_link_surface_state_data(model, ...)  | model%link_surface_state_data(...)   |
| fabm_get_interior_data(model, ...)        | model%get_interior_data(...)         |
| fabm_get_horizontal_data(model, ...)      | model%get_horizontal_data(...)       |
| fabm_get_scalar_data(model, ...)          | model%get_scalar_data(...)           |
| fabm_get_interior_diagnostic_data(model, ...)   | model%get_interior_diagnostic_data(...)   |
| fabm_get_horizontal_diagnostic_data(model, ...) | model%get_horizontal_diagnostic_data(...) |

The following are removed altogether:

* fabm_get_light_extinction
* fabm_get_albedo
* fabm_get_drag
* fabm_get_light

## Call order when retrieving source terms

1. Before you retrieve model source terms (`model%get_interior_sources`, `model%get_bottom_sources`, `model%get_surface_sources`), you must call `model%prepare_inputs`. This ensures that all variables that the source routines depend on are computed. This replaces calls to `fabm_update_time`, `fabm_get_light_extinction`, `fabm_get_light`, which together achieved the same in the past. `model%prepare_inputs` optionally takes arguments for the current time, year, month, day, just like `fabm_update_time` did before.
2. The routines that return sources (`model%get_interior_sources`, `model%get_bottom_sources`, `model%get_surface_sources`) can be called in any order.
3. After you retrieve model source terms, you must call `model%finalize_outputs`. This ensures that diagnostics unrelated to source routines are computed.

Both `model%prepare_inputs` and `model%finalize_outputs` operate on the entire model domain. They therefore do not take spatial indices as argument.