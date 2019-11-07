### model units
- for each model, the user should set units of time, length, volume and amount
- we import these model units from the SBML model
   - if not present, we use the COPASI defaults:

| unit | Time | Length | Volume | Amount |
|------|------|--------|--------|--------|
| COPASI defaults | s (second) | m (metre) | ml (millilitre) | mmol (10^-3 mol) |
| SI | s (second) | m (metre) | m^3 (cubic metre) | mol (Avodagro's number 6.02214076e23) |

- note both SBML and COPASI treat Area and Volume as independent units, rather than being derived from Length, e.g. `Litre` for volume but `Metre` for length seems common.
- we also treat Volume as an independent unit from Length to maintain compatibility with existing models / common practice
- but we set the area units to length units squared to try to ensure consistency with diffusion constant units

### units user sees / interacts with
- everything must be in model units
- the GUI sometimes allows user to input numbers in different units than the model units
   - e.g. image size they can choose the length unit
   - but it is then converted to model units
- diffusion constants may also need converting
- what to do with numbers with units that are not the model units set above?
  1. rescale number to have the right units (but then user loses original value - not very user friendly)
  2. maintain original number and unit in GUI (and store this info as an annotation in SBML), use rescaled value with model units internally and in SBML (more user friendly, but less robust, have to ensure annotations remain consistent etc)

- what to do when model units are changed?
  - treat units properly: rescale all numbers appropriately
- 2d or 3d?
  - typically reaction rates, diffusion constants etc. will have 3d units
  - need to work out how to sensibly relate these to our 2d simulation (e.g. consider it a 2d slice with an implied thickness? but what about diffusion in third dimension?)
  - todo: look up 2d vs 3d diffusion: is there a trivial rescaling between the two?
  - also if we have unit length in 3rd dimension, changing units changes the compartment volumes (maybe not an issue, since the volume should not play a direct role in the PDEs)

### SBML units

- in SBML we can specify the units of all quantities
- but they are purely cosmetic: for simulations the dimensionless numbers are used, ignoring all units
- todo: investigate the units checking functions in libSBML
- currently we import/export model-wide SBML units: `substanceUnits`, `timeUnits`, `lengthUnits`, etc - and ignore any other units
- supporting models with inconsistent / different units for different variables in the model will be complicated and prone to errors, both on our side and the user side
- one solution may be to add a number with non-consistent units as an annotation, and store a rescaled number with the correct model units as the actual value
- NOTE: in sbml `avogadro` defined as 6.02214179e23 - slightly different to current definition used above, but the numerical value is probably not actually used anywhere so shouldn't matter

### DUNE units

- no issues here: DUNE takes a set of PDEs to solve, where all numbers assumed to have correct and consistent units
- just need to ensure all our units are consistent before we construct the PDE

related issues:
- [#61](/lkeegan/spatial-model-editor/issues/61)
- [#103](/lkeegan/spatial-model-editor/issues/103)
- [#105](/lkeegan/spatial-model-editor/issues/105)