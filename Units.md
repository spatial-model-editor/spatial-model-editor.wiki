lots of possible implementations for units - should focus on one that reduces possibility of user confusion / error, and with as much consistency checking as possible

### internal units
- for each model, the user should set units of
  - time
  - length
  - amount
- we then use these both in the GUI and in the SBML document

### units user sees / interacts with
- user will have models using range of units
- also reaction rates, etc. typically come with units
- diffusion constants need to have units

### SBML units

- in SBML we can specify the units of all quantities
- but they are purely cosmetic: for simulations the dimensionless numbers are used, ignoring all units
- this means all units must be consistent (i.e. cancel out) in the SBML model
- todo: investigate the units checking functions in libSBML
- ideally we want the numbers in SBML to be the same as those we display in the GUI

### DUNE units

- DUNE takes a set of dimensionless PDEs to solve

related issues:
- [#61](/lkeegan/spatial-model-editor/issues/61)