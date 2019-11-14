### Converting an ODE (non-spatial SBML) model to a PDE (spatial SBML) model

#### ODE
we start with a non-spatial SBML model, which contains reactions of the form
- d`AMOUNT`/dt = stoich_coeff * R(`CONCENTRATIONS`)
  - LHS is rate of change of total *amount* of a species in a compartment
  - RHS function R takes *concentrations* of species in a compartment (and possibly of species in a neighbouring compartment)

#### PDE
- in spatial SBML models we can set `isLocal=true` for the reaction
  - for a reaction within a compartment
     - the LHS is then d CONCENTRATION / dt
     - the reaction occurs locally at every point within the compartment
  - for a reaction between compartments
     - the LHS is then FLUX, i.e. AMOUNT / time / area, where area is the area of the membrane between the two compartments
     - the reaction only occurs on the membrane, i.e. the boundary between the two compartments containing the species involved in the reaction

#### Automatic conversion

- for a reaction within a compartment
   - we can divide the reaction rate by the *compartment volume* on import
   - this can be done analytically using existing `symbolic` class
   - then use this new reaction rate and set `isLocal=true`
   - for the spatially homogeneous case this PDE is then equivalent to the original ODE
   - see [#101](/lkeegan/spatial-model-editor/issues/101)

- for a reaction between two compartments
   - we can divide the reaction rate by the *membrane area* (membrane length * unit length in our case)
   - area is not a known quantity on import of model, as it depends on the geometry
   - could do this when user first assigns geometry, maybe optionally?
   - then use this new reaction rate and set `isLocal=true`
   - for spatially homogeneous & infinite diffusion case this PDE is equivalent to the original ODE
   - see [#102](/lkeegan/spatial-model-editor/issues/102)

