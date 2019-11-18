We save and import models in SBML format with the (draft) Spatial extension:
- <http://sbml.org/Documents/Specifications/SBML_Level_3/Packages/spatial>

Open issues / things to clarify

- x,y,z ordering in `SampledField`
  - SampledField is a flat array containing n1 x n2 x n3 samples
  - n1, n2, n3 are matched to coordinate axes of model (presumably n1 <-> `coord1` == `cartesianX`, etc)
  - but ordering within array is *not* specified
    - we are assuming n1 index first, then n2, then n3, i.e.
    - index of point [i1][i2][i3] = i1 + n1 * i2 + n1 * n2 * i3
  - note also array bounds not clear in spec (3.50.1)
    - we are assuming that i1 corresponds to physical point minX + (i1/n1)(maxX-minX), etc.
    - the spec has example of 10x5 array, with [0][0] point being (minX, minY), and [10][5] point being (maxX, maxY)
    - this is a little unclear, as [10][5] is out of the array bounds, but if it were within the array then we would match the specification for this example
  - see [#56](/lkeegan/spatial-model-editor/issues/56)