### Issues when converting an ODE model to a PDE

### ODE
- non-spatial SBML model contains reactions of the form
- d AMOUNT / dt = stoich_coeff * R(CONCENTRATIONS)
  - LHS is rate of change of total *amount* of a species in a compartment
  - RHS function R takes *concentrations* of species in a compartment (and possibly of species in a neighbouring compartment)

### PDE
- in spatial SBML models we can set `isLocal=true` for the reaction
  - for a reaction within a compartment, the LHS is then d CONCENTRATION / dt
  - for a reaction between compartments, the LHS is then FLUX, i.e. AMOUNT / time / area, where area is the area of the membrane between the two compartments

#### SBML
- the inputs to a reaction in SBML are concentrations of species, i.e. local, or *intensive* variables
- the outputs however are amounts of species: the total amount in the compartment, i.e. global or *extensive* variables
- the difference between the two for an ODE is just a compartment volume factor
- to construct a PDE we need reactions to be local, i.e. we need the concentration rather than the amount

#### within a compartment
- when constructing the PDE, we choose to divide the reaction term output by the compartment volume to get a value in terms of concentration
- for the spatially invariant case, the resulting PDE will produce the same results as the original ODE
- note: we should do this division for the actual rate equation in the SBML document (parse it symbolically and simplify), and then set the Spatial extension reaction parameter `isLocal=true`: this means that the output of the reaction is a local concentration rather than an amount.

#### between two compartments
- reactions involving species in two compartments are assumed to take place on the membrane separating them
- again the inputs are concentrations, but the output is a total amount
- we choose to divide the reaction term output by the *length* of the membrane separating the two compartments
- unlike above, the length of the membrane is not in the original model, but we would measure it (by counting pixels)
- as above, for the spatially invariant case, this means the total flux between the compartments will be the same as for the ODE
- also as above, we should set the `isLocal` parameter to true
