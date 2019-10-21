### Issues when converting an ODE model to a PDE

### within a compartment
- rate equations in SBML give a result in terms of amount, not concentration
- the inputs are concentrations, but there is then typically an implicit compartment volume factor in the equation to convert the result into an amount
- to get back the concentration, we need to divide by the compartment volume
- this means if we change the volume, we change the reaction rate, since we don't also change the volume factor hard-coded into the rate equation in the SBML
  - maybe we should?
