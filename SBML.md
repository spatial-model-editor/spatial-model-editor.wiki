SBML notes

- SIds and Namespaces
  - most objects are in the global (`Model`) namespace, and need to have unique `SId`s
  - exceptions:
     - `UnitDefinition`s - only have to be unique w.r.t other unitdefs
     - `LocalParameter`s - only have to be unique within a reaction (and in the event of a name clash with a global namespace variable, the local parameter takes precedence)
     - spatial variables have `SpId`s and live in the `Geometry` namespace