### model units
- for each model, the user should set units of time, length, volume and amount
- we import/export SBML model units: `substanceUnits`, `timeUnits`, `lengthUnits`, `areaUnits`, `volumeUnits`, and ignore any other units present in the SBML file
   - if not present, we use the COPASI defaults:

| unit | Time | Length | Volume | Amount |
|------|------|--------|--------|--------|
| COPASI defaults | s (second) | m (metre) | ml (millilitre) | mmol (10^-3 mol) |
| SI | s (second) | m (metre) | m^3 (cubic metre) | mol (Avodagro's number 6.02214076e23) |

- note both SBML and COPASI treat Area and Volume as independent units, rather than being derived from Length, e.g. `Litre` for volume but `Metre` for length seems common.
- we also treat Volume as an independent unit from Length to maintain compatibility with existing models / common practice
- but we set the area units to length units squared to try to ensure consistency with diffusion constant units, and flux units for membrane reactions

### DUNE units

- DUNE takes a set of PDEs to solve, where all numbers assumed to have correct and consistent units
- just need to ensure all our units are consistent before we construct the PDEs

### units user sees / interacts with

- everything is in model units
- the GUI sometimes allows user to input numbers in different units than the model units
   - e.g. image size they can choose the length unit
   - but it is then converted to model units
- species concentration units: amount / volume
- diffusion constants units: length^2/time
- compartment reaction rates: concentration / time = amount / volume / time
- membrane reaction rates: amount / area / time

### open issues

- what to do with custom unit in SBML doc
  - currently we ignore it and use the COPASI default instead
  - instead we should import it and add it to the list of units in the GUI
  - see [#103](/lkeegan/spatial-model-editor/issues/103)

- what to do when model units are changed?
  - goal is to treat units properly, i.e. update numerical values to reflect the change in units
  - when length unit changes, we update values of
     - pixel width
     - x,y min/max values
     - mesh points
     - compartment interior points
     - todo: diffusion constants?
     - todo: flux for membrane reactions (has units `amount`/`length`^2/`time`)
  - when volume unit changes
     - todo: compartment volumes?
     - todo: concentrations?
  - when time unit changes
     - todo: diffusion constants?
     - todo: reaction rates?
        - ideally by constants involved having units & being approriately rescaled...
  - when amount unit changes
     - todo: concentrations?
     - todo: membrane reactions?

- 2d or 3d?
  - typically reaction rates, diffusion constants etc. will have 3d units
  - need to work out how to sensibly relate these to our 2d simulation (e.g. consider it a 2d slice with an implied thickness? but what about diffusion in third dimension?)
  - todo: look up 2d vs 3d diffusion: is there a trivial rescaling between the two?
  - also if we have unit length in 3rd dimension, changing units changes the compartment volumes
     - this might not be an issue, since the volume should not play a direct role in the PDEs
     - but maybe good to give user option to set 3rd dimension size
     - see [#105](/lkeegan/spatial-model-editor/issues/105)

- variables in SBML can have units that differ from the model units
  - but these are purely cosmetic: for simulations the dimensionless numbers are used, ignoring all units
  - supporting models with inconsistent / different units for different variables in the model will be complicated and prone to errors, both on our side and the user side
  - for now we just ignore these units and use the model units everywhere
  - one option would be to offer to convert the values to model units on import, then remove the units of the variable in the SBML

- in SBML `avogadro` defined as 6.02214179e23 - slightly different to current definition above, but the numerical value is probably not actually used anywhere so it shouldn't matter

## Reaction units

Assuming we only define Length, Amount and Time units, then everything is unambiguous:
- for 3d model, concentration is A/L^3 = A/V == C
- for 3d compartment reaction: units are concentration/time = A/L^3/T = A/V/T = C/T
- for 2d membrane reaction: units are amount/area/time = A/L^2/T = LA/V/T = LC/T

However, if we allow volume V to differ from L^3, we have an ambiguity that we need to resolve in our definitions above, namely what are the units of these three quantities?
- concentration is probably A/V == C (note this is no longer equivalent to A/L^3)
- compartment reactions should be this divided by time, A/V/T == C/T
- but membrane reactions: intuitive units are A/L^2/T, but this is no longer equivalent to LC/T

So, at least two things that need to be done:
1. we need to decide what our units are for these quantities
2. we need to work out what the SBML spatial units are (or if they implicitly assume V=L^3)

Also:
- if we use C/T for compartments, but A/L^2/T for membranes, then 2d->3d rescaling is different for the two values
- if unit of length is changed, then relative values of these two quantities also need rescaling - not very intuitive for the user...

related issues:
- [#61](/lkeegan/spatial-model-editor/issues/61)
- [#103](/lkeegan/spatial-model-editor/issues/103)
- [#105](/lkeegan/spatial-model-editor/issues/105)