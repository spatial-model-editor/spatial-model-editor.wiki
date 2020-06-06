Some notes from reading the SBML [spatial spec](https://sourceforge.net/p/sbml/code/HEAD/tree/trunk/specifications/sbml-level-3/version-1/spatial/specification/spatial-v1-sbml-l3v1-rel0.95.pdf)

- (3.3.1) all spatial objects have an `SpId`, which is in a different namespace to the usual `SId` of SBML objects 

- (3.6) SBML `Compartment` has a `CompartmentMapping` which specifies:
  - `domainType` which defines the physical shape of the compartment
  - `unitSize` which is the fraction of the `domainType` to use (??), which I guess we'll just set to 1

- (3.8) SBML `Parameter` can be extended in two ways:
  - `spatialSymbolReference` allows core SBML to refer to a spatial object (e.g. to be able to use the x, y coordinates in initial assignments of species concentration)
  - the parameter can be set to one of `advectionCoefficient`, `boundaryCondition`, `diffusionCoefficient`

- (3.12) Species boundary conditions (both at compartment and model boundaries) are implicitly zero-flux boundary conditions if not specified

- (3.18.2) In a 2d model: `DomainType` for a compartment should have 2 dimensions, while for a membrane between two compartments it should have 1 dimension.
