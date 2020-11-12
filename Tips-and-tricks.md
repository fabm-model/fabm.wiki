## Speed up compilation by including only a subset of biogeochemical models

By default FABM includes biogeochemical models from all "institute directories" under [`src/models`](../tree/master/src/models). You can restrict this to a subset of directories by providing `-DFABM_INSTITUTES=<INSTITUTES>` as argument to cmake. Here, `<INSTITUTES>` is a semi-colon separated list of institute names.

## Efficient debugging by compiling in "debug mode"

While you are developing new biogeochemical models or couplers that link FABM with a new host, it is highly recommended to compile FABM in debug mode. This is done by providing `-DCMAKE_BUILD_TYPE=debug` as argument to cmake. In debug mode, FABM performs many more runtime checks. For instance, it verifies whether biogeochemical models actually provide values for the diagnostics they have registered, and it checks the extent of arrays provided by the host model. This comes at the expense of computational performance and is therefore not recommended for production runs. It is very useful for debugging though.
