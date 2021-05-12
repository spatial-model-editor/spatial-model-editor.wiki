How we convert an ODE (non-spatial SBML) model to a PDE (spatial SBML) model

#### ODE

we start with a non-spatial SBML model, which contains reactions of the form
- d`AMOUNT`/dt = stoich_coeff * R(`CONCENTRATIONS`)
  - LHS is rate of change of total *amount* of a species in a compartment
  - RHS function R takes *concentrations* of species in a compartment (and possibly of species in a neighbouring compartment)

Note that the compartment where a reaction should take place is generally not specified - since this makes no difference to the interpretation of an ODE model. However for a PDE model it does make a difference: either a reaction can take place everywhere within a compartment, or it can take place on the membrane between two compartments.

Sometimes looking at the species involved it is clear which of these is correct, e.g. if species from two neighbouring compartments are involved the reaction must be a membrane reaction.
But a reaction that only involves species from a single compartment could be a compartment or membrane reaction.

#### PDE

in a spatial SBML model we can set `isLocal=true` for a reaction
  - for a reaction *within* a compartment
     - the LHS is then d`CONCENTRATION`/dt
     - the reaction occurs locally at every point within the compartment
  - for a reaction *between* compartments
     - the LHS is then `FLUX`, i.e. `AMOUNT` / unit time / unit area
     - where area refers to the area of the membrane between the two compartments
     - the reaction only takes place on the membrane, i.e. the boundary between the two compartments containing the species involved in the reaction

#### Automatic conversion

- for a reaction within a compartment
   - we divide the reaction rate R by the *compartment volume* on import
   - we then set `isLocal=true` (which implies the LHS of reaction is now in terms of `CONCENTRATION`)
   - for the spatially homogeneous case this PDE is then equivalent to the original ODE
   - see [#101](/lkeegan/spatial-model-editor/issues/101)

- for a reaction between two compartments
   - we divide the reaction rate R by the *membrane area* (membrane length * unit length in our case)
   - as this is not a known quantity on import of model, we do it when the user assigns the geometry
   - we then set `isLocal=true` (which implies the LHS of reaction is now a flux of `AMOUNT`/area/time)
   - for spatially homogeneous & infinite diffusion case this PDE is equivalent to the original ODE
   - note: it might be preferable in the future to:
      - not divide T by the membrane area
      - this introduces an arbitrary constant into the expression: not very transparent
      - also the rescaling is of limited use, since the dynamics will in any case be different
      - instead we could inform user of the change in meaning of the equation on import
      - and identify some simple cases (passive diffusion, etc) where the appropriate constant to rescale can be identified in the expression, and offer to rescale that with the membrane area
   - see [#102](/lkeegan/spatial-model-editor/issues/102)

#### Simulation

- reaction within a compartment
   - we have directly the PDE reaction term we need
- reaction between compartments
   - have a flux J of `AMOUNT`/area/time crossing the membrane
   - need a reaction term on the membrane, i.e. d`CONCENTRATION`/dt
   - J / membrane_width gives `AMOUNT`/`length`^3/time
   - then need to convert the `length`^3 to `volume`
   - d`CONCENTRATION`/dt = J / (membrane_width * units_factor)
   - where units_factor = `volume_unit`/`length_unit`^3

