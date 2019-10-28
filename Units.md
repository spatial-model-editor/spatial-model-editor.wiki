lots of possible implementations for units - should focus on one that reduces possibility of user confusion / error, and with as much consistency checking as possible

### internal units
- for each model, the user should set units of time, length, volume and amount

| unit | Time | Length | Volume | Amount |
|------|------|--------|--------|--------|
| SI | s (second) | m (metre) | m^3 (cubic metre) | mol (Avodagro's number 6.02214076e23) |
| COPASI defaults | s (second) | m (metre) | ml (millilitre) | mmol (10^-3 mol) |

- note both SBML and COPASI treat Area and Volume as independent units, rather than being derived from Length, in particular `Litre` for volume but `Metre` for length seems common.
- for now we always set area units to lenght units squared
- we then use these units both in the GUI and in the SBML document

### units user sees / interacts with
- user will have models using range of units for species amounts, concentrations, reaction rates, volume, etc.
- diffusion constants may also need converting
- what to do with numbers with units that are not the model units set above?
  1. rescale number to have the right units (but then user loses original value - not very user friendly)
  2. maintain original number and unit in GUI (and store this info as an annotation in SBML), use rescaled value with model units internally and in SBML (more user friendly, but less robust, have to ensure annotations remain consistent etc)
- what to do when model units are changed?
  - offer to either rescale all numbers appropriately, or do nothing?
- 2d or 3d?
  - typically reaction rates, diffusion constants etc. will have 3d units
  - need to work out how to sensibly relate these to our 2d simulation (e.g. consider it a 2d slice with an implied thickness? but what about diffusion in third dimension?)
  - todo: look up 2d vs 3d diffusion: is there a trivial rescaling between the two?
  - also if we have unit length in 3rd dimension, changing units changes compartment volumes

### SBML units

- in SBML we can specify the units of all quantities
- but they are purely cosmetic: for simulations the dimensionless numbers are used, ignoring all units
- this means all units must be consistent (i.e. cancel out) in the SBML model
- todo: investigate the units checking functions in libSBML
- currently we import/export model-wide SBML units: `substanceUnits`, `timeUnits`, `lengthUnits`, etc
- ideally we want the numbers in SBML to be the same as those we display in the GUI
- one solution is to add a number with non-consistent units as an annotation, and store a rescaled number with the correct model units as the actual value, as mentioned above.
- when importing an existing model with various defined units, have to avoid making a big mess
- NOTE: in sbml `avogadro` defined as 6.02214179e23 - slightly different to current definition used above, but the numerical value is probably not actually used anywhere so shouldn't matter

### DUNE units

- no issues here: DUNE takes a set of PDEs to solve, all numbers assumed to have correct and consistent units
- just need to ensure all our units are consistent before we construct the PDE

related issues:
- [#61](/lkeegan/spatial-model-editor/issues/61)
- [#103](/lkeegan/spatial-model-editor/issues/103)