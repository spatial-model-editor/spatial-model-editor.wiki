Some notes from reading the SBML [spatial spec](https://sourceforge.net/p/sbml/code/HEAD/tree/trunk/specifications/sbml-level-3/version-1/spatial/specification/spatial-v1-sbml-l3v1-rel0.95.pdf)

- (3.3.1) all spatial objects have an `SpId`, which is in a different namespace to the usual `SId` of SBML objects 

- (3.6) `Compartment` has a `CompartmentMapping` which specifies:
  - `domainType` which defines the physical shape of the compartment
  - `unitSize` which is the fraction of the `domainType` to use (??), which I guess we'll just set to 1