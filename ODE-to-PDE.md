### ODE to PDE
Converting an ODE (non-spatial SBML) model to a PDE (spatial SBML) model

#### ODE

we start with a non-spatial SBML model, which contains reactions of the form
- d`AMOUNT`/dt = stoich_coeff * R(`CONCENTRATIONS`)
  - LHS is rate of change of total *amount* of a species in a compartment
  - RHS function R takes *concentrations* of species in a compartment (and possibly of species in a neighbouring compartment)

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
   - want to convert to a reaction term on the membrane, i.e. d`CONCENTRATION`/dt
   - for pixel based simulation
      - area = (pixel_width * 1)
      - `AMOUNT`/time = J * (pixel_width * 1)
      - `CONCENTRATION`/time = J * (pixel_width * 1) / (pixel_volume)
      - if volume unit is just length^3, then this becomes J/pixel_width or J/membrane_width
      - but in our case not generally the case, so need to distinguish volume and length
      - can do e.g. d`CONCENTRATION`/dt = J * (pixel_width * 1 * number_of_compartment_pixels) / (compartment_volume)
      - or with units factor d`CONCENTRATION`/dt = (J/membrane_width) (`LENGTH UNIT`^3/`VOLUME UNIT`)
   - for DUNE simulation
      - have explicit membrane with known width
      - but don't know size of element, so have to use units factor version above
      - therefore should use it for pixel as well
