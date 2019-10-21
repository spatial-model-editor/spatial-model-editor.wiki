### Issues when converting an ODE model to a PDE

#### within a compartment
- rate equations in SBML give a result in terms of amount, not concentration
- the inputs are concentrations, which means there is an implicit compartment volume factor in the equation to convert the result into an amount
- to get back the concentration for the PDE, we divide by the compartment volume
  - so in the limit of no spatial variation in the species concentrations, the PDE gives the same results as the ODE
- this means if we want to change the volume of the compartment in the model, but keep the same reaction, we will also need to rescale the reaction equation by the ratio of old to new volumes to cancel out the hard-coded volume factor
  - maybe we should do this?

#### between two compartments
- reactions involving species in two compartments are assumed to take place on the membrane separating them
- again the inputs are concentrations, but the output is a total amount being transferred via the membrane from one compartment to the other
- to get back the concentration, we need to divide by the compartment volume
- this means if we change the volume, we change the reaction rate, since we don't also change the volume factor hard-coded into the rate equation in the SBML
  - maybe we should?
