### Issues when converting an ODE model to a PDE

#### SBML
- the inputs to a reaction in SBML are concentrations of species, i.e. local, or intensive quantities
- the outputs however are amounts of species: the local species concentration integrated over the entire compartment volume, i.e. global or extensive quantities
- to specify a PDE we need the output as a concentration, i.e. a local quantity
- the difference between the two for an ODE is just a compartment volume factor

#### within a compartment
- we choose to divide the reaction term output by the compartment volume to get a value in terms of concentration, with which we can write down a local term for the PDE
- for the spatially invariant case, the resulting PDE will produce the same results as the original ODE
- note we have an implicit dependence of the reaction rate on the compartment volume:
  - if we change the compartment volume, we change the *local* reaction term
  - this doesn't make sense physically: the latter is an intensive quantity
  - maybe we should also rescale the reaction rate by the ratio of old to new volumes, such that the local term is not affected by a change in the compartment volume?

#### between two compartments
- reactions involving species in two compartments are assumed to take place on the membrane separating them
- again the inputs are concentrations, but the output is a total amount being transferred via the membrane from one compartment to the other
- to get back the concentration, we need to divide by the compartment volume
- this means if we change the volume, we change the reaction rate, since we don't also change the volume factor hard-coded into the rate equation in the SBML
  - maybe we should?
