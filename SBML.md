SBML notes

- Namespaces
  - most objects are in global namespace, and need to have unique `SId`s
  - except `UnitDefinition`s - only have to be unique w.r.t other unitdefs
  - and `LocalParameter`s - only have to be unique within a reaction (and local parameter takes precedence over a model parameter if they have the same Id)